---
name: tokkun-flowchart-svg
description: |
  tokkun-flowchart 学習教材の docs/chapterXX.md に SVG フローチャート図を追加するスキル。
  ASCII アートのフローチャートを draw.io スタイルの SVG に置き換え、初学者向けに視覚的にわかりやすい図解を生成する。
  「chapter01 に SVG を追加して」「docs の図を SVG にして」「chapterXX を見やすくして」
  「ASCII アートを画像に」「SVG フローチャートを作成」などの依頼で必ず使用する。
  tokkun-flowchart プロジェクト（/home/ubuntu/projects/claude/tokkun-flowchart）での作業時に積極的に適用する。
---

# tokkun-flowchart SVG 生成スキル

## 作業の流れ

1. 対象 `docs/chapterXX.md` を読み込み、SVG 化が必要な箇所を特定する
2. `docs/images/` に SVG ファイルを作成する
3. markdown を更新し、ASCII アートの code block を `![](images/...)` に置き換える
4. git コミットは指示があるまでしない

---

## SVG ファイルの命名規則

```
docs/images/chXX-<種類>.svg
```

| 種類 | ファイル名の例 |
|------|--------------|
| その章の説明用導入例 | `ch01-intro.svg` |
| 問題 N の例（解説図） | `ch01-ex01.svg`, `ch02-ex03.svg` |
| 記号一覧（ch00 のみ） | `ch00-symbols.svg` |

章番号は 2 桁ゼロ埋め（ch01, ch02 … ch07）。

---

## draw.io スタイルの視覚規則

### 記号の色とスタイル

| 記号 | 形 | fill | stroke |
|------|-----|------|--------|
| 端子（開始） | 角丸長方形 `rx="22"` | `#d5e8d4` | `#82b366` |
| 端子（終了） | 角丸長方形 `rx="22"` | `#f8cecc` | `#b85450` |
| 処理 | 長方形 | `#dae8fc` | `#6c8ebf` |
| 判断 | ひし形 | `#fff2cc` | `#d6b656` |
| 入出力 | 平行四辺形（右傾き 10px） | `#f5f5f5` | `#666` |

- 形の `stroke-width`: `1.5`
- フォント: `font-family="Arial, sans-serif"` / `font-size="12"` / `fill="#333"`
- 端子のテキストは `font-size="13"`

### 矢印マーカー（すべての SVG の `<defs>` に必須）

```xml
<defs>
  <marker id="arr" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
    <polygon points="0 0, 8 3, 0 6" fill="#333"/>
  </marker>
</defs>
```

矢印線: `stroke="#333" stroke-width="1.5" marker-end="url(#arr)"`

### テキスト配置（必ずセンタリング）

```xml
<text x="..." y="<shape_center_y>" text-anchor="middle" dominant-baseline="middle"
      font-family="Arial, sans-serif" font-size="12" fill="#333">テキスト</text>
```

---

## レイアウト共通ルール

- ノード高さ: **44px** 固定
- ノード間の矢印スペース: **前ノードの bottom + 36px = 次ノードの top**
- 端子（terminal）の横幅: `140px`（短いラベル）〜`160px`（やや長いラベル）
- 処理ノードの横幅: テキスト長に応じて `160〜200px`
- IO（平行四辺形）の BBox 横幅: `120〜160px`（スラント 10px を含む）

### 平行四辺形の座標の求め方

BBox の `left, right, top, bottom` が決まったとき:
```
TL = (left + 10, top)
TR = (right,     top)
BR = (right - 10, bottom)
BL = (left,      bottom)
```
テキスト中心 x = (left + right) / 2

---

## パターン別テンプレート

### パターン A: 順次処理（幅 280px）

中心 x = 140。ノードを上から並べるだけ。

```xml
<svg width="280" height="<H>" viewBox="0 0 280 <H>" xmlns="http://www.w3.org/2000/svg">
  <!-- defs は省略 -->

  <!-- 開始: y=20〜64 -->
  <rect x="70" y="20" width="140" height="44" rx="22" fill="#d5e8d4" stroke="#82b366" stroke-width="1.5"/>
  <text x="140" y="42" text-anchor="middle" dominant-baseline="middle"
        font-family="Arial, sans-serif" font-size="13" fill="#333">開始</text>
  <line x1="140" y1="64" x2="140" y2="98" stroke="#333" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- 次ノード: top=100, bottom=144 -->
  <!-- ... 以下繰り返し: 前bottom + 36 = 次top ... -->

  <!-- 終了 -->
  <rect x="70" y="<Y>" width="140" height="44" rx="22" fill="#f8cecc" stroke="#b85450" stroke-width="1.5"/>
  <text x="140" y="<Y+22>" text-anchor="middle" dominant-baseline="middle"
        font-family="Arial, sans-serif" font-size="13" fill="#333">終了</text>
</svg>
```

高さの目安: ノード数 × 80px + 余白 20px

### パターン B: 分岐（幅 480px）

メイン列 center x=160、右分岐列 center x≈375。

- ひし形: `center (160, 200)`, `half-w=80, half-h=30`
  - `points="160,170 240,200 160,230 80,200"`
- Yes 矢印（下）: `(160,230)→(160,268)`, ラベル `x="173" y="253"`
- No 矢印（右）: `(240,200)→(<右IO_left>,200)`, ラベル `x="<中間>" y="<200-7>"`
- 右 IO: `center y=200`（ひし形と同じ高さ）、left ≈ 315、BBox 幅 120px

```xml
<!-- Yes/No ラベルの例 -->
<text x="173" y="253" font-family="Arial, sans-serif" font-size="11" fill="#555">Yes</text>
<text x="263" y="193" font-family="Arial, sans-serif" font-size="11" fill="#555">No</text>
```

### パターン C: 繰り返し（幅 440px）

メイン列 center x=160、右に終了（No 出口）、左にループバック矢印。

- ひし形: `center (160, 200)`, 同上
- Yes 下矢印 → IO/処理 → 更新ノード
- No 右矢印 → 終了（右端）
- ループバック（polyline）:

```xml
<polyline points="160,<更新ノードbottom> 40,<同> 40,200 79,200"
          fill="none" stroke="#333" stroke-width="1.5" marker-end="url(#arr)"/>
```

終了ノード右端: center x≈368, `width="136"`, `rx="22"`
終了の y: ひし形 center y=200 → `y=178, height=44`

### パターン D: 複合（分岐 + 繰り返し）

B と C を組み合わせる。ひし形が複数ある場合は、外側ループのひし形をより上に配置し、内側の処理を下に積む。スペースが不足したら SVG 幅・高さを拡大し、左ループバック矢印の x 経路を 40→30 などに調整して重なりを避ける。

---

## Markdown の更新方法

### 置き換えルール

```markdown
<!-- 変更前: ASCII アートの code block -->
```
[開始]
  ↓
[x を入力する]
```

<!-- 変更後 -->
![フローチャートの例](images/ch01-ex01.svg)
```

- code block（`` ``` `` で囲まれた ASCII フローチャート）は SVG に置き換える
- `![説明](images/...)` の alt テキストは「例1 フローチャート」程度で簡潔に
- heading（`### 例1：順次処理` など）はそのまま残す
- 前後の説明文もそのまま残す

---

## 実装のチェックリスト

各 SVG を作成したら確認:

- [ ] `<defs>` の矢印マーカーが含まれているか
- [ ] 全ノードに `dominant-baseline="middle"` のテキストがあるか
- [ ] 開始（緑）・終了（赤）の色が正しいか
- [ ] ループバック矢印が他のノードと重なっていないか（x 経路で調整）
- [ ] SVG の `height` がノードがすべて収まる値か

## 作業完了後

markdown のプレビューで各 SVG が表示されることを確認してから報告する。
