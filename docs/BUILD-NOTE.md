# Build note — Gatefold 1.4.6

A record of one local build of this repository: what was produced, with which tools, what passed,
and what was deliberately not installed here. Companion to [RELEASING.md](RELEASING.md) (the
release procedure) and [CONTRIBUTING.md](../CONTRIBUTING.md) (the pre-PR checklist).

| | |
|---|---|
| Date | 2026-11-30, 09:02–09:33 — checks, tests, theme archive, panels<br>2026-12-04, 08:39–09:00 — the installer (+07:00, Asia/Vientiane) |
| Version | `1.4.6` (`package.json`, `theme/js/version.js`, `theme/gatefold.json` agree) |
| Commit | `2f9c37e` on `main`; no tracked file was modified — this note is the only new file |
| Result | **All checks pass.** 509 end-to-end assertions, 0 failures. 5 packages built, the installer included. |

## 1. What was built

Everything lands in `dist/` (git-ignored). Sizes and SHA-256 as produced by this build:

| Artifact | Size | SHA-256 |
|---|---|---|
| `dist/gatefold-theme-1.4.6.zip` | 1 605 414 B (1.53 MiB) | `fb08651276edab1633b438c30aa7d2ec103245a893aaa6b0150d96540684d808` |
| `dist/Gatefold-Setup-1.4.6.exe` | 15 123 376 B (14.4 MiB) | `6b81bed019e687fd0e4106045d868c541a8dda1ac6765543b715c8bfc490b871` |
| `dist/SHA256SUMS.txt` | 182 B | — |
| `dist/panels/gatefold-seekbar-1.0.1.zip` | 255 506 B (250 KiB) | `2c4b0ed9fa3026d6bd22953d8772f2a902ab6069608fb7683d1c3da6731e0d57` |
| `dist/panels/gatefold-covers-1.0.1.zip` | 513 410 B (501 KiB) | `bb23eced42f18905c4eb7e7ce49261d1c703dda297d519a4606338c5551db0cf` |

The theme has no build step of its own — `theme/` is shipped as it stands (plain HTML/CSS/ES
modules). "Building" it means packaging it the way the in-app updater demands, which this build
verified inside the archive:

- one top-level folder, `gatefold/` — 146 files plus the folder entry (147 zip entries);
- `gatefold/index.html` present;
- `gatefold/js/version.js` reads `export const VERSION = '1.4.6';`, and `gatefold/gatefold.json`
  carries the same version — so a client on any older version accepts the archive;
- deflate-compressed, which the updater accepts (deflate or stored).

`SHA256SUMS.txt` is in the format the updater parses — `<sha256>␠␠<name>`, one asset per line:

```
fb08651276edab1633b438c30aa7d2ec103245a893aaa6b0150d96540684d808  gatefold-theme-1.4.6.zip
6b81bed019e687fd0e4106045d868c541a8dda1ac6765543b715c8bfc490b871  Gatefold-Setup-1.4.6.exe
```

Both lines were re-verified against the files after writing. The updater
(`theme/js/updater.js:134`) looks for the line that ends with the archive's name, so the extra
installer line does not disturb it; the release workflow's `sha256sum -c` accepts both.

The two panel packages are built by `panels/build.py` (version from `panels/VERSION`, `1.0.1`) and
contain only the modules each panel imports from the theme: seekbar 17 files, covers 34 files,
each with its own `VERSION`, `LICENSE` and `THIRD_PARTY_NOTICES.md`.

## 2. Environment

| | |
|---|---|
| OS | Windows 11 Home Single Language, 10.0.26300, 64-bit |
| CPU / RAM | Intel Core Ultra 9 185H (22 logical CPUs) / 23.4 GB |
| Node.js | v26.13.1 |
| npm | 12.2.3 |
| Python | 3.12.14 |
| Playwright | 1.56.0 (`tests/requirements.txt`) |
| onnx | 1.17.0, numpy 2.3.5 |
| onnxruntime-web | 1.22.0 (vendored copy in `theme/js/vendor/ort/` matches it) |
| Browser under test | Microsoft Edge 158.0.4370.45, used as a stand-in for Playwright's Chromium |
| Inno Setup | 6.7.4, installed per-user into `%LOCALAPPDATA%\Programs\InnoSetup6` (CI uses 6.6 from Chocolatey; both are in the 6.x line the script targets) |
| Bundled software | foobar2000 2.26.1, foo_ui_webview2 `v2.0.0`, WebView2 bootstrapper — all verified against `installer/deps.lock.json` |

## 3. What was run, in order

```powershell
npm ci                                     # 20 packages, ~2 min
node tools/check.mjs                       # static checks — all green
python panels/build.py dist\panels         # the two panel packages
# package theme/ into dist\gatefold-theme-1.4.6.zip, then SHA256SUMS.txt (see §8)
python tests/e2e.py                        # 41 tests, run as the 8 CI shards
pwsh installer/fetch-deps.ps1 -Fb2kVersion 2.26.1 -ComponentTag v2.0.0   # the bundled software
ISCC /DAppVersion=1.4.6 /DRepoUrl=… installer\gatefold.iss              # → the installer
```

`npm ci` printed one warning that changes nothing here:

```
1 package had install scripts blocked because they are not covered by allowScripts:
  protobufjs@7.6.6 (postinstall: node scripts/postinstall)
```

npm 12 blocks lifecycle scripts by default. Nothing in this build uses protobufjs' postinstall —
the only consumer of `node_modules` is `tools/check.mjs`, which compares
`node_modules/onnxruntime-web/dist/{ort.wasm.min.mjs,ort-wasm-simd-threaded.mjs}` byte for byte
with the vendored copies, and that comparison passed.

## 4. Static checks — `node tools/check.mjs`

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

Exit code 0. What each line covers: every script under `theme/js/` parses as a module (or a classic
script); no `waitForExitMs` or synchronous HTTP call that would freeze foobar2000's UI thread; the
version is identical in the three places that carry it; all 1238 `$t()`/`plural()`/markup strings
exist in `de`, `en`, `es` and `zh` with matching placeholders and `one|other` plurals and no stale
entries; the EBU R128 meter matches 7 reference values; the radio's scoring and its planner survive
20 simulated runs. Russian is the source language, so there is no `ru.js`.

## 5. End-to-end tests — `python tests/e2e.py`

41 tests / ≈866 s of test time, run as the 8 parts CI uses (`SHARD=i/8`), against a mocked
foo_ui_webview2 bridge in headless Chromium, with all network access blocked
(`--host-resolver-rules=MAP * ~NOTFOUND, EXCLUDE 127.0.0.1`).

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

Slowest tests on this machine: `stability` 72 s, `layout` 60 s, `sound_ai` 58 s, `canvas_idle` 50 s.

### 5.1 Two test bodies wait on nothing — the flake to know about

The first attempt ran all 8 parts **at once** on this one laptop (22 CPUs, 8 browsers). Five parts
passed; three died on an exception rather than an assertion, all at the same kind of place:

```
parts 2 and 3, test language_de / language_es
  Page.evaluate: TypeError: window.__i18nMissing is not iterable      (tests/e2e.py:97)
part 5, test guests_select_separators
  Page.evaluate: TypeError: Cannot read properties of undefined (reading 'appears')   (tests/e2e.py:2536)
```

Re-run one part at a time, the same three parts pass completely (96 s, 105 s, 97 s), and the two
language tests pass on their own. So the code under test is fine here; what is fragile is the
waiting in those two tests. Both read a module's state right after a fixed timeout:

- `test_language` (`tests/e2e.py:97`) reads `window.__i18nMissing`, which `theme/js/i18n.js:52` sets
  only after its top-level `await import('./locales/<lang>.js')` resolves. The test also
  deliberately delays every locale file by 0.6 s (`slow_locales`), so on a loaded machine the
  module is still pending when the read happens — the Russian markup renders, so the screen checks
  pass, and only this read fails.
- `test_guests_select_separators` (`tests/e2e.py:2536`) imports `js/artists.js` and immediately reads
  `artistsState.list` / `.byKey`; under load the artists store has not been built yet.

CI runs each part on its own runner, so it is much less likely to hit this — but a slow or noisy
runner is exactly the condition that produces it. The robust form is a `wait_for_function` on the
value being present (e.g. `() => Array.isArray([...window.__i18nMissing])` and
`() => window.__artistsState?.list?.length > 0`) before the assertion, instead of the fixed
`wait_for_timeout`. **Not changed by this build** — no source file was touched; this is recorded
as a follow-up, not a fix.

### 5.2 The browser was Edge, not Playwright's Chromium

`python -m playwright install chromium` failed on this machine:

```
Downloading Chromium 141.0.7390.37 (playwright build v1194) from
  https://playwright.download.prss.microsoft.com/dbazure/download/playwright/builds/chromium/1194/chromium-win64.zip
Error: getaddrinfo ENOTFOUND playwright.download.prss.microsoft.com
```

The download host does not resolve here. `tests/e2e.py` accepts `CHROMIUM=<path>` for exactly this
case, so the suite ran on the installed Edge 158, which is Chromium-based and worked for every test.
The only difference from CI is the browser build number. To use Playwright's own Chromium, install
it on a machine that can reach that host (or set `PLAYWRIGHT_DOWNLOAD_HOST` to a mirror), then run
without `CHROMIUM`.

## 6. The installer

`dist\Gatefold-Setup-1.4.6.exe` — 15 123 376 B, version resource `1.4.6`, product name `Gatefold`,
**not code-signed** (`NotSigned`, as `docs/SIGNING.md` and the README say; SmartScreen will warn on
first run). It is a real Inno Setup package (`Inno Setup Setup Data` present) built by ISCC 6.7.4 in
5.9 s.

**What went into it.** `fetch-deps.ps1` downloaded the three pinned bundles and hashed them; every
hash matches `installer/deps.lock.json`. Two of the three are also verified with
`Check-Signature -Required`, and both carry a valid Authenticode signature:

```
foobar2000 2.26.1        Valid  CN=Illustrate Ltd, O=Illustrate Ltd, L=Bury, C=GB
WebView2 bootstrapper    Valid  CN=Microsoft Corporation, O=Microsoft Corporation, L=Redmond, …
5272e575…  foo_ui_webview2-2.0.0.fb2k-component   ← a zip, NOT Authenticode-signed
72fe15a8…  foobar2000-x64_v2.26.1.exe              (the hash pinned in deps.lock.json)
10fd2720…  MicrosoftEdgeWebview2Setup.exe
```

The component is the exception: it is a `.fb2k-component` (a zip), `Get-AuthenticodeSignature`
reports `UnknownError` on the archive, and the `foo_ui_webview2.dll` inside is **NotSigned**. It is
pinned only by its GitHub tag and the hashes above — nothing about it is publisher-verified, which
matters for the Smart App Control problem in [§7](#7-why-windows-blocks-it--smart-app-control).

The compile log lists **157 compressed entries**: all 146 theme files, the component (both the
root and `x64\` layouts, as foobar2000 expects), the foobar2000 installer, the WebView2
bootstrapper, its own icon and the fresh-config template. `installer/deps/versions.iss` was written
by the fetch step and `#include`d, so the setup knows which versions it carries. Every `[Files]`
source existed and was read — ISCC fails the build otherwise — so the package is internally
consistent.

**Not installed here, on purpose.** CI follows the compile with a silent install, a check that the
profile and `foo_ui_webview2.dll` landed, and `tools/first-start-check.ps1`. This machine is not a
throwaway runner: it already has **foobar2000 2.26.3** and **Gatefold 2.2.1** installed
(`%APPDATA%\foobar2000-v2`, uninstall entry "Gatefold for foobar2000 2.2.1"). Running the 1.4.6
setup would replace those profile files with this older tree and re-register the product at 1.4.6 —
a downgrade of a live music player, so it was skipped by decision, not by failure. The person
running the build can do it deliberately:

```powershell
$p = Start-Process dist\Gatefold-Setup-1.4.6.exe -ArgumentList '/VERYSILENT','/SUPPRESSMSGBOXES','/NORESTART',"/LOG=$PWD\dist\setup.log" -Wait -PassThru
$p.ExitCode                                    # 0 = installed
Get-ChildItem "$env:APPDATA\foobar2000-v2\webview-ui\default\index.html",
              "$env:APPDATA\foobar2000-v2\user-components-x64\foo_ui_webview2\foo_ui_webview2.dll"
```

On a machine that can be wiped, CI's exact sequence is in `.github/workflows/ci.yml`
(`Installer — builds`).

## 7. Why Windows blocks it — Smart App Control

Both symptoms on this machine come from one switch, not from anything the build does wrong.

**The switch.** `HKLM\SYSTEM\CurrentControlSet\Control\CI\Policy` → `VerifiedAndReputablePolicyState = 1`
and `SmartAppControlState = On` (previous state `2`, evaluation). The Code Integrity policy
`VerifiedAndReputableDesktop` was activated on 2026-11-30 13:07.

**The built installer — blocked three times.** `Microsoft-Windows-CodeIntegrity/Operational`:

```
12/04 08:50:09, 08:50:17, 08:51:14   event 3118 "Smart App Control Block Deteails"
  file   \Device\HarddiskVolume4\coding\gatefold-foobar2000\dist\Gatefold-Setup-1.4.6.exe
  sha256 (flat) 6B81BED019E687FD0E4106045D868C541A8DDA1AC6765543B715C8BFC490B871
                 ← identical to the artifact published in SHA256SUMS.txt, so the block hit exactly
                   this build, unmodified
event 3077  Requested Signing Level = 2, Validated Signing Level = 1, Status = 0xC0E90002
event 3118  DefenderThreatName = ""   IsUnfriendlyFile = false   DefenderTrust = -16777216 (unknown)
            DefenderCloudHTTPCode = 0xC8000000 (the reputation lookup returned nothing)
```

**The already-installed Gatefold — blocked at load.** Same log, same day:

```
12/04 08:29:13  event 3118   file  \Device\HarddiskVolume3\Users\koumo\AppData\Roaming\
                                    foobar2000-v2\user-components-x64\foo_gatefold\foo_gatefold.dll
```

That is Gatefold 2.x's own native component (`foo_gatefold.dll`, 2 732 544 B, version resource empty,
`NotSigned`), which `foobar2000.exe` tries to load into itself. Windows refuses, so the installed
2.2.1/2.2.2 interface does not come up. Its log ends 2026-11-26 14:04, and `gatefold\failed-starts`
is empty — it worked until SAC was switched on four days later, and has not run since.

**The rule, in Microsoft's words** ([Smart App Control FAQ](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)):

> If the security service is unable to make a confident prediction about the app, then Smart App
> Control checks to see if the app has a valid signature. If the app has a valid signature, Smart App
> Control will let it run. If the app is unsigned, or the signature is invalid, Smart App Control
> will consider it untrusted and block it for your protection.

and, on allowing one app:

> There is currently no way to bypass Smart App Control protection for individual apps.

So: no malware was found — Defender's own history is empty (`Get-MpThreat` returns nothing, the
08:16 quick scan finished clean), and the block event says `IsUnfriendlyFile = false`. An unsigned
binary with no cloud reputation is simply *untrusted by default*. SmartScreen's "More info → Run
anyway" does **not** apply here; SAC has no override.

**The part that outlives signing the installer.** Even a signed `Gatefold-Setup-1.4.6.exe` would not
be enough, because the theme runs inside `foo_ui_webview2.dll` — also `NotSigned` — and that DLL is
loaded into `foobar2000.exe` (signed, `CN=Illustrate Ltd`, so it runs) exactly like `foo_gatefold.dll`
was at 08:29. Every native binary in the chain has to be signed, not just the setup.

**Options, honestly:**

| | What | Trade-off |
|---|---|---|
| Keep the build pipeline as is, turn SAC off | Windows Security → App & browser control → Smart App Control → **Off**. The FAQ notes recent Windows updates allow turning it back on without reinstalling Windows | Removes a real protection layer machine-wide; the installed Gatefold starts working again immediately (nothing to reinstall) |
| Sign the binaries | An OV/EV certificate or Azure Trusted Signing for `Gatefold-Setup-*.exe` **and** `foo_gatefold.dll`; `foo_ui_webview2.dll` belongs to its own author and would need signing there too | The only fix that keeps SAC on. Costs a certificate, and SmartScreen reputation still builds slowly |
| Do not install on this machine | Build and test in a VM/CI without SAC; on this machine use the browser harness (`python tests/e2e.py`, `python -m http.server`) — HTML/JS is not code-integrity checked | The installer stays untested here, as in [§6](#6-the-installer) |

## 8. How to reproduce this build

```powershell
npm ci
node tools/check.mjs

# the theme archive the updater expects: one top-level folder, deflate, version inside
$v = (Get-Content package.json | ConvertFrom-Json).version
$stage = "$env:TEMP\gatefold-stage"
Remove-Item -Recurse -Force $stage -ErrorAction Ignore
New-Item -ItemType Directory -Force "$stage\gatefold" | Out-Null
Copy-Item theme\* "$stage\gatefold" -Recurse -Force
New-Item -ItemType Directory -Force dist | Out-Null
Compress-Archive -Path "$stage\gatefold" -DestinationPath "dist\gatefold-theme-$v.zip" -CompressionLevel Optimal
"$((Get-FileHash "dist\gatefold-theme-$v.zip" -Algorithm SHA256).Hash.ToLower())  gatefold-theme-$v.zip" |
  Set-Content -NoNewline dist\SHA256SUMS.txt

python panels/build.py dist\panels

# the installer: the pinned bundles first (signatures and hashes checked), then the compiler
pwsh installer/fetch-deps.ps1 -Fb2kVersion 2.26.1 -ComponentTag v2.0.0
& "$env:LOCALAPPDATA\Programs\InnoSetup6\ISCC.exe" /DAppVersion=$v `
    /DRepoUrl=https://github.com/koumoua01/gatefold-foobar2000 installer\gatefold.iss
"$((Get-FileHash "dist\Gatefold-Setup-$v.exe" -Algorithm SHA256).Hash.ToLower())  Gatefold-Setup-$v.exe" |
  Add-Content dist\SHA256SUMS.txt

# the tests; CHROMIUM is only needed where Playwright's own Chromium is unavailable
pip install -r tests/requirements.txt
python -m playwright install chromium
python tests/e2e.py                      # everything, ≈15 min serially
```

`installer/gatefold.iss` needs Inno Setup 6.4+ (`WizardStyle=modern dynamic` wants 6.6+). Where it is
not installed, it can be had without administrator rights — note that `files.jrsoftware.org` no
longer serves the `.exe`, only `.issig` signatures; the binaries are on jrsoftware's GitHub releases:

```powershell
$is = "$env:TEMP\innosetup-6.7.4.exe"
Invoke-WebRequest 'https://github.com/jrsoftware/issrc/releases/download/is-6_7_4/innosetup-6.7.4.exe' -OutFile $is
(Get-AuthenticodeSignature $is).Status      # Valid, CN=Pyrsys B.V.
Start-Process $is -ArgumentList '/VERYSILENT','/SUPPRESSMSGBOXES','/NORESTART','/CURRENTUSER',
  "/DIR=$env:LOCALAPPDATA\Programs\InnoSetup6" -Wait
```

Parallel, the way CI splits it (a second copy of the same suite cannot share a port, so run the
parts as separate processes):

```powershell
1..8 | ForEach-Object {
  $env:SHARD = "$_/8"; python tests/e2e.py *> "dist\e2e\shard-$_.log"
}
```

Note for this machine: `PYTHONIOENCODING=utf-8` is needed, otherwise the `≈` in the plan output
crashes the console encoder on a cp1252 code page, and `CHROMIUM` must point at Edge.

## 9. Follow-ups found by this build

| | What | Where |
|---|---|---|
| 1 | `test_language` reads `window.__i18nMissing` without waiting for the i18n module — aborts under load instead of failing | `tests/e2e.py:97` |
| 2 | `test_guests_select_separators` reads `artistsState` without waiting for the store — same | `tests/e2e.py:2536` |
| 3 | No local target builds the release theme archive; the recipe lives in `tests/e2e.py:release_zip()` and in this note, and the 2.x release workflow expects the file to arrive on the `release-files` branch already built | `docs/RELEASING.md:6` |
| 4 | Version skew in this tree: `package.json`/`version.js`/`gatefold.json` say **1.4.6** while the README announces **2.0** and the released product is already **2.2.1** — so an installer built from `main` today is numbered below the public one. Worth bumping before anything built here is published | `package.json:3`, `theme/js/version.js:2`, `README.md:10` |
| 5 | `installer/fetch-deps.ps1` exits 1 outside GitHub Actions: its last step writes `$env:GITHUB_OUTPUT`, which is null locally, so a successful fetch ends in a PowerShell binding error after the files and `versions.iss` are already written. Guard it with `if ($env:GITHUB_OUTPUT)` | `installer/fetch-deps.ps1:94` |
| 6 | **Gatefold cannot run on a machine with Smart App Control on**: the native components it needs — `foo_gatefold.dll` (2.x) and `foo_ui_webview2.dll` (1.x) — are unsigned and loaded into `foobar2000.exe`, so Windows blocks them whatever the setup is signed with. Signing only `Gatefold-Setup-*.exe` does not fix it | [§7](#7-why-windows-blocks-it--smart-app-control) |
| 7 | `fetch-deps.ps1` verifies a publisher signature only for foobar2000 and the WebView2 bootstrapper; the component that actually renders the interface is hashed but never signature-checked | `installer/fetch-deps.ps1:55`, `:81` |
| 8 | Two capabilities worth knowing about before this is signed and trusted — the theme can start `powershell.exe -ExecutionPolicy Bypass -Command` through `shell.spawn` (arguments single-quote escaped by `psq()`), and the self-updater installs JavaScript from a GitHub release after checking only a SHA-256 served by that same release | `theme/js/coverfetch.js:238`, `theme/js/updater.js:118` |

None of items 1–5 blocks a release: the archive layout, checksums, translations, every end-to-end
test and the installer build are verified. Items 1, 2 and 5 are small independent fixes. Item 6 is
not a defect in this tree — it decides where the product can be used, and needs a decision about
signing (or about SAC) rather than a patch here.
