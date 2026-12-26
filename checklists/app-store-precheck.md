# App Store pre-submit technical checklist

Use this on the release candidate before **Add for Review**. Mark Pass / Fail / N/A. If Apple’s live Help disagrees with a number here, follow Apple.

Related: `../SKILL.md`, `../docs/index.html`.

Official references:

- Guidelines: <https://developer.apple.com/app-store/review/guidelines/>
- Keywords / version fields: <https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/>
- Product page keywords: <https://developer.apple.com/app-store/product-page/>
- Privacy details: <https://developer.apple.com/app-store/app-privacy-details/>
- Age rating: <https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions/>
- 2027 descriptors: <https://developer.apple.com/news/?id=yxkh08us>

---

## 1. Build and signing

- [ ] Archive with the Release configuration; bitcode rules as required by current Xcode.
- [ ] Bundle ID, version, and build number match App Store Connect; build number unique.
- [ ] Distribution certificate and provisioning profile valid; capabilities (Push, Associated Domains, App Groups, HealthKit, Sign in with Apple, …) match entitlements.
- [ ] `ITSAppUsesNonExemptEncryption` / export compliance answered accurately.
- [ ] No leftover staging API hosts, test IAP, or `DEBUG` menus.
- [ ] Launch on a clean device **and** the oldest supported iOS; no crash on first run without network if the app claims offline use.
- [ ] iPad / Mac Catalyst / visionOS slices, if enabled, actually run. A broken extra platform is a common reject.

## 2. Keywords — 100-byte UTF-8 recount

Do this **per localization**. The interactive counter is in `docs/index.html`.

Apple’s two published limits:

- Connect reference: keywords up to **100 bytes**; each keyword **greater than two characters**; searchable name and company name should **not** be repeated; other apps’ or companies’ names are not allowed.
- Product page / search docs: **100 characters**, comma-separated, **no spaces after commas**. Spaces inside a phrase are allowed (`Real Estate`). Avoid plurals, the words “app” / category names, duplicates, and `#` `@` unless they are the brand.

Recount procedure:

1. Paste the exact Connect string into a UTF-8 counter (`wc -c` on a UTF-8 file without newline, or `new TextEncoder().encode(s).length`).
2. **Fail if UTF-8 bytes > 100** (conservative vs the Connect reference; identical to character count for plain ASCII).
3. Also count Unicode code points. **Fail if characters > 100.**
4. Split on `,`. Trim. Drop empties. Deduplicate case-insensitively. Flag tokens of length ≤ 2.
5. Subtract words already present in **Name** (30 characters) and **Subtitle** (30 characters). Repeating them wastes the field.
6. Confirm no competitor product names, celebrity names, or unrelated trending tokens.
7. Save the final string back to Connect and copy it into the release ticket.

Worked sizes (UTF-8):

| Sample | Characters | UTF-8 bytes |
| --- | --- | --- |
| `notes,todo,offline` | 18 | 18 |
| `笔记,待办,离线` | 8 (including commas) | more than 8; CJK is 3 bytes each |
| 100 ASCII chars | 100 | 100 |
| 100 CJK chars | 100 | 300 — fails the **byte** budget this pack uses |

If you ship CJK and choose to follow the 100-**character** product-page rule, still record the byte count so a reviewer of this checklist can see both numbers. This pack’s HTML tool treats **> 100 UTF-8 bytes** as over budget.

Other metadata lengths (Connect):

- [ ] Promotional text ≤ 170 characters (does not affect search rank).
- [ ] Description ≤ 4000 characters, plain text.
- [ ] What’s New ≤ 4000 characters (required after the first version).
- [ ] Support URL loads and shows a real contact path.
- [ ] Review notes ≤ **4000 bytes**.

## 3. Guideline 4.2 Minimum Functionality — self-check

Apple: elevate the experience beyond a **repackaged website**. Not useful, unique, or “app-like” → may be rejected.

- [ ] Write a 5-line “why this is an app” note: native navigation, offline, device APIs, persistence, notifications, widgets, etc.
- [ ] First launch is not only a marketing site in `WKWebView`. If a web view is used, native chrome, account, and at least one device capability must be real.
- [ ] 4.2.2: not primarily ads, clippings, a link farm, or a brochure. Catalogs are the stated exception.
- [ ] 4.2.3: works without installing another app. Extra resource downloads on first launch disclose size and ask first.
- [ ] 4.2.6: not an unmodified commercial template dumped under your team ID.
- [ ] Every tab has production content. No “Coming soon,” empty states without explanation, or dead buttons.
- [ ] Screenshots match the binary the reviewer installs.
- [ ] If the app is a thin client, confirm it is not a prohibited cloud thin client under the remote-desktop rules (4.2.7) when that guideline applies.

Paste the 5-line note into Review Notes so 4.2 is answered before it is asked.

## 4. Guideline 4.3 Spam — self-check

- [ ] 4.3(a): one Bundle ID for one product. No per-city, per-team, or white-label clone submitted as a separate app. Variations belong in one binary (config or IAP).
- [ ] 4.3(b): if the category is saturated (dating, flashlight, wallpaper, simple timers, fortune telling, and similar), document the **meaningful difference** with screenshots of the unique flow.
- [ ] Name, icon, and UI are not a minor rename of another listing you or someone else already ships.
- [ ] No copycat icon, brand, or product name (4.1 / impersonation).
- [ ] Repeated low-effort submissions avoided; they can escalate beyond a single rejection.

## 5. Demo account and review notes

App Review Information is not shown to customers. It **is** required when login exists.

- [ ] Contact name, email, and phone. Phone in international form: `+` and country code.
- [ ] **Sign-in required:** username and password for a demo account that **does not expire**.
- [ ] If the app uses SSO (Sign in with Apple is fine; third-party SSO needs demo credentials too).
- [ ] Extra roles (admin vs user, paid vs free) listed in Notes with credentials.
- [ ] 2FA / SMS OTP: disable for the demo user or give a static code and the exact steps.
- [ ] Hardware, region locks, or sample QR codes described. Attach a demo video only if Connect asks or the flow is hard to find.
- [ ] Notes explain: how to reach IAP, how to delete the account, and the 4.2 native features.
- [ ] Notes stay within **4000 bytes** (UTF-8). Chinese notes consume bytes quickly — recount.
- [ ] Reviewer can finish the core loop in a few minutes on a US storefront device unless the app is region-specific (then say so).

## 6. Privacy nutrition labels

Required to submit new apps and updates. Covers **your code and third-party partners**.

Apple **collect** = data leaves the device and you or a partner can keep it longer than needed to serve the request in real time.

- [ ] List every SDK from the resolved dependency graph (SPM, CocoaPods, Carthage, vendored xcframeworks).
- [ ] For each data type on Apple’s taxonomy: collected? linked to the user? used for tracking? purposes?
- [ ] Optional-disclosure exceptions applied only when **all** listed criteria hold. Ongoing collection after a permission prompt is **not** optional.
- [ ] Tracking defined as linking with third-party data for advertising or measurement, or sharing with a data broker. If yes: ATT, usage string, and no fingerprinting fallback when the user denies ATT.
- [ ] `PrivacyInfo.xcprivacy` present for the app and required SDK signatures; required-reason APIs (UserDefaults, file timestamp, disk space, system boot time, active keyboards) list an approved reason.
- [ ] Purpose strings in `Info.plist` (`NSCameraUsageDescription`, location, tracking, Bluetooth, …) match real prompts and are localized.
- [ ] Privacy policy URL matches the label.
- [ ] Account deletion available in-app if account creation exists (Guideline 5.1.1(v)).
- [ ] Label updated when an SDK is added, even if you can edit the label without a new binary — ship the binary only after the label is true.

## 7. Age rating — 2027 self-check

- [ ] Questionnaire completed in App Store Connect → App Information. Unrated apps cannot publish on the App Store.
- [ ] Answers match in-app UGC, chat, ads, contests, medical info, violence, and unrestricted web access.
- [ ] In-app controls and capabilities (parental controls, age assurance) declared if present.
- [ ] **Shared Location** descriptor (sharing real-world location with another person or group): declare yes/no. Live, background, precise, or approximate sharing all count. Collecting location for your own feature is not the same as **sharing with people**.
- [ ] **Dating and Relationships**: declare yes/no. Includes dating between people **and** a virtual companion that engages the user in sexual or romantic content. **Yes → minimum 18+** (global).
- [ ] Deadline: these two descriptors arrived in Connect on **16 Nov 2026**. They are required on updates and rating edits, and **all apps must complete them by 12 January 2027**.
- [ ] Brazil: Shared Location → **A16**; Dating and Relationships → **A18**, unless you hold a verified lower rating from Brazil’s MJSP.
- [ ] Kids Category, if used, meets the extra 1.3 / 5.1.4 rules; age rating and audience must agree.
- [ ] After answers change, confirm the displayed rating on a device running the current OS rating system.

## 8. Screenshots and product page

- [ ] Required screenshot sizes for every device class you enable (iPhone 6.9"/6.5", iPad 13", etc. per current Apple specs).
- [ ] No alpha issues on marketing frames if a tool exported PNG-32 unnecessarily; follow Apple’s current screenshot spec for the slot.
- [ ] Status bar clean; no placeholder data that contradicts the description.
- [ ] App Preview videos, if any, meet length and capture rules; optional.
- [ ] Subtitle and description do not claim features the review build lacks.

## 9. Common rejection fixes

| Guideline / topic | Typical reviewer note | Fix |
| --- | --- | --- |
| 2.1 Completeness | Crash, placeholder, cannot log in | Crash-free RC; working demo user; hide unfinished IAP |
| 2.3 Metadata | Screenshots or keywords mislead | Align shots, name, keywords; drop competitor terms |
| 3.1.1 IAP | Digital goods on an external paywall | Use IAP for digital unlocks; restore purchases works |
| 4.2 | Web wrapper / little native value | Add durable native function or do not submit |
| 4.3 | Duplicate or saturated clone | Merge Bundle IDs or ship a distinct product |
| 5.1.1 | Privacy / permission string vague or missing | Accurate purpose strings; label + policy |
| 5.1.1(v) | No account deletion | In-app deletion that actually deletes |
| 5.1.2 | ATT / tracking mismatch | Prompt + label agree with network traffic |
| Age rating | New 2026–2027 questions unanswered | Finish Shared Location and Dating descriptors |

Reply in Resolution Center with the build number, the exact change, and steps to verify. Do not argue policy in the abstract.

## 10. Sign-off

- [ ] Keyword UTF-8 byte count and character count recorded per locale.
- [ ] 4.2 note and 4.3 uniqueness note pasted into Review Notes.
- [ ] Demo account login tested by a second person on cellular, not only office Wi-Fi.
- [ ] Privacy label, privacy manifest, and a shortCharles/Proxyman pass agree.
- [ ] Age rating questionnaire includes the 2027 descriptors.
