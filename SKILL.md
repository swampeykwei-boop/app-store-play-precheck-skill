---
name: app-store-play-precheck
description: >
  Pre-submit technical checks for Google Play and the Apple App Store.
  Use when preparing an Android or iOS app for store review: verify Play
  closed testing (12 testers × 14 continuous days), APK/AAB sensitive
  permissions and Play Protect false-positive risk, Data Safety and privacy
  nutrition labels, screenshot format/aspect, App Store 100-byte/100-character
  UTF-8 keywords, Guideline 4.2/4.3, demo accounts and review notes, and the
  2027 age-rating questionnaire. Produces a pass/fail checklist with evidence.
---

# App Store + Google Play precheck

This skill walks a coding agent or a developer through a **technical pre-submit review**. It does not submit binaries, fill consoles, or guarantee approval. Store policy pages change; re-read the linked official docs when a number or form field looks stale.

Companion files in this pack:

- `checklists/google-play-precheck.md`
- `checklists/app-store-precheck.md`
- `checklists/closed-testing-12-14.md`
- `docs/index.html` (offline interactive lists, keyword counter, 12×14 schedule, screenshot ratio)

## When to run

Run this skill when any of the following is true:

- A personal Play Console account created after 13 Nov 2023 is about to apply for production access.
- An APK/AAB declares SMS, notification-listener, accessibility, background location, all-files, or broad package visibility.
- An App Store version is about to be submitted, or keywords / privacy labels / age rating were edited.
- A previous rejection cited 4.2, 4.3, metadata, privacy, login, or testing quality.
- An EEA developer has exhausted Google’s internal appeal and needs the official DSA Article 21 path described, not a workaround.

Do **not** use this skill to invent store policy, bypass review, or generate placeholder login credentials.

## Agent workflow

1. Identify platforms: Play, App Store, or both. Ask for `targetSdk`, account type (personal vs organization), and whether login is required.
2. Collect evidence from the repo: `AndroidManifest.xml`, `Info.plist`, `PrivacyInfo.xcprivacy`, permission usage descriptions, screenshot files, keyword strings, privacy policy URL.
3. Walk the modules below. For each item record **Pass / Fail / Unknown**, the file or console field, and the fix.
4. Export a Markdown report. Unknowns stay Unknown until a human confirms console state.
5. Point the developer at `docs/index.html` for local tracking.

---

## Module A — Google Play 12-tester / 14-day closed testing

Official rule (Play Console Help, “App testing requirements for new personal developer accounts”):

- Applies to **personal** Play Console accounts created **after 13 November 2023**.
- Before production: run a **closed** test.
- At the moment of applying for production access: **at least 12 testers** must be opted in, and they must have been opted in **continuously for the preceding 14 days**.
- Internal testing does **not** replace closed testing. Open testing is available only **after** production access.
- Opt-out then opt-in **restarts** that tester’s 14-day clock. A tester who never accepts the invite does not count.
- Organization accounts and older personal accounts are outside this specific 12×14 gate; still complete App content and policy checks.

Agent checks:

1. Confirm account type and creation date from the developer (console screenshots if provided).
2. Confirm a closed track exists and a production-candidate build is on that track.
3. Build a tester table: email, opted-in date, still opted in, installed (if known). Count only rows with ≥14 continuous opted-in days **as of apply day**.
4. Require a buffer: recommend ≥15 opted-in testers so one dropout does not break the 12.
5. Confirm testers were told to stay opted in for 14 days and how to send feedback (`Monitor and improve → Ratings and reviews → Testing feedback`).
6. Confirm a feedback log exists (what was asked, what came back, what shipped).
7. If production access was denied: Google’s published path is **keep the closed test running and reapply** after fixing count, engagement, or quality. Do not advise creating a second personal account or a new package name to skip the gate.

The production-access form has three parts. See `checklists/closed-testing-12-14.md` for fill guidance:

1. About your closed test  
2. About your app/game  
3. About your production readiness  

Review of that application usually takes **seven days or less**.

---

## Module B — APK sensitive permissions and Play Protect false positives

### B1. Manifest and merged permissions

1. Dump the **merged** manifest (`./gradlew :app:processReleaseManifest` or inspect the AAB), not only the app module.
2. List every `uses-permission`, `uses-permission-sdk-23`, and special access (`MANAGE_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, accessibility service, notification listener).
3. For each sensitive item, require a one-line **core functionality** justification that matches the store listing.
4. Strip SDK-injected permissions the app never uses (`tools:node="remove"` after confirming the SDK still works).

High-attention Play declarations (Permissions Declaration Form under **App content → Sensitive app permissions**):

| Permission / access | Typical allowed core use | Common fail |
| --- | --- | --- |
| `READ_SMS` / `RECEIVE_SMS` / `SEND_SMS` | Default SMS/MMS handler; SMS backup with prominent disclosure | OTP autofill — use SMS Retriever or SMS User Consent |
| `READ_CALL_LOG` / `PROCESS_OUTGOING_CALLS` | Default phone/dialer | Analytics or “spam ID” without being the default handler |
| `ACCESS_BACKGROUND_LOCATION` | Core feature that is broken without background location; video + prominent disclosure | Ads, analytics, or “just in case” |
| `QUERY_ALL_PACKAGES` | Device search, AV, file manager, browser, or other listed core visibility need | Checking “is package X installed” — use `<queries>` |
| `MANAGE_EXTERNAL_STORAGE` | File manager, backup, AV, document manager that cannot use SAF/MediaStore | Generic “save a file” |
| AccessibilityService | Assistive tech / declared use; `isAccessibilityTool` only if true | Automation, overlay clickers, credential scraping |
| Notification listener | Wear companion, focus/aggregator, launcher/widget UI the user enabled | Silent reading of OTPs or chat |

Foreground service types, exact alarms, and `POST_NOTIFICATIONS` (API 33+) also need a user-visible reason.

### B2. Play Protect false-positive precheck

Play Protect is separate from Play Console review. Sideloaded installs (browser, messenger, file manager) that declare `RECEIVE_SMS`, `READ_SMS`, notification listener, or accessibility can be **blocked** in some markets with: “This app can request access to sensitive data.”

Precheck:

1. Prefer distributing the same applicationId through Play; sideload builds will see stricter Protect heuristics.
2. Replace SMS permission OTP with [SMS Retriever](https://developers.google.com/identity/sms-retriever/overview) or User Consent.
3. Do not set `android:isAccessibilityTool="true"` unless the app is an accessibility tool for users with disabilities. A false flag triggers “Deceptive Accessibility Tool”.
4. Keep `targetSdkVersion` current. As of 31 Aug 2026, new Play apps and updates must target **API 36** (Wear/Automotive 35, TV/XR 34), with any published extension window checked in Console. Protect also warns when target SDK is **more than two levels** below the device API.
5. Use standard APK/ZIP headers; do not pack unexpected executable blobs.
6. Scan the **exact release artifact** (same SHA-256 you will ship). Record package name + SHA-256.
7. If a warning is believed erroneous, use Google’s **Play Protect appeal** after fixing the listed causes. Policy removals from Play use the Play Console appeal, not the Protect form. See [Play Protect developer guidance](https://developers.google.com/android/play-protect/warning-dev-guidance).

---

## Module C — App Store keywords: 100-byte UTF-8 check

Apple publishes **two** official wordings for the same field:

- App Store Connect Help, *Platform version information*: “You can provide up to **100 bytes** of content.” Keywords should be **greater than two characters**. Do not duplicate app name or company name. Other apps’ or companies’ names are not allowed.
- *Creating Your Product Page* / *App Store search*: “Keywords are limited to **100 characters** total,” comma-separated, **no spaces after commas**. Avoid plurals of included words, category names, the word “app”, duplicates, and `#` `@` unless they are brand identity.

Practical rule this skill enforces:

1. Measure **UTF-8 bytes** (`TextEncoder` / `utf8.encode`). Fail if **> 100 bytes**. This is the conservative Connect-reference budget and matches ASCII 1:1.
2. Also measure **Unicode characters** (code points). Fail if **> 100 characters**, because product-page docs and observed Connect saves use a 100-character cap. CJK/Thai/Japanese fields can be under 100 characters and over 100 UTF-8 bytes.
3. Split on commas. Trim. Reject empty tokens. Deduplicate case-insensitively. Flag tokens with length ≤ 2.
4. Do not repeat words already in the **name** or **subtitle** (search indexes those separately).
5. No competitor names, celebrity names, or irrelevant trending terms.
6. Localized keyword fields are independent; recount **each** localization.
7. Promotional text is **not** a keyword field and does not affect search ranking.

Live helper: `docs/index.html` (byte counter + dedupe). Checklist: `checklists/app-store-precheck.md`.

---

## Module D — Guideline 4.2 / 4.3 and privacy nutrition labels

### D1. Guideline 4.2 Minimum Functionality

Apple: the app should include features, content, and UI that elevate it beyond a **repackaged website**. If it is not useful, unique, or “app-like,” it may be rejected.

Self-check steps:

1. List native capabilities the binary actually uses: offline storage, push, camera, widgets, HealthKit, background tasks, Apple Pay, etc. A WKWebView shell of the marketing site fails 4.2 unless the product is a legitimate browser-like client with lasting utility.
2. 4.2.2: catalogs are the exception; marketing brochures, ad containers, web clippings, aggregators, and link lists are not apps.
3. 4.2.3: the app must work without installing another app. If first launch downloads extra resources, disclose size and prompt.
4. 4.2.6: commercial template / app-generator output is rejected unless submitted by the content owner (or the template vendor ships one aggregated binary).
5. Cold-start the review build on a clean device with network throttled. Every tab must show real content, not “coming soon.”
6. Screenshots and description must match in-app UI. Placeholder lorem or competitor chrome fails both 4.2 and metadata rules.

### D2. Guideline 4.3 Spam

1. 4.3(a): do not ship multiple Bundle IDs of the same app (city-by-city clones, white-label duplicates). Use one app plus configuration or IAP.
2. 4.3(b): saturated categories (dating, flashlight, wallpaper, simple timers, fortune telling, and similar) need a **meaningfully different or improved** experience. Document that difference in review notes with screenshots of the unique flow.
3. Compare name, icon, and first-run UI against the developer’s other listings and against the category leaders. Near-copies fail even if the code was rewritten.
4. Low-effort joke apps can be rejected and, if repeated, can affect program membership.

### D3. Privacy nutrition labels (App Privacy)

Required for new apps and updates. Declare **the app and third-party partners** (analytics, ads, crash SDKs).

Apple’s definition of **collect**: transmitting data off device such that you or a partner can access it longer than needed to service the request in real time.

Steps:

1. Inventory SDKs from the lockfile / Podfile / Gradle. Open each vendor’s privacy nutrition guidance and privacy manifest.
2. For each data type (contact, identifiers, usage, location, diagnostics, …) record: collected? linked to identity? used for tracking? purposes?
3. Optional disclosure is narrow (all listed criteria must hold). Ongoing collection after a permission prompt **must** be declared.
4. Tracking = linking with third-party data for ads/measurement, or sharing with a data broker. If true, ATT prompt + `NSUserTrackingUsageDescription` + `SKAdNetwork` / privacy manifest as applicable.
5. Ship a `PrivacyInfo.xcprivacy` that matches the label. Required-reason APIs must list an approved reason.
6. Privacy policy URL must load over HTTPS and describe the same practices.
7. Labels can be updated in App Store Connect without a binary, but a binary that behaves differently from the label is a review risk. Re-audit when adding an SDK.

Pair with Play **Data safety** (`checklists/google-play-precheck.md`): closed/open/production tracks need the form; **internal-only** tracks are exempt. Pseudonymous IDs still count. SDK collection is the developer’s declaration.

---

## Module E — Login, review notes, screenshots, age rating (short)

**App Store**

- If any feature needs auth, provide a **non-expiring demo account** in App Review Information, plus SSO demo credentials when used.
- Notes field: max **4000 bytes**. Explain 4.2 native features, hardware needs, and how to reach paid or gated screens. Contact phone in `+<country>` form.
- Age rating: complete the current questionnaire. New descriptors **Shared Location** and **Dating and Relationships** (from 16 Nov 2026) must be finished for **all apps by 12 January 2027**. Dating and Relationships → minimum **18+**. Brazil: Shared Location A16, Dating A18 unless MJSP grants otherwise.

**Google Play**

- Phone screenshots: JPEG or **24-bit PNG, no alpha**; 2–8 images; each side 320–3840 px; max 8 MB.
- English Play Help (preview assets): for standard phone and tablet screenshots the long side must be **≤ 2.3×** the short side. Some localized pages still say **2×**. This pack’s HTML helper flags **> 2×** as conservative fail and **> 2.3×** as hard fail. 9:16 (1.78) always passes; 20:9 (2.22) is the 2.0–2.3 band.
- App icon is **32-bit PNG with alpha**, 512×512 — do not reuse a no-alpha screenshot export for the icon, or vice versa.
- If login is required, App access credentials in Console must work for the reviewer.

---

## Module F — EEA DSA Article 21 (independent review)

Use only after a Play **content or account restriction** and Google’s **internal appeal**:

1. Save the decision email, Policy status screenshot, and **Original Case ID**.
2. Read Google’s [EU DSA resolution options](https://support.google.com/european-union-digital-services-act-redress-options/answer/13535501) and [content identifiers](https://support.google.com/legal/answer/15151955).
3. Choose a certified out-of-court dispute settlement body from the European Commission list. ODS is for eligible DSA restrictions; it is **not** a substitute for fixing a non-compliant binary, and the body’s decision is **not binding** on Google.
4. EEA business-user **mediation** (for example the Play mediation scheme described in Play’s EEA access conditions) is a **separate** DMA/P2B path. Do not conflate it with DSA Art. 21.
5. Court action remains available; this skill only maps the official sequence.

---

## Report template

```markdown
# Precheck report
- App / package:
- Platforms:
- Account type:
- Date:

## Fail
- [ ] …

## Unknown (needs console or device)
- [ ] …

## Pass
- [ ] …

## Next actions
1. …
```

Keep language technical. Cite the file path or console screen for every Fail.
