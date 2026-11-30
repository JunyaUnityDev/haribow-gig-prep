# haribow-gig-prep

HARIBOWチームメンバー向け「案件に行く前に」プレップページ。公開閲覧サイトだが対象は参加者ではなくチームメンバー。
全体ルール・案件概要は `~/projects/haribow/CLAUDE.md` および `~/projects/haribow/performance/CLAUDE.md`、
本体プロジェクトの決定記録は `~/projects/haribow/performance/member_presence/decisions/` 参照。

## 役割
本番/撮影の前にチームメンバーが目を通す1ページ：
- 立ち振る舞い（アピール・表情・意識の解説動画）
- 振り付け確認（パート別解説動画）

「写真を撮られるとき・ポージング」節は 2026-11-30 にJUNYAの指示で削除（関連のFAQ「急に写真撮るよ」も削除）。

## デザイン（2026-11-30〜）
「AIっぽさを削る」方針の素朴な1カラム。左寄せ・最大幅880px。
- 使わないもの：中央寄せの大見出し／丸いボタン／見出し下の説明文／タグ／カードの影・角丸大・ホバー拡大／スクロールで出る演出／すりガラスの固定ナビ／アコーディオン／キャッチコピー見出し／絵文字
- 配色：リネン #f6f3ed 地に深緑 #153132 の文字、補助文字 #5d6a63、リンク苔色 #3d5a4a、区切り線 #d6d3c8。黒・青・オレンジは使わない（JUNYAに「ダサい」と言われた）
- フォント：M PLUS 1（Google Fonts）。見出しは太さ500
- 「こんな時どうする？」は質問と答えを最初から全部見せる（dl）
- 動画はサムネイル（角丸4px）＋下に題名1行。押すとその場で再生

## 曲編集の依頼フォーム（`edit-request/`・2026-10-14〜）
- メンバーが曲編集（エイト単位のカット・伸ばし等）を依頼するフォーム。index.html からはリンクしない（URLを直接渡す）
- 送信先は GAS「曲編集依頼受付」（`~/projects/haribow/performance/count_edit/request_gas/`）の doPost。
  依頼一覧SS `1a8F2kB_6dlvoy7dWL-mZgXHVuLYGGoKtVmF84oqtCQE` に1行足し、JUNYAへ内部用LINEで通知
- ルールの正本は `performance/count_edit/RULES.md`。納品日の最短（3日後）はフォームとGASの両方で見ている

## 技術スタック
- 静的HTML/CSS/JS（フレームワーク無し）、単一ファイル `index.html`
- 動画はすべてYouTube限定公開埋め込み（`haribow.dd@gmail.com`チャンネル。詳細はHARIBOW全体メモリ参照）
- ロゴ画像は `haribow-audition-second-site` のGitHub Pages URLを直接参照（1ソース、複製しない）

## 動画の追加・更新
アップロードは `~/projects/haribow/performance/member_presence/youtube_upload.py` を使う。
新しい動画を追加したら `index.html` の該当セクションにカード（`data-youtubeid`）を追記し、
`performance/member_presence/decisions/` に決定記録を残す。

## リポジトリ
- GitHub: `JunyaUnityDev/haribow-gig-prep`
- `main` ブランチ運用
- GitHub Pages: `main` ブランチ `/`（ルート）から配信
- 公開URL: **https://prep.haribow.com/**（2026-11-30〜。`CNAME`ファイル＋ムームーDNSの `prep CNAME junyaunitydev.github.io`。HTTPS強制ON）。旧 `junyaunitydev.github.io/haribow-gig-prep/` は301で自動転送
- 曲編集フォーム: https://prep.haribow.com/edit-request/
