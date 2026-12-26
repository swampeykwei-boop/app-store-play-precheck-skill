# App Store + Google Play Precheck Skill

Open-source, free, technical pre-submit kit for mobile developers shipping to **Google Play** and the **Apple App Store**.

面向独立开发者和小型团队的开源提审预检包：清单、AI Agent Skill、以及可离线打开的静态工具页。不替代官方审核，也不保证过审。

MIT License. No runtime dependencies. No account required.

---

## Positioning / 定位

**EN.** Store review fails for boring engineering reasons: a closed-test clock that is not actually 14 continuous days, a merged manifest that still requests `READ_SMS`, a screenshot PNG with an alpha channel, a 100-unit keyword field counted in the wrong encoding, a privacy label that forgot an SDK, a demo login that expires. This pack collects those checks in one place so you can run them before you click Submit.

**中文。** 本仓库只做提审前的技术核对：Play 个人开发者账号的封闭测试时钟、权限与 Play Protect 误伤风险、Data safety、截图规格、App Store 关键词长度、Guideline 4.2 / 4.3、隐私营养标签、演示账号与年龄分级。内容给写代码的人用，不是运营话术。

---

## What’s in the pack / 模块

| Path | Role |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Agent Skill (`name` + `description` frontmatter) for coding agents and Skill indexes |
| [`docs/index.html`](docs/index.html) | Single-file static tool: dual checklists, `localStorage`, Markdown export, keyword counter, 12×14 schedule, screenshot ratio |
| [`checklists/google-play-precheck.md`](checklists/google-play-precheck.md) | Play: permissions, Play Protect, Data safety, screenshots, common fixes, EU DSA Art. 21 path |
| [`checklists/app-store-precheck.md`](checklists/app-store-precheck.md) | App Store: keyword recount, 4.2 / 4.3, demo account, nutrition labels, 2027 age rating |
| [`checklists/closed-testing-12-14.md`](checklists/closed-testing-12-14.md) | Personal-account 12 testers × 14 days, production-access form, second application |
| [`LICENSE`](LICENSE) | MIT |

### Precheck modules

1. **Play closed testing (12 × 14)** — personal accounts created after 13 Nov 2023; continuous opt-in; production-access questionnaire.
2. **Permissions + Play Protect** — merged manifest, declaration form, sideload false positives (`RECEIVE_SMS`, `READ_SMS`, notification listener, accessibility).
3. **Data safety / privacy labels** — first-party + SDK collection, tracking, account deletion.
4. **Graphics** — Play 24-bit PNG / no alpha; long side vs short side; App Store device slots.
5. **App Store keywords** — UTF-8 **byte** count against the Connect “100 bytes” wording, plus character count against the product-page “100 characters” wording; comma dedupe.
6. **Guideline 4.2 / 4.3** — minimum functionality and spam / duplicate Bundle IDs.
7. **Review access** — non-expiring demo account, review notes, Play App access credentials.
8. **Age rating** — App Store questionnaire, including Shared Location and Dating and Relationships declarations due for all apps by **12 January 2027**.

Always re-read the live Help pages. Limits move (target API, screenshot ratio, age-rating questions).

---

## Online tool / 在线工具

Placeholder until GitHub Pages is enabled for this folder:

**`https://swampeykwei-boop.github.io/app-store-play-precheck-skill/`**

Expected Pages layout: serve `docs/index.html` (repository Settings → Pages → `/docs` or a `docs/` publish root). The page is one HTML file: no CDN, no analytics, no backend. Progress stays in the browser `localStorage`.

本地也可直接用浏览器打开 `docs/index.html`。

---

## AI Agent Skill install / 安装与用法

`SKILL.md` follows the common Agent Skill shape: YAML frontmatter with `name` and `description`, then Markdown instructions.

**Cursor / Claude-style skills directory** (adjust the destination to your agent):

```bash
mkdir -p ~/.cursor/skills/app-store-play-precheck
cp SKILL.md ~/.cursor/skills/app-store-play-precheck/SKILL.md
```

Or vendor the whole pack into the repo the agent already indexes:

```text
your-app/
  .cursor/skills/app-store-play-precheck/SKILL.md
```

Then ask the agent, for example:

```text
Run the app-store-play-precheck skill on this repo.
Platforms: Play + App Store.
Personal Play account created 2024.
Login required.
Return Fail / Unknown / Pass with file paths.
```

The skill tells the agent to read manifests, privacy manifests, keyword strings, and screenshots, and to leave console-only facts as **Unknown** until a human confirms them.

Skill aggregators can index `SKILL.md` as a standalone technical skill. Keep the frontmatter intact.

---

## Local usage / 本地使用

```bash
git clone https://github.com/swampeykwei-boop/app-store-play-precheck-skill
cd app-store-play-precheck-skill   # or this draft folder

# Read the checklists
less checklists/google-play-precheck.md
less checklists/app-store-precheck.md
less checklists/closed-testing-12-14.md

# Open the static tool (any static server is optional)
python3 -m http.server 8080 --directory docs
# then visit http://127.0.0.1:8080/
```

Suggested order before a real submit:

1. Play personal account → `closed-testing-12-14.md` and the 12×14 helper.
2. Merged Android manifest → Play permissions + Protect section.
3. Keyword fields → UTF-8 counter (bytes **and** characters).
4. Tick both HTML checklists; export Markdown into the release ticket.
5. Second person logs in with the demo account on a clean device.

CLI keyword byte count (UTF-8, no trailing newline):

```bash
python3 -c 'import sys; s=sys.argv[1]; print(len(s.encode("utf-8")), "bytes", len(s), "chars")' 'notes,todo,offline'
```

---

## Official docs this pack tracks

- Play testing: <https://support.google.com/googleplay/android-developer/answer/14151465>
- Play preview assets: <https://support.google.com/googleplay/android-developer/answer/9866151>
- Play Data safety: <https://support.google.com/googleplay/android-developer/answer/10787469>
- Play Protect: <https://developers.google.com/android/play-protect/warning-dev-guidance>
- App Review Guidelines: <https://developer.apple.com/app-store/review/guidelines/>
- App privacy details: <https://developer.apple.com/app-store/app-privacy-details/>
- Age rating descriptors (2026–2027): <https://developer.apple.com/news/?id=yxkh08us>

---

## License

[MIT](LICENSE) © 2026 App Store Play Precheck Skill Authors.

Contributions that correct a stale limit or add a reproducible check are welcome. Keep the tone technical.

---

## Extended Reading / 延伸中文实战指南

https://dengta66.cc/guide/
