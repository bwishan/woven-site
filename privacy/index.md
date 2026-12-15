---
title: Woven Privacy Policy
permalink: /privacy/
render_with_liquid: false
---

# Woven Privacy Policy

Effective December 14, 2026

Woven is an iPhone, iPad and Apple Watch app for training plans, workout logging, an AI training coach and heart-rate broadcasting. It is built by an independent developer ("we", "us"). This policy explains what Woven handles, where that data goes and the choices you have.

## Summary

- Your workout library is stored on your devices. Optional iCloud sync copies eligible training data to your private CloudKit database. Connecting Woven Coach sends coaching requests to the server you configure.
- Apple Health data is read only with your permission. It is never used for advertising, marketing or data mining, and it is never sold.
- The AI coach sends your conversation and training context to **the coaching service you connect**. Hosted Woven Coach forwards the request through OpenRouter to the selected model provider. The Apple Health summary and readiness check-ins are included only if you turn on **Share Health context with Coach**.
- **Share usage & diagnostics** sends privacy-filtered app diagnostics to PostHog. It is **off by default** in TestFlight and App Store builds.
- Woven has no ads, does not track you across apps or websites, and does not sell or rent personal data.

## Data stored on your devices

Woven stores the following in its app container on your device. Some items are also stored in its App Group so that its widgets and Live Activities can read them.

- Your training profile: goal, schedule, experience, equipment, available load, limitations and any notes you add.
- Plans, including weekly focuses and per-side set prescriptions, coach conversations, workout logs (the Journal), readiness check-ins and timers. Woven remembers the unit you choose for each exercise. Your weight display choices also go to your paired Watch. Your week preparation status stays on this device.
- Heart-rate broadcast history, including heart-rate samples, and heart-rate zone settings.
- Preferences and the AI provider and model you chose.

This data is written with iOS file protection. The sharing choices below control which parts leave your device. The local library, retained legacy broadcast files and app/App Group preference directories containing health data are excluded from device cloud backups. Local-only conversations, feedback and broadcasts not saved to Apple Health cannot be recovered through Woven's iCloud restore or those backups.

Widgets, Live Activities and the Watch app can show your heart rate, workout and plan on your Lock Screen, Home Screen and watch face.

## Optional iCloud training sync

iCloud sync is off until you enable it on each device. Woven uses your private CloudKit database, tied to your iCloud account, to sync confirmed training goals, schedule and equipment, plans, Journal workouts and logged sets, exercise definitions, saved timer templates and the automatic-rest preference. Journal entries can include workout linking and save identifiers. A temporary marker tells other devices when a paired device is still finishing a workout so they can avoid duplicate saves. That marker carries no sensor readings, device identity or permissions. Sync never uses it or the identifiers to read or write Apple Health automatically.

Heart-rate broadcast history, samples, average/maximum heart rate, zone totals and all HR zone settings stay device-local. Conversations, injury/restriction context, personal workout feedback and notes, Health readings and sharing permissions, diagnostic consent, provider choices and credentials do not sync through CloudKit.

Apple operates iCloud under its own terms and privacy policy. Woven keeps immutable versions and deletion markers to preserve edits and conflicts; removing an item does not physically erase its older cloud versions. Turning sync off keeps both copies. Reset disables sync and erases the device's copy only; enabling sync again can restore the cloud library.

To remove the iCloud copy, turn sync off on every device, then remove Woven's cloud storage in **Settings → [your name] → iCloud → Manage Storage**. Re-enabling sync on a device with saved training can upload that training again. Apple Health records are managed separately in Apple Health.

## Apple Health

With your permission, Woven reads:

- heart rate, to broadcast it and show it during workouts
- workouts from the last 14 days, for coaching context; separately, Woven-created workouts in a 90-day history window, with explicit earlier loading when available
- sleep, resting heart rate, heart rate variability (SDNN), respiratory rate, blood oxygen, sleeping wrist temperature, cardio fitness (VO₂ max) and 1-minute heart-rate recovery, for training context

If you choose **Record workouts** on Apple Watch, Woven runs a HealthKit workout session while you train. With your permission it uses live heart rate and active energy. You can choose **Just log sets** instead, or change the recording choice on your Watch. Recording a training session does not start a Bluetooth broadcast.

When you end a training workout, you can choose whether to save it to Apple Health. Saving is initially selected for a Watch recording. For a phone-only workout you can set a separate default in **Settings → Apple Health**. A phone-only save includes the activity and recorded time. A Watch save can include sensor data. If you turn saving off, Woven discards the Watch workout recording. Apple may still keep sensor readings it collects independently.

You can also save from the Journal. Woven uses a workout identifier to check for an existing Health record before retrying a save or when you check a pending Watch save. This check does not turn on Health sharing with Coach.

**Connect Apple Health** in broadcast history requests read-only workout and heart-rate access. It does not enable coaching sharing or workout writes. Readable Woven workouts appear alongside local broadcasts; Health-only details are derived in memory, not copied into Woven's CloudKit database. Apple independently manages any Health synchronization, and access or sync delays can limit what another device shows. Local listener details and zone totals are available only on the recording device. Explicitly saving an external-sensor broadcast requests heart-rate write access and saves its collected samples.

Woven reads most Health data only when it needs to show it or build coaching context. It keeps these Health-derived values on your device:

- **Broadcast heart rate** includes samples, average and maximum heart rate and time in each zone in your local broadcast history. During a training recording Woven shows the latest heart rate in memory on your Watch. It does not copy that stream into your broadcast history.
- **Heart-rate zones**: when Woven has Health access, it saves your latest Health resting heart rate with its zone settings. If you use Health for your zones, it also saves your preferred Health heart-rate zones.
- **Link and save**: if you link an Apple Health workout to a planned session, Woven saves that workout's identifier, source app, start time and duration in your Journal entry.
- **Save to Apple Health**: when you save a Woven workout to Apple Health, Woven records the new Health workout's identifier and activity type in the Journal entry.
- **Plan reviews**: when **Share Health context with Coach** is on, the latest summary of the readings above may be saved with Woven's local coaching data. This stops the coach from repeating a plan review for unchanged data.

Heart-rate records and cached readings stay device-local. Training Journal linking/save metadata can accompany eligible training sync as described above. **Reset Woven** erases Woven's local records, not the Apple Health originals or the separate iCloud copy.

You can change Woven's Health access at any time in the Health app or in **Settings → Apple Health**.

Woven never uses Health data for advertising, marketing or data mining. It shares Health data only in these cases, and only after you choose to:

- **With your selected coaching service and its model provider**, when **Share Health context with Coach** is on. See the next section. Apple Health workout identifiers are never sent.
- **Over Bluetooth**, when you start a heart-rate broadcast. See "Bluetooth" below.

## AI coaching providers

The coach runs on an AI provider that **you** connect in **Settings → Coach**:

- **Woven Coach** requires an invitation or a personal access token, separate from signing in to Woven. Vercel processes the request. OpenRouter routes coaching requests to the model provider, such as Google, OpenAI or Anthropic. You can choose a hosted model or let Woven select one. Woven sends your choice with the request and stores it on this device. Changing hosted models turns off Health sharing. Hosted GPT models don’t use your ChatGPT subscription.
- **ChatGPT plan**: you sign in with your OpenAI account in a secure browser sheet.
- **OpenAI API, Anthropic, OpenRouter** or a **custom endpoint**: you provide an API key.

In Settings → Coach, enable **Allow hosted coaching** and connect your server, or authorize a direct provider. Direct providers receive requests from your device. Hosted Coach receives the same conversation and training context described below, including the Health summary only when you allow sharing. The server uses a separate Coach account identifier. Its Upstash Redis database retains each completed reply, any proposed workout or profile change, the date, turn identifier and a request fingerprint for seven days. The twenty most recent full workout proposals are available for download on devices connected to that account. A reply can contain personal details you discussed. Raw prompts and transcripts are processed in memory by the application. Vercel, the database operator, OpenRouter and the underlying provider may process service metadata under their own policies. Local reset or disconnection removes local access. Server results expire independently.

Woven sends the provider the following when you message the coach. It also sends it automatically when you return to the app with a saved plan, a connected provider and changed training data, so the coach can check your plan. Automatic checks don't run with the Demo coach or during a workout.

- up to 30 recent conversation messages, including your messages and the coach's earlier replies
- your training profile (goal, schedule, experience, equipment, load, limitations, travel and other notes you provide)
- your current plan, including workouts you have completed in it, and any draft plan
- your five most recent Journal entries: the exercises and sets you performed, your feedback and timing. For a linked Apple Health workout, this includes the start time and duration logged in the entry
- today's date

Only if **Share Health context with Coach** is on, Woven also sends:

- a summary of your recent Apple Health workouts (type, duration, date and source app), and the source app of workouts linked in your plan and recent Journal entries
- the latest values of the Health readings listed above, with their dates and sources
- your current self-reported readiness score and note

Health context sharing is a separate choice that is off until you turn it on. It is also turned off when you change or disconnect a provider.

The provider's own terms and privacy policy govern how it handles this data. Some providers, such as OpenRouter, forward requests to other model providers under their own terms. When you use a ChatGPT plan, Woven asks OpenAI not to store responses (`store: false`). OpenAI may still keep data under its own policies, for example for abuse monitoring.

The **Demo coach** runs entirely on your device and sends nothing to any provider.

AI providers are independent services. Direct providers use the account you connect. Hosted Coach uses the server operator’s OpenRouter account. Woven sends them data only after you connect them and allow requests, and only to provide the coaching you ask for. Review a provider's privacy policy before you connect it, especially a custom endpoint.

AI output can be wrong. Woven's coach is not medical advice. Check with a doctor before you start or change a training program, especially if you have an injury or a medical condition.

## Credentials

Hosted Coach access tokens, ChatGPT sign-in tokens and provider API keys are stored in the iOS Keychain on this device only. They are not restored to a different device from a backup. They are sent only to the provider that issued them.

**Sign in with Apple** is optional. Signing in creates or opens a Woven account, even if you don’t use hosted coaching. Woven sends Apple’s signed identity token and a one-time random value to Woven’s server for verification. We don’t request your name or email, keep the Apple token or forward identity details to the AI model. The device keeps Apple’s app-specific user identifier and a Woven session credential in Keychain. Upstash stores a hash of the Apple identifier with its issuer, linked to your Woven account until deletion. Redeeming an invitation or linking an existing pilot account connects that identity to the invited account and replaces the basic session. Session credential hashes expire after 30 days, unused invitation hashes after 24 hours, and one-time sign-in checks after ten minutes. Existing personal tokens continue to work until revoked or the account is deleted. Signing in does not enable hosted coaching, Health sharing or iCloud sync.

ChatGPT sign-in gives Woven your OpenAI account's email address and account identifier. Woven uses them on the device to show which account is connected and to keep each account's model choice separate. We never receive them.

To remove credentials:

- Use **Settings → Woven account → Sign out** for Apple sign-in. If the server cannot be reached the local credential is removed and the server session expires separately. Disconnect personal tokens, ChatGPT or API providers separately in **Settings → Coach**.
- Or use **Reset Woven**.
- You can also revoke access, or delete your API keys, in your provider account.

## Bluetooth

When you start a broadcast, Woven advertises a standard Bluetooth Heart Rate Service named "Woven". This lets workout apps and equipment near you show your heart rate. Like other heart-rate sensors, **any nearby device can receive the broadcast heart rate while broadcasting is on.** Stop broadcasting to end it.

Woven can also connect to a Bluetooth heart-rate sensor you choose. Device names and identifiers stay on your device.

## Exercise videos

Exercises can include a video link, added by you, by the coach or by a plan. When you play or open a video, Woven connects directly to YouTube or to the HTTPS host in the link. That service receives your IP address and the requested video, and handles them under its own privacy policy.

## Apple Watch

The Watch app runs workouts and gets heart rate and active energy from Apple Health. It exchanges the current workout, exercise selection, edits to sets before and after logging, weight units, timers and recording status with your paired iPhone using Apple's Watch Connectivity. To finish a recording after an interruption, the devices retain workout and recording identifiers, activity type, start and stop times, the save or discard choice and any Health save confirmation. These recovery details stay on the paired devices. Only the temporary marker and the workout link described above can accompany a Journal entry through training sync. If you stop waiting for a Watch that is no longer available, Woven keeps the unconfirmed request on this device so you can check for a matching Health workout later. Completed Journal entries can include the linking identifiers described above.

The Watch app does not contain an analytics SDK. If you turn on diagnostics, it may queue up to 64 diagnostic records for up to 7 days for the iPhone app to send. Turning diagnostics off clears that queue.

## Optional usage and diagnostics (PostHog)

**Share usage & diagnostics** is in the first-run setup and in **Settings → Privacy & diagnostics**. It is off by default in TestFlight and App Store builds. When it is on, the iPhone and iPad app sends diagnostics to [PostHog](https://posthog.com/privacy), our analytics service provider, using PostHog's US cloud. PostHog processes this data on our behalf to help us find and fix problems.

**What it sends**

- App opens, setup completion and fixed-name actions, such as "plan review opened" or "training profile confirmed".
- Broadcast, relay and Health diagnostics: whether operations succeeded, their timing and categorized errors. Readings are not included.
- Coach request diagnostics:
  - stages, timing and HTTP status
  - the reply deadline, first response-byte and last stream-event timing, and whether streaming completed
  - stage and idle timing, periodic progress while waiting, app lifecycle transitions during a reply, whether a request is a retry and whether a saved plan exists
  - categorized errors
  - provider request IDs
  - the requested, resolved and returned model names
  - token counts
  - tool-call outcomes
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

Diagnostics are pseudonymous. They are linked to the random installation identifier, not to your name or email. We use them only to operate and improve Woven. We do not use them for advertising and do not combine them with other data to identify you.

PostHog is our service provider and processes diagnostics only on our behalf. We require service providers that receive Woven data to protect it at least as well as this policy does.

## How long data is kept, and how to delete it

**On your device**

- Your data stays until you delete it.
- **Settings → Reset Woven** erases the following and turns diagnostics sharing off:
  - plans, conversations, workout and broadcast history, profile, timers and preferences
  - saved connections on that device
- Deleting the app removes its local data. iOS may keep Keychain items after an app is deleted, so disconnect your provider first to remove its credentials.
- Reset disables iCloud training sync but does not delete its cloud copy, your Apple Health records or your accounts with AI providers.

**Diagnostics**

- Turning off **Share usage & diagnostics** stops all new uploads immediately. It does not delete data PostHog has already received.
- We keep diagnostics only as long as they help us diagnose and improve Woven. Woven uses PostHog's free plan, which deletes events automatically after 1 year. If we move to a plan that keeps data longer, we will update this policy first.
- To ask us to delete your diagnostics, contact us (see below). Include the **Latest diagnostic** ID if you have one; it appears in **Settings → Privacy & diagnostics** after a problem. Because diagnostics are not linked to your identity, we need an identifier like this to find your records.

**Woven account**

After signing in with Apple, use **Settings → Woven account → Delete Woven account** and confirm. This removes your linked identities, active sessions and indexed hosted replies for all devices. Replies created before the account index was introduced that are not in the download list expire within seven days of creation. For hosted accounts, we keep a closed-account marker so an old personal token cannot reopen the account. Local plans, chats, Apple Health, iCloud and direct provider accounts are separate. To remove Woven’s authorization at Apple too, go to **Settings → Apple Account → Sign in with Apple → Woven** on your device. Resetting Woven or signing out is not account deletion.

**AI providers**

Data sent to an AI provider is handled under that provider's retention policies. Use your provider account to manage or delete it. For example, ChatGPT usage can be managed at chatgpt.com.

## Security

Woven's network connections to AI providers, PostHog and exercise video hosts use HTTPS. It uses iOS file protection for local data and the Keychain for credentials. Diagnostics are filtered so that only allowlisted fields are sent. No method of storage or transmission is perfectly secure, but we design Woven to keep as little data off-device as possible.

## Children

Woven is not directed to children under 13, or the minimum age in your country. We do not knowingly collect personal data from children. Woven does not collect names, birthdates or contact details itself. If you believe a child's data has been sent to us through diagnostics, contact us and we will delete it.

## Your rights

Depending on where you live, you may have rights to access, correct, delete or object to the processing of your personal data. Most Woven data never leaves your device, so you can view, change or erase it directly in the app. For hosted results, contact the operator of the server you connected. For diagnostics held by PostHog on our behalf, contact us using the method below.

## Changes

If we change how Woven handles data, we will update this policy and its effective date. We will ask for your consent in the app before any new use of your data that needs it.

## Contact

For privacy questions or deletion requests:

- **TestFlight testers**: use **Send Beta Feedback** in TestFlight, or the feedback email shown on Woven's TestFlight page.
- **App Store users**: use the support link on Woven's App Store page.

<!-- woven-privacy-sha256: 337061418bde88de784be0bb266f17396590a7acfcd5890316828d179794c269 -->
