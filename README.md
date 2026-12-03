# research-plan-skill

研究計画書（卒業研究や、数か月の短い研究のテーマ決め）を書く・直す・レビューするための手順と、実際につまずいた事例集です。

[Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) の形式（`SKILL.md`）で書いてあるので、Claude に読ませて使えます。中身はただの Markdown なので、人が読むだけでも使えます。スクリプトや外部のツールは使っていないので、OS や環境を選びません。

## 中身

```
research-plan/
├── SKILL.md                      進め方と約束（論理のつながり、決める順番、実現可能性の確認、指摘を受けたときの直し方）
├── references/
│   ├── pitfalls.md               つまずき事例集（なぜ・やること・失敗の例・確認の質問）
│   └── review-checklist.md       提出前のセルフレビュー
└── templates/
    └── plan-template.md          研究計画書のひな形
```

## 使い方

### Claude Code

`research-plan` フォルダを、次のどちらかにコピーします。

- 自分だけで使う：`~/.claude/skills/research-plan/`
- リポジトリで共有する：`<リポジトリ>/.claude/skills/research-plan/`

```bash
git clone https://github.com/code-yuto/research-plan-skill.git
mkdir -p ~/.claude/skills
cp -r research-plan-skill/research-plan ~/.claude/skills/
```

「研究計画書を見て」「新規性を考えたい」「評価方法を決めたい」などと頼むと、自動で読み込まれます。

### Claude.ai（Web・デスクトップアプリ）

`research-plan` フォルダを zip にして、設定のスキルの画面からアップロードします。

### Claude を使わない場合

`research-plan/SKILL.md` から読み始めてください。書く前に `references/pitfalls.md`、提出する前に `references/review-checklist.md` を使います。ひな形は `templates/plan-template.md` です。

## 注意

- 書式（研究テーマの字数、節の名前など）は、所属先に決まりがあればそちらを優先してください。このスキルの書式は一例です。
- 事例集の「失敗の例」は、実際の計画書づくりで起きたことです。分野（ネットワーク・機械学習など）が違っても、「なぜ」の部分はそのまま使えます。

## ライセンス

[MIT License](LICENSE)
