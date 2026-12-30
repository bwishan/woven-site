---
title: Woven Privacy Policy
permalink: /privacy/
render_with_liquid: false
---

# Woven Privacy Policy

Effective December 30, 2026

Woven is an iPhone, iPad and Apple Watch app for training plans, workout logging, an AI training coach and heart-rate broadcasting. It is built by an independent developer ("we", "us"). This policy explains what Woven handles, where that data goes and the choices you have.

## Summary

- Your workout library is stored on your devices. When you sign in with Apple or Google, Woven queues your portable training library for sync to Woven Cloud, hosted by Convex and isolated per account. For Apple sign-in, Woven also stores a minimal non-secret account continuity marker in iCloud Keychain so a fresh install or second device can recognize your account. Woven Coach is the app's only AI coach. When you allow it, coaching requests go to Woven's server.
- Apple Health data is read only with your permission. It is never used for advertising, marketing or data mining, and it is never sold.
- When you allow Woven Coach, it receives your conversation and training context. Woven Coach forwards the request through OpenRouter to the selected model provider and can query your synced Woven Cloud library and set history for your signed-in account. The Apple Health summary and readiness check-ins are included only if you turn on **Share Health context with Coach**.
- **Share usage & diagnostics** sends privacy-filtered app and Woven server diagnostics to PostHog. It is **off by default** in TestFlight and App Store builds.
- Woven has no ads, does not track you across apps or websites, and does not sell or rent personal data.
- The website waitlist is optional. We use the address you give us to send the invitation or launch notice you requested.

## Website waitlist

When you join, Vercel processes your signup. Convex stores your email address, when you first joined, whether you requested a Woven Coach invitation and your separate TestFlight choice and its update time. A Woven administrator can review the list and create an invitation when a spot opens. If you signed up only for a launch notice, that choice stays in place unless you request an invitation.

You can request a Coach invitation without sharing your email with Apple. The optional TestFlight box starts unchecked. If you check it, we may send your address to Apple when we invite you to test Woven. Earlier Coach requests stay Coach-only unless you opt in. To withdraw that choice, submit the form again with the box unchecked or contact us. This stops future enrollment attempts. If you already joined the TestFlight group, contact us to request removal.

Joining does not create an account, grant Coach access or subscribe you to a newsletter. We don’t connect the list to your workouts, Apple Health or diagnostics. The interactive sample workout does not submit your entries.

We delete the list when we finish sending invitations and launch notices or close the waitlist. You can ask us to remove your address and any separate invitation record sooner (see **Contact** below). Deleting an app account does not remove a separate waitlist signup.

## Coach tester invitations

When a Woven administrator invites you to test Coach, Vercel processes your email address. Upstash Redis stores the address, whether the invitation came from the waitlist, invitation times, email sending status, whether the code was used and, if applicable, whether Apple confirmed your addition to Woven’s TestFlight group. We keep these records for up to 90 days and can delete them sooner on request. Only the administrator can retrieve the encrypted copy of the code. We remove that copy when the code is redeemed or deleted, or after 14 days.

For invitations that include TestFlight, we send your email address to Apple through App Store Connect so Apple can add you to Woven’s external testing group and email you a TestFlight invitation. We share the Coach code separately and never send it to TestFlight. We don’t match the invitation address to your Woven sign-in or share it with AI providers. Deleting the Coach invitation leaves your TestFlight membership unchanged. Contact us to request removal from the group.

The private admin page also reads available email addresses from Apple’s external tester list and compares them with recent Coach invitation records. This lets the administrator offer a Coach code to testers added directly in TestFlight. Woven doesn’t save a separate copy of the tester list. Checking the list sends no invitations. To limit guessing, we count short-code attempts for five minutes using a hashed sign-in identifier.

Creating a code never emails the Coach code automatically. If the administrator chooses to email your invitation, Resend processes your address and the message, including the single-use code and its expiration time, to deliver it. We disable open and click tracking.

The private admin site verifies the administrator’s email using Sign in with Apple and keeps an expiring session in a browser cookie. This is separate from signing in to the app.

## Data stored on your devices

Woven stores the following in its app container on your device. Some items are also stored in its App Group so that its widgets and Live Activities can read them.

- Your training profile: goal, schedule, experience, equipment, available load, limitations and any notes you add.
- Personal exercise definitions and core-exercise overrides, saved workout templates, plans (including weekly focuses and per-side set prescriptions), coach conversations, workout logs (the Journal), readiness check-ins and timers. Woven remembers the unit you choose for each exercise. Your weight display choices also go to your paired Watch. Your week preparation status stays on this device.
- Woven may keep extra copies of a workout, including its notes and Health link, so that syncing can't erase work you logged. These copies never sync. **Reset Woven** erases them. If you reset in an older build that doesn't know about them, they stay hidden on the device until you reset again in a newer one.
- Heart-rate broadcast history, including heart-rate samples, and heart-rate zone settings.
- For your latest Coach replies, whether your Health readings were available to Coach and, if you share diagnostics, the diagnostic IDs of those requests. We use these to prepare a feedback report if you want to send one. Signing out, deleting your Woven account or **Reset Woven** erases them.
- When you last opened Woven, so that Coach’s take can catch you up after a week or more. It never syncs, and **Reset Woven** erases it.
- Preferences, your Woven Coach consent and the hosted model you chose.

This data is written with iOS file protection. The sharing choices below control which parts leave your device. The local library, retained legacy broadcast files and app/App Group preference directories containing health data are excluded from device cloud backups. Conversations, injury notes, personal workout feedback and broadcasts not saved to Apple Health cannot be recovered through Woven Cloud sync or those backups. You can include conversation excerpts in a feedback report.

Widgets, Live Activities and the Watch app can show your heart rate, workout and plan on your Lock Screen, Home Screen and watch face.

## Woven Cloud library sync & iCloud account continuity

Woven works offline on your device even if you never sign in. When you sign in with Apple or Google, Woven tries to sync your portable training library to Woven Cloud, hosted by Convex. If the service is unavailable, pending changes stay on your device until they sync. Woven’s server verifies your session and uses a separate, hashed library identifier to keep each account’s records together. Convex receives that identifier, the library records and sync information such as version numbers, operation IDs and timestamps.

When a deletion syncs, Convex marks the item as deleted but keeps the last synced copy, if any. If your device sends a new copy with the deletion, Convex keeps that copy instead. Your devices can still receive the deleted item’s content during sync. Convex keeps that content until another sync replaces it or you delete your Woven account.

Convex also keeps a receipt for each sync change it applies until you delete your Woven account. The receipt records when Convex applied the change, its sequence number in your library, the hashed library identifier, the operation ID and the item’s type, ID and new version number. Some exercise IDs include all or part of the exercise name. The receipt does not contain the rest of the item’s content. If your device retries the same operation, the receipt prevents the change from being applied twice.

Convex also keeps a receipt when a Coach change is saved to your plan or undone, until you delete your Woven account. It records the request’s ID, when the change was made, the hashed library identifier, the type, ID, new version number and sequence number of each changed item, and a digest that identifies the change. Some exercise IDs include all or part of the exercise name. The receipt does not contain the rest of the content.

We index completed sets separately in Convex for exercise history. When a workout deletion syncs, Convex removes that workout’s entries from this index.

Your sign-in identity and session credentials stay with Woven’s sign-in service. The following items can sync.

- your confirmed training profile (goals, schedule, experience and equipment)
- personal exercise definitions and core-exercise overrides (such as custom aliases, cues, video links and default weight increments)
- saved workout templates and plans
- Journal workouts and logged sets (including optional workout linking/save identifiers and a temporary marker telling other devices when a paired device is still finishing a workout so they avoid duplicate Apple Health saves; that marker carries no sensor readings, device identity or permissions, and sync never uses it or the identifiers to read or write Apple Health automatically)
- saved timer templates and the automatic-rest preference

If you turn on **Import workouts** in **Settings → Apple Health**, Woven copies workouts that other apps and devices saved to Apple Health to Woven Cloud, so you can see them on all your devices. The first time, that covers the last 14 days. After that, it covers new ones. We store only the type of workout, when it started, how long it took, the app or kind of device it came from, and its Apple Health ID. These workouts never go to iCloud. Each device has its own switch. Turning it off stops new imports from that device and keeps the ones you already have. If you delete an imported workout in Apple Health while the import is on, we remove it the next time Woven syncs and keep only its ID so that it doesn't come back.

iCloud is no longer used to sync workouts. Instead, when you sign in with Apple, Woven writes a minimal, non-secret account continuity marker to iCloud Keychain (Apple's app-scoped user identifier, the configured Woven server origin and a timestamp). On a fresh install or second device, Woven checks that marker with Apple's Sign in with Apple authorization state so you can confirm and resume your Woven library without repeating setup. Each device still mints its own separate Woven session credential, so signing out on one device does not sign out your other devices. Apple operates iCloud Keychain under its own terms and privacy policy.

Other Apple Health data, heart-rate broadcast history, raw samples, average and maximum heart rate, zone totals and all HR zone settings, Health permissions, sign-in credentials, and (by default) coach chat transcripts, injury/medical restriction notes and personal workout feedback are excluded from library sync and iCloud. Feedback reports are separate from your library and may include messages you choose to send. (Health context is still sent to Coach only per-turn when **Share Health context with Coach** is explicitly enabled.)

**Delete Woven account** in **Settings → Woven account** permanently deletes your Woven Cloud training library (including copies of deleted items), imported workouts, sync and Coach change receipts, account identity links, active sessions, feedback and bug reports and Coach mailbox entries across all devices. Convex keeps a closed-library marker with the hashed library identifier to reject late uploads. **Settings → Reset Woven** erases only the device's local copy and does not delete your Woven Cloud library or your Apple Health records.

## Apple Health

With your permission, Woven reads:

- heart rate, to broadcast it and show readings during workouts and in workout history
- workouts from the last 14 days, for coaching context, and newer ones if you turn on **Import workouts**; separately, Woven-created workouts in a 90-day history window, with explicit earlier loading when available
- sleep, resting heart rate, heart rate variability (SDNN), respiratory rate, blood oxygen, sleeping wrist temperature, cardio fitness (VO₂ max) and 1-minute heart-rate recovery, for training context

Logging sets on Apple Watch works without Health access. Under **Workout actions → Heart rate**, choose **Start recording** for this workout or turn on **Record future workouts** for automatic recording. With your permission Woven runs a HealthKit workout session to collect live heart rate and active energy. Recording a training session does not start a Bluetooth broadcast.

When you end a training workout, you can choose whether to save it to Apple Health. Saving is initially selected for a Watch recording. For a phone-only workout you can set a separate default in **Settings → Apple Health**. A phone-only save includes the activity and recorded time. A Watch save can include sensor data. If you turn saving off, Woven discards the Watch workout recording. Apple may still keep sensor readings it collects independently.

When you open a workout in the Journal with Health connected or choose **Show heart rate**, Woven looks up that workout in Apple Health, even if it is older than 14 days. It reads the heart-rate samples, summary and zones available for the workout. For a logged workout without attached samples, it can display separate Health readings during the recorded time. It can also show available readings for up to three minutes after the workout. These views are calculated in memory on your device. Woven doesn’t add the readings to Woven Cloud, Coach messages or diagnostics.

You can also save from the Journal. Woven uses a workout identifier to check for an existing Health record before retrying a save or when you check a pending Watch save. This check does not turn on Health sharing with Coach.

**Connect Apple Health** in broadcast history requests read-only workout and heart-rate access. It does not enable coaching sharing or workout writes. Readable Woven workouts appear alongside local broadcasts; Health-only details are derived in memory, not copied into Woven Cloud or iCloud. Apple independently manages any Health synchronization, and access or sync delays can limit what another device shows. Local listener details and zone totals are available only on the recording device. Explicitly saving an external-sensor broadcast requests heart-rate write access and saves its collected samples.

Today can show the share of recorded sleep in each available stage and compare your latest resting heart rate and heart rate variability with daily averages from the previous two weeks. Woven calculates these charts in memory on your device. The chart history is not sent to Coach.

If you enable **Morning workout notification** in Apple Health settings in Woven, iOS can wake Woven when sleep data changes. Woven refreshes your authorized training readings and checks your schedule on this device. The local notification says your workout is ready to review and includes no readings. Woven remembers the notification setting and the last notification date on this device to avoid repeated alerts. You can turn this off separately from Health access and Coach sharing.

Woven reads most Health data only when it needs to show it or build coaching context. It keeps these Health-derived values on your device:

- **Broadcast heart rate** includes samples, average and maximum heart rate and time in each zone in your local broadcast history. During a training recording Woven shows the latest heart rate in memory on your Watch. It does not copy that stream into your broadcast history.
- **Heart-rate zones**: when Woven has Health access, it saves your latest Health resting heart rate with its zone settings. If you use Health for your zones, it also saves your preferred Health heart-rate zones.
- **Link and save**: if you link an Apple Health workout to a planned session, Woven saves that workout's identifier, source app, start time and duration in your Journal entry.
- **Save to Apple Health**: when you save a Woven workout to Apple Health, Woven records the new Health workout's identifier and activity type in the Journal entry.
- **Plan reviews**: when **Share Health context with Coach** is on, the latest summary of the readings above may be saved with Woven's local coaching data. Woven also saves when Coach last reviewed your plan. This stops the coach from repeating a plan review for unchanged data, and from reviewing it more than once a day when only your Apple Health data is new.

Heart-rate records and cached readings stay device-local. Training Journal linking/save metadata can accompany eligible training sync as described above. **Reset Woven** erases Woven's local records, not the Apple Health originals or your Woven Cloud library.

You can change Woven's Health access at any time in the Health app or in **Settings → Apple Health**.

Woven never uses Health data for advertising, marketing or data mining. It shares Health data only in these cases, and only after you choose to:

- **With Woven Coach and its model provider**, when **Share Health context with Coach** is on. See the next section. Apple Health workout identifiers are never sent.
- **With Woven Cloud**, when **Import workouts** is on. See "Woven Cloud library sync" above.
- **Over Bluetooth**, when you start a heart-rate broadcast. See "Bluetooth" below.

## Woven Coach

Woven Coach is the app's AI coach. You sign in with Apple or Google and allow Woven Coach during setup or in **Settings → Coach**. Some accounts also need an invitation. Until you allow it, Woven sends nothing to Woven Coach, and you can keep planning and logging workouts on your device. Vercel processes the request. OpenRouter routes coaching requests to the model provider, such as Google, OpenAI or Anthropic. You can choose a hosted model or let Woven select one. Woven sends your choice with the request and stores it on this device. Changing hosted models turns off Health sharing.

If you let Woven select the model and a workout request fails before Coach shows a reply or starts using tools, Woven may send the same request once to a different model provider through OpenRouter. This includes the same Health context if you chose to share it. If you chose a specific model, Woven does not switch models.

Woven Coach receives the conversation and training context described below, including the Health summary only when you allow sharing, and can query your synced Woven Cloud exercises, saved workout templates and completed set history on the server for your signed-in account so it can reuse tracked movements and program realistic loads. When you ask about your saved plan, or Coach checks it automatically, the server also reads the plan and its workouts from Woven Cloud to check and save Coach’s changes. The server uses a separate Coach account identifier. Its Upstash Redis database retains each completed reply, any proposed workout or profile change or feedback draft, the date, turn identifier and a request fingerprint for seven days. When Coach proposes a change to your saved plan, even if you don't accept it, we also store the hashed library identifier, your time zone, what the change replaces and the IDs of other workouts on the same days with the reply, so that you can undo it. The twenty most recent full workout proposals are available for download on devices connected to that account. A reply can contain personal details you discussed. Raw prompts and transcripts are processed in memory by the application. Vercel, Convex, Upstash Redis, OpenRouter and the underlying provider may process service metadata under their own policies. Local reset or turning off Woven Coach removes local access. Server results expire independently, while your synced Woven Cloud library stays until you edit or delete your account.

When you select an item to discuss, the chip identifies the part of your workout or plan you are asking about. Woven keeps unsent text for that item in memory while the window stays open. Sending includes that context, such as the exercise name, day and week, in your message. When you ask about a workout on Today, Coach also receives the sets and targets shown there, including a suggested workout or its lighter version before you save it. The selected item identifiers stay with the conversation on your device for review and retry.

Woven sends Woven Coach the following when you message the coach or ask it for a workout. It also sends it automatically when you return to the app with a saved plan, Woven Coach connected and changed training data, so the coach can check your plan and suggest a change to it. A suggested change is saved only if you accept it. Automatic checks don't run during a workout.

- up to 12 recent messages. For longer conversations, Woven may include short excerpts from up to six earlier messages you wrote. Your device selects them from the same conversation. It excludes older Coach replies from the excerpts and starts a new excerpt history when you confirm your profile
- your training profile (goal, schedule, experience, equipment, load, limitations, travel and other notes you provide)
- your current plan, including workouts you have completed in it, and any draft plan
- with a saved plan: your time zone, the version numbers of the plan and its workouts, which workouts Coach can’t change, such as those in your Journal, those with work that is only on this device, and today’s workouts that you already made lighter or kept as planned, and the reason if Coach can’t change the plan right now
- your five most recent Journal entries: the exercises and sets you performed, your feedback and timing. For a linked Apple Health workout, this includes the start time and duration logged in the entry
- today's date

Woven shortens long requests on your device. It may summarize repeated sets or omit workout details to fit the request. This keeps the full conversation and workout records on your device. The shortening step uses no additional AI service.

Coach can propose a recurring training preference. You can confirm, edit or discard it. Confirmed notes are part of the training profile sent with future coaching requests. These free-text notes stay out of Woven Cloud sync. You can edit or remove them in **Settings → Training profile**. Removing a note leaves earlier messages in your conversation.

Only if **Share Health context with Coach** is on, Woven also sends:

- a summary of your recent Apple Health workouts (type, duration, local date and time, and source app), without copies of workouts it already gets from Woven, and the source app of workouts linked in your plan and recent Journal entries
- the latest values of the Health readings listed above, with their dates and sources
- your current self-reported readiness score and note

Health context sharing is a separate choice that is off until you turn it on. It is also turned off when you change hosted models or turn off Woven Coach.

OpenRouter and the model provider are independent services, and their own terms and privacy policies govern how they handle this data. Woven Coach uses the server operator’s OpenRouter account. Woven sends them data only after you allow Woven Coach, and only to provide the coaching you ask for. Earlier versions of Woven could also connect ChatGPT, an API key or a custom server directly. Woven no longer offers those connections and removes their saved credentials from your device.

AI output can be wrong. Woven's coach is not medical advice. Check with a doctor before you start or change a training program, especially if you have an injury or a medical condition.

## Feedback and bug reports

You can send us a report from Coach or from Settings. You can review everything in it first, and nothing is submitted until you tap Send. It has a description, which Coach can write for you and you can edit, details about the app and your device and, if included, up to six recent messages with Coach. If you share diagnostics, it also points to the diagnostics of your recent requests when they're available, which connects those to your account.

On our servers, we store reports with your account for up to 90 days, or until you delete your account. People at Woven read them. To investigate problems, our AI tools can use the app details, the diagnostic IDs and the diagnostics they point to. They don't get the description, your messages or your account. If you're offline, a report waits on your device, and you can cancel it. After 7 days it's no longer sent. Woven removes it, and any report you didn't finish, the next time you open the app. Please leave out passwords and health details.

Your device keeps a copy of reports sent from Coach so you can review what you sent. It removes the saved copy when newer Coach replies replace it, or when you sign out, delete your account or reset Woven. This copy can stay on your device longer than 90 days.

Vercel processes reports and Convex stores them. We leave out Coach messages that appear to mention your Apple Health readings, and you can check what's included before you send. Asking Coach to write a description uses the same services as other Coach requests.

## Credentials

Your Woven session credential is stored in the iOS Keychain on this device only. It is not restored to a different device from a backup, and it is sent only to Woven's server.

**Sign in with Apple or Google** opens WorkOS, which handles sign-in for Woven. WorkOS receives information from the provider you choose, which can include your name, email address and provider account identifier. Woven sends a one-time code, a matching verification value and its client ID to WorkOS. Woven checks the sign-in method and email verification status. For Apple, the server also requests the identities associated with your WorkOS profile to find your Apple identifier. Woven discards the profile and provider tokens after verification. We don’t send workouts, Apple Health data or Coach conversations to WorkOS, or sign-in details to the AI model.

Choose Apple to restore a library created with Apple on an earlier version. Older versions send Apple’s signed identity token and a one-time value directly to Woven for verification. Both paths look up the same Apple identifier. Google uses a separate Woven account even if your email matches. Signing in enables Woven Cloud sync. It does not enable Woven Coach or Health sharing.

The app stores a sign-in identifier with your device-only session and in the local sync record so your library stays connected to the same account. This is your app-specific Apple identifier or a value derived from your WorkOS user ID for Google. When you sign in again, the app may send a hash of this identifier to Woven to prevent an account mix-up. Only Apple sign-in writes the iCloud Keychain hint described above.

Upstash Redis keeps a hashed identity mapping, the account record and a link to the original library when an invitation upgrades an account. Deletion removes these mappings. Redis also stores session credential hashes for 30 days, unused invitation hashes for 14 days, one-time sign-in checks for ten minutes and short-lived request counters. If Apple sends a signed revocation or account deletion notice, Woven ends sessions for that Apple identity issued before the event. This does not delete your library.

Signing out of Woven ends the current Woven session. Signing out of WorkOS does not end Woven sessions, which expire after 30 days. Deleting the Woven account removes the link and ends its Woven sessions. It does not delete the WorkOS user profile. Contact us for help removing that profile.

To remove credentials:

- Use **Settings → Woven account → Sign out**. If the server cannot be reached the local credential is removed and the server session expires separately.
- Or use **Reset Woven**.

## Bluetooth

When you start a broadcast, Woven advertises a standard Bluetooth Heart Rate Service named "Woven". This lets workout apps and equipment near you show your heart rate. Like other heart-rate sensors, **any nearby device can receive the broadcast heart rate while broadcasting is on.** Stop broadcasting to end it.

Woven can also connect to a Bluetooth heart-rate sensor you choose. Device names and identifiers stay on your device.

## Exercise videos

Exercises can include a video link, added by you, by the coach or by a plan. When you play or open a video, Woven connects directly to YouTube or to the HTTPS host in the link. That service receives your IP address and the requested video, and handles them under its own privacy policy.

## Apple Watch

The Watch app runs workouts and gets heart rate and active energy from Apple Health. It exchanges the current workout, exercise selection, edits to sets before and after logging, weight units, timers and recording status with your paired iPhone using Apple's Watch Connectivity. To finish a recording after an interruption, the devices retain workout and recording identifiers, activity type, start and stop times, the save or discard choice and any Health save confirmation. These recovery details stay on the paired devices. Only the temporary marker and the workout link described above can accompany a Journal entry through training sync. If you stop waiting for a Watch that is no longer available, Woven keeps the unconfirmed request on this device so you can check for a matching Health workout later. Completed Journal entries can include the linking identifiers described above.

The Watch app does not contain an analytics SDK. If you turn on diagnostics, it may queue up to 64 diagnostic records for up to 7 days for the iPhone app to send. Turning diagnostics off clears that queue.

## Optional usage and diagnostics (PostHog)

**Share usage & diagnostics** is in the first-run setup and in **Settings → Privacy & diagnostics**. It is off by default in TestFlight and App Store builds. When it is on, the app and Woven’s servers send diagnostics to [PostHog](https://posthog.com/privacy), our analytics service provider, using PostHog's US cloud. PostHog processes this data on our behalf to help us find and fix problems.

**What it sends**

- App opens, setup completion and fixed-name actions, such as "plan review opened" or "training profile confirmed".
- Broadcast, relay and Health diagnostics: whether operations succeeded, their timing and categorized errors. Readings are not included.
- Watch sync diagnostics cover update requests, delivery failures, deferred transfers and whether the Watch applied an update. They exclude workout identifiers, set details and sensor readings.
- Service requests to Woven’s servers for sign-in, the exercise catalog, library sync and Coach. The server reports the service name, request method, processing stage, status, duration, outcome, a fixed error category when applicable and a random request ID. It excludes the URL, query, headers and request and response content.
- Cloud sync diagnostics include fixed dependency rejection reasons, coarse source/dependency categories, validation stage, bucketed pending and batch counts, a capped chunk ordinal, whether an earlier chunk succeeded, the trigger (such as local save, foreground, manual sync or scheduled retry), whether the queue changed since its previous rejection, and the recovery outcome. Queue comparisons stay in memory; no record IDs or content hashes are sent. They also include the step that finished, failed or was deferred, such as checking sign-in, uploading, downloading, applying changes, resolving conflicts or refreshing the catalog. A random operation ID connects each sync or account request with its server calls. Diagnostics exclude account identifiers, library records, sync cursors and error messages.
- Coach request diagnostics:
  - whether a request was a conversation turn or an automatic return check, its stages, timing and HTTP status. The app reports preparing the request, checking credentials, starting the request, reading the reply stream and downloading the result. The server reports receiving a Coach request separately from finishing it
  - the reply deadline, first response-byte and last stream-event timing, and whether streaming completed
  - stage and idle timing, periodic progress while waiting, app lifecycle transitions during a reply, whether a request is a retry and whether a saved plan exists
  - categorized errors, such as a message, training context or entire request exceeding its limit, a missing connection, or a change during the review. These categories do not include message text, the training context, or credentials
  - provider request IDs and the HTTP status of the last failed model request, when available. The server does not send the provider's error message or response body
  - the requested, resolved and returned model names and, for automatic workout requests in the pilot, whether Coach stayed on the pilot route or switched to the default route
  - token counts
  - whether a turn came from chat, one-workout feedback, plan feedback, week preparation or an automatic check
  - model-step and workout-revision attempt counts, fixed rejection categories (including schema field groups, equipment, exercise references and eligibility), whether a proposal was staged, whether a model-provider error was retried, and a categorized final stop reason. Feedback, validation messages, tool payloads and workout or exercise identifiers are excluded.
  - tool names and outcomes, including whether Coach drafted feedback, and whether the server corrected or rejected a proposed schedule. The dates and preferred weekdays are excluded.
- Crash reports: stack traces, app and OS version, and device model.
- A random installation identifier, plus random IDs for each diagnostic attempt.

Diagnostics may also include coarse operational details: app lifecycle and low-power state, connection and delivery counters, and response format, size and stream-event categories. They never include response content.

**What it never sends**

- Your prompts, coach replies, plans, goals or notes.
- Tool inputs or outputs.
- Health readings or records, heart-rate values or zone thresholds.
- Device or sensor names, Bluetooth identifiers or exact workout durations.
- Email addresses, account identifiers or credentials.

Screen recording, session replay, automatic tap capture, surveys and location enrichment are disabled. Like any internet service, PostHog receives your IP address when the app connects. We do not use it to locate or identify you.

Diagnostics are pseudonymous. The app uses a random installation identifier. When sharing is on, the app tells Woven’s servers to report diagnostics for that request. A random trace ID connects the app’s Coach request to the server’s model and tool calls. The server uses a fresh random identifier for each request and sends no account or installation identifier to PostHog. We use them only to operate and improve Woven. We do not use diagnostics for advertising. When you submit a feedback report with diagnostic links, the report connects those diagnostics to your account. We use those links only to investigate problems. Removing a report does not delete events already sent to PostHog.

PostHog is our service provider and processes diagnostics only on our behalf. We require service providers that receive Woven data to protect it at least as well as this policy does.

## How long data is kept, and how to delete it

**On your device**

- Your data stays until you delete it.
- **Settings → Reset Woven** erases the following and turns diagnostics sharing off:
  - plans, conversations, workout and broadcast history, profile, timers and preferences
  - saved connections, pending feedback reports and local copies of sent reports
- Deleting the app removes its local data. iOS may keep Keychain items after an app is deleted, so sign out first to remove your session credential.
- **Reset Woven** signs out on this device and erases only the device's local copy; it does not delete your Woven Cloud library or your Apple Health records.

**Diagnostics**

- Turning off **Share usage & diagnostics** stops new app uploads and disables reporting for new server requests. A server request already underway may finish reporting. It does not delete data PostHog has already received.
- We keep diagnostics only as long as they help us diagnose and improve Woven. Woven uses PostHog's free plan, which deletes events automatically after 1 year. If we move to a plan that keeps data longer, we will update this policy first.
- To ask us to delete your diagnostics, contact us (see below). Include the **Latest diagnostic** ID if you have one; it appears in **Settings → Privacy & diagnostics** after a problem. Unless you have shared diagnostic links with us, we need an identifier like this to find your records.

**Woven account**

After signing in, use **Settings → Woven account → Delete Woven account** and confirm. This permanently deletes your Woven Cloud training library (confirmed profile, personal exercise definitions and overrides, saved workout templates, plans, Journal workouts, logged sets and saved timers), sync and Coach change receipts, account identity links, active sessions, feedback and bug reports and Coach mailbox entries for all devices, and removes the matching Apple account marker from iCloud Keychain. Replies created before the account index was introduced that are not in the download list expire within seven days of creation. Convex retains a closed-library marker with the hashed library identifier to reject late uploads. For hosted accounts, Upstash Redis keeps a closed-account marker so an old personal token cannot reopen the account. Local plans, chats and Apple Health are separate. To remove Woven’s authorization at Apple too, go to **Settings → Apple Account → Sign in with Apple → Woven** on your device. Resetting Woven or signing out is not account deletion.

**Woven Coach**

Woven Coach keeps replies for seven days, as described above. OpenRouter and the model provider handle data under their own retention policies.

## Security

Woven's network connections to Woven's servers, PostHog and exercise video hosts use HTTPS. It uses iOS file protection for local data and the Keychain for credentials. Diagnostics are filtered so that only allowlisted fields are sent. No method of storage or transmission is perfectly secure, but we design Woven to keep as little data off-device as possible.

## Children

Woven is not directed to children under 13, or the minimum age in your country. We do not knowingly collect personal data from children. If you believe a child's data has been sent to us, including through the waitlist or diagnostics, contact us and we will delete it.

## Your rights

Depending on where you live, you may have rights to access, correct, delete or object to the processing of your personal data. Most Woven data never leaves your device, so you can view, change or erase it directly in the app. For hosted results, contact the operator of the server you connected. For diagnostics held by PostHog on our behalf, contact us using the method below.

## Changes

If we change how Woven handles data, we will update this policy and its effective date. We will ask for your consent in the app before any new use of your data that needs it.

## Contact

For privacy questions or deletion requests:

- **TestFlight testers**: use **Send Beta Feedback** in TestFlight, or the feedback email shown on Woven's TestFlight page.
- **App Store users**: use the support link on Woven's App Store page.

<!-- woven-privacy-sha256: 5e07ec2748a713d0951aac7ee9f84c63833c7da21fadd14a0b23bf072ec80353 -->
