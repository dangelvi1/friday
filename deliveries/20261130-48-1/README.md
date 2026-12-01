# FRIDAY voice wake repair v48.1

For supported v47.3 or v48 installations, both existing voice families. This small source-only patch does not replace appointment, WhatsApp, Calendar, accounting, Ads or other modules. No API credentials, database content or private configurations are changed.

Changes:
- Accept leading Friday, Hi Friday, Hey Friday, Hello Friday, Good morning/afternoon/evening Friday, Hola Friday, Oye Friday, Buenos días Friday and Buenas tardes/noches Friday, with normal punctuation/case. A mention later in a sentence (for example “I told Friday to call”) does not wake her. Unrelated names do not wake her.
- Normalize only the recognized greeting prefix to Friday before the existing voice-command/approval handler, preserving the remaining command, original speech timestamp and owner/action protections. “Hey Friday, stop” stops immediately. Stop still requires a fresh wake; normal brief conversational follow-ups remain supported.
- Increase microphone prefix padding from 400 to 700 ms and use the standard 0.5 speech threshold to reduce clipped first syllables. Keep the existing transcription model and short-pause merge. Improve spelling context without telling the transcriber to add an unspoken wake word.
- Briefly show “Heard: …” on the private status line when a phrase is rejected, then clear it after eight seconds or the next activity. Rejected ambient phrases are not sent as commands or added to chat/history. This is ephemeral screen feedback, not a new transcript archive.
- A completed transcript can finalize its own microphone segment even when its speech-stopped event was lost. An older stopped/completed event cannot end a newer active sentence.

Install:
1. Extract this ZIP directly into S:\AI\Fixing-Files-Folder. The ZIP already contains the FRIDAY-Voice-Wake-Repair-v48-1 folder.
2. Stop both existing FRIDAY server windows with Ctrl+C.
3. Run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Voice-Wake-Repair-v48-1\Install-Wake-Repair.ps1' -ProjectPath 'S:\AI\friday-ai'
if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
Set-Location 'S:\AI\friday-ai'
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
```

4. Restart the normal backend (`npm.cmd run server`) and frontend (`npm.cmd run dev`) in separate PowerShell windows from S:\AI\friday-ai. Hard-refresh Chrome with Ctrl+Shift+R, then reconnect FRIDAY voice. Do not leave an old connected voice tab running while testing the new tab.
5. Click Use microphone. Say “Hey Friday, how are you?” as one sentence. Then test “Hi Friday” and a brief follow-up. Say Stop and check that a new greeting/name is required afterward.
6. If it still returns to Waiting, copy the exact temporary Heard text and current error/status. Check Quiet replies is Off and Enable spoken replies if text answers appear without sound. No passwords, keys or private medical details are needed for troubleshooting.

The installer checks supported source hashes and creates a verified backup before changing any file. Unknown edits are refused without overwriting them. It never force-installs over an unknown source. Optional historical tests may be absent; existing edited tests remain protected. To roll back, stop both servers, run Restore-Wake-Repair.ps1 from the printed backup directory, rebuild and restart. The restore script checks for later edits first.

Verification is local/synthetic: automated voice-state tests, actual browser production UI tests, TypeScript/build checks and real Linux PowerShell install/restore scenarios. No live microphone/OpenAI response on Salvador's PC is claimed. Actual voice results must be tested after installation and reconnecting.
