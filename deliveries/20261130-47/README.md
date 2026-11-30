# Download and commands

Stop both FRIDAY servers before installing.

```powershell
$downloadFolder = 'S:\AI\Fixing-Files-Folder'
New-Item -ItemType Directory -Force -Path $downloadFolder | Out-Null
$zipPath = Join-Path $downloadFolder 'FRIDAY-Voice-Maps-v47.zip'
Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/dangelvi1/friday/raw/refs/heads/main/deliveries/20261130-47/FRIDAY-Voice-Maps-v47.zip' -OutFile $zipPath
if ((Get-FileHash -LiteralPath $zipPath -Algorithm SHA256).Hash -ne 'f7c51014bae7734d883ecfa55b3181ef0a2ce28d35fb9ca16ab16a78035edbda') { throw 'Download verification failed. Stop here.' }
Expand-Archive -LiteralPath $zipPath -DestinationPath $downloadFolder -Force
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Voice-Maps-v47\Install-Voice-Maps.ps1' -ProjectPath 'S:\AI\friday-ai'
if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
Set-Location 'S:\AI\friday-ai'
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
```

Then enter the two Google Maps keys privately:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Voice-Maps-v47\Configure-Google-Maps.ps1' -ProjectPath 'S:\AI\friday-ai' -DailySearchLimit 10
if ($LASTEXITCODE -ne 0) { throw 'Maps configuration failed. Stop here.' }
```

Restart both servers, refresh Chrome and reconnect.

# FRIDAY v47 — voice, Google Maps and result positioning

This is a functional cumulative source update for the two supported FRIDAY voice families on exact v41–v46 source profiles. It preserves the v46 internal research, private profiles, phone/calendar and v45 Ads functionality. No credentials or live business data are included.

## Install on Salvador's PC

Stop the FRIDAY frontend and backend first. Extract this folder separately from S:\AI\friday-ai. Run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Voice-Maps-v47\Install-Voice-Maps.ps1' -ProjectPath 'S:\AI\friday-ai'
if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
Set-Location 'S:\AI\friday-ai'
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
```

Restart your usual frontend and backend launchers, hard-refresh Chrome and reconnect FRIDAY. Do not run duplicate backend instances. No dependency reinstall or database migration is required. Installation makes no provider request or native action. Previously approved backend jobs may resume on restart.

The installer verifies every copied source file, checks 45 unchanged dependencies, makes a hash-verified source backup and refuses unsupported/edited files before writing. Save the backup path it prints. To roll back, stop both servers and run `Restore-Voice-Maps.ps1` from that backup folder, rebuild and restart. Restoration refuses later source edits or damaged backups; it does not delete private configuration, jobs, receipts or usage counters. To return to the old map provider after a source rollback, move the private `credentials\maps-google.json` aside while FRIDAY is stopped; preserve its encryption key. Never upload the credentials folder.

## What changed

- Each result opens at its beginning within the center workspace, rather than centering a long list or scrolling to its final row. Works through the shared dashboard helper, including same-origin embedded dashboards. Hidden modules and unrelated modal reviews are not scrolled. New user commands rearm the reveal; later completion/status updates and manual scrolling do not repeatedly pull the page. Deliberate result/card selection still reveals that selected result.
- Doctor/place searches put their result heading and map first. Long limitations are available in a collapsed details section. Chat streaming no longer forces the conversation to its bottom on every token.
- Voice standby requires `Friday` at the beginning of the spoken sentence. `Hey Friday` and mentions such as `on Friday` do not wake it. Typed commands remain usable without a wake word.
- Related spoken follow-ups are allowed for 45 seconds after an active answer. A bounded, non-tool OpenAI classifier checks relation to the current conversation; uncertain, failed, expired and background follow-ups fail closed. Unrelated new topics should begin with Friday.
- Semantic end-of-thought detection uses low eagerness, rather than an 800ms pause triggering an automatic answer. Automatic responses and automatic speech interruption are disabled. This helps with pauses; it does not guarantee perfect turn-taking or speaker identification.
- A standalone `Stop`, `Friday stop`, `please stop`, or the supported Spanish equivalents silences replies and returns to standby. New spoken commands then require Friday. Explicit commands such as `Friday stop the call` continue through the existing call-stop controls. Stop does not reverse previously submitted calls, bookings, calendar actions, jobs or campaign actions.
- Mic audio items are intercepted before SDK history and deleted from the live conversation before accepted text is forwarded. Rejected ambient text does not enter the app chat history or approval gate. Response metadata and tool-call IDs bind tool dispatch/results to the current authorized turn, preventing late old results from restarting a stopped turn. Owner changes/disconnects reset the gate; already-submitted operations must be checked in their receipts.
- This is an application speech gate, **not a local/offline wake-word detector or authentication mechanism**. While the microphone is enabled, its audio still goes to the existing OpenAI Realtime transcription service. Use Pause microphone to stop the hardware tracks. Brief follow-up classification uses the existing server OpenAI key, `store:false`, a short live text context and no tools, private profile lookup or saved-history database.

## Google Maps setup — use the existing Gmail FRIDAY Cloud project

No additional OAuth app, Gmail scope or Google Ads developer token is needed. Do not replace your Gmail OAuth credentials.

1. In Google Cloud select the existing FRIDAY project and link billing.
2. Enable **Places API (New)** and **Maps JavaScript API**.
3. Create separate API keys in APIs & Services > Credentials:
   - **FRIDAY Places Server**: API-restrict to Places API (New). If the server has a fixed public egress IP, restrict it to that IP. Do not put localhost or a private LAN IP in the public-IP restriction. If your public IP changes, update its restriction before searches.
   - **FRIDAY Maps Browser**: website restrictions `https://localhost:5173/*` and `https://friday.dangelvi.com/*`; API-restrict to Maps JavaScript API. Add another exact origin only if you actually use it. Browser keys are public by design and require these restrictions.
4. Set Google Cloud quota limits and a budget alert. A billing alert is not a spending cap. Current Google prices/free allowances were not verified from this Cloud environment; consult the official pricing console before enabling billing. Phone, website and rating fields can incur a higher Places field tier than basic names.
5. Enter both keys privately on your PC:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Voice-Maps-v47\Configure-Google-Maps.ps1' -ProjectPath 'S:\AI\friday-ai' -DailySearchLimit 10
if ($LASTEXITCODE -ne 0) { throw 'Maps configuration failed. Stop here.' }
```

The prompts hide your input; do not paste keys into chat. Setup validates different key formats and stores AES-256-GCM encrypted configuration and a separate local encryption key under credentials, with restricted Windows file permissions. Keep both in private backups. The setup makes no Google request. Restart both servers and refresh after configuration.

Google search is then the default nearby-place provider. Without configuration, the existing internal web-search/OpenStreetMap provider remains. Google authorization/billing errors are shown without automatic retry or paid fallback. Google Maps data is displayed on a Google map; it is not plotted on OpenStreetMap. Key configuration status is not a live Google API connection test.

### Usage and results

- Defaults to 10 Places text-search attempts per Eastern calendar day across this FRIDAY backend. Maximum configurable local limit: 100. Failed attempts count; a durable counter is reserved before sending. A missing/corrupt/unwritable counter fails closed. The existing same-owner search cache and concurrent deduplication reuse recent results for up to 15 minutes; no durable Places catalog is created.
- This is a local text-search request limit, **not a guaranteed dollar cap**. Google map loads and other project API activity have their own billing; map instances are reused while their panel remains mounted. Google Cloud quotas/alerts and the number of backend instances also matter.
- At most five Places results per request, with direct provider name/address/location/phone/rating/review count and source links. Review text is not fetched or invented; the review link opens the provider's full reviews when you choose it. Google/third-party attribution is retained. Permanently closed entries are excluded. Missing phone numbers or coordinates remain missing.
- No automatic pagination, per-card Place Details requests or repeated paid retries. Generic recipes/health/general questions still use the existing sourced internal research tool, not Places.
- Uses saved HOME ZIP by default, or the explicit ZIP/approximate device-location override. Google receives that search/location. Saved birthdate, insurance IDs and private profile fields are not sent to Places. A search still cannot establish insurance acceptance, appointment availability, wait times or driving distance.
- Clicking a numbered map pin reveals the matching result. Use for appointment only fills the existing reviewed call form; it does not dial. Confirmed appointments continue through the existing approved call/calendar rules.

## Test on your PC

1. While connected, say `find a doctor` without Friday: no response or action. Say `Friday find doctors near my home`: results should appear at the start of the center workspace.
2. When she finishes, ask `Which one has better reviews?` as a brief related follow-up. For a new topic or after 45 seconds, begin with Friday again.
3. While she answers, say `Stop`. Verify silence. A subsequent unprefixed request must not run; `Friday ...` and typed commands should work.
4. Pause partway through a sentence and continue; verify end-of-thought timing with your actual microphone. TV/other speakers and transcription errors still require judgment; wake words are not proof of identity.
5. Repeat the same nearby query: verify cached results. When configured, verify a Google map, numbered results, phone/rating links and the first card. Scroll down; later status updates should leave your position alone. Repeat on iPhone Chrome.
6. Select a doctor: verify the name/phone/address in the call draft. No call is placed until its existing approval. Check the receipt after any actual call; test the personal calendar only with an actual confirmed appointment.

## Validation and limits

Both voice-family frontend typechecks, strict changed-backend typechecks and the Vite production build pass. Automated coverage includes actual Chromium desktop/mobile UI, map-marker selection with a mocked Google script, real SDK tool wrappers, owner-scoped PostgreSQL chat/approvals, encrypted local setup and persistent search limits. Provider requests and all native actions are synthetic. The original large-chunk build advisory remains.

The PowerShell installer/restore is exercised with real Linux PowerShell across 12 exact source/voice profiles, tests present/absent, modified source/new-file collisions, tampering, verified backup/restore and refusal of later edits/damaged backups. Actual Windows execution, live Google billing/key authorization, real iPhone microphone/turn-taking, native calls and calendar actions still need the PC tests above. No real call, email, booking, calendar write, ad launch or spend was performed here.


Final validation: 165 non-overlapping Node test entries pass (including parent subtests), plus 31 actual Linux PowerShell installation/restore scenarios. Repeated focused runs are not added to that count. Both frontend voice families and changed backend code typecheck; production build succeeds with the existing chunk-size advisory. Live provider/Windows/iPhone tests remain as described above.
