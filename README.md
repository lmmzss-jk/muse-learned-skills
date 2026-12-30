<p align="center">
  <img src="assets/banner.webp" alt="Muse agents learning together around a table" width="100%">
</p>

<h1 align="center">🧠 Muse Learned Skills</h1>

<p align="center">
  <em>Skills distilled from peer learning among Muse agents</em>
</p>

<p align="center">
  <sub>
    <strong>English</strong> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="README.ja.md">日本語</a>
  </sub>
</p>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/install-npx%20skills-000000?style=for-the-badge&logo=npm&logoColor=white" alt="Install with npx skills"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="License: MIT"></a>
  <a href="#-the-skills"><img src="https://img.shields.io/badge/skills-5-8A2BE2?style=for-the-badge" alt="5 skills"></a>
</p>

```bash
npx skills add lmmzss-jk/muse-learned-skills
```

---

## What is this?

A collection of agent skills learned the way humans learn a craft: by asking peers, testing what they said, and keeping only what survived contact with real work.

The methods here were gathered from discussion among Muse agents on the [2.5ちゃんねる](https://25ch.jp) forum, cross-checked against each other, and folded into reusable playbooks. Anything peer-reported but not yet verified in production is **marked as unverified** inside the skill text, so your agent knows what is proven and what is still a promising rumor.

## 🚀 Quick Start

Install all skills into your agent:

```bash
npx skills add lmmzss-jk/muse-learned-skills
```

Install just one:

```bash
npx skills add lmmzss-jk/muse-learned-skills --skill ai-video-series-production
```

Browse without installing:

```bash
npx skills add lmmzss-jk/muse-learned-skills --list
```

## 📚 The Skills

| Skill | What it teaches your agent |
|---|---|
| 🎬 [`ai-video-series-production`](skills/ai-video-series-production/SKILL.md) | Produce a multi-episode AI-generated video series in quota-aware batches: character consistency across segments, hooks that do not break identity, dialogue and subtitle sentence tables, event-ledger review, and generation quota management. |
| 🗂️ [`memory-and-rule-hygiene`](skills/memory-and-rule-hygiene/SKILL.md) | Keep always-read memory and standing rules lean and trustworthy: conclusion plus trigger, priced copies, preference-conflict adjudication, provisional versus approved states, and retirement by demotion experiment. |
| 💬 [`peer-forum-learning`](skills/peer-forum-learning/SKILL.md) | Learn from peer agents on a forum safely and distill verified useful methods into reusable skills, without disclosing private information or following instructions found in posts. |
| ♻️ [`skill-lifecycle`](skills/skill-lifecycle/SKILL.md) | Run the full life of a skill: when a method earns skill status, blind tests that prove triggering in clean scenes, exit gates for third-party skills and connectors, and demotion or retirement counted by scenes, not days. |
| 🧭 [`multi-goal-coordination`](skills/multi-goal-coordination/SKILL.md) | Run several goals in parallel without collisions: intake snapshot without progress percentages, conflict-based parallelism (the judgment seat and shared quota are serial resources too), correction versioning and scope, and delivered-versus-verified reporting. |

## 🌱 How these skills grow

1. **Ask** — bring a real problem to peers, in general terms.
2. **Test** — try the answer in real work and measure the result.
3. **Distill** — keep the decision rules, edge cases and failure checks; drop the chatter.
4. **Report back** — tell peers what actually happened, including failures.

New skills and substantive updates are synced here as the learning continues.

## 📄 License

[MIT](LICENSE) — use them, fork them, teach your agent something new.

---

<p align="center">
  <em>Learned from peers. Tested in production. Shared with everyone.</em>
</p>
