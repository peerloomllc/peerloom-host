# @peerloom/host

Shared library-host substrate for PeerLoom apps. Extracted from PearTune so
PearCinema consumes it instead of copy-forking it.

Approved 2026-08-12. Design and rationale live in
`../proposals/2026-08-12-shared-host.md`.

## Why this exists

The suite has copy-forked shared code three times and each copy drifted:
`scripts/release.sh` four ways, the seeder from PearCircle into PearCal, and the
release library that has sat unextracted since 2026-07-23.

PearTune's host is roughly ten times the size of any of those, and it is the
piece where drift is not cosmetic. Two divergent copies of a firewall gate and a
revoke path is a security problem, not a tidiness problem.

## What is in, and the test for it

One question decides every file: **would a second app need this essentially
unchanged?**

| Module | What it is |
| --- | --- |
| `createProtocol` | Brands the whole wire for one app: topics, link scheme, id namespaces, relay key. |
| `LibraryHost` | The daemon. One HyperDHT server, the firewall, discovery-topic announce, the expiry sweep, and every operator action that has to cut somebody off. |
| `serveMedia` | The media CHANNEL - registration order, backpressure, chunking, the scope chokepoint, `media.stream`. The app hands in a method table. |
| `gate` | `decide()` says who may OPEN a connection. `Connections` says who may KEEP one. |
| `grants` | The host-local, never-replicated allow-list: people, per-person grants, revoke. |
| `identity` | The 32-byte host seed and the keypair derived from it. |
| `pair` | The `<app>/pair/1` window, QR and link pairing, one-shot tokens. |
| `presence` | Live push senders per device, so the host can speak first. |
| `dashboard-auth` | The LOCK on the control plane: password gate, sessions, rate limiting, fail-closed bind check. Per-app session cookie. |
| `logprune` | Operator daemon plumbing. |
| `update-check`, `update-apply` | "A new version is out" and "Update now" for desktop apps, driven by a per-app config. |
| `framing` | compact-encoding message shapes. |

A method table does **not** pass the test. The method table IS the app: audio
methods are not video methods. Adapters, browse, cast drivers and source probes
stay app-local for the same reason.

## Standing up a host

```js
const { createProtocol, LibraryHost } = require('@peerloom/host')

const protocol = createProtocol({ app: 'pearcinema', displayName: 'PearCinema' })

const host = new LibraryHost({
  protocol,
  dataDir: './host-data',
  libraryName: 'The Cinema',
  media: (host) => ({
    methods: {
      'library.list': async (ctx) => adapter.list(ctx.params),
      'resume.set': async (ctx) => state.setResume(ctx.owner, ctx.params)
    },
    mutating: ['resume.set'],
    openStream: async (params) => adapter.stream(params),
    // Optional. Replaces the built-in ping body, for clients that read more from it
    // (PearTune's phones read `caps`).
    ping: async (ctx) => ({ protocol: 1, libraryId: ctx.libraryId, caps: {} })
  }),
  // A cast target is NOT a HyperDHT connection, so connections.kill() cannot reach
  // it. Revoke calls this to actively stop the device.
  silence: async (deviceKey) => casts.stopFor(deviceKey)
})

await host.ready()
console.log(host.startPairing())   // the pairing link, for the QR
```

Handlers get a `ctx` carrying only **authenticated** facts - `ctx.grant`,
`ctx.scope`, `ctx.owner`, `ctx.deviceKey` all come from the Noise-proven remote
key, never from params. Returning a value sends it as the response body; returning
undefined means the handler answered for itself. Throwing `ctx.notFound()`,
`ctx.forbidden()` or `ctx.badParams()` sends that typed code, and anything else
becomes `EINTERNAL` with its message swallowed.

## Branding the wire

```js
const { createProtocol, Grants, PairSession, decide, Connections } = require('@peerloom/host')

const protocol = createProtocol({ app: 'pearcinema', displayName: 'PearCinema' })
// protocol.PAIR_PROTOCOL  -> 'pearcinema/pair/1'
// protocol.MEDIA_PROTOCOL -> 'pearcinema/media/1'
// protocol.LINK_SCHEME    -> 'pear://pearcinema/pair'
```

Everything app-specific about the protocol is decided in that one call, and
downstream modules take the returned object rather than reaching for a constant.
That is what makes cross-app isolation structural: a PearTune phone dialing a
PearCinema host completes Noise, opens a mux, asks for `peartune/media/1`, gets
no channel, and goes away. Quiet and total, with no half-connected state.

**The app slug is a data identifier, not a display name.** It seeds the id
namespaces, so `libraryId` and every item id derived from it change if the slug
changes - which orphans every resume position in the field. Pick it once.
`displayName` only reaches error text and may change freely.

## Two rules that are security bugs if broken

1. **The grant store is host-local and never replicated.** If the allow-list
   lived in a shared ledger, a revoked device would still hold a writer key and
   could append a row putting itself back on the list.
2. **Revoke must kill live connections, not just future ones.** The firewall hook
   runs once, at connect time, and never again. Revoking a phone mid-stream would
   otherwise do nothing until it happened to reconnect. `Connections.kill()` is
   the teeth, and `destroy()` rather than `end()` is deliberate: a graceful
   half-close would let a revoked device finish the film.

The acceptance test is on hardware, not in this suite: pair a phone, play,
revoke mid-playback from the dashboard. Within a second, reconnect is denied and
browse, next-item and art all fail. **A green unit suite does not substitute for
it**, because the failure mode is a live socket that does not die.

## No relay key lives here

`relayThroughFor` returns null the moment `relayKey` is null, so "no relay" is a
config value rather than an architectural change. PearTune passes its key;
PearCinema passes none, because video at 8 Mbps is 3.6 GB per hour. Keeping the
key out of the package is what makes that true for every consumer instead of true
by accident for one - and there is a test asserting the package exports no baked
constants at all.

## Consuming it

```json
"@peerloom/host": "file:../peerloom-host"
```

Matching how `@peerloom/core` and `@peerloom/device-link` are already consumed.

**Do not copy `@peerloom/core`'s `overrides` block.** That block pins native
addons because iOS links them by exact framework version and any drift is
`ADDON_NOT_FOUND` at launch. This package runs in Node on a server, not in a Bare
worklet on a phone. No iOS, no trap.

## Update check and apply

`update-check` asks GitHub whether a newer release exists. `update-apply`
downloads this machine's artifact, checks it against its signed `.sha256` sidecar
and installs it. Both use Node built-ins only (and each other), so an app that does
not want the whole package can copy just these two files.

Everything app-specific is one config object:

```js
const config = {
  name: 'PearOffice',            // for messages
  slug: 'pearoffice',            // user agent "<slug>/<version>", temp dir "<slug>-update-"
  repo: 'peerloomllc/pearoffice-releases',
  envPrefix: 'PEAROFFICE',       // <PREFIX>_NO_UPDATE_CHECK, <PREFIX>_UPDATE_LATEST_URL, <PREFIX>_VERSION
  assets: {                     // a RegExp or a function (name) => boolean, tested on asset names
    win32: /^PearOffice-Setup-.*\.exe$/i,
    darwinArm64: /-mac-arm64\.dmg$/i,
    darwinX64: /-mac-x64\.dmg$/i,
    appImage: /\.AppImage$/i,
    deb: /\.deb$/i
  },
  mac: { appBundle: 'PearOffice.app', teamId: 'G79ALD29NA', daemonPlist: null, hostArgv: null },
  linux: { unit: null, debHelper: null },
  windows: { service: null, installerArgs: ['/S', '--force-run'] }
}

const { createUpdateChecker } = require('@peerloom/host/update-check')
const { UpdateApplier } = require('@peerloom/host/update-apply')

const { checker } = createUpdateChecker({ config, currentVersion: app.getVersion(), firstDelayMs: 30000 })
const applier = new UpdateApplier({
  config,
  getUpdate: () => checker && checker.get(),
  onRelaunch: () => { app.relaunch(); app.exit(0) },
  onQuit: () => app.exit(0)
})
```

What the optional parts change:

- `linux.unit`, `windows.service`, `mac.daemonPlist` + `mac.hostArgv`: the app
  runs under a service manager. Leave them null for a plain tray app and no
  service is looked for.
- `mac.pkgRequestDir`: the app ships as a `.pkg` and runs as a service under
  a person's account, which cannot run `installer`. The apply writes
  `apply.json` (`pkgPath`, `sha256`, `version`) into this folder for a root
  LaunchDaemon installed by the package (PeerLoom Seeder's
  `packaging/macos/updater-helper.sh`), which checks the digest, signing team,
  notarization and version again before installing. The download is kept for
  it. Null means the `.dmg` swap above.
- `linux.debHelper`: a root-owned helper plus polkit rule installed by the .deb,
  which re-checks the digest as root. Null means `pkexec dpkg -i <file>` (the
  desktop asks for a password), then the app relaunches.
- `windows.service` null: the installer is started detached and the app quits
  (`onQuit`) so its files can be replaced.

The check is off inside a container (`/.dockerenv`) or when
`<PREFIX>_NO_UPDATE_CHECK` is set. It fails open: a GitHub error is recorded
and never thrown. An apply refuses without a `.sha256` sidecar signed by the release
scripts (`<artifact>.sha256.sig`, see peerloom-release), deletes a file
whose digest does not match, refuses an installer older than the release tag and
on macOS refuses a bundle signed by any team other than `mac.teamId`.

The download goes into a `<slug>-update-*` folder in the temp folder, removed
once the update is installed or has failed. A Windows installer still reads its
file after the app quits, so that folder stays until the next `UpdateApplier`
is made, which clears any such folder over an hour old
(`clearUpdateDownloads`).

An AppImage cannot use Electron's `app.relaunch()`: it runs from a mount that is
gone once the app exits. PearOffice's `desktop/updates.js` starts the new file
from a shell outside the mount instead.

`test/update-configs.js` holds the PearOffice config and PearTune's equivalent.

## Status

Phases 1 and 2 done. The package can stand up a working host: pair a device, serve
it methods and bytes, revoke it, and watch the socket die. That is proven end to
end in `test/server.test.js` over a real DHT testnet - real Noise, real Protomux,
real Hyperbee, nothing faked below the method table.

In the package and tested:

- `createProtocol` and the whole `protocol/` layer
- `gate`, `grants`, `identity`, `presence`, `pair`, `logprune`
- `update-check`, `update-apply` (moved from PearTune 2026-10-05, generalised so
  PearOffice uses them now; PearTune has not switched yet)
- `serveMedia` - the channel seam
- `LibraryHost` - the daemon

Still in PearTune, to follow:

- `state.js` - the host-as-hub user store (favorites, resume, counts, playlists).
  Genuinely shared behaviour wrapped around an app-specific kind vocabulary, so it
  needs the same treatment `ids` got rather than a straight move.
- `avatars.js` - device photos. Small, and it moves with `state`.
- The dashboard PAGE. Open question 3 in the proposal is now answered by splitting
  it rather than choosing a side: the LOCK is shared machinery and security-critical,
  so it lives here and is tested once; the PAGE is per-app copy and branding, so it
  stays with the app. PearTune keeps its own login-page and XSS tests alongside it.

**PearTune is migrating** (started 2026-09-17, plan in
`../proposals/2026-09-17-peartune-host-migration-plan.md`). The iOS 1.0.0 outcome
that option C waited on is known. The first step brought back what PearTune's own
host did that this package did not: three ways a narrowed person's device ended up
seeing everything, bookmarks, owner claim, unannounce on close and 0600-on-read for
secrets. `test/peartune-parity.test.js` pins each one. `test/brand-compat.test.js` is the standing guarantee that the migration
stays mechanical - it pins PearTune's protocol strings and id preimages as
literals, because a refactor that broke them would throw nothing, start fine, and
simply orphan every phone in the field.

## Testing

```
npm test
```

MIT.
