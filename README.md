# 🖨️ SUNMI Tools

SUNMI V2 PRO / V2s のサーマルプリンターをもっと楽しく使うためのツール集です。

ブラウザで HTML ファイルを開くだけで使えます。インストール不要、サーバー不要。

---

## 🙏 Thanks / このプロジェクトについて

このツール集は **[@mitsuharu](https://github.com/mitsuharu)** さんの [mobile-printer](https://github.com/mitsuharu/mobile-printer) を使って印刷することを前提に作られています。

mobile-printer は SUNMI V2 PRO / V2s でレシート型名刺やテキスト・画像・QR コードを印刷できる素晴らしいアプリです。mobile-printer がなければこのツール集は生まれませんでした。開発・公開してくださっている mitsuharu さんに心から感謝します。

> **mobile-printer**: https://github.com/mitsuharu/mobile-printer
>
> 業務用端末 SUNMI V2 PRO / V2s を使用したレシート型名刺などを印刷するアプリ

---

## 📦 ツール一覧

### 🖨️ [名刺デザイナー](tools/meishi-designer.html)

レシート型名刺をノーコードでデザインできるツール。

- 名前・肩書き・連絡先・QR コードなどを自由に追加・並べ替え
- フォントサイズ、太字、配置などを細かく調整
- セクションの ON/OFF で表示項目をかんたん切り替え
- 実寸プレビュー（384px = SUNMI 58mm 幅）
- スクショモードで印刷用画像を取得

### 🎫 [チケット＆レターメーカー](tools/ticket-letter-maker.html)

チケット・クーポン・ミニ手紙をかんたんに作れるツール。

- **チケット / クーポンモード**: イベント入場券、割引クーポン、抽選券、ごほうびチケット、ギフトカード
- **ミニ手紙モード**: ありがとう、勉強会メモ、応援メッセージ、ラブレター、フリー
- 30 種類の飾り絵文字、3 種類のフォント
- スクショモードで印刷用画像を取得

### 📖 [セットアップガイド](docs/setup-guide.md)

SUNMI 端末の入手から mobile-printer のインストール、印刷までの完全ガイド。

- 端末モデル別の GMS（Google Play）有効化手順
- APK のダウンロードとインストール方法
- トラブルシューティング

---

## 🚀 使い方

### 1. ツールの HTML ファイルをダウンロード

このリポジトリの `tools/` フォルダから使いたい HTML ファイルをダウンロードしてください。

### 2. SUNMI 端末に転送

PC からメール添付、USB転送、Google Drive、ブラウザ版 X の DM など、お好みの方法で SUNMI 端末に HTML ファイルを送ります。

### 3. ブラウザで開く

ファイルマネージャーから HTML ファイルをタップするか、ブラウザ（[Via Browser](https://play.google.com/store/apps/details?id=mark.via.gp) 推奨）で開きます。

### 4. デザインしてスクショ

ツール上でデザイン → 「📸 スクショ用に全画面表示」ボタン → `電源 + 音量▼` 同時長押しでスクリーンショット。

### 5. mobile-printer で印刷

mobile-printer アプリ →「汎用印刷」→「画像」→ スクショを選択 → 印刷！

---

## 💡 SUNMI の楽しい使い方いろいろ

サーマルプリンターとしてだけでなく、SUNMI 端末にはこんな遊び方もあります：

- **白黒インスタントカメラ** — 撮影 → 即印刷でチェキ風
- **レシートアート** — 384px 幅のドット絵や白黒イラスト
- **即売レジ** — [DDWorks](https://www.ddworks.info/) で同人イベント用 POS レジ
- **NFC タグ書き込み** — Wi-Fi 情報や SNS リンクをタグに（NFC 搭載モデルのみ）

---

## 🔗 関連リンク

| リンク | 説明 |
|--------|------|
| [mobile-printer](https://github.com/mitsuharu/mobile-printer) | SUNMI V2 PRO / V2s 用レシート型名刺印刷アプリ（by @mitsuharu） |
| [react-native-sunmi-printer-library](https://github.com/mitsuharu/react-native-sunmi-printer-library) | SUNMI プリンターの React Native ライブラリ（by @mitsuharu） |
| [mobile-printer 紹介記事（Qiita）](https://qiita.com/mitsuharu_e/items/2aeb060c6934e763b6c0) | アプリの詳しい紹介 |
| [SUNMI V2 PRO 開発準備の手引き（Qiita）](https://qiita.com/mitsuharu_e/items/3f2add415136005da719) | 端末セットアップの技術的な解説 |
| [mobile-printer デモ動画（YouTube）](https://www.youtube.com/watch?v=s9HNWSZ2Gbo) | 実際の印刷の様子 |

---

## ⚙️ 技術的な補足

- すべてのツールはスタンドアロン HTML ファイルです（サーバー不要、`file://` で動作）
- QR コード生成には [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)（CDN 経由）を使用
- フォントは Google Fonts（Noto Sans JP, Zen Maru Gothic, DotGothic16）を CDN 経由で読み込み
- SUNMI V2 PRO（Android 7.1 / RAM 1GB）の制約を考慮し、html2canvas 等の重いライブラリは不使用
- 画像保存は Android 標準のスクリーンショット機能（`電源 + 音量▼`）を利用

---

## 📄 ライセンス

MIT License

このリポジトリのツール自体は自由にご利用ください。
印刷には [mobile-printer](https://github.com/mitsuharu/mobile-printer) が必要です（別リポジトリ、別ライセンス）。
