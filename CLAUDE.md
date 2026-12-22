# 伝票撮影アプリ (jyoujyou-slip-capture)

納品書(伝票)をスマホで撮影 → 定期タスクがOCR解析して下書きを作る → 本人が確認して
承認 → 承認分を「Jコスト」(林さん所有の原価アプリ)へ自動登録する、という省力化アプリ。

このフォルダ(`~/Desktop/jyoujyou-slip-capture`)が唯一の正規の作業コピー。

## バックエンド

Firebase Realtime Database、プロジェクト`jyoujyou-slip-capture`(リージョン`asia-southeast1`)。

**①上々(`jyoujyou-shop2`)・②③④⑨とは完全に別のFirebaseプロジェクト。絶対に混同しない。**
(過去に②近藤家アプリへ①の内容を誤って上書きした事故があるため、新規プロジェクトを
作る時は必ず専用のFirebaseプロジェクトを使う方針になっている)

データベースのセキュリティルールは「認証済みのみ許可」(`auth != null`)にデプロイ済み
(`database.rules.json`)。匿名認証もFirebase Consoleで有効化済み。

## データ構造

```
slips/{slipId}/
  capturedAt, photoBase64(JPEG base64、登録完了後は削除予定), photoHash(sha256),
  status: pending|needs_review|approved|rejected|registered|registration_failed,
  draft: { vendorId, vendorName, vendorNameRaw, date, items[], subtotalExclTax,
           totalInclTax, taxInclusiveAssumed, unmatchedVendor, duplicateWarning },
  review: { reviewedAt, decision },
  registration: { registeredAt, deliveryId, error }

vendorsCache/{vendorId}: { name, taxRate }   -- Jコストのvendors一覧のキャッシュ。
  定期タスク(jyoujyou-slip-draft-registerスキル)が毎回書き込む。確認タブの業者選択用。
```

## 秘密鍵は一切持たない設計

このアプリ(静的HTML、ソースが丸見え)には`JCOST_KEY`等の秘密鍵を一切埋め込まない。
Jコストへの実際の登録(`vendors`/`deliveries`/`addDelivery`呼び出し)と、写真を見て
業者・金額を判断する処理は、すべて`~/.claude/skills/jyoujyou-slip-draft-register/SKILL.md`
に従ったローカルのClaude Code定期タスク側で行う。このアプリ自身がやるのは
「写真を撮ってRTDBに置く」「下書きを見て承認/却下する」の2つだけ。

## 公開

GitHub Pagesのみ(Netlifyは使わない)。リポジトリは`atsup0917-arch/jyoujyou-slip-capture`。
GitHubへのpushは毎回ユーザーの明示的な指示があった時だけ行う(①②④と同じ方針)。

## 関連

- `~/.claude/skills/jyoujyou-slip-draft-register/SKILL.md`: 定期タスク(10日・20日・月末)の手順書
- `~/.claude/skills/jcost-delivery-register/SKILL.md`: Jコストへの登録APIの使い方(業者マッチ・
  税抜/税込判定・重複チェックの知見の元ネタ)
- auto memory: `jyoujyou_jcost_collaborator.md`

変更履歴は`git log`を参照(このファイルには変更ログを書かない)。
