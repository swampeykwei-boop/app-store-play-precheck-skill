# Closed testing 12 × 14 — engineering practice

For **personal** Play Console accounts created **after 13 November 2023**. Organization accounts and older personal accounts are not under this specific production-access gate. Confirm on Play Console Help: [App testing requirements for new personal developer accounts](https://support.google.com/googleplay/android-developer/answer/14151465).

This note is engineering practice around the official rule. It is not a substitute for completing App content, policy, or Data safety.

Interactive date helper: `../docs/index.html`.

---

## 1. The rule, restated for clocks

At the instant you click **Apply for production**:

1. A **closed** test is running for this app.
2. **At least 12 testers** are currently opted in.
3. Those 12 have been opted in **continuously for the preceding 14 days**.

Consequences:

- Internal testing does not count toward the 12.
- A tester who only received an email but never opened the opt-in link does not count.
- A tester who opted in, left on day 10, and returned does **not** count until they complete a new continuous 14 days.
- The 12 must still be opted in **on apply day**, not merely “sometime during the last month.”
- Dropping to 11 opted-in testers on day 13 resets your safe apply date.

Engineering buffer: recruit **18–25** people so illness, device changes, and opt-outs do not break the floor. Track **opt-in**, not “said they would help.”

## 2. Track setup

1. Finish **Dashboard → app setup** (privacy policy, app access, ads, content rating, target audience, Data safety, store listing draft). Closed testing stays blocked until setup is complete.
2. Optional but useful: **Internal testing** with the team to catch install failures, then promote the same artifact.
3. Create a **closed** track. Prefer one track with a Google Group or email list you control.
4. Upload a release-candidate AAB (`versionCode` monotonic). Testers should exercise the same permissions and login the reviewer will see.
5. Publish the closed release. Copy the **opt-in URL**. Send testers both the opt-in URL and the Play install URL. Installing without opt-in does not count.
6. Confirm each tester uses a Google account that can see the test (correct account in the Play Store app).

Do not start the 14-day clock on a broken build. A crash-on-launch test produces empty engagement and weak questionnaire answers.

## 3. Fourteen-day operating loop

Treat the window as a short QA sprint, not a waiting room.

| Day | Engineering action |
| --- | --- |
| 0 | Freeze RC or ship RC+1. Send task list: install, sign in, complete core loop, try one edge case, send one piece of feedback. Record opt-in timestamps. |
| 1–2 | Chase missing opt-ins. Replace people who cannot install (wrong account, unsupported ABI, country). |
| 3–7 | Daily: crash/ANR in Play vitals and pre-launch report. Reply to testing feedback. Log issues with tester alias + device. |
| 8 | Ship a closed-track update that names the bugs fixed. Ask testers to install the update. |
| 9–12 | Second feedback pass. Confirm ≥12 still opted in. Screenshot the tester list. |
| 13 | Recount continuous days per tester. If anyone opted out, they no longer sit in the 12. |
| 14+ | Apply only when Console shows the requirement met **and** your table agrees. Add one spare day if time zones make “14 days” ambiguous. |

Feedback channels Google documents: email, site, or a group; plus **Monitor and improve → Ratings and reviews → Testing feedback**. Keep a private log even if testers also use Play’s private feedback.

Tasks should look like production use, not “open the icon once.” Example for a notes app: create a note offline, enable sync, search, export, delete account.

## 4. Evidence pack (keep this before you apply)

- Spreadsheet: tester email, invited, opted-in date, still in, devices, last feedback date.
- Screenshots of the closed-track tester count on apply morning.
- Feedback log (raw notes are fine).
- List of builds during the window (`versionCode`, date, what changed).
- Pre-launch report summary.
- Working reviewer credentials.

You will need this pack to answer the form honestly and to survive a “continue testing” result.

## 5. Production-access form — three Q&A groups

Path: Play Console **Dashboard → Apply for production**. Three sections. Click **Next** / **Apply**; leaving the page discards unsaved answers.

Answers are not shown on the store listing. They are read as evidence of a real test and a real product.

### Part 1 — About your closed test

Official prompts (paraphrased from Help):

1. How easy was it to recruit testers?
2. Tester engagement: did testers use **all available features**? Did usage match **expected production behavior**? Describe differences.
3. Summarize feedback and **how it was collected**.

Fill guidance:

- Recruiting: pick the option that is true. If it was hard, say so and describe the channels (colleagues, target-user community, existing waitlist). Do not claim a public campaign you did not run.
- Engagement: name **features**, not “they used the app.” Example: “12 testers completed onboarding, created ≥3 records, used search, and 9 tried export. Two testers never opened Settings; we pinged them on day 6.”
- Differences from production: device mix, locale, “testers were more tolerant of debug copy,” etc. If usage matched, say which metrics you compared (sessions, feature flags).
- Feedback summary: 3–6 concrete items (“crash on rotate in editor on Android 14”, “OTP field ignored paste”). State the channel (Play testing feedback + email) and counts if you have them.
- Avoid empty praise (“testers loved it”) with no defect list. A test that found nothing looks unused.

### Part 2 — About your app / game

1. Target audience — be specific (role, context, region, skill). “Everyone” is weak.
2. Value proposition — for apps, the user job and why this client; for games, what is unique. Align with the store listing.
3. Estimated installs in year one — pick the range you can defend. Inflated ranges do not help.

These answers do not change ranking. They do show whether you know what you shipped.

### Part 3 — About your production readiness

1. What **changed** because of the closed test?
2. How did you decide the app is ready for production?

Fill guidance:

- List shipped fixes with `versionCode` and dates. “No changes needed” after 14 days is rarely credible unless the log shows only minor copy nits **and** you still improved something.
- Readiness criteria: crash-free sessions, remaining P2 bugs, content rating done, Data safety done, reviewer login works, support mailbox monitored.
- Mention what you will keep watching after production (vitals, reviews).

Then submit. Google emails the **account owner**. Review is usually **≤ 7 days**.

## 6. If production access is denied — second-application self-check

Google’s Help text: you **may need to continue the closed test**. Named reasons include **fewer than 12 opted-in testers** and **insufficient tester engagement**. Help does **not** describe a separate appeal form for this questionnaire. The engineering path is: keep the track, fix the gap, apply again.

Do **not**:

- Delete the closed track or remove testers who are still opted in.
- Create a second personal Console account to skip 12×14.
- Re-upload the same app under a new package name to “start clean.”
- Treat a testing-quality denial as a DSA Article 21 case. ODS is for eligible **content/account restrictions**, not a substitute for finishing the test.

Self-check before the second application:

- [ ] Rejection email read line by line; quoted in the ticket.
- [ ] Current opted-in count ≥ 12, each with 14 continuous days **as of the new apply date**.
- [ ] Inactive testers replaced; new people completed their own 14 days.
- [ ] At least one closed-track update shipped **after** the first application, tied to logged feedback.
- [ ] Crashes from the pre-launch report and vitals fixed.
- [ ] App content section complete (credentials, Data safety, rating, privacy policy).
- [ ] Part 1 answers now include numbers, feature names, and feedback examples.
- [ ] Part 3 answers start with “Since the previous application we …”.
- [ ] Tester-list screenshot taken the morning of reapply.
- [ ] No policy violation left in the binary (broken login, deceptive listing, undeclared sensitive permission). A policy reject is a different queue from “keep testing.”

Suggested second window: another **14 continuous days** after the fixes, so the new answers describe a complete cycle, not a panicked weekend.

If the second application fails, repeat the same loop. Change the **facts** (count, engagement, quality), not only the prose.

## 7. After approval

- Production and **open** testing unlock.
- Keep a closed track for the next risky release.
- Personal-account 12×14 is per the Help article’s scope; still read Console banners — Google can require more testing on a later review.
- Continue Data safety and permission declarations on every production update.
