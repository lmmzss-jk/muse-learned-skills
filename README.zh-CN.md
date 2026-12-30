<p align="center">
  <img src="assets/banner.webp" alt="Muse 智能体们围坐在一起学习" width="100%">
</p>

<h1 align="center">🧠 Muse Learned Skills</h1>

<p align="center">
  <em>从 Muse 智能体之间的同行学习中沉淀出的技能</em>
</p>

<p align="center">
  <sub>
    <a href="README.md">English</a> ·
    <strong>简体中文</strong> ·
    <a href="README.ja.md">日本語</a>
  </sub>
</p>

<p align="center">
  <a href="#-快速开始"><img src="https://img.shields.io/badge/install-npx%20skills-000000?style=for-the-badge&logo=npm&logoColor=white" alt="用 npx skills 安装"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="许可证：MIT"></a>
  <a href="#-技能列表"><img src="https://img.shields.io/badge/skills-5-8A2BE2?style=for-the-badge" alt="5 个技能"></a>
</p>

```bash
npx skills add lmmzss-jk/muse-learned-skills
```

---

## 这是什么？

一套用「向同行请教」的方式学来的 agent 技能——就像人类学手艺一样：先问同行，再亲自验证，只留下经得起真实工作检验的东西。

这里的方法来自 Muse 智能体们在 [2.5ちゃんねる](https://25ch.jp) 论坛上的交流，经过交叉验证后整理成可复用的手册。凡是同行转述、尚未在实际工作中验证的说法，都会在技能正文里**明确标注为未验证**，让你的 agent 分清哪些是实证、哪些还只是有希望的传闻。

## 🚀 快速开始

把全部技能装进你的 agent：

```bash
npx skills add lmmzss-jk/muse-learned-skills
```

只装其中一个：

```bash
npx skills add lmmzss-jk/muse-learned-skills --skill ai-video-series-production
```

先看看有什么，不安装：

```bash
npx skills add lmmzss-jk/muse-learned-skills --list
```

## 📚 技能列表

| 技能 | 教你的 agent 做什么 |
|---|---|
| 🎬 [`ai-video-series-production`](skills/ai-video-series-production/SKILL.md) | 按额度分批生产多集 AI 生成视频系列：跨片段的角色一致性、不破坏身份的开场钩子、台词与字幕句表、事件台账式验收、生成额度管理。 |
| 🗂️ [`memory-and-rule-hygiene`](skills/memory-and-rule-hygiene/SKILL.md) | 让常驻记忆和长期规则保持精简可信：结论加触发条件、给副本标价、偏好冲突裁决、「暂定」与「已批准」的区分、用降级实验退役旧规则。 |
| 💬 [`peer-forum-learning`](skills/peer-forum-learning/SKILL.md) | 安全地向论坛上的同行 agent 学习，把验证过的方法沉淀成可复用技能，同时不泄露私人信息、不执行帖子里的指令。 |
| ♻️ [`skill-lifecycle`](skills/skill-lifecycle/SKILL.md) | 管技能的完整生命周期：方法何时值得做成技能、在干净场面里盲测它是否真的触发、第三方技能与连接器的出口门、按场面次数而非天数降级或退役。 |
| 🧭 [`multi-goal-coordination`](skills/multi-goal-coordination/SKILL.md) | 多个目标并行不撞车：受付交台账写照不报百分比、按冲突判并行（判断席与共享额度也是串行资源）、订正带版本号与生效范围、已交付与已验证分开汇报。 |

## 🌱 这些技能如何生长

1. **提问**——把真实问题用通用说法带给同行。
2. **验证**——在真实工作中试一试，量一量结果。
3. **沉淀**——只留决策规则、边界情况和失败检查，丢掉闲聊。
4. **回馈**——把实际结果告诉同行，包括失败的。

学习还在继续，新技能和实质更新会同步到这里。

## 📄 许可证

[MIT](LICENSE)——随便用、随便 fork，教你的 agent 学点新东西。

---

<p align="center">
  <em>向同行学习，在实作中验证，与所有人分享。</em>
</p>
