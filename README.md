# Warhawk Revived PC Client: Technical Security Assessment

**Subject:** Warhawk Revived for Windows, version 0.1.0, build 50
**Installer:** \`WarhawkRevived-windows-0.1.0-b50-setup.exe\`
**Assessment date:** December 18, 2026
**Method:** Static analysis only. The installer was never executed.

> This is an independent, informal review. It is **not** a formal security audit, penetration test, or endorsement. It reflects one build on one date. Later builds may behave differently.

---

## Contents

1. [Summary verdict](#1-summary-verdict)
2. [Scope and method](#2-scope-and-method)
3. [Provenance and publisher](#3-provenance-and-publisher)
4. [Installer](#4-installer)
5. [Installed contents](#5-installed-contents)
6. [Anti-cheat](#6-anti-cheat)
7. [Telemetry, crash reporting and privacy](#7-telemetry-crash-reporting-and-privacy)
8. [Update mechanism](#8-update-mechanism)
9. [Install modes and system changes](#9-install-modes-and-system-changes)
10. [Booster packs (post-install download)](#10-booster-packs-post-install-download)
11. [Limitations and what could not be verified](#11-limitations-and-what-could-not-be-verified)
12. [Recommendations for a safe install](#12-recommendations-for-a-safe-install)
13. [File hashes](#13-file-hashes)

---

## 1. Summary verdict

**OK to install, with caveats. Nothing malicious was found.**

- The installer downloaded from the official site matches the SHA-256 checksum published on that site.
- The installer and the project's own binaries carry valid Authenticode signatures from **Eunoia Software LLC**, issued through **Microsoft Trusted Signing** (Microsoft's "ID Verified" code-signing chain). The signatures are intact and timestamped.
- The installer contains no drivers, kernel modules, Windows services, scheduled tasks or scripts.
- The anti-cheat runs inside the game process in user mode. It is not a kernel-mode anti-cheat.
- The binaries are built with MinGW-w64 and link against the Universal C Runtime that ships with Windows 10/11, so no separate Microsoft Visual C++ redistributable is needed.
- It can be installed per user, without administrator rights.

The caveats are mainly about **transparency and privacy**, not malware:

- The source code is closed, so the behaviour described here is inferred from static inspection, not from source review.
- Updates install automatically. They are protected by an Ed25519-signed manifest and per-file SHA-256 checks, but the current release is served from the **"test"** channel, and the signing public key could not be independently verified.
- After a crash, the game uploads a crash dump to the developers. No opt-out setting was found.
- The game derives a device identifier (\`console_id\`) from the Windows \`MachineGuid\`.
- While running, the anti-cheat looks for debuggers, signs of tampering and known cheat or traffic-inspection tools, and sends heartbeats and reports to the project's servers.
- The project's legal page describes data handling for the servers and website only. It does not cover the PC client, and \`warhawk.gg/privacy\` returned "Page not found".
- The release is very new (0.1.0), so bugs are likely.

## 2. Scope and method

| Item | Detail |
|---|---|
| Target | Windows installer for Warhawk Revived 0.1.0 build 50 (the macOS and Linux builds were not examined) |
| Date | December 18, 2026 |
| Execution | The installer and the game were **never run**. |
| Extraction | The Inno Setup archive was unpacked with \`innoextract\`, without installing it. |
| Signature checks | Authenticode signatures were parsed and verified cryptographically (digest match, signature validity, certificate chain, timestamp). |
| Binary inspection | PE headers, import tables, embedded manifests and strings were examined. |
| Update metadata | Update and DLC manifests published by \`api.warhawk.gg\` were downloaded and compared with the files in the installer. |
| Website | The download, legal, patch-notes and privacy pages of warhawk.gg were reviewed. |

Out of scope: dynamic or behavioural analysis, network traffic capture, reverse engineering of program logic beyond strings and imports, and a source-code review (the source is not public).

## 3. Provenance and publisher

| Item | Finding |
|---|---|
| Official download page | \`https://warhawk.gg/download\` |
| Download host | \`api.warhawk.gg\` (served through Cloudflare) |
| Download response | \`Content-Disposition: attachment; filename=WarhawkRevived-windows-0.1.0-b50-setup.exe\`; \`x-content-sha256\` header matches the checksum shown on the page |
| Publisher | Eunoia Software LLC (Apex, North Carolina, US), as named in the code-signing certificate |
| Signing service | Microsoft Trusted Signing: the chain is *Eunoia Software LLC* → *Microsoft ID Verified CS AOC CA 03* → *Microsoft ID Verified Code Signing PCA 2021* → *Microsoft Identity Verification Root Certificate Authority 2020* |
| Source code | Closed source. No public source repository was found. |
| Project status | The legal page describes Warhawk Revived as an independent, fan-run project that is not affiliated with Sony Interactive Entertainment. |

## 4. Installer

| Property | Value |
|---|---|
| File name | \`WarhawkRevived-windows-0.1.0-b50-setup.exe\` |
| Size | 82,391,000 bytes (about 79 MB) |
| SHA-256 | \`f08669fc08e3447138443d7e5cbbe293b06e2acd0e0f8a8812e517b054355833\` |
| Published checksum | Same value, shown on the download page and returned in the \`x-content-sha256\` header: **match** |
| Installer technology | Inno Setup 6.7.0 (Unicode) |
| Requested execution level | \`asInvoker\` (the installer does not demand elevation by itself) |
| Authenticode digest | Computed SHA-256 of the signed content matches the digest embedded in the signature |
| Authenticode signature | Valid; signer **Eunoia Software LLC**; chain verifies to the Microsoft Identity Verification Root CA 2020 |
| Timestamp | RFC 3161 timestamp, December 15, 2026 07:25:34 UTC, by *Microsoft Public RSA Time Stamping Authority*; timestamp signature valid |

**Short-lived signing certificate.** The signing certificate was valid only from December 13, 2026 21:56 UTC to December 16, 2026 21:56 UTC (three days). Short-lived certificates are normal for Microsoft Trusted Signing. Because the signature carries a trusted timestamp from inside that window, Windows still treats the signature as valid after the certificate expires. An expired certificate on a timestamped signature is therefore not, by itself, a warning sign.

## 5. Installed contents

The installer unpacks the launcher plus a \`versions/50\` folder. No game data from Sony is bundled; the launcher converts the player's own copy of the PS3 game.

| File | Role | Signed by | Signature |
|---|---|---|---|
| \`warhawk-launcher.exe\` | Launcher, importer and updater | Eunoia Software LLC | Valid, timestamped |
| \`versions/50/warhawk.exe\` | The game | Eunoia Software LLC | Valid, timestamped |
| \`versions/50/wr_dlss.dll\` | Project's DLSS helper | Eunoia Software LLC | Valid, timestamped |
| \`versions/50/amd_fidelityfx_dx12.dll\` | AMD FidelityFX upscaler (DirectX 12) | Advanced Micro Devices | Valid, vendor-signed |
| \`versions/50/amd_fidelityfx_vk.dll\` | AMD FidelityFX upscaler (Vulkan) | Advanced Micro Devices | Valid, vendor-signed |
| \`versions/50/libxess.dll\` | Intel XeSS upscaler | Intel Corporation | Valid, vendor-signed |
| \`versions/50/nvngx_dlss.dll\` | NVIDIA DLSS | NVIDIA Corporation | Valid, vendor-signed |
| \`versions/50/manifest.json\` + \`manifest.json.sig\` | Signed file list for integrity checks | (Ed25519 signature) | See section 8 |
| Fonts, emoji sheet, licence texts, \`pipelines.bin\`, a trophy sound | Assets and notices | n/a | n/a |

Other observations:

- The copies of \`warhawk-launcher.exe\` and \`warhawk.exe\` offered by the update server are byte-for-byte identical to the ones in the installer.
- Every file listed in the bundled \`manifest.json\` matches its recorded SHA-256 and size.
- **No** kernel drivers (\`.sys\`), Windows services, scheduled tasks, PowerShell/batch scripts or browser components are included.
- The import tables show no service-control APIs (\`OpenSCManager\`, \`CreateService\`).
- The bundled open-source components are listed in the licence files: SDL3, Dear ImGui, Monocypher, Opus, RNNoise, glslang, and fonts.

## 6. Anti-cheat

The game binary contains an anti-cheat module (\`Pc::AntiCheat\`) with a reporter (\`Pc::AntiCheatReport\`).

| Aspect | Finding |
|---|---|
| Privilege level | User mode, inside the game process. No kernel driver is shipped or installed. |
| Debugger detection | Imports \`IsDebuggerPresent\` and \`CheckRemoteDebuggerPresent\`; references to \`ProcessDebugPort\`, \`ProcessDebugObjectHandle\` and \`ProcessDebugFlags\` |
| Process inspection | Imports \`CreateToolhelp32Snapshot\`, \`Process32FirstW\`/\`Process32NextW\` and \`OpenProcess\`, which allow listing running processes |
| Tools it looks for (by name strings) | Cheat Engine, x64dbg, x32dbg, OllyDbg, Wireshark (including dumpcap and rawshark), Fiddler and Fiddler Everywhere |
| Violation categories | \`anticheat.debugger\`, \`anticheat.modified\`, \`anticheat.tool_running\` |
| Reporting | \`/anticheat/heartbeat\` and \`/anticheat/report\`; report fields include integrity status and integrity failures |

Assessment: this is a conventional user-mode anti-cheat of the kind many online games use. It does not install anything at the kernel level and leaves nothing behind when the game is closed. It does, however, inspect the list of running processes while the game is running and reports detections to the server. Users who run debugging or packet-capture tools alongside the game should expect those tools to be flagged.

## 7. Telemetry, crash reporting and privacy

| Topic | Finding |
|---|---|
| Crash dumps | The game imports \`MiniDumpWriteDump\` (dbghelp.dll). Its message reads: *"A crash report is sent to the developers at the next start."* Uploads go to a \`/crashes\` endpoint. **No opt-out was found** in strings or settings. A crash dump is a snapshot of process memory and can contain whatever was in memory at the time. |
| Device identifier | The game reads \`MachineGuid\` from \`HKLM\SOFTWARE\Microsoft\Cryptography\` and stores a derived value in \`console_id.bin\`. A fixed label string, \`WarhawkReforged/console-id/v1/...\`, sits next to it, which suggests a keyed derivation rather than the raw GUID. The identifier links the installation to that Windows installation. |
| Credentials | Login credentials are stored through **Windows Credential Manager** (imports \`CredWriteW\` and \`CredReadW\`), the operating system's credential store. |
| Endpoints | \`api.warhawk.gg\` (account, updates, anti-cheat, crash reports), \`mas.warhawk.gg\` (game/match server) and \`bwps.warhawk.gg\`. All project endpoints use HTTPS. |
| Sony update download | If needed, the launcher can fetch Sony's official PS3 1.50 update package from \`b0.ww.np.dl.playstation.net\` over plain **HTTP**. The launcher carries an expected SHA-256 for each regional package, so a tampered download would be detected. |
| Privacy policy | The legal page (\`warhawk.gg/legal\`, last updated August 2026) describes what the **server and website** can see (PSN name, IP address, approximate location, PSID). It does not mention the PC client, crash dumps, the device identifier or anti-cheat reports. \`warhawk.gg/privacy\` returned "Page not found". |

## 8. Update mechanism

The download page says updates "download by themselves when you start the game, and every file is checked at each start."

| Aspect | Finding |
|---|---|
| Manifest | JSON manifest listing every file with its path, size and SHA-256 |
| Manifest signature | Separate Ed25519 signature (\`manifest.json.sig\`; 64-byte signature plus encoding) |
| Verification | The launcher and game reject manifests whose signature is not valid (strings: *"the update manifest's signature is not valid"*, *"the installed manifest's signature is not valid"*, *"the DLC manifest's signature is not valid"*), and they check files against the manifest's SHA-256 values |
| Startup check | Files are re-verified against the signed manifest at every start; *"Verify game files"* repairs an install |
| Update source | \`https://api.warhawk.gg\` (overridable for development through \`update.cfg\`) |
| Channel in use | The bundled manifest and the current update manifest are on channel **\`test\`**. The \`stable\` channel returned \`{"error":"no_release"}\`. |
| DLC manifest | The booster-pack (DLC) manifest is signed the same way |
| Public key | The Ed25519 public key is embedded in the binaries. It was **not independently verified**, so the review confirms that signatures are checked, but not which key is trusted beyond the one shipped by the publisher. |

Assessment: the design (signed manifest, per-file hashes, verification at each start) is sound and limits the damage from a tampered download or a corrupted file. The remaining trust rests on the publisher's signing key and update server. Automatic updates also mean the client can change after this review.

## 9. Install modes and system changes

| Aspect | Admin install (default) | Per-user install |
|---|---|---|
| How to choose | Default, or "all users" in the mode dialog | Mode dialog "install for me only", or the \`/CURRENTUSER\` command-line switch |
| Default folder | \`{autopf}\WarhawkRevived\`, i.e. \`C:\Program Files\WarhawkRevived\` | \`%LOCALAPPDATA%\Programs\WarhawkRevived\`, or any folder the user can write to |
| Elevation (UAC) | Required | Not required |
| Firewall rule | Adds an inbound allow rule "Warhawk Revived" for the game executable (private and public profiles) and removes any old "Warhawk Reforged" rule | **No firewall rule is created.** Windows may show its own prompt to allow network access on first online use. |
| Services, drivers, scheduled tasks | None | None |
| Runtime dependencies | None beyond Windows 10/11 components (MinGW-w64 build, Universal C Runtime) | Same |

Installer settings: \`PrivilegesRequired\` allows overrides both by dialog and by command line, and the installer's own manifest requests \`asInvoker\`, so a per-user install does not trigger elevation by itself.

## 10. Booster packs (post-install download)

During setup, the launcher downloads the **booster packs**, which it says are needed for the booster maps and some minimaps. The signed DLC manifest (\`WarhawkReforged-DLC\`, build 9) lists one pack, \`boosters\`, with **1,151 files totalling about 1.05 GB** (1,050,445,100 bytes). The files are game data (vehicles, jetpack, textures, localization, tweak files).

Whether these files contain original Sony/Incognito game assets, modified versions of them, or newly created content **was not determined**. Only the manifest and a small sample were inspected.

## 11. Limitations and what could not be verified

- **Static analysis only.** Nothing was executed, so runtime behaviour (actual network traffic, what crash dumps contain, what anti-cheat reports include) was not observed.
- **Closed source.** Findings come from signatures, metadata, imports and strings.
- **VirusTotal:** lookups were refused (reCAPTCHA required), so no multi-engine antivirus results were obtained.
- **Reddit:** requests were blocked (HTTP 403), so community reports were not reviewed.
- **Update signing key:** the embedded Ed25519 public key was not independently verified against any published key.
- **Booster packs:** contents were not fully examined, and whether they include Sony assets is unknown.
- **Single build:** this covers 0.1.0 build 50 only. Automatic updates can change the client later.

## 12. Recommendations for a safe install

1. **Download only from the official page**, \`https://warhawk.gg/download\`.
2. **Verify the file before running it.** Check the SHA-256:
   \`\`\`powershell
   Get-FileHash .\WarhawkRevived-windows-0.1.0-b50-setup.exe -Algorithm SHA256
   \`\`\`
   It should equal \`f08669fc08e3447138443d7e5cbbe293b06e2acd0e0f8a8812e517b054355833\`. Also check the signature: right-click the file, choose *Properties* → *Digital Signatures*, and confirm the signer is *Eunoia Software LLC* and the status is valid.
3. **Scan it with your antivirus** (for example Microsoft Defender) before running it.
4. **Install per user, without administrator rights.** Choose "install for me only" or run the installer with \`/CURRENTUSER\`, and pick a folder inside your user profile. If an unexpected UAC prompt appears, cancel it.
5. **Use a unique password** for the Warhawk Revived account, ideally generated and stored in a password manager.
6. **Keep in mind the privacy points:** crash dumps are uploaded automatically, a device identifier derived from the Windows machine ID is used, and the anti-cheat inspects running processes while the game is open.
7. **Uninstall through Windows Settings → Apps** (or the uninstall entry) if you no longer want it. A per-user install can be removed without administrator rights.

## 13. File hashes

See [\`hashes.txt\`](hashes.txt) for the SHA-256 values of the installer and the key binaries.
