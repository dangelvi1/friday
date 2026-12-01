# FRIDAY Appointments & WhatsApp v48

Cumulative source update for the exact supported v47, v47.1, v47.2 or v47.3 installations (both existing voice families). The installer verifies source hashes, makes a verified source backup and refuses unknown edits. Stop both FRIDAY servers before installation. Private records, device rules, Google/Twilio credentials and other modules are preserved. Installation makes no provider request. Keep this package separate from the running project.

## Install

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Appointments-WhatsApp-v48\Install-Appointments-WhatsApp.ps1' -ProjectPath 'S:\AI\friday-ai'
if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
Set-Location 'S:\AI\friday-ai'
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
```

Restart both existing servers using your normal commands and hard-refresh/reconnect FRIDAY. No dependency reinstall is required. The installer prints its exact backup location. To restore, stop both servers and run `Restore-Appointments-WhatsApp.ps1` inside that backup, then rebuild/restart. Restore refuses later edited files and retains private appointment records and added database tables. WhatsApp has its own `.env` backup if you run the optional setup script; source rollback does not silently restore secrets. Disable WhatsApp and stop the backend before rolling it back.

## Included

- v47.1–v47.3 voice/playback/local routing/natural approval repairs. Say Friday to start, brief conversational follow-ups are allowed, Stop requires a new Friday.
- Doctor-only first available: no invented fixed appointment date/time, any future day including tomorrow unless restricted. Checks ONLY Personal calendar via the existing authorized Calendar events API before accepting an offered slot. Busy/unreadable slots are not authorized. Uses the authenticated owner legal contact profile for “me.” One confirmed completed real call can add one verified event without another slot/calendar approval when auto-calendar is enabled. Concurrent calendar edits and external office availability can still change after a check; a booking is assistant-reported, not independent proof.
- Call-now/can-you-call: one actual fresh live/typed owner command can authorize one call plan when its destination is source-verified or the number was explicitly supplied. An unverified number/name still needs clarification or one review. Source text/model arguments cannot grant authorization. No duplicate redial after an uncertain provider result.
- Call-and-connect mode: reach a conversational live representative, then call/screen the saved owner phone before connecting. IVR selection uses official Twilio `<Play digits>` and a signed stream reconnect on the same call, max six short steps / 12 digits, no identifiers/PINs/payments. Complex menus, voice-only menus and long holds may require manual follow-up; the existing five-minute provider call limit remains.
- Office hours from an actual selected Google Places result: open calls run now; closed calls can be authorized for the next published opening. The call time is distinct from the eventual appointment time. The persistent worker requires the backend/PC running. Restart recovery avoids repeats and expired opening windows. Unknown hours are shown as unknown; no opening is invented. A manual Call now option is available. No calendar event is created merely by scheduling a call.
- Private owner-scoped family/patient profiles with nicknames, patient address, DOB, insurance and doctor-only medical notes. Ambiguous nicknames require clarification. “Me” cannot be another patient's nickname. Medical details need their specific sharing permission, are provided to the approved doctor assistant/office only when asked, and are excluded from calendar descriptions and deterministic doctor outcome summaries. Current visit notes can be entered separately. Public office address is used for the appointment location. Text transcription remains optional and requires recipient permission; no audio recording is introduced.
- WhatsApp: official signed Twilio webhooks, private owner/phone pairing, text conversation/research, doctor call preparation/approval, call-and-transfer preparation, call summaries, and active-call Yes/No questions. Each provider message is claimed once; provider-uncertain calls/messages are not automatically resent. Short recent conversation context is available, scoped to this paired owner. Operational WhatsApp text/outbox history expires after seven days while the configured backend runs; pairing remains. Pairing changes invalidate queued messages from the old phone.

## Google Calendar / iPhone reminders — no new reminder automation

New FRIDAY events explicitly use the chosen Google calendar's default reminders. Configure Personal calendar defaults in Google Calendar on the web: Settings > Settings for my calendars > Personal > Event notifications, adding Notification and/or Email at the times you want. Google Calendar native alerts do not provide SMS. These are reminders relative to each event; this update does not promise a custom 7 AM daily text/agenda.

On iPhone/iPad, add the same Google account in iOS Calendar settings and enable Calendars, or use the Google Calendar iOS app. Enable notifications for the calendar app you use. Share the Google Personal calendar with Dayanna through Google's calendar sharing if desired; she must accept and configure notifications on her own device/account. FRIDAY cannot remotely enable iOS notifications or apply another person's personal alert settings. Google delivers existing calendar reminders independently; FRIDAY does not need a new reminder worker. The PC must run only for FRIDAY's calls, scheduled-call dispatch and WhatsApp processing.

## WhatsApp setup — awaiting your Twilio configuration

Regular WhatsApp on your personal phones is fine. FRIDAY needs its own official Twilio WhatsApp sender. Use a dedicated business sender (your Twilio voice number only if eligible), not Salvador's or Dayanna's personal recipient number. A Twilio WhatsApp Sandbox is suitable for the first private test: follow Twilio's join instructions from each test phone before pairing. Sandbox limitations apply. For ongoing use, register an official WhatsApp Business sender through Twilio/Meta. Twilio/Meta messaging charges and account/template approval may apply; this is not unlimited free messaging.

1. Open https://console.twilio.com/ and find Messaging > Try it out > Send a WhatsApp message (Sandbox), or Messaging > Senders > WhatsApp senders for the production sender. Use the same Twilio account as the existing private credentials, or configure that account consistently before testing. Do not send tokens in chat.
2. Stop the backend and run the optional sender setup:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Appointments-WhatsApp-v48\Setup-WhatsApp.ps1' -ProjectPath 'S:\AI\friday-ai'
   if ($LASTEXITCODE -ne 0) { throw 'WhatsApp configuration failed. Stop here.' }
   ```
   Enter the official Twilio WhatsApp sender shown in the console when prompted. Existing TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN and FRIDAY_PUBLIC_BASE_URL remain private. Restart the backend.
3. In the Twilio sender/Sandbox incoming message configuration, use POST:
   `https://friday.dangelvi.com/phone/whatsapp/hooks/incoming`
   Outgoing delivery status callback is set by the module to POST:
   `https://friday.dangelvi.com/phone/whatsapp/hooks/status`
   If Cloudflare Access protects these paths, add an Access bypass application/rule **only for these exact two provider paths**. Keep the homepage, dashboard and all settings private. The application checks the exact public URL, Twilio signature, account, sender and paired phone; do not bypass all `/phone/*` paths. Keep the original public base URL identical to Twilio's URL. No authentication HTML/redirect may be returned to Twilio.
4. In FRIDAY > Phone appointments > WhatsApp, click Check WhatsApp setup, then Pair my WhatsApp. Leave the phone field blank to use your saved personal number. Send `PAIR <displayed-code>` from that phone's WhatsApp to FRIDAY's business sender within 10 minutes. The code is single-use. Dayanna signs into her own owner profile and pairs her number separately. One phone cannot impersonate both owners.
5. Test with typed messages: “Hello Friday,” “Find primary-care doctors near my home,” then an unambiguous selected office, “Call [office/number] and make the soonest appointment for me,” or “Call [office/number] and transfer me when a representative answers.” Ambiguous/missing information is clarified; a prepared call can be approved with APPROVE or canceled with CANCEL. Replies do not claim a booking without the actual call report. Only Personal calendar is checked for automatic first-available doctor slots.
6. WhatsApp free-form replies/updates require an open 24-hour customer-service window after your incoming message. Outside it, configure an approved Twilio WhatsApp Content Template whose variable `1` accepts the call-update text. Rerun Setup-WhatsApp.ps1 with `-UpdateContentSid 'HX...'` after approval. Without that approved template, out-of-window updates are marked `needs_template` in the dashboard rather than falsely “sent.” Config presence is not a live connection test. Earlier blocked/uncertain messages are not automatically replayed.
7. Send STOP to disable commands and updates, or use Disable in the dashboard. Re-enable from the signed-in dashboard. Dashboard activity distinguishes submission from delivered/read callbacks. Do not keep calling/retrying an uncertain action. FRIDAY must stay running and online; an always-on worker is not deployed by this patch.

Supported here: typed text, source-linked web/nearby search, bounded doctor booking and transfer workflows, call outcomes and exact pending call questions. Unsupported WhatsApp features remain explicit: voice notes, image/file ingestion, arbitrary accounting/Ads/Shopify actions, payments, and a separate recurring morning reminder service. General dashboard features remain available. This patch does not silently forward every private dashboard conversation or full medical transcript to WhatsApp.

## Validation and remaining live checks

Checked with local synthetic providers, real browser UI tests, PGlite/PostgreSQL semantics, TypeScript, production Vite bundle and actual Linux PowerShell install/restore. No real Google, Twilio call, WhatsApp delivery or iOS alert was performed here. You must install/restart on the PC, then test your own phone first. Setup/Cloudflare/sender/template approval, real microphone permissions and iOS notifications require the corresponding live account/device.

## Folder-wrapped download

`FRIDAY-Appointments-WhatsApp-v48-Folder.zip` contains one top-level `FRIDAY-Appointments-WhatsApp-v48` folder with the same verified installer and payload. Extract this ZIP directly into `S:\AI\Fixing-Files-Folder`.
