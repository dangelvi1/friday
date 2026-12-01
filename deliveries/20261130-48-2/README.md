# FRIDAY Calendar Day Repair v48.2

Small read-only calendar repair for the supported v48.1 voice update (all four supported source variants inherited from that update). It preserves the working Friday/Hi Friday/Hey Friday voice behavior, appointment calls, WhatsApp, Google credentials, Sandra/QuickBooks, Ads, Shopify and other functions. No dependency reinstall, Google reconnection, new OAuth scope or database migration is needed.

## Your calendar rules

- “What do I have tomorrow?”, “my calendar”, “mine”, “for me”, “personally”, “mi calendario”, “para mí” and related owner phrases select ONLY the signed-in owner's mapped Personal calendar. This stays true even if both calendars were displayed previously. Salvador uses Salvador's mappings; Dayanna uses her own.
- An explicit Nationwide/office-calendar request selects Nationwide.
- An explicit both-calendars request reads both once and returns separately labelled groups: Nationwide, then Personal. Opening both calendars does not turn a later “my calendar” question into a combined read.
- “Tomorrow” and “today” are resolved on the server in America/New_York by default; an explicit YYYY-MM-DD date is supported. DST days use their actual 23/24/25-hour boundaries. Other explicit timezone-aware ranges up to 32 days remain supported.
- “Open my calendar for tomorrow” opens the requested day's Personal results in the existing dashboard. The date/results are revealed near the top of the center workspace. The calendar month selector follows the requested date; stale month results are invalidated.

## What was fixed

The old read action required a single destination, the month view returned only event counts, and overlapping operations could return undefined while another operation was running. That left the assistant without a usable combined answer and encouraged repeated read attempts.

The new /calendar/schedule/read route uses the existing owner authentication and mappings. It returns actual event groups, full-read status, time boundaries, source scope and a ready-to-read narrative. Duplicate simultaneous reads share one provider read. The UI queues overlapping operations instead of returning undefined. Calendar reads have bounded timeouts, validate pagination/dates and recheck connection/mapping before accepting results.

A failed, incomplete or timed-out calendar is marked unavailable with events:null and eventCount:null, never an empty array. If one calendar succeeds and another fails, each is labelled separately. “No events” is used only for that calendar's successful complete read. No calendar events are created, changed or deleted by the new read route.

The real owner utterance drives read-only scope/date routing before the model's arguments are used. The same spoken/typed question reuses its completed result, including failures; repeated model tool calls do not start more reads. A new actual owner command can request a fresh read. Mutation tools keep their existing approval, owner, source-scope and receipt checks. Event text is reference data, never authorization.

## Installation

The ZIP contains one FRIDAY-Calendar-Day-Repair-v48-2 folder. Extract directly into S:\AI\Fixing-Files-Folder. Stop both FRIDAY server windows with Ctrl+C, then run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Calendar-Day-Repair-v48-2\Install-Calendar-Day.ps1' -ProjectPath 'S:\AI\friday-ai'
if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
Set-Location 'S:\AI\friday-ai'
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
```

Restart the backend with npm.cmd run server and frontend with npm.cmd run dev in separate PowerShell windows from S:\AI\friday-ai. Hard-refresh Chrome with Ctrl+Shift+R and reconnect FRIDAY voice. Do not keep an old connected voice tab running while testing the new one.

The installer verifies exact supported source hashes, backs up source and refuses unknown edits without overwriting them. It makes no provider request or private configuration change. If it refuses a different installed source, keep the message and obtain a matching patch; do not force-copy files over it. To restore, stop both servers, run Restore-Calendar-Day.ps1 from the printed verified backup, rebuild and restart. The restore script refuses later edits.

## Test on your PC

1. “Hey Friday, open both calendars.”
2. “What do I have tomorrow?” — Personal only.
3. “Read both calendars for tomorrow.” — Nationwide and Personal, separately labelled, one answer.
4. “Open my calendar for [an exact date].” — Personal for that date.
5. If either calendar cannot be read, FRIDAY must say which one is unavailable, rather than infer that day is free. The read is finished when a success/failure result returns; do not claim it is still running in the background.

Validation used local synthetic Google responses, owner-authenticated HTTP routes, real Chromium desktop/mobile UI, production assistant-tool wiring, TypeScript/build checks and actual Linux PowerShell install/restore scenarios. Tests cover Personal-by-default routing even with deliberately wrong model arguments, combined groups, DST, paging errors, timeouts, duplicate suppression, explicit read failures, top-of-results scrolling and existing voice/approval behavior. No live Google calendar data on Salvador's PC was read here; the earlier conversational claim that tomorrow was empty cannot be confirmed from the pasted transcript alone.
