# FRIDAY v47.2 — localhost conversational follow-up repair

Install on exact v47 OR v47.1, either supported voice family. This is cumulative: it includes the v47.1 spoken-playback repair and safe Google Places rejection reasons. Do not reinstall older updates after it. No dependency installation, new credentials or database migration.

## Confirmed problem

The v47/v47.1 client requested `/voice/followup`, but the installed Vite localhost configuration does not proxy `/voice`. The initial Friday wake can work without this endpoint, while the next unprefixed request cannot reach its backend check and is silently ignored. General online answers also used `/research/web`, whose prefix was not proxied in that configuration.

## Repair

- The client now uses `/phone/appointments/voice-followup` and `/phone/appointments/web-research`, under the existing authenticated `/phone` proxy. The previous backend endpoints remain as aliases for compatibility. No Vite settings, local certificate files, allowed origins, owner/device authentication or Cloudflare rules are changed.
- A short related follow-up remains allowed for 45 seconds after an answer. A directly addressed task following a bare Friday wake and the assistant's invitation is explicitly recognized by the classification instructions. Stop still returns to waiting for a new leading Friday. There is no blanket permission for background speech or automatic approvals.
- Follow-up infrastructure failures now say the check is unavailable, instead of silently presenting them as rejected speech. Failed/missing/incomplete provider checks remain fail-closed; they cannot approve or execute a command.
- The voice status shows when the provider detects microphone speech or fails transcription, without displaying or saving rejected ambient text. This helps distinguish microphone/transcription trouble from a wake-word rejection.
- Includes v47.1: release mute on validated response rather than waiting only for a playback-buffer event; allow valid long-running answers after the follow-up timer; keep Quiet/Stop and response/tool lineage protections; Enable spoken replies button and actionable browser playback failure messages.
- Includes v47.1 Google diagnostics: allowlisted reason codes with fixed guidance. Existing server/browser API keys, local encryption key and daily search counter are unchanged. This does not fix Google Cloud billing/restriction settings automatically.

## Installation

Stop BOTH FRIDAY servers. Extract this folder outside the project. Run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Conversation-Repair-v47-2\Install-Voice-Repair.ps1' -ProjectPath 'S:\AI\friday-ai'
if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
Set-Location 'S:\AI\friday-ai'
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
```

Restart BOTH backend and frontend, hard-refresh Chrome and reconnect FRIDAY. Restarting only the frontend leaves the new backend routes unavailable.

The installer checks 12 payload files, 79 unchanged source dependencies and four exact source/voice profiles. It creates a hash-verified source backup and prints its path. Stop both servers before rollback; run Restore-Voice-Repair.ps1 from that backup, rebuild and restart. Restore refuses later edited source or damaged backups and preserves private records, Maps keys/counters, phone/calendar jobs and other configuration. Restart can resume already-approved background jobs; installation itself makes no provider or native action.

## Verify on Salvador's PC

1. Set Quiet replies Off. Click Enable spoken replies if Chrome asks for playback permission.
2. Click Use microphone. Say `Friday` and wait for her answer.
3. Within 45 seconds, say `Find doctors near my home` WITHOUT Friday. This should now reach the backend and be processed as an addressed follow-up.
4. After the result, try `Which one has better reviews?` as a related follow-up.
5. Say Stop. An unprefixed request must not execute. Say `Friday, say hello` to begin again. Typed commands remain available without a wake word.
6. If the status says Follow-ups unavailable, confirm BOTH servers were restarted. If no microphone-speech status appears, check Use microphone and Chrome microphone permission. If speech is detected but transcription fails, reconnect voice. Actual PC microphone/echo behavior still requires this test.
7. Try one internal recipe/general-information search to exercise the other repaired endpoint.
8. A remaining Google Places 403 is separate. Read its exact code. Check active GOOGLE CLOUD billing in the Places Server key's project, Places API (New) enabled, and the server key's API restriction. Do not put Websites/referrers on that server key. Website restrictions belong on the Maps Browser key. `https://localhost:5173/*` and `https://friday.dangelvi.com/*` explicitly cover paths; Google's bare-origin examples are also accepted. Never paste keys into chat.

## Validation

A new integration test evaluates the actual installed Vite proxy configuration with fixture certificates, runs a real Vite HTTP proxy against authenticated backend routes, verifies anonymous denial, then drives a wake, an unprefixed follow-up, Stop and a fresh wake through the actual voice gate. It verifies a sourced online answer through the same proxy. The classification/search provider is mocked; no live OpenAI or Google request is made. This tests the proxy boundary missed by the earlier static production-build fixtures.

Both frontend voice families and changed backend code typecheck; Vite production build passes with the existing chunk advisory. Existing Chromium/PostgreSQL chat, real HTML media playback, wake/Stop, scroll/map, owner and phone-route regressions are checked. Real Linux PowerShell install/restore checks cover v47 and v47.1, both voice families, tests present/absent, edited sources, collisions, tampering and restore guards. Actual Windows/iPhone microphone use, live Google billing/key authorization and native calls remain to be tested on the user's PC. No real call, email, calendar mutation or ad spend ran here.

ZIP SHA256: `a1104f0d63290662a216a7ab88a897740ab56adf19f34f1cf599721dbb0dfb74`
