# AI駆動フロントエンド開発ルール

どのAIがいつ作ってもなるべく同じ書き方になるようにするためのルールです。
Next.jsかAstroでTypeScriptとTailwind CSSを使う案件が対象です（Next.js 16、Astro 7、Tailwind CSS v4で確認）。

## 使い方

1. `AGENTS.md`、`CLAUDE.md`、`docs/`を案件のフォルダにコピペする（`CLAUDE.md`はClaude Codeを使うときだけ）
2. デザインや文言の資料があれば同じフォルダに置く
3. 最初にAIへこう伝える

   > 資料があれば全部読んで、`AGENTS.md`の`<>`を埋めて。そのあと、このルールに沿って作る計画を出して

4. 計画を見て、フォルダの分け方など案件ごとに変わることを決めてから実装に進む

## 中身

```
├── AGENTS.md          # 全ツール共通の入口（基本方針・コマンド・docsへの案内）
├── CLAUDE.md          # 「@AGENTS.md」の1行だけ
└── docs/
    ├── typescript.md  # TypeScriptの規約
    ├── markup.md      # HTMLの規約
    ├── tailwind.md    # Tailwind CSSの規約
    ├── react.md       # Reactの規約
    ├── nextjs.md      # Next.jsの規約
    └── astro.md       # Astroの規約
```

使わないほうの規約（Next.jsの案件なら`astro.md`）は残したままで構いません。
