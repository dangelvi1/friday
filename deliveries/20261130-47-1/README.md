# FRIDAY v47.1 — spoken playback repair and Google Places diagnostics

Requires the exact v47 installation, either supported voice family. Install this small repair after v47; do not reinstall v47 afterward. Existing Maps keys, Gmail/Google Ads authorization, private data, search usage counters, call/calendar jobs and other modules are retained. No new dependencies or database migration.

Stop both FRIDAY servers. Run Install-Voice-Repair.ps1 -ProjectPath 'S:\AI\friday-ai', check its exit code, then npm.cmd run build from that project. Restart the usual backend/frontend servers, hard-refresh Chrome and reconnect. The installer checks six payload file hashes, 82 unchanged source files and the exact voice source, creates a verified backup and prints its location. To roll back, stop both servers and run Restore-Voice-Repair.ps1 from that backup directory, rebuild and restart. Later source edits/damaged backups cause restoration to refuse before changing files.

## Spoken replies

v47 initially mutes playback and releases it on a playback-buffer event. This repair also begins audio when the app receives a validated response, so a missing playback-start event does not leave text replies silent. The conversational follow-up timeout no longer incorrectly suppresses a valid long-running reply's audio. Response lineage, wake-word filtering, Stop, quiet mode and owner protections remain enforced.

The chat controls now include **Enable spoken replies**. A real click can resume browser-blocked media playback. Rejected play promises show a clear recovery message rather than failing silently. Quiet replies remains an intentional mute. Stop/destroy mute and pause audio; stale play promises cannot remute a newer authorized reply. Enabling playback does not wake FRIDAY or authorize tools.

Test after reconnecting: Quiet replies Off, click Enable spoken replies, type `Say hello out loud`, then click Use microphone and say `Friday, say hello`. Say Stop; verify silence until a fresh Friday command. If there is still no sound, check Chrome's tab/site sound permission and Windows output device. Physical speakers and real microphone/phone operation still require the PC test.

## Google Places HTTP 403

This repair does not change credentials or Google Cloud settings. Recognized Google ErrorInfo reason codes are shown with fixed guidance, for example SERVICE_DISABLED, BILLING_DISABLED, API_KEY_SERVICE_BLOCKED, API_KEY_HTTP_REFERRER_BLOCKED or API_KEY_IP_ADDRESS_BLOCKED. Arbitrary provider error text, API keys, project metadata and tokens are not echoed. Unknown errors retain generic guidance. No automatic retry is added; failed attempts continue to count against the existing daily limit.

In the SAME Cloud project as the Places Server key:
- Link active **Google Cloud billing**, which is separate from Google Ads billing.
- Enable **Places API (New)** and restrict the server key's API access to it. Do not use Websites/referrers on this server key. Use a current public egress-IP restriction where practical, or None under application restrictions while keeping the API restriction. Never paste keys into chat.
- The separate **Maps Browser key** uses Websites/referrers and Maps JavaScript API. Recommended website entries are `https://localhost:5173/*` and `https://friday.dangelvi.com/*`. Bare origins are also accepted by Google's website-restriction UI; the wildcard explicitly covers paths.
- In the original v47 Configure-Google-Maps.ps1 setup, the first prompt is the Places Server key; the second is the Maps Browser key. Re-enter them locally only if they were swapped or changed. Preserve the existing local encryption key and usage counter.

After Google settings are saved, make one new search and read the exact reason shown if it fails. Live Google billing/API-key authorization cannot be verified here without the user's configured server. No real Google request, call, calendar action, email or ad spend was performed during development or installation.

## Validation

Both frontend voice families typecheck and the Vite production build passes with the existing large-chunk advisory. Changed backend code typechecks. Focused checks cover playback without the buffer-start event, replies after the follow-up timeout, quiet/Stop, stale play-promise races, safe Google diagnostics and the encrypted Maps/search controls. The real Chromium media test simulates an initial NotAllowedError, clicks the actual spoken-replies control and verifies a real HTML audio stream advances unpaused/unmuted; it also verifies quiet/Stop. This does not claim a live speaker/microphone test.

The existing production-main Chromium/PostgreSQL chat tests and wake/scroll/map tests pass. Real Linux PowerShell installation/restore scenarios cover both exact v47 voice profiles, tests present/absent, edited source, new-file collisions, package tampering, later edits and damaged backups. Actual Windows/iPhone use remains to be tested on Salvador's devices.


ZIP SHA256: `c713283be649661689bd485596ba54e98154fa662cc6417e70483716ff9a0f58`
