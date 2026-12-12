# 進捗: 教育漢字さん（edu-kanji-checker）

## 2026-12-12 キーボード操作

- ページ先頭のスキップリンクから主操作領域へ移動できるようにした。貼り付けの空欄エラーを入力欄に関連付け、フォーカスを戻す。

## 2026-12-03 セッション（検索経由の利用の改善）

- 先生向けの利用場面を、折りたたみの「使い方・よくある質問」に1問追加した（画面の構成と `<title>` は変更なし）。`npm test` 全件成功。

## 2026-11-06 セッション（検索対策: ツールの説明節）

- Google の site: 検索と Search Console で、表記統一さん・文字数集計さん・黒板補正さん・図形作成さん・配色提案さんが未登録と判明。原因は、送信済みのサイトマップが旧 `/各ツール/sitemap.xml`（取得不可）だけで、ルートの `/sitemap.xml` が未送信だったこと（Search Console で送信し、旧3件を削除済み。ハブの progress.md 参照）。
- 本文が少なかったため、`</main>` と `<footer>` の間に「〇〇さんでできること・使い方・よくある質問」の節（`.et-about`）を追加。内容は README の機能・制限事項の範囲だけで書いた。CSS は「edi-tool 共通: ツールの説明」として末尾に追加。
- ユーザー指摘（末尾が長く美しくない）を受け、同日中に閉じた開閉パネル（`<details class="et-about">`、見出し「使い方・よくある質問」、幅 40rem）へ改めた。本文は HTML に残るので、Google は閉じた中身も評価の対象にする。
- 検証: `npm test`・`npm run check` 緑。Playwright（システムの Chrome）で PC 1280px／スマホ 375px・ダークの表示と横スクロールなしを確認。

## 2026-11-06 セッション（edi-tool 共通デザイン 2026-11-06 版の適用）

- edi-tool/.github の `DESIGN.md` 2026-11-06 版（案C「ソフト面×蛍光オレンジ」）に合わせて配色を置換した。背景 #f8f6f2 → #f5f5f7、アクセント #f28c06 → #ff6a00、文字用アクセントとフォーカス枠 #9a5200・#b35f00 → #c2410c、ダークは無彩の黒（#0b0b0c・#161618 ほか）に。
- 角丸の 6/10/14/20px を 8/12/16/24px に置き換えた（それ以外の値はそのまま）。
- 共通の上部バー（「edi-tool ＞ ツール名」、`.et-bar`）を追加し、旧 `.brand-link` を外した。見出しを左寄せ・太字（800）に。`--accent-soft` を淡オレンジから無彩の薄灰 #f0f0f3（ダーク #222225）に。
- PC 利用が中心のため、カードの最大幅を 800px → 1040px、角丸を 16px に。
- 文字記号（⚠・✓・🔒・▼・↓・←・→・×）を、共通の線のアイコン（`data-icon` 属性と `.et-i`、CSS マスク）に置き換えた。
- コピーボタンの結果表示にアイコンと読み上げを付け、表示時間を 1.5 秒に。`ogp.png` を新しい配色に。
- ファビコンを共通の形（蛍光オレンジの角丸＋ツールの線アイコン）に。`favicon.svg`・`favicon.ico`（16/32/48）・`favicon.png`（192）・`apple-touch-icon.png`（180）を置き、`<head>` の指定を3行にそろえた（生成はハブの `scripts/ogp/favicon.js`）。
- ブックマーク名（`<title>`・`og:title`）を「短い用途｜ツール名」にそろえ、「教育漢字チェック｜教育漢字さん」にした。登録済みのブックマーク名は自動では変わらない。

## 2026-10-21 セッション（エージェント向け規則の一本化）

- `CLAUDE.md` と `AGENTS.md` に規則が別々に書かれ、内容がずれていた（Claude Code は `CLAUDE.md` があると `AGENTS.md` を自動では読まず、Codex は `CLAUDE.md` を読まない）。両方の規則を `AGENTS.md` に統合し、`CLAUDE.md` は `@AGENTS.md` の取り込みだけにした。
- org 共通の取り決めと検査は edi-tool/.github#1（`PRINCIPLES.md`・`templates/CLAUDE.template.md`・`tools/check-template-sync.mjs`）。

## 2026-10-13 セッション（判定精度の見直し）

- **部首用文字コードの自動置き換え**: PDF 由来の CJK 部首補助（⻑ U+2ED1 など）を配当外と誤判定していた。Unicode の EquivalentUnifiedIdeograph.txt（18.0.0）の 114 対応で通常の漢字へ置き換えてから判定する（`kanji-normalize.js`。常用漢字さんと同じ内容。片方を直したらもう片方へもコピーする）。
- **「その他」を 2 つに分割**: 配当表にない常用漢字 1,110 字を「中学〜」、常用漢字表にない漢字を「表外」として表示。`kanji_data.js` に `secondaryJoyoKanji` と、判定用の `KANJI_GRADE_MAP` を追加（常用漢字表の字体「塡・剝・頰・𠮟」も常用漢字扱い）。
- **PDF**: PDF.js を 6.1.200 → 6.4.299。`cMapUrl` を指定し、フォントを埋め込んでいない日本語 PDF から文字を取り出せるようにした。
- **入力**: 文章の貼り付けと .txt の読み込みに対応。
- 学年別漢字配当表（1,026 字）自体は変更なし。テスト 11 件。PDF.js のバージョンは `index.html` の 3 か所（import・worker・`PDFJS_CMAP_URL`）と README をそろえる。

## 2026-10-13 セッション（踊り字・漢数字ゼロの除外）

- 「々」「〻」「〇」は Unicode 上 Script=Han のため「表外」の漢字として数えていた。`kanji-normalize.js` に `isNonKanjiHanMark` を追加し（常用漢字さんと同じ内容）、`analyzeKanji` で判定の対象から外す。テストを1件追加。未push。

## 2026-10-01 セッション（保守）

- mammoth を 1.12.0 → 1.13.0 に更新（変更履歴付き Word の「移動」段落の読み取り改善。呼び出しは `await` のみで Promise 実装変更の影響なし）。
- CDN スクリプトに SRI（`integrity` sha384 + `crossorigin="anonymous"`）を付与。未公開原稿を扱うため、CDN 側が改ざんされた場合にブラウザが読み込みを拒否する。
  ハッシュは jsDelivr の配信ファイルから算出し、メタデータ API の sha256 と一致を確認。誤ったハッシュで遮断されること、変更履歴（挿入）を含む docx の本文抽出もブラウザで確認済み。
- **CDN の版を上げるときは `integrity` も必ず更新する**（古いハッシュのままだと読み込みが拒否され、Word 読込が動かなくなる）。
- GitHub Actions を Node 24 対応の最新メジャー版へ更新（Node 20 は 2026-09-23 にランナーから撤去）。

## 2026-09-24 セッション（SEO）

- `og:site_name`（edi-tool）を追加
- Search Console 確認ファイルを jekyll-sitemap の出力から除外（`_config.yml` の defaults）
- `<head>` の mammoth・漢字データ読み込みを `defer` 化（描画ブロック解消）。preconnect を実際の CDN（cdn.jsdelivr.net）に修正
- meta description を具体化（対応形式・判定基準・用途を明記）
- `<title>`・`og:title` をキーワード先頭（「{機能名} | {ツール名}」）に変更
- 構造化データを `@graph` 化: WebApplication に `url`・`operatingSystem`・`offers`（無料）・`isPartOf`/`publisher` を追加し、BreadcrumbList を追加

## 2026-07-14 セッション

- **バグ/安全性**: 文脈スニペットとエラーメッセージを `innerHTML` へ挿入する前に
  `escapeHTML()` を通すよう修正（文書内の `<` `&` 等による表示崩れ・スクリプト混入を防止）。
- **デザイン統一**: `:root` に共通デザイントークン（背景/アクセント等）を導入し色を変数化。
  無効だった `noto-sans` 先頭のフォント指定を `system-ui`＋日本語フォントの実効スタックへ。
  ファイル入力ホバー色を共通アクセント(#f28c06)に統一、文脈表示の等幅フォントを本文フォントへ。
  `:focus-visible` リング・`prefers-reduced-motion` 対応・`theme-color` を追加。
- **SEO**: `og:image`（favicon）と `twitter:card` を追加（canonical/OGP/JSON-LD/sitemapは既存）。

## 2026-09-24 セッション（UI/デザイン改善）

- ファイル選択をドロップゾーンに（クリック・ドラッグ＆ドロップ・キーボード）。処理は `handleFile(file)` に集約。PDF の進行状況表示。
- 結果冒頭に学年別の分布（積み上げ横棒＋凡例）と合計字種数・出現回数。漢字ごとに出現回数バッジ、学年ごとに「この学年の漢字をコピー」。
- タブを WAI-ARIA Tabs パターンに（role/aria-selected、←→/Home/End）。学年色は棒用 `--g` と文字用 `--g-text`（濃い色）に分離。
- h1 を他ツールと同じ 18px に。判定ロジック（`getKanjiGrade`・分類）は変更なし。
- **共通**: 見出しの上に「edi-tool」（ハブへのリンク）、フッターに「← edi-tool ツール一覧」を追加。`--text-sub` を #6b6b6b に濃くし、文字用アクセント `--accent-text: #b35f00` を追加（WCAG AA）。

## 2026-09-24 セッション（第2弾: 印刷・OGP・改行）

- **印刷**: 分布の横に「全学年を印刷」ボタン。印刷時はタブを隠して全学年を順に出し、入力欄・ボタン・フッターを隠す。分布バーの色は `print-color-adjust: exact` で残す。
- **OGP**: 共有カード用の `ogp.png`（1200×630、Noto Sans JP で生成）を追加し、`og:image` をファビコンから差し替え、`twitter:card` を `summary_large_image` に。
- **改行**: body の `word-break: break-all` を `normal` + `overflow-wrap: anywhere` に変更。和文は従来どおり1字単位で折り返し、英単語（License、Word 等）は途中で割らない。

## 関連

- 組織ハブ: https://edi-tool.github.io/ （`edi-tool/edi-tool.github.io` リポジトリ）
