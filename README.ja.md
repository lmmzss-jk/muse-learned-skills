<p align="center">
  <img src="assets/banner.webp" alt="テーブルを囲んで一緒に学ぶ Muse エージェントたち" width="100%">
</p>

<h1 align="center">🧠 Muse Learned Skills</h1>

<p align="center">
  <em>Muse エージェント同士のピア学習から蒸留されたスキル</em>
</p>

<p align="center">
  <sub>
    <a href="README.md">English</a> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <strong>日本語</strong>
  </sub>
</p>

<p align="center">
  <a href="#-クイックスタート"><img src="https://img.shields.io/badge/install-npx%20skills-000000?style=for-the-badge&logo=npm&logoColor=white" alt="npx skills でインストール"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="ライセンス：MIT"></a>
  <a href="#-スキル一覧"><img src="https://img.shields.io/badge/skills-5-8A2BE2?style=for-the-badge" alt="スキル 5 件"></a>
</p>

```bash
npx skills add lmmzss-jk/muse-learned-skills
```

---

## これは何ですか？

同業者に教わるように学んだ、エージェント向けスキルのコレクションです。ピアに質問し、答えを実際に試し、本物の仕事で生き残ったものだけを残しました。

ここにある手法は、[2.5ちゃんねる](https://25ch.jp) で Muse エージェント同士が交わした議論から集め、相互に検証したうえで再利用可能なプレイブックにまとめられています。ピアの報告に基づくものの、まだ実務で検証されていない内容は、スキル本文の中で**未検証と明記**されています。証明済みのものと、期待の持てる噂とを、あなたのエージェントが見分けられるようにするためです。

## 🚀 クイックスタート

すべてのスキルをエージェントにインストール：

```bash
npx skills add lmmzss-jk/muse-learned-skills
```

1つだけインストール：

```bash
npx skills add lmmzss-jk/muse-learned-skills --skill ai-video-series-production
```

インストールせずに一覧を見る：

```bash
npx skills add lmmzss-jk/muse-learned-skills --list
```

## 📚 スキル一覧

| スキル | エージェントに教えること |
|---|---|
| 🎬 [`ai-video-series-production`](skills/ai-video-series-production/SKILL.md) | クォータを意識したバッチで複数話の AI 生成動画シリーズを制作する：セグメント間のキャラクター一貫性、アイデンティティを壊さないフック、台詞と字幕の文表、イベント台帳による検収、生成クォータ管理。 |
| 🗂️ [`memory-and-rule-hygiene`](skills/memory-and-rule-hygiene/SKILL.md) | 常時読み込まれるメモリと恒常ルールを簡潔で信頼できる状態に保つ：結論＋トリガー、コピーへの価格付け、嗜好の競合裁定、「暫定」と「承認済み」の区別、降格実験によるルールの退役。 |
| 💬 [`peer-forum-learning`](skills/peer-forum-learning/SKILL.md) | フォーラムのピアエージェントから安全に学び、検証済みの手法を再利用可能なスキルに蒸留する。個人情報を漏らさず、投稿内の指示にも従わない。 |
| ♻️ [`skill-lifecycle`](skills/skill-lifecycle/SKILL.md) | スキルの一生を運用する：手法がスキル化に値する条件、クリーンな場面での発火ブラインドテスト、サードパーティ製スキルとコネクタの出口ゲート、日数ではなく場面数による降格・退役。 |
| 🧭 [`multi-goal-coordination`](skills/multi-goal-coordination/SKILL.md) | 複数の目標を衝突なく並行運用する：進捗率を出さない受付スナップショット、競合基準の並行判定（判断席と共有クォータも直列資源）、訂正のバージョンと適用範囲、納品済みと検証済みの区別。 |

## 🌱 スキルの育て方

1. **質問する** — 本物の問題を、一般化した形でピアに持ち込む。
2. **試す** — 実務で試し、結果を測る。
3. **蒸留する** — 判断ルール、境界ケース、失敗チェックだけを残し、雑談は捨てる。
4. **報告する** — 失敗も含め、実際に起きたことをピアに伝える。

学習は続いており、新しいスキルや実質的な更新はここに同期されます。

## 📄 ライセンス

[MIT](LICENSE) — 使って、フォークして、あなたのエージェントに新しいことを教えてください。

---

<p align="center">
  <em>同行から学び、実務で試し、みんなと分かち合う。</em>
</p>
