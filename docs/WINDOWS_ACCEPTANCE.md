# Windows audio acceptance — revision 3, partial validation

The revised build has not been exercised on Windows in the preparation environment; subsequent manual results are summarized below. Previous-preview reports confirmed a clean build, 42 tests, independent Discord VAIO/AUX levels and restoration after restarting Discord; reconnecting voice and first-run games were not tested. Scenarios below must be recorded for this revision; do not carry forward a blanket pass. Neither the Python SQL checks nor the C# unit harness exercise real WPF/WASAPI/Voicemeeter audio. Begin with a low physical headphone/speaker level. Do not infer safety from a percentage.

Record the Windows version, original and preview version, build report, endpoint names (redact private data), and each result without publishing user paths, configuration databases or raw logs.

| # | Scenario | Required observation | Status |
| --- | --- | --- | --- |
| 1 | Start preview with the supplied isolated launcher | Visible UI; copied data; original data and autostart entry unchanged | Pending |
| 2 | Attempt preview while original runs | Launcher refuses; no process is killed or duplicate controller started | Pending |
| 3 | Enable device mode, check VAIO and AUX | Both outputs stay managed concurrently | Pending |
| 4 | Set Discord/VAIO low and Discord/AUX independently | Effects change without changing voices or another app | Pending |
| 5 | Switch master-output display between VAIO/AUX | No session rule is reapplied merely by selecting another display output | Pending |
| 6 | Display an unchecked non-default output | No session volume write on that output | Pending |
| 7 | Restart Discord and recreate a voice session | Both endpoint overrides are restored independently | Pending |
| 8 | Reset an unlocked live volume externally | Live display updates; saved target is not silently overwritten | Pending |
| 9 | Enable Maintain after an external reset | Previously saved target is used, not the high reset volume | Pending |
| 10 | Reset a maintained volume on an existing session | Target is corrected without toggling mute | Pending |
| 11 | Introduce repeated conflicting writes at a low physical level | Maintain never suspends; correction occurs rapidly while avoiding high-frequency rewrite loops | Pending |
| 12 | Start a new app on a managed output | Default applies; separately measure first-buffer latency without claiming a universal guarantee | Pending |
| 13 | Start an app with an existing global preference | Preference is inherited; adding one device override does not modify global or other endpoint rules | Pending |
| 14 | Disconnect/reconnect managed output; change Windows default | Rules retained; only checked plus explicitly followed default outputs managed; no matching by friendly name | Pending |
| 15 | Multiple live sessions with unequal volumes on same output | Mixed range shown; explicit slider change addresses that output's group | Pending |
| 16 | Quit preview; return to original; reboot only after acceptance | No concurrent controller; original configuration available; document live-volume differences separately | Pending |

Additional revision-3 acceptance:

| # | Scenario | Required observation | Status |
| --- | --- | --- | --- |
| 17 | Briefly drag the Windows Discord/VAIO slider down, then release | Saved target returns quickly without reconnecting, refreshing or toggling Maintain | Pending |
| 18 | A writer also overrides recovery probes | Writes are paced per session (no multi-second pause); other sessions/outputs remain independent | Pending |
| 19 | Windows profile installation from the separate kit | Tested profile is preserved; normal profile/Run value backed up; normal launch has enabled autostart checkbox | Pending |
| 20 | Enable Start with Windows in the installed app; next logon | Installed EXE is registered and launches once, using the normal migrated profile | Pending |
| 21 | Roll back the installation | Prior normal profile and Run value restored; newer settings/binaries retained; no automatic audio-level restoration claimed | Pending |
| 22 | Latest build attempt fails | Preview/install/submission helpers refuse an older success report or wrong revision | Pending |

Code review may proceed while outstanding acceptance observations are recorded. Review readiness does not imply full hardware acceptance or merge readiness. Test the self-contained package on a Windows machine without an existing .NET runtime as an additional deployment check. Verify dependency notices before distributing public binary releases.

## Review readiness update — 2026-11-30

The public PR records a successful Windows x64 build, 58/58 automated C# tests, and a successful Windows CI workflow for `87917ce`. Manual Windows/Voicemeeter observations reported in the PR include independent Discord VAIO/AUX volumes, restoration after restarting Discord, revision-3 Maintain correction during repeated slider adjustments, unaffected Firefox/YouTube playback, and successful permanent installation. These are partial observations, not blanket passes of the numbered scenarios above.

Outstanding real-system checks: first launch of an unknown game (including first-buffer behavior), voice channel leave/rejoin, endpoint unplug/replug, startup after Windows reboot, full installation rollback, and measured correction latency. Automated policy, persistence and pacing tests provide partial coverage but do not exercise real WASAPI/WPF/audio hardware. Other numbered observations remain pending unless explicitly recorded. Audible pumping/crackling under conflicting writes remains a known limitation; this is not a hearing-protection solution.
