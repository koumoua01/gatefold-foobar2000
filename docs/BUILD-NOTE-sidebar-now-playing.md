# Build note — the sidebar now-playing fix branch

A record of one local build of the branch `pr/sidebar-now-playing`: what was produced, with which
tools, what passed, and what was deliberately not run here. Companion to
[RELEASING.md](RELEASING.md) (the release procedure) and [BUILD-NOTE.md](BUILD-NOTE.md) — the same
build of `1.4.6` from `main` (the file lives on `main`), whose sections this note refers back to.

| | | |
|---|---|---|
| Branch | `pr/sidebar-now-playing`, commit `8a07a16` — *Sidebar: track the playing playlist, not the host's stale flag* |
| Date | 2026-12-08, 08:56–09:08 (+07:00, Asia/Vientiane) |
| Version | `1.4.6` — the branch does not bump it; `package.json`, `theme/js/version.js`, `theme/gatefold.json` agree |
| Working tree | clean before and after; no tracked file was modified by the build (this note is the only new file) |
| Result | **All checks pass.** 509 end-to-end assertions in 41 tests, 0 failures. 5 files built — two packages, two panel packages and the checksum file — the installer included. |

## 1. What is being built, and what it is meant to prove

The branch fixes one behaviour: the now-playing glyph in the playlist sidebar was a snapshot of the
host's `isPlaying` flag, taken only when playlist structure changed, so starting playback in the
playlist already open moved nothing and a stop left frozen bars behind. The branch keeps the value
in the interface instead (`theme/js/library.js`: `playingGuid`, `markPlayingPlaylist`, `plMarker`)
and feeds it from one transport hook that fires after a successful `playlist.playTrack`
(`theme/js/bridge.js`: `onPlayStarted`). Playback events repaint what is already known; the host's
flag is read once, as a starting value.

What a build can show, then, is not the glyph moving on a real interface — that needs foobar2000
with the component loaded, see §8 — but that the branch still packages, still passes every existing
check, and that the fix, and only the fix, is what the produced files carry.

That last point is the useful result of having the `1.4.6` build of `main` still on disk: the two
theme archives were compared entry by entry (§3), and exactly two files differ.

## 2. What was built

Everything lands in `dist/` (git-ignored). Sizes and SHA-256 as produced by this build:

| Artifact | Size | SHA-256 |
|---|---|---|
| `dist/gatefold-theme-1.4.6.zip` | 1 606 655 B (1.53 MiB) | `147aafdf59d0e86937c7bfe6cd263da2d60c00e4da51db00ea75f9a884eea822` |
| `dist/Gatefold-Setup-1.4.6.exe` | 15 124 169 B (14.4 MiB) | `39e288f80835570f2f1c7bba88227333675ad8b0514c72b65a435b358c5caa11` |
| `dist/SHA256SUMS.txt` | 181 B | — |
| `dist/panels/gatefold-seekbar-1.0.1.zip` | 255 778 B (250 KiB) | `c22e89cc50a440d57acc33dbf0a98f07479596972ffab7b7f21881c407d475cd` |
| `dist/panels/gatefold-covers-1.0.1.zip` | 513 682 B (501 KiB) | `7acd9e1aee18b6ebdb874f0d72669e27925947162587952d335af03d68ead9b5` |

`dist/SHA256SUMS.txt` is in the format the in-app updater parses, one asset per line, both lines
re-hashed against the files after writing:

```
147aafdf59d0e86937c7bfe6cd263da2d60c00e4da51db00ea75f9a884eea822  gatefold-theme-1.4.6.zip
39e288f80835570f2f1c7bba88227333675ad8b0514c72b65a435b358c5caa11  Gatefold-Setup-1.4.6.exe
```

The theme archive was verified the way the updater reads it: one top-level folder `gatefold/`
(147 zip entries — 146 files plus one directory entry), `gatefold/index.html` present,
`gatefold/js/version.js` reading `export const VERSION = '1.4.6';`, `gatefold/gatefold.json` at the
same version, deflate-compressed, and **no file on disk missing from the archive** (146 files on
disk, 146 in the zip, 0 differences).

The two panel packages are built by `panels/build.py` from `panels/VERSION` (`1.0.1`) — seekbar 17
files, covers 34 — and each carries this branch's `theme/js/bridge.js` as `gf/bridge.js`, which was
confirmed byte for byte against `theme/js/bridge.js`.

The previous build of `main` was moved aside rather than overwritten, because it carries the same
version number: `dist/prev-main-1.4.6/` holds `gatefold-theme-1.4.6.zip`,
`Gatefold-Setup-1.4.6.exe` and its `SHA256SUMS.txt` as they were produced on 2026-11-30 / 2026-12-04.

## 3. Proof that the fix is in the packages — and nothing else is

Both theme archives (`dist/prev-main-1.4.6/gatefold-theme-1.4.6.zip` and the new one) were opened
and every entry hashed. They hold the same 146 files; two differ:

| Entry | `main` (1.4.6) | this branch |
|---|---|---|
| `gatefold/js/bridge.js` | `218701dcc7400a61…` | `a7a17e40244ebf31…` |
| `gatefold/js/library.js` | `f3ee6ac4f95b2e99…` | `abac47704aa8f668…` |

Nothing was added and nothing removed. The branch's commit touches exactly those two files, so the
archive is the fix and the fix is the archive — no stale copy of the old sidebar code survived
packaging. The installer compresses `theme/` directly (`Compressing:
installer\..\theme\js\…` in `dist/iscc-sidebar.log`), so the same 146 files are inside it.

The size growth matches: the theme archive is 1 241 B larger than the `1.4.6` one
(1 606 655 vs 1 605 414 B) and the installer 793 B (15 124 169 vs 15 123 376 B).

## 4. Environment

| | |
|---|---|
| OS | Windows 11 Home Single Language, 10.0.26300, 64-bit |
| CPU / RAM | Intel Core Ultra 9 185H (22 logical CPUs) / 23.4 GB |
| PowerShell | 7.7.0 |
| Node.js / npm | v26.13.1 / 12.2.3 |
| Python | 3.12.14 |
| Playwright | 1.56.0 |
| onnxruntime-web | 1.22.0 (vendored copy in `theme/js/vendor/ort/` matches — checked by `tools/check.mjs`) |
| Browser under test | Microsoft Edge 158.0.4370.61 (`CHROMIUM=` — Playwright's own Chromium cannot be downloaded on this machine, see BUILD-NOTE.md §5.2) |
| Inno Setup | 6.7.4, per-user in `%LOCALAPPDATA%\Programs\InnoSetup6` |
| Bundled software | foobar2000 2.26.1, foo_ui_webview2 `v2.0.0`, WebView2 bootstrapper 1.3.323.19 — all from `installer/.dl-cache`, hashes re-verified |

## 5. What was run, in order

```powershell
node tools/check.mjs                       # static checks — all green
# package theme/ into dist/gatefold-theme-1.4.6.zip; SHA256SUMS.txt after the installer
python panels/build.py dist\panels         # the two panel packages
pwsh installer/fetch-deps.ps1 -Fb2kVersion 2.26.1 -ComponentTag v2.0.0   # the bundled software
ISCC /DAppVersion=1.4.6 /DRepoUrl=… installer\gatefold.iss              # → the installer
python tests/e2e.py                        # 41 tests, run as the 8 CI shards
```

Wall clock: checks 08:58, archive 08:59:07, bundled software 08:59:27, installer 08:59:56–09:00:21,
the test suite 08:58:36–09:07:42 (§7). No step needed the network: the bundled software was served
entirely from `installer/.dl-cache`.

`installer/fetch-deps.ps1` failed at its last line again, exactly as recorded in BUILD-NOTE.md §9
item 5: every file was fetched from the cache and hashed first, and *then* the step that writes
`$env:GITHUB_OUTPUT` threw because that variable is only set inside GitHub Actions.

The relevant lines of its output, in its own order:

```
  signature: Valid CN=Illustrate Ltd, O=Illustrate Ltd, L=Bury, C=GB
  signature: Valid CN=Microsoft Corporation, … C=US
  5272e5755b8e65bf389d46e5c37f60db188706e6570ef4da14f4367e3e6d6092  foo_ui_webview2-2.0.0.fb2k-component
  72fe15a88b085ee4e49d68114e2bb9655000c2e0fdf40dcc128bbef8bcaf3600  foobar2000-x64_v2.26.1.exe
  10fd2720374297d03886c70bb3ef26dcdf985d55b30ef885da05233037fa0375  MicrosoftEdgeWebview2Setup.exe
Out-File: …\fetch-deps.ps1:94  Cannot bind argument to parameter 'FilePath' because it is null.
```

The hashes match `installer/deps.lock.json` (`foobar2000_sha256`) and the previous build's
`installer/deps/SHA256SUMS.txt`, so the compiler was given the same three bundles as before.

## 6. Static checks — `node tools/check.mjs`

Verbatim output:

```
✓ 92 scripts parse
✓ no host calls that block foobar2000's UI thread
✓ version 1.4.6
✓ de.js: 1238 strings translated
✓ en.js: 1238 strings translated
✓ es.js: 1238 strings translated
✓ zh.js: 1238 strings translated
✓ loudness meter: 7 reference checks
✓ radio: versions, scores and 20 simulated radios (3 of 480 tracks from sound-alike strangers)
```

Exit code 0 — identical to the `1.4.6` build, as expected: the branch adds no string, no version
change and no new host call. The radio simulation draws from a fixed seed, so its `3 of 480` is
reproducible rather than a different run.

## 7. End-to-end tests — `python tests/e2e.py`

41 tests / 509 assertions, run as the 8 parts CI uses (`SHARD=i/8`) against the mocked
foo_ui_webview2 bridge in headless Edge, with network access blocked. Each part's tests and
assertion counts:

| Part | Tests | Assertions `ok` | Failed |
|---|---|---|---|
| 1/8 | language_zh, sound_panel, up_next, stability | 42 | 0 |
| 2/8 | language_de, lyrics_sync, level, sound_offer, text_clipping | 42 | 0 |
| 3/8 | language_es, playlists, photo_separators_import, cover_sharpness, layout | 36 | 0 |
| 4/8 | language_en, tooltips, fb2k_prefs, folders, sound_ai | 96 | 0 |
| 5/8 | guests_select_separators, archives, heavy_library, canvas_idle | 36 | 0 |
| 6/8 | columns, settings, updates, vu, colors, cover_pick | 81 | 0 |
| 7/8 | language_ru, youtube, canvas_volume, welcome, album_details, tracks | 75 | 0 |
| 8/8 | youtube_captions, playlist_editing, windows, smart_color_radio, similar_albums, editions_artists | 101 | 0 |
| **Total** | **41 tests** | **509** | **0** |

Same tests, same part assignment and the same per-part assertion counts as the `1.4.6` build of
`main` — so the fix changed no behaviour the suite watches, and the suite's view of the interface is
unchanged. Logs: `dist/e2e-sidebar/shard-<n>.log` and `dist/e2e-sidebar/rerun-shard-<n>.log`.

### 7.1 Four parts aborted under load; all pass on their own

Run all 8 parts at once on this one laptop and parts 1, 3, 5 and 7 pass while the other four die on
an exception (parts 2 and 4 get as far as one check each). The exceptions are the flake
BUILD-NOTE.md §5.1 described, now in four places:

```
part 2, language_de     Page.evaluate: TypeError: window.__i18nMissing is not iterable
part 4, language_en     Page.evaluate: TypeError: window.__i18nMissing is not iterable
part 6, columns         Page.evaluate: TypeError: Cannot read properties of null (reading 'click')
part 8, youtube_captions  Page.fill: Timeout 30000ms exceeded — waiting for "#view-youtube .yt-search input"
```

Re-run one at a time, all four pass completely: 98 s, 105 s, 110 s, 109 s (42, 96, 81, 101
assertions). The code under test is fine; what is fragile is the waiting — each of these reads a
value or clicks a button after a fixed sleep instead of waiting for the thing itself. CI runs one
part per runner, so it is much less likely to hit this, but a slow runner is exactly the condition.

### 7.2 The fix itself has no test

No test in `tests/e2e.py` mentions the now-playing glyph (`markPlayingPlaylist`, `plMarker`,
`playingGuid` — no match). The mock does mark playlist `{A}` as `isPlaying: true`
(`tests/fixtures/mock-bridge.js:89`), so the opening paint from the host's flag is exercised, but
nothing checks that starting playback in the open playlist moves the glyph, that pressing Next a
few seconds later does not move it back, or that a stop restores the track count. Those are the
three behaviours the commit fixes. See §10 item 3.

## 8. The installer

`dist\Gatefold-Setup-1.4.6.exe` — 15 124 169 B, version resource `1.4.6` / product `Gatefold` /
company `Gatefold contributors`, **not code-signed** (`NotSigned`, as [SIGNING.md](SIGNING.md)
says), a real Inno Setup package (`Inno Setup Setup Data` present at offset 742 156). ISCC 6.7.4
compiled it in 16.265 s.

The compile log (`dist/iscc-sidebar.log`) lists **157 compressed entries**: the 146 theme files —
this branch's `js/bridge.js` and `js/library.js` among them — the component in both the root and
`x64\` layouts (`foo_ui_webview2.dll`, `WebView2Loader.dll`, the resources README), the foobar2000
installer, the WebView2 bootstrapper, the setup icon, the fresh-config template and `preset-ui.ps1`.
Same 157 as the `1.4.6` build. Every `[Files]` source existed and was read, or ISCC fails the
build, so the package is internally consistent. Compiled twice (once quietly, once to capture the
log): both runs produced 15 124 169 B.

**Built, not installed.** This is the maintainer's machine, and it is already running Gatefold: the
uninstall entry reads *Gatefold for foobar2000 1.4.6* with `InstallDate 20261208` — installed today —
and the profile it wrote (`%APPDATA%\foobar2000-v2\webview-ui\default`, 146 files) carries
`js/library.js` = `f3ee6ac4…` and `js/bridge.js` = `218701dc…`, i.e. exactly the `main` build of §3,
the one this branch fixes. foobar2000 itself is 2.26.3.

The obstacle the 2026-12-04 build ran into is gone: **Smart App Control is now off**
(`HKLM\SYSTEM\CurrentControlSet\Control\CI\Policy` → `VerifiedAndReputablePolicyState = 0`, where it
was `1` and blocking on 2026-12-04, BUILD-NOTE.md §7). So this setup would install — and, same
`AppId` and same version, it would replace those two files in place with the fixed ones.

It was not run as part of this build: writing into a live player's profile — with foobar2000 possibly
open — is the owner's decision, not a build step. The command is one line:

```powershell
$p = Start-Process dist\Gatefold-Setup-1.4.6.exe -ArgumentList '/VERYSILENT','/SUPPRESSMSGBOXES','/NORESTART',"/LOG=$PWD\dist\setup.log" -Wait -PassThru
$p.ExitCode                                    # 0 = installed
# then close and reopen foobar2000; the sidebar should keep the glyph on the playlist that plays
```

**So the fix, as built here, is verified by the suite rather than by watching the glyph.** If the
installer above is run, the profile's `js/library.js` should read `abac4770…` (§3) — one command
tells you whether the fixed theme really landed — and the three cases in §10 item 3 are then the
manual check: start playback in the open playlist (glyph moves), press Next a few seconds later
(glyph stays), stop (the count comes back).

## 9. Nothing else changed

`git status` was clean before the build and is clean after it; no tracked file was touched. The
artifacts and logs are all inside ignored paths (`dist/`: artifacts, `dist/e2e-sidebar/`: test logs,
`dist/iscc-sidebar.log`, `dist/prev-main-1.4.6/`). The runner script used here lives in
`.scratch/` (ignored too); the loop it runs is below, for reproduction:

```powershell
$env:PYTHONIOENCODING='utf-8'; $env:PYTHONUTF8='1'; $env:PYTHONUNBUFFERED='1'
$env:CHROMIUM='C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe'
1..8 | ForEach-Object { $env:SHARD="$($_)/8"; python tests/e2e.py *> "dist\e2e-sidebar\shard-$_.log" }
# then, one at a time for any part that aborted: $env:SHARD='<i>/8'; python tests/e2e.py
```

## 10. Follow-ups

Numbered after BUILD-NOTE.md §9; items marked *carried* are the same open items, unchanged here.

| | What | Where |
|---|---|---|
| 1 | *Carried.* `test_language` reads `window.__i18nMissing` without waiting for the i18n module — aborts under load instead of failing. Hit twice in this build (parts 2 and 4). The fix is a `wait_for_function` on the value, not a longer sleep | `tests/e2e.py:97` |
| 2 | *Carried.* `test_guests_select_separators` reads `artistsState` without waiting for the store. Did not trip this time (part 5 passed under 8-way load), still the same bug | `tests/e2e.py:2536` |
| 3 | **New.** Nothing tests the behaviour this branch fixes: no test starts playback in the open playlist and checks that the glyph moves, survives a Next, or gives way to the count on a stop. A test would need the mock to emit `playback:trackChanged` / `playback:stopped` after `playlist.playTrack` and to assert on the row's `.eq` / `.badge` swap | `tests/e2e.py` (`test_playlists`) |
| 4 | **New.** `test_columns` clicks `#plModes [data-m=compact]` after a fixed `nav()` wait and finds the button missing under load: `Cannot read properties of null (reading 'click')` in part 6 | `tests/e2e.py:225` |
| 5 | **New.** `test_youtube_captions` fills `#view-youtube .yt-search input` with no wait for the YouTube view: `Page.fill: Timeout 30000ms exceeded` in part 8 under load | `tests/e2e.py:151` |
| 6 | **New.** `tests/e2e.py` carries 24 of its 36 named test functions a second time, exactly 1 207 lines further down — e.g. `test_vu` at `:644` and `:1851`, `test_up_next` at `:1759` and `:2966` — with byte-identical bodies (checked on three pairs). Python binds the last definition, so the earlier copies are dead code. Present on `main` as well: not introduced by this branch, but it doubles the surface anyone has to read and edit | `tests/e2e.py` |
| 7 | *Carried.* No local target builds the release theme archive; the recipe is in this note and in `tests/e2e.py:release_zip()`, and the 2.x release workflow expects the file already built on `release-files` | `docs/RELEASING.md:6` |
| 8 | *Carried.* Version skew stands: this branch builds an installer numbered **1.4.6** while the released product is 2.2.1. Anything built here that is meant to reach people needs a version bump first — a decision for the branch, not the build | `package.json:3` |
| 9 | *Carried.* `installer/fetch-deps.ps1` still exits 1 outside GitHub Actions (null `$env:GITHUB_OUTPUT`) after a successful fetch. Hit again in this build | `installer/fetch-deps.ps1:94` |
| 10 | *Carried.* Only foobar2000 and the WebView2 bootstrapper are signature-checked; `foo_ui_webview2` — the component that renders the interface — is hashed but not signature-verified. Hit again: `Valid CN=Illustrate Ltd` / `Valid CN=Microsoft`, then a bare hash for the component | `installer/fetch-deps.ps1:55`, `:81` |

Of these, 1, 2, 4, 5 and 9 decide whether a run on a busy machine is green or red, 3 decides whether
the fix is pinned down, 8 decides what this build could be published as, and 6 and 10 are debt
carried in from before this branch. None blocks the branch: the packages are consistent, carry
exactly the fix, and the suite is green on every test.
