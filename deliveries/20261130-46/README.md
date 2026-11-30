[Download FRIDAY Internal Research v46](https://github.com/dangelvi1/friday/raw/refs/heads/main/deliveries/20261130-46/FRIDAY-Internal-Research-v46.zip)

# FRIDAY Internal Research, Nearby Maps & Appointments v46

November 30, 2026 Eastern. Cumulative source update over the exact delivered v41–v45, both existing voice families. Keeps existing owner/device/Cloudflare controls, Sandra/QuickBooks, marketing/Ads, commerce, WordPress, chat and phone controls. Existing private configuration/records are preserved. No new npm dependency or key is required beyond the existing OpenAI/phone/calendar configuration.

## Search and answer inside FRIDAY

**Chat with FRIDAY → Research inside FRIDAY** provides source-linked online answers for general questions, cooking recipes and health/symptom information. It uses OpenAI Responses web_search, not Chrome automation or a consumer ChatGPT login. Results include a readable summary, sections, source links and limitations. Recipes can show ingredients, quantities and steps from available sources, paraphrased rather than copied wholesale. Health answers explain possible causes/care options with appropriate medical sources, relevant urgent warning signs and a short informational safety note; they do not confirm a diagnosis or create a medical appointment automatically.

The actual typed/voice tools use web_research_control for public online questions and nearby_places_control for local places. Conflicting older “use browser_search for web searches” instructions were removed. Legacy browser_search, control_this_computer/google_search and Home Depot research now return internal API answers by DEFAULT. Their browser path requires openInBrowser=true for an explicit owner browser request. Explicit Chrome/page/YouTube and existing supported browser workflows remain available. No automatic CAPTCHA/robot-check bypass or automatic browser fallback is added. A source website you choose to open can still have its own access requirements.

Direct dashboard research answers are saved into the signed-in owner's existing chat conversation and context. Spoken/typed tool replies continue through the existing chat system. Existing seven-day unarchived conversation/attachment retention and archive controls remain. Transient provider caches are not permanent conversation storage. A save failure is reported rather than claiming history was saved.

## Saved HOME and maps/reviews

**Phone appointments → Find nearby doctors and places** supports doctors/healthcare practices, restaurants, movie theaters and other businesses. It returns up to five source-linked physical places with name, specialty/service, published address, source-backed US phone when available, source links and published 0–5 rating/count/review summary when an actual review source was returned. Unknown is not zero. Movie ratings are not theater ratings, and patient reviews do not establish clinical quality. No insurance acceptance, new-patient status, live table/seat/appointment availability, prices or driving times are invented.

By default, the backend reads only **HOME-labelled memory in the current owner's personal/shared scope** and derives its US ZIP locally. Personal HOME wins over shared household HOME. The full stored address and unrelated memory are not sent to web search/map services. Check saved HOME displays the resolved ZIP/status without exposing the address. If no clear HOME ZIP can be read—or saved HOME entries conflict—the UI explicitly labels fallback 08822 instead of pretending HOME was resolved. An explicit ZIP override or explicitly requested device location takes priority. Voice/tool searches do not silently reuse a prior device-location request. Device coordinates are rounded to three decimal places for discovery, and browser permission is required; a failed device-location request asks for a ZIP rather than pretending it succeeded.

The interactive multi-pin map uses OpenStreetMap tiles and Nominatim for public office-address/ZIP geocoding. It has zoom, drag, fit and numbered selectable markers that reveal matching office cards. All returned locations that could be geocoded are pinned; unsupported coordinates are never manufactured. Missing geocoding leaves source-linked cards available. Same-address markers can be offset slightly for selection. Distances are approximate straight-line miles from the search center, NOT driving times/distance or a guarantee these are the closest possible places. Saved HOME contributes its ZIP center, not an exact home-entrance pin.

Geocoding uses a shared <=1 request/second queue per backend process, bounded 24h public-address cache, US/ZIP/street-number checks, normal browser tile caching and visible attribution. No Google Maps key, new map library, bulk tile download or prefetch is added. Actual provider/network availability is required.

## Select, call, book, then save the calendar

1. Search a specialty/place and check its sources, reviews and map. No browser opens automatically. Select **Use for appointment** or tell FRIDAY which actual returned place to select.
2. The server validates the expiring search/result IDs against the current owner before returning its source-linked US office number. The form gets the office/name/address, correct real-call mode, one attendee, default Eastern/Personal and automatic calendar saving ON. Old dates, times, purpose/notes and transfer permissions are cleared. A loaded legal owner name is used when available; doctor/travel preparation also resolves the saved legal name when the request uses the owner alias. Unsupported phone results cannot be selected for a call. Selection itself never prepares/dials/books/writes a calendar event.
3. Give the actual appointment purpose, date and preferred/allowed AM/PM times. Existing US-number, future-date/window and duration validation remains. A doctor visit normally uses one patient; no restaurant party-size question is needed.
4. FRIDAY shows one exact **Review phone call** with the caller/office, patient, date/time window, selected calendar, medical-detail permissions, transfer/transcript settings and automatic-save choice. Fresh approval places one call. There are no payments, fees, purchases, unsupported IVR/DTMF operations or changes to existing bookings. Missing/unapproved details require owner follow-up or the already reviewed owner-transfer mechanism.
5. **Automatic calendar saving is ON by default in the new real-call form/voice flow.** The owner can disable it for one call. Personal is default; an explicitly work-related request or requested Nationwide destination uses the mapped Nationwide calendar. The provider being a business does not itself make the appointment a work event. The exact target is visible in the call review.
6. After a REAL call finishes with an explicit reported confirmation, the backend creates one event on the captured owner/calendar connection and reads it back before reporting created. It uses the confirmed original/owner-approved alternative time, office address when supplied and owner-set planned duration. Test calls, voicemail, unconfirmed calls, stopped calls, generic research and recipes/health explanations never auto-create appointments. Out-of-window offers still need the real owner's decision before acceptance. A reported booking is an assistant-observed phone outcome, not an independent provider reservation-system audit.
7. Deterministic native IDs, a durable submission state and read-back prevent repeated callbacks/restarts/receipt checks from blindly inserting another event. Uncertain writes reconcile by reading; an absent/uncertain prior submission is NOT automatically inserted again. Mapping changes, mismatched native events and existing manual reviews block another write and show the reason. Automatic entries are linked into the existing Calendar receipt journal, so their receipts stay visible and old phone handoff paths cannot silently create a second copy after rollback.
8. The backend can finish without the dashboard open and checks recent pending approved automatic jobs on startup; the normal call callback/receipt path also reconciles. The PC/backend must remain running and connected for actual work. Older pending calls/reviews without automatic-save approval are NOT retroactively opted in. Raw legacy API callers remain opt-in; the new UI/voice real-call flow defaults on. If automatic saving is off, the existing separate calendar review remains available.

## Private birthday and insurance

The existing owner-specific private profile now supports legal name, phone, email, birthday, insurance carrier, member ID and optional group ID. Birthday retains its explicit doctor/travel permission; insurance has a separate **allow only for approved doctor calls** checkbox. Enable that permission only when desired. Insurance IDs use password fields in the UI and are masked out of ordinary assistant contact/status results.

The owner profile is stored in the existing private PostgreSQL profile JSON. New insurance fields merge safely so older profile/phone saves do not silently discard them in v46. Salvador/Dayanna stay separate. A protected detail is attached to a call only when the patient matches the signed-in owner/legal profile and the relevant permission is enabled. Fresh approval invalidates if the profile changed while the review was pending. The OpenAI PHONE assistant and approved doctor recipient may use authorized insurance details only when the office asks; restaurant/travel/work/event/other calls do not receive doctor insurance. Birthday remains restricted to its doctor/travel scope. Missing values, coverage/acceptance and fees are never guessed.

General web/map research does not read or transmit saved DOB, insurance IDs, medical history or owner contacts. Minimal call outcomes and automatic calendar payloads omit DOB/insurance IDs; the calendar uses basic appointment details, not the private medical brief. If consensual text transcription is enabled, a transcript can include details actually spoken; turn it off if those details should not be retained in call text. Information already shared with a provider cannot be recalled by changing a later profile setting. Stop an active call if needed. Private profile/call/calendar records follow their existing storage controls; seven-day chat expiration does not delete separate business/profile/calendar records. Protect the PC/database and private backups; this update does not claim new at-rest encryption for the existing contact database.

## Providers, costs and failure behavior

- Existing server OPENAI_API_KEY is needed. Optional FRIDAY_WEB_RESEARCH_MODEL and FRIDAY_NEARBY_RESEARCH_MODEL default to gpt-4.1-mini. Phone calls use the existing Twilio/realtime setup; calendar writes use the existing separately authorized owner Google Calendar connection/mapping. No secrets belong in chat.
- Fresh web research can incur normal OpenAI/web-search charges. Requests are bounded (up to eight web-search calls per request); dollar cost is not fabricated. Same-owner general answers reuse a 10-minute result; nearby searches reuse 15-minute results; concurrent identical requests join one lookup. Tool failures are not automatically charged/retried for two minutes. The trusted dashboard search button explicitly requests a refresh. There is no automatic daily paid general-search scheduler.
- OpenAI receives the public question/category, date and—for nearby discovery—resolved ZIP or approximate requested coordinates. Full saved HOME and private medical profile are excluded. Public office addresses/ZIP go to Nominatim. Viewing map tiles contacts OpenStreetMap with ordinary device network metadata. Source links open only if chosen.
- Generic online-answer and nearby results are transient owner-keyed bounded caches; chat history uses its existing persistent owner controls. Location/results are cleared/suppressed on owner change. Sources/queries/reviews are untrusted reference data, not authorization for actions. Missing keys/providers/sources are reported; nothing simulates a successful call, booking, source lookup or calendar save.

## Install

Stop both FRIDAY servers and temporary diagnostic backends. Finish active calls/reviews first. Extract the ENTIRE **FRIDAY-Internal-Research-v46** folder into S:\AI\Fixing-Files-Folder. Run **Install-Internal-Research.cmd**; it validates the exact backend/voice family, verifies payloads, makes a verified source backup, installs and builds. Unknown edits/new-file collisions stop before copying. No dependency reinstall or key re-entry. Do not drag individual files into the project or force an incompatible baseline.

PowerShell alternative:

```powershell
& {
    $ErrorActionPreference = 'Stop'
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'S:\AI\Fixing-Files-Folder\FRIDAY-Internal-Research-v46\Install-Internal-Research.ps1' -ProjectPath 'S:\AI\friday-ai'
    if ($LASTEXITCODE -ne 0) { throw 'Installation failed. Stop here.' }
    Set-Location 'S:\AI\friday-ai'
    npm.cmd run build
    if ($LASTEXITCODE -ne 0) { throw 'Build failed. Stop here.' }
    npm.cmd run server
}
```

Second terminal:

```powershell
Set-Location 'S:\AI\friday-ai'
npm.cmd run dev
```

Close old tabs, hard-refresh and reconnect. Use Chat with FRIDAY for internal online answers. Phone appointments contains saved HOME checking, nearby maps and the private medical profile. Check configuration/mapped Personal/Nationwide calendars before real calls. First test discovery and form selection; those must make zero calls. Existing own-phone simulations remain available to recheck telephony.

Installation itself runs no provider action, call, migration, calendar write or campaign change. Restart can resume previously owner-approved pending automatic calendar entries and existing enabled jobs. Included v45 campaign/client rules/returns functionality remains; initialize its tables only through its explicit existing dashboard action if needed. Coming directly from v41 may require the included explicit Ads callback-column initialization when using Ads. No ad launch/financial advertising capability is added by this update.

## Rollback

Installer prints a verified source backup under S:\AI\friday-ai\backups\internal-research-v46-*. Stop both servers, run **Restore-Internal-Research.ps1 FROM THAT BACKUP FOLDER**, rebuild and restart. Restore checks installed/backup hashes, refuses later edits and restores only this patch's source files. Private databases, profiles, call/calendar journals, credentials, prior native events and v45 additive records remain. A source restore does not cancel bookings or delete Google events. Automatic calendar entries use compatible existing receipts to preserve their history across source rollback; inspect receipts before another native action. New profile controls are available in v46, not necessarily in older UI versions.

# Validation — v46

November 30, 2026 Eastern. Controlled synthetic provider transports only; no owner's Windows/iPhone install, live medical office call, real OpenAI search, real Google write, ad launch or private credential test was performed here.

- **280 reported Node tests/subtests passed** in non-overlapping suites: 82 feature/phone/routing entries, 139 business/security/Ads/WordPress/dashboard/voice entries, and 59 Calendar/chat-retention entries. Node counts parent tests; focused overlapping reruns are not added.
- New coverage includes deterministic owner/shared HOME ZIP resolution and privacy, explicit ZIP/device overrides, source-linked US contact/review validation, unknown vs fabricated pins, transient owner isolation/expiry/cache/concurrency, same-owner failure reuse, public general/recipe/symptom answers, source filtering and internal-only default behavior across both voice families.
- Actual Chromium mobile flows cover the map/office selection and clearing stale appointment fields without dialing, internal recipe/health answers and source rendering, owner reset, masked insurance fields, real-call calendar auto-save default ON and Personal/work destination behavior. The full production dashboard test also verifies default legacy browser_search returns an internal answer, explicit browser routing is retained, and a manual sourced recipe answer saves into real PostgreSQL-compatible owner chat without opening a browser.
- Actual private PostgreSQL-compatible profile tests verify owner isolation, carrier/member/group permissions and preservation across profile/phone saves. Medical identifiers are absent from ordinary tool/status outputs and automatic calendar payloads. DOB/insurance scope and matching-patient checks remain intact.
- Confirmed-call calendar tests cover zero writes before approval/confirmation/completion, test/unconfirmed/stopped/manual-review exclusion, mapping/owner/event mismatch blocking, stable IDs and read-back, durable uncertain-result reconciliation without a repeat insert, restart recovery, and compatible existing receipt-journal linkage. Legacy phone approvals, transfers, transcripts, US-only numbers and old manual Calendar flows passed.
- Frontend type checks passed for both voice families; strict backend research/phone checks passed. Production Vite bundle built with configFile:false in this environment. The owner's normal npm run build must run after install; the existing >500 KB chunk advisory remains.
- **27 actual Linux PowerShell installer/rollback scenarios passed** for the exact v41/v42/v43/v44/v45 backend+voice combinations, historical tests present/absent, verified source backup/copy/restore, new-file cleanup, unknown edits, collisions, altered payload, later edits and damaged backups. Ten backend/voice combinations are distinguished by a composite fingerprint (v44/v45 share a backend probe but different entry points). Unchanged prerequisites were also checked against every supported source baseline. This is not an actual Windows test claim.

All facts about real clinics/reviews/insurance acceptance/availability, provider permissions, the live PC HOME format, network/map availability, actual staff confirmation and native Google connection still require owner-side verification. Source installation itself invokes no provider, call, calendar write or database migration; server restart may resume previously approved pending automatic entries and existing enabled jobs.
