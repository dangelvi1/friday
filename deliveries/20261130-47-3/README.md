# FRIDAY v47.3 — microphone turns and natural appointment approval

Urgent cumulative repair for exact v47, v47.1 or v47.2, either supported voice family. Includes the previous playback and localhost routing repairs. It does not yet contain the separate expanded doctor/profile/call-navigation work under development.

## Repairs

The previous low-eagerness semantic detector could leave a short wake word or sentence waiting too long to finish. The microphone now uses server silence detection with a 1-second pause, no automatic responses/interruptions, and app-controlled merging of nearby speech segments. Continuing speech pauses response dispatch; a fresh leading Friday cannot be swallowed by an earlier ambient fragment. ASR receives the assistant name as transcription context. This remains cloud transcription, not a local/offline wake detector; use Pause microphone to stop its hardware tracks.

Actual speech-start time is preserved through buffering, so speech begun before a review appears cannot approve that later review. An explicit approve/approve it/cancel it reply to one real current owned review need not pass a separate AI follow-up classifier or fail merely because 45 conversational seconds elapsed. Stop still locks the conversation until a fresh Friday. Ambiguous yes/no retains its existing exact-question checks. Missing/multiple/expired/changed reviews, owner changes and company-name requirements remain guarded.

Approve the appointment, confirm the appointment and supported Spanish equivalents target phone/calendar reviews. They cannot approve finance, Ads, website or other unrelated reviews. Calendar reviews are tagged explicitly. All actions retain one-use command/receipt semantics; this does not treat model text or retrieved documents as owner approval.

## Install

Stop BOTH FRIDAY backend and frontend. Extract this folder separately from the project, then run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Voice-Approval-Repair-v47-3\Install-Voice-Repair.ps1' -ProjectPath 'S:\AI\friday-ai'
if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
Set-Location 'S:\AI\friday-ai'
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
```

Restart both servers, refresh Chrome and reconnect. Quiet replies Off; Enable spoken replies remains available. Say Friday, wait for a response, then give a brief follow-up. In a current calendar review, say approve, approve it or approve the appointment; check the actual saved result/receipt. Say Stop, then confirm unprefixed speech cannot act until Friday again. A voice status now distinguishes speech detection, transcription wait/failure and unavailable follow-up checking.

The installer checks 17 payload files, 78 unchanged source dependencies and six exact voice/source profiles. Source backup is verified and its location is printed. To restore, stop both servers, run Restore-Voice-Repair.ps1 from that backup folder, rebuild and restart. Later source edits or damaged backups refuse restoration. Credentials, Maps keys/counters, calendars, family/account data and submitted jobs are retained. Installation makes no provider request or native write; previously approved jobs may resume after restart.

Validation: 45 Node test entries pass, including production-main Chromium/PostgreSQL chat, actual live approval phrase dispatch to a scoped synthetic calendar action exactly once, Stop/wake, buffered speech/actual-start ordering, expired conversation window with a pending review, cross-action rejection and map/scroll. Both voice families typecheck; production build passes with its pre-existing chunk advisory. Nineteen real Linux PowerShell install/restore scenarios cover all six profiles, tests present/absent, tampering, collisions and restore guards. Tests do not claim actual Windows/iPhone microphone accuracy, audible speaker output, live calendar writes, native calls, Google API authorization or perfect ASR. No real email/call/booking/calendar/ad action was made here.

ZIP SHA256: `b81179ffbb40cdefd5712e05880c823cab1af3b9626c18f6ffe0ea606a07c833`
