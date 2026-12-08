# 電気回路 公式メモサイト

`notes/circuits.md` を編集して `git push` するだけで自動更新される、KaTeX対応のシンプルな公式メモサイトです（ビルド不要・無料デプロイ対応）。

## ファイル構成

- `index.html` — 表示用サイト本体（KaTeX + Marked.js、検索・単元フィルタ・ダークモード対応）
- `notes/circuits.md` — 公式データ本体（ここだけ編集すればOK）

## 公式の追記ルール

`notes/circuits.md` に `## タイトル [タグ]` の形式でセクションを足すと、自動でカードとフィルタボタンが追加されます。

```markdown
## 低域フィルタ（LPF） [2. 周波数特性]

$$T(\omega) = \frac{1}{1 + j\omega CR}, \qquad f_c = \frac{1}{2\pi CR}$$

- 遮断周波数 $f_c$ で $-3\text{ dB}$、位相 $-45^\circ$
```

他のAI（Claude Code など）に追記を頼むときは、**「`notes/circuits.md` に既存の `## タイトル [タグ]` 形式で公式だけ簡潔に追記して」**と伝えるだけで同じ見た目で揃います。

## ローカルでの表示確認

ブラウザのセキュリティ制限（`fetch`）のため、以下のコマンドで簡易サーバーを立てて確認してください。

```bash
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開くと表示されます。

## デプロイ手順（無料）

### GitHub Pages の場合
1. このフォルダを GitHub の新規リポジトリに push する
2. リポジトリの **Settings → Pages → Build and deployment** で Branch を `main` / `/ (root)` に設定して Save
3. 数十秒後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開完了

### Vercel の場合
1. このフォルダを GitHub に push する
2. Vercel で「Add New Project」からリポジトリを選択し、設定はそのままで **Deploy** をクリック
