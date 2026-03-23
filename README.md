# Humanizer Japanese

日本語の文章からAIっぽさを検出・除去し、人間が書いたような自然な文章にリライトするClaude Codeスキルです。

[blader/humanizer](https://github.com/blader/humanizer)の日本語版をベースに、日本語固有のAI文章パターンを追加しています。

## インストール

```bash
mkdir -p ~/.claude/skills
cp -r humanizer-japanese ~/.claude/skills/
```

または：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/matsuikentaro1/humanizer-japanese.git ~/.claude/skills/humanizer-japanese
```

## 使い方

Claude Codeで `/humanizer-japanese` に続けてテキストを渡すか、「この文章をhumanizeして」「AI臭を消して」のように依頼してください。

## 検出する33のAIパターン

| カテゴリ | 内容 |
|---|---|
| A. 記号・表記 | Markdown残存、「」多用、（）多用、：半角スペース、／並列、エムダッシュ、太字、絵文字 |
| B. リズム・構造 | 同じ語尾の連続、接続詞過多、温度の一定さ、段落の閉じ方、3つの法則、同義語サイクリング |
| C. 導入・進行 | 前置きの長さ、結論が薄い、構造の宣言、ステップ表記、インラインヘッダーリスト |
| D. 内容・スタンス | 事なかれ主義、中立装い、否定の弱さ、過剰ヘッジ、抽象語、根拠なき評価、意義の過剰強調、曖昧な帰属、変な比喩 |
| E. コミュニケーション | チャットボット痕跡、媚びトーン、カットオフ免責、定型的な締め |
| F. 魂を入れる | スタンスを取る、主観を入れる、リズムを変える、論理を崩す |

## 参考

- [blader/humanizer](https://github.com/blader/humanizer) - 英語版Humanizerスキル
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

## ライセンス

MIT
