# 検証手順

## 2026-12-20: TypeScript 7.1・Bun 1.5への移行

- Bun 1.5.0とTypeScript 7.1.2でnative lint／format、型検査、48件のBun test、library build、依存監査を実行して成功した。
- 実ブラウザーでのLTR／RTLページめくり、npm公開、Release作成は今回実施していない。

## 2026-11-10: README本文と配布情報の整備

- 変更したMarkdown文書はプロジェクトのPrettier設定で整形し、対象ファイルの整形検査に合格した。

- Git履歴の移動前後と現在のREADMEを比較し、移動案内・競合マーカー・新たなコードフェンス不整合が残っていないことを確認した。復元で追加された相対リンクの参照先とアンカーを確認した。
- 今回は文書と配布メタデータの変更で、アプリ本体のビルド・端末への適用・新規リリースは実施していない。

## 2026-10-31: Dependabot PR #22 の依存監査

- jsdomの更新に伴うundiciとminimatchを修正版へそろえ、Bun 1.3.14で固定インストールと `release:check` が成功した。監査、lint、整形、型検査、単体テスト、配布パッケージのdry-runを含む。
- 既存の3ファイルの整形だけを修正し、Dependabotとworkflowの設定値を維持した。GitHub CIの結果は更新後のheadで確認する。

## 2026-10-16: findings.mdへの文書分離

- 比較元: `53e5a8ddd89c54f4c0edadae36a359360d885a80`。目的は、共通の行動規律と固有の実現手段・過去の知見を分け、次の作業者が着手前に全文確認できるようにすること。
- 13件の移動本文を元文書と照合し、空白・改行以外の本文を保持した。旧見出しのアンカー、findingsへの参照、Markdownのコードフェンス、UTF-8、`git diff --check`を確認した。利用者向け導入・操作手順はREADMEへ残した。
- GitHubの既存Dependabotアラート0件、Open PR 0件を確認した。依存定義・lockfileに変更なし。更新確認は既存の更新PRの有無を確認した範囲であり、全依存の最新バージョン一致を意味しない。
- 新規の外部依存監査は未実施。今回の横断作業では外部監査送信が自動承認レビューで拒否されたため、既存GitHub警告の読み取りとローカルの文書・依存ファイル差分確認を代替にした。新しい脆弱性データベースとの照合結果として扱わない。再開には外部監査が許可された環境または更新済みのローカルDBが必要。
- 文書だけの変更のため、アプリのビルド・配布・インストール・実機操作・稼働プロセスの再起動は実行していない。実装や端末の動作を再検証済みとは扱わない。

## 依存関係の検証

`bun install --frozen-lockfile` の後、`bun run release:check` と `bun run build` を実行する。Dependabot PR の CI が `bun audit` で失敗した場合は、ログに示された依存経路と脆弱性情報の修正版を確認する。lockfile 更新後に `bun audit` を再実行し、PR の最新 head SHA の CI 結果を確認する。

## Dependabot 自動処理（2026-09-23）

`.github/workflows/dependabot-automation.yml` を actionlint で検査し、PR 用 workflow 名（CI）と一致することを確認する。Dependabot の更新は major を含めて全 PR チェック成功の場合だけ取り込み、古い SHA・再失敗は残す。

実際の Dependabot PR がまだない場合、動作経路は未検証として扱う。実 PR 発生後に自動化ジョブ、CI の再試行、マージ結果を確認する。

初回の GitHub CI は追加した3つの YAML の Prettier 書式で失敗した。設定の意味を変えず整形し、actionlint と Prettier の検査を再実行した。

大量の Dependabot PR により CI 完了より分類が遅れる場合でも、分類後の `workflow_dispatch` が現在の PR 番号と head SHA を照合して再評価する。別の作成者、古い SHA、未完了の CI はマージしない。

## 2026-10-05: GitHub受付・READMEの整備（公開前）

- 比較元: `e54a7bfa68f04d8436aa449ea02d77b59ff969d0`（`main`）。
- 受付フォーム 2 件のYAML構造、重複キー・ID、入力型、選択肢、予約ファイル名を一括検査し、エラー0件。
- 既存の固有質問・入力例・必須条件を原文と照合。READMEのリンク・画像・コマンド・条件を確認し、裏付けがある誤記だけを訂正した。
- 既存のCI、Dependabot、labeler、ライセンスのファイル内容は比較元から変更していない。
- 製品のビルド・インストール・実機操作、GitHub上のフォーム表示、公開後CIは今回の静的検証に含めない。公開後に実際の受付表示と必要ラベルの適用を確認する。

## 2026-10-20: Dependabot 月末一括処理

- `.github/dependabot.yml` は毎月28日00:00、`.github/workflows/dependabot-automation.yml` は同日18:00（いずれも `Asia/Tokyo`）に設定した。呼び出し先は検証済み共通 workflow の固定 SHA とし、現在の head SHA、Dependabot の資格状態、全 PR チェック成功を merge 前に再確認する。
- YAML 構文、変更差分、空白エラーをローカルで検査した。実際の月末 schedule と Dependabot PR の merge 経路は、次回の毎月28日実行で確認する。
