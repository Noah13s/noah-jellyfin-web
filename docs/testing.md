# Testing the maintained player

Run from the repository root with Node 24 and npm 11:

```sh
npm ci --ignore-scripts --allow-remote=all --no-audit --no-fund
npm run test:local
```

The local command runs source verification, the focused safety lint, the
TypeScript check, all Vitest files and the Cast contracts. Run
`npm test -- --coverage` to generate local coverage. GitHub Actions builds
and uploads the release `dist/` and its integrity manifest.

## Test ownership

| Layer | What it proves | Boundary |
| --- | --- | --- |
| Vitest policy/DOM tests | Recovery decisions, resume, subtitles, bridge and UI behavior | Simulated DOM; no physical decoder |
| Cast contract tests | Receiver ownership, ACK/error paths, cold rejoin, track reload and lifecycle | Fake Google SDK; not receiver radio/network behavior |
| Source verification and safety lint | Integration hooks, worker integrity, no dynamic code execution | Not a full security audit |
| Production build | Shipping module graph and type compatibility | Does not play a video |

The Cast cases were migrated from the integration repository's legacy bundle
tests. Fixture pagehide events now model trusted document events, and the cold
restore fixture sets `isInitialized` on the **native transport**, as the real
plugin does. No production recovery condition was relaxed to make them pass.

The old resume bundle harness is an archived deployment test, not a gate for
this source player. Current resume/recovery regressions belong beside
`src/plugins/noah` and the HTML player. New tests must import the maintained
source, not copied deployment bundles.

### Audio and subtitle intent across iframe replacement

`trackSelection.test.js` covers manual choices on a French/Polish-default file,
subtitles off, account/server/item/source isolation, replaced files, changed
track metadata, expiry, bounded storage and unavailable browser storage.
`embedded.test.js` destroys the embedded module and opens its replacement while
retaining browser storage; both preparation and Play must receive the selected
source ID and track indices. Existing recovery tests cover the in-place path.

Only explicit local-player track changes are remembered. Defaults are not
recorded as user intent. Choices live in this browser for up to 30 days, with
at most 64 item/source records. Restoring requires the same account, server,
item, source ID, source ETag and matching track metadata. Invalidated choices
defer to the normal server selection. Private-storage denial must not prevent
playback; in that case a choice cannot survive complete frame destruction.

For live verification, use an isolated account and a multilingual file whose
default audio differs from the manual selection. Choose audio and subtitles,
close and reopen, and inspect the negotiated source/audio/subtitle indices;
then check seek, recovery and subtitles off. A mocked DOM test does not prove
Safari decoding, audio rendering or all historical incident causes.

Native decoder/emulator and disposable Jellyfin storage/service checks are owned
by the private Noah Stream integration repository. Physical Cast, Safari, HDR,
Bluetooth and TCL frame pacing still require targeted device validation.

## Python audit tools

```sh
python3 -m venv .venv-tests
.venv-tests/bin/python -m pip install --only-binary=:all: --require-hashes -r scripts/requirements-test.txt
.venv-tests/bin/python -m coverage run --rcfile=.coveragerc -m unittest discover -s scripts -p test_unused.py
.venv-tests/bin/python -m coverage xml --rcfile=.coveragerc -o coverage/python.xml
```

Use the venv's `Scripts/python.exe` on Windows. The translation audit runs in
a temporary checkout. SonarCloud is separate from build and publication.
