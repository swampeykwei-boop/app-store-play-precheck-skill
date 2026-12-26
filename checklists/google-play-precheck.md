# Google Play pre-submit technical checklist

Use this before uploading a production-candidate AAB or applying for production access. Mark each line Pass / Fail / N/A. Policy text lives on Play Console Help; if a limit disagrees with this draft, the live Help page wins.

Related: `closed-testing-12-14.md`, `../SKILL.md`, `../docs/index.html`.

Official references:

- Testing requirements: <https://support.google.com/googleplay/android-developer/answer/14151465>
- Preview assets: <https://support.google.com/googleplay/android-developer/answer/9866151>
- Data safety: <https://support.google.com/googleplay/android-developer/answer/10787469>
- Sensitive permissions: <https://support.google.com/googleplay/android-developer/answer/9214102>
- Play Protect: <https://developers.google.com/android/play-protect/warning-dev-guidance>
- Target API: <https://support.google.com/googleplay/android-developer/answer/11926878>
- DSA redress: <https://support.google.com/european-union-digital-services-act-redress-options/answer/13535501>

---

## 1. Binary and target API

- [ ] Upload an **AAB** for Play (APK only where Play still allows a specific form factor).
- [ ] `applicationId` stable; `versionCode` strictly greater than every prior upload.
- [ ] Release signing uses Play App Signing; upload key backed up offline.
- [ ] `targetSdkVersion` meets the current Play requirement. As of **31 Aug 2026**, new apps and updates must target **Android 16 (API 36)**; Wear OS and Android Automotive **API 35**; Android TV and Android XR **API 34**. Existing apps remaining visible on newer OS versions must meet the published floor (API 35 for phones as of that date). Check Console for any extension deadline.
- [ ] `minSdkVersion` matches the devices you claim to support.
- [ ] 64-bit native libraries present when 32-bit is shipped.
- [ ] No debug flags, test AdMob IDs, or staging hosts in the release build.
- [ ] ProGuard/R8 mapping uploaded if you obfuscate, so Play vitals can deobfuscate.

## 2. APK / AAB permissions

Work from the **merged** manifest.

- [ ] Every permission is used by a user-visible feature on first or second session.
- [ ] Runtime permissions are requested **in context**, after an in-app explanation, not on cold start as a batch.
- [ ] Dangerous permissions unused in the release flavor are removed, including those added by SDKs (`tools:node="remove"`).
- [ ] `<queries>` used for known packages instead of `QUERY_ALL_PACKAGES`.
- [ ] Photo/video: prefer the system picker or MediaStore; `READ_MEDIA_*` only when the picker cannot serve the core feature.
- [ ] `POST_NOTIFICATIONS` (API 33+) requested only when notifications are part of the product.
- [ ] Foreground service `android:foregroundServiceType` matches the actual work (location, mediaPlayback, dataSync, …).
- [ ] Exact alarms (`SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM`) only for alarm/calendar-class features.

### Sensitive permissions declaration

Play Console → **App content → Sensitive app permissions**. Complete the form **before** review when the artifact declares a restricted permission.

| Permission | Allowed core uses (summary) | Precheck |
| --- | --- | --- |
| SMS / Call Log | Default handler apps; narrowly listed exceptions | OTP must use SMS Retriever or User Consent, not `READ_SMS` |
| `ACCESS_BACKGROUND_LOCATION` | Core feature that fails without background location | Prominent disclosure + short demo video URL; one feature only |
| `QUERY_ALL_PACKAGES` | Core need to see all installed apps (search, AV, file manager, browser, and other listed cases) | Justify why `<queries>` is insufficient |
| `MANAGE_EXTERNAL_STORAGE` | File manager, backup/restore, AV, document manager that cannot use SAF/MediaStore | Show why scoped storage fails |
| Accessibility | Assistive or clearly declared accessibility use | `isAccessibilityTool` only if the app is an accessibility tool |
| Notification listener | User-enabled companion, focus, or alternate UI | No silent OTP/chat scraping |

- [ ] Store listing description **prominently** documents the core feature that needs the sensitive permission.
- [ ] Reviewer instructions in Console explain how to reach that feature.
- [ ] Privacy policy lists the same data uses.

## 3. Play Protect false-positive precheck

Play Protect warnings often show up on **sideload** installs and on devices that have never seen the package. Console approval does not automatically clear a Protect block.

- [ ] Release APK/AAB SHA-256 recorded; same bits scanned with a multi-engine scanner.
- [ ] No SMS, notification-listener, or accessibility permission unless the core feature needs it (these four classes are named in Protect’s sideload block: `RECEIVE_SMS`, `READ_SMS`, notification listener, accessibility).
- [ ] `isAccessibilityTool` is absent or accurately `true`.
- [ ] `targetSdk` is not more than two API levels below current devices (Protect “built for an older version of Android” warning).
- [ ] APK uses standard ZIP/APK headers; no unexpected nested executables.
- [ ] Native libs and third-party `.so` files come from known SDKs; unexpected packers removed.
- [ ] If testers sideload: give them the Play closed-testing opt-in link so the install source is Play, not a chat attachment.
- [ ] If Protect still blocks after the above: fix remaining causes, then use **File a Play Protect appeal** on the Protect developer guidance page. Include package name, SHA-256 of the exact file, and a factual permission justification. Removals **from Play** use the Console policy appeal, not the Protect form.

## 4. Data safety form

Required for every app on **closed, open, or production** tracks. Internal-testing-only apps are exempt. Apps that collect nothing still complete the form and attach a privacy policy.

- [ ] Privacy policy URL is public HTTPS, not a PDF behind login, and names the publisher.
- [ ] Inventory first-party code **and** every SDK (ads, analytics, crash, auth, payments, maps).
- [ ] For each data type: collected? shared? ephemeral? required vs optional? purposes (app functionality, analytics, ads, fraud, personalization, account management)?
- [ ] “Collect” includes off-device transmission. WebView content **you** control counts; the open web inside a browser view does not.
- [ ] Ephemeral processing still belongs on the form; it may be hidden on the store listing only if it meets Google’s ephemeral standard.
- [ ] Pseudonymous IDs (advertising ID, installation ID) are declared when collected.
- [ ] Encryption in transit declared only if true for the relevant data.
- [ ] Account deletion: if users can create an account, provide an in-app path **and** a web link to request deletion, matching the Data safety answers.
- [ ] Families / target audience answers match the listing and the actual content rating questionnaire.
- [ ] After adding or removing an SDK, update the form **before** the next release. Mismatch between binary behavior and the form is an enforcement risk.

## 5. Screenshots, icon, feature graphic

Phone / default listing (preview-asset requirements):

- [ ] **2–8** phone screenshots.
- [ ] Format: **JPEG or 24-bit PNG with no alpha**. A PNG that “looks opaque” but still has an alpha channel is rejected.
- [ ] Each side **320–3840 px**; file **≤ 8 MB**.
- [ ] Aspect: English Help currently requires that for standard phone and tablet screenshots the long side is **not more than 2.3×** the short side. Some localized Help pages still say **2×**. Safe production choice: **9:16** (1080×1920) or **16:9** (1920×1080). The HTML helper flags `long > short × 2` as a conservative fail and `long > short × 2.3` as a hard fail.
- [ ] No stretched UI, no device frames required, no ranking badges, no “Best / #1 / Sale”.
- [ ] Screenshots show the **current** binary, not a design mock that the reviewer cannot reach.

Store icon (different rule from screenshots):

- [ ] **32-bit PNG with alpha**, **512×512**, **≤ 1024 KB**, Play icon spec.
- [ ] Feature graphic: **1024×500**, JPEG or 24-bit PNG, no alpha.

Large screens (tablets / Chromebook): follow the 1080–7680 px guidance on the Help page; 16:9 landscape or 9:16 portrait is the recommended shape.

Recommendation surfaces (not blocking, but eligibility): apps generally need **four** screenshots at ≥1080 px in 16:9 or 9:16.

## 6. App content and review readiness

- [ ] App access: working reviewer credentials if login exists; 2FA disabled or a documented bypass for the review account.
- [ ] Ads declaration, content rating questionnaire, target audience, news/COVID/government/financial declarations completed as applicable.
- [ ] Ads and IAP products load in the review build; prices visible.
- [ ] Pre-launch report: no crash loops, no missing resources on the tested devices.
- [ ] Broken deep links and empty WebViews fixed.
- [ ] Store listing language matches the default in-app language you claim.

## 7. Common rejection / stall fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Production / pre-registration locked | 12×14 closed test not met | See `closed-testing-12-14.md`; keep ≥12 continuously opted in |
| “App not ready for production” | Count, engagement, or thin answers | Continue closed test; ship a feedback-driven update; reapply with specifics |
| Screenshot upload error | Alpha channel, ratio, or size | Flatten to 24-bit PNG or JPEG; recrop to 9:16 |
| Permission declaration rejected | Core functionality not shown | Remove the permission or add listing + video evidence |
| Data safety mismatch | SDK collects undeclared IDs | Re-audit lockfile; update form |
| Reviewer cannot log in | OTP to a private phone, expired password | Static demo user; document steps in App access |
| Play Protect blocks sideload | SMS / listener / accessibility | Remove or replace API; appeal only after the fix |
| Target API warning | `targetSdk` below floor | Raise target SDK and retest behavior changes |

Re-submit a policy fix with a **higher `versionCode`**. Answer the rejection with the exact policy name and the change, not a generic “please recheck.”

## 8. EU DSA Article 21 — independent review (official path)

This is a **legal redress** sequence for eligible EEA restrictions. It is not a way around incomplete testing or a missing privacy policy.

1. **Correct the app** if the finding is valid. A compliant update is usually faster than any dispute body.
2. **Internal appeal first.** Use the appeal link in Google’s enforcement email or the Play appeal form. Save the email, Policy status screen, and case / report identifiers.
3. Read Google’s **EU Digital Services Act resolution options** and **Content Identifiers Assistance**. Developers are treated as recipients of the service for eligible Play app decisions; include the identifiers Google lists (Play Apps, and review IDs when the dispute is about a review).
4. After the internal process, an eligible complainant may refer the matter to a **certified out-of-court dispute settlement (ODS) body**. The European Commission publishes the certified list. File with the body you choose, in line with that body’s procedure and your Member State.
5. Typical ODS properties under DSA Art. 21: the procedure is free or only a nominal fee for the recipient; Google engages where required by law; Google has stated it is **not bound** by ODS decisions. You keep the right to go to court.
6. **Do not confuse** DSA ODS with **EEA business-user mediation**. Play’s EEA access conditions describe a separate mediation scheme for certain policy disputes after internal appeal. Different forms, different legal bases.
7. Keep a folder: decision email, appeal text, appeal outcome, listing URL, package name, dates. ODS forms ask for these.

If the account is in good standing and the only issue is the 12×14 production-access questionnaire, DSA ODS is the wrong tool — continue closed testing and reapply.

## 9. Sign-off

- [ ] Closed-testing clock still valid on the planned apply date (personal accounts in scope).
- [ ] Merged-manifest permission table attached to the release ticket.
- [ ] Data safety + privacy policy reviewed by someone who did not write the SDKs list alone.
- [ ] Screenshot set exported from the release candidate and checked for alpha + ratio.
- [ ] Reviewer login tested on a clean device by someone other than the author.
