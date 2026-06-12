# tokkun-flowchart — フローチャート・アルゴリズム学習教材

## プロジェクト概要

フローチャートとアルゴリズムを題材にした初学者向けプログラミング前夜の学習教材。
C# や SQL を学ぶ前のステップとして、「アルゴリズムを図で考える力」を養うことを目的とする。

「基礎説明を読む → draw.io でフローチャートを描く → サンプル入力で手でたどって検証 → 解答例と見比べる」
というサイクルで、論理的思考を手を動かしながら身につける。

### 学習の流れ

```
1. docs/ の README（基礎説明 + 問題文）を読む
2. exercises/ の .drawio ファイルを VSCode で開き、フローチャートを描く
3. 問題文の「動作確認用サンプル」でフローチャートを手でたどり、期待通りの出力になるか確認する
4. answers/ の解答例 .drawio と目視で比較する
```

---

## ディレクトリ構成

```
tokkun-flowchart/
├── .devcontainer/
│   └── devcontainer.json       # VSCode devcontainer 設定（draw.io 拡張入り）
├── docs/
│   ├── chapter00.md            # はじめに（説明のみ・演習なし）
│   ├── chapter01.md            # 基礎説明 + 問題文（章ごと）
│   └── ...
├── exercises/
│   ├── chapter01/
│   │   ├── ex01.drawio         # 学習者がフローチャートを描くファイル
│   │   └── ...
│   └── ...
├── answers/
│   ├── chapter01/
│   │   ├── ex01.drawio         # 解答例フローチャート（変更しない）
│   │   └── ...
│   └── ...
├── templates/
│   └── base.drawio             # コピー用白紙テンプレート
├── CLAUDE.md
└── README.md
```

---

## 章の構成

| 章 | タイトル | 主なトピック | 問題数 |
|----|----------|--------------|--------|
| 00 | はじめに | フローチャートとは・記号の種類・読み方 | 0（説明のみ） |
| 01 | 順次処理 | 入力→処理→出力・四則演算 | 3 |
| 02 | 分岐 | if/else・複数条件・ネスト | 4 |
| 03 | 繰り返し | カウンタループ・条件ループ | 4 |
| 04 | 集計処理 | 合計・平均・最大値・最小値 | 4 |
| 05 | 探索 | 線形探索・見つからない場合の処理 | 3 |
| 06 | 整列 | バブルソート・選択ソート・考察問題 | 3 |
| 07 | 総合演習 | 分岐＋繰り返し＋集計の複合問題 | 3 |

---

## exercises ファイルのルール

| 章 | ファイルの状態 | 理由 |
|----|--------------|------|
| ch01〜03 | テンプレート（開始・終了の端子記号入り） | 記号の使い方に慣れるまでは足場を提供する |
| ch04〜07 | 白紙（`base.drawio` と同一） | 記号の選択から自分で考えさせる |

**ch06/ex03 は考察問題**のため、exercises に .drawio ファイルは存在しない（docs の問題文に記述欄あり）。

新しい exercises ファイルを作るときは `templates/base.drawio` をコピーして使う。

---

## docs/chapterXX.md の構成テンプレート

各章の Markdown ファイルは以下の構造で書く。

```markdown
# X章 タイトル

## 基礎知識
（概念説明・記号の使い方・図解）

---

## 問題 X-1: タイトル

### 問題文
（入力・出力・処理の仕様を明記する）

### ヒント（ch01〜02 のみ記載）
（記号の選び方など）

### 動作確認用サンプル
| 入力 | 期待する出力 |
|------|------------|
| 5    | 25         |

### チェックリスト（ch01〜03 のみ）
- [ ] 開始・終了記号があるか
- [ ] 分岐の Yes/No が明記されているか
- [ ] ループの終了条件があるか

### 使用ファイル
- 作業: `exercises/chapterXX/exYY.drawio`
- 解答例: `answers/chapterXX/exYY.drawio`
```

---

## draw.io 記号スタイルの規則

フローチャートの記号は以下のスタイルで統一する。

| 記号 | 用途 | draw.io スタイル |
|------|------|-----------------|
| 端子（開始・終了） | フローの始まりと終わり | `rounded=1;whiteSpace=wrap;html=1;arcSize=50;` |
| 処理 | 演算・代入などの処理 | `rounded=0;whiteSpace=wrap;html=1;` |
| 判断 | 条件分岐（Yes/No） | `rhombus;whiteSpace=wrap;html=1;` |
| 入出力 | データの入力・出力 | `shape=parallelogram;perimeter=parallelogramPerimeter;whiteSpace=wrap;html=1;fixedSize=1;size=10;` |
| 矢印 | フローの方向 | `edgeStyle=orthogonalEdgeStyle;html=1;` |

---

## 問題追加の手順

新しい問題・章を追加するときの手順：

1. `docs/chapterXX.md` に基礎説明と問題文を書く（上記テンプレートに従う）
2. `exercises/chapterXX/exYY.drawio` を作成する
   - ch01〜03：開始・終了の端子記号入りテンプレートを用意する
   - ch04〜07：`templates/base.drawio` をコピーして白紙ファイルを用意する
3. `answers/chapterXX/exYY.drawio` に解答フローチャートを作成する

---

## devcontainer（.devcontainer/）

### 含める環境

- VSCode 拡張機能
  - `hediet.vscode-drawio`（draw.io ファイルを VSCode 上で直接編集できる）

ランタイムは不要。draw.io 拡張のみで学習が完結する。

---

## ブランチ構成

| ブランチ | 用途 |
|---|---|
| `main` | exercises のみ（テンプレートまたは白紙）。answers/ は含まない |
| `answer` | main の内容 ＋ answers/ の解答例フローチャート |

### main の変更を answer に反映する手順

```bash
git checkout answer
git merge main --no-edit
git push origin answer
git checkout main
```

---

## Git コミット方針

- コミットは **変更理由（目的）ごとに分割**すること
- コミットメッセージには必ず以下のプレフィックスをつけること

| プレフィックス | 用途 |
|---|---|
| `feat:` | 新機能・新しい問題・新しい章の追加 |
| `fix:` | 誤り・バグの修正 |
| `docs:` | ドキュメント（説明文・問題文）のみの変更 |
| `style:` | draw.io ファイルの見た目の調整（論理に影響しない） |
| `refactor:` | 構造の整理（問題数変更・章の並び替えなど） |
| `chore:` | devcontainer・設定ファイルの変更 |
