# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`（作成のみ。削除・置き換えなし）
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
（ここに /tmp/lambda_block.txt の中身を貼る）
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2QAE4MD8TGKCC`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`、`x-amzn-errortype: UnauthorizedException`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
（ここに /tmp/lambda_log.txt の中身を貼る）
```

- 気づき・疑問：
  - STEP 1 の確認で、自分のアカウントの Bedrock（Nova Lite）を直接呼べた。共有の Bedrock への切り替えは起きていない（ログに `Switching to the shared Bedrock role` の行はない）。
  - plan の Lambda のブロックで、タイムアウト 30 秒、メモリ 128 MB、実行環境 python3.14、環境変数 `MODEL_ID` が `us.amazon.nova-lite-v1:0` であることを、apply の前に確かめられた。
  - 「こんにちは。自己紹介を1文でお願いします。」への回答で、Nova Lite は自分を「オープンソースの言語モデル」と名乗った。Nova Lite は Amazon が提供するモデルでオープンソースではないので、モデルは自分自身についても誤ったことを答えることがある。

## 宿題

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い、初回デプロイからログイン・回答・ログの確認までを通した。そのうえで、動作・公開範囲・構成・月額試算を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-07 00:33:23（UTC）に、画面から 1 回質問した。ログでは、使ったモデルは `us.amazon.nova-lite-v1:0`、トークン数は入力 11・出力 26（合計 37）、Lambda の実行時間は 2,701.41 ms（課金対象 3,040 ms）、初回起動の時間（Init Duration）は 338.12 ms、メモリの使用量は 90 MB（割り当て 128 MB）だった。
  - **公開範囲**：
    - 画面（CloudFront の URL）：URL を知っていれば誰でも開ける。ただし、ログインしないとチャットは使えない。
    - API（API Gateway）：Cognito のログインのトークンが必要。トークンなしで呼ぶと、API Gateway が 401 を返し、Lambda は呼ばれない（STEP 5 の `curl` で確認）。
    - サインアップ：画面からはできない。ログインできるのは `allowed_emails` に書いたアドレスだけ。
    - 画面ファイルを置く S3 は一般公開を禁止し、CloudFront（Origin Access Control）からだけ読める。
  - **構成**（`terraform state list` のリソースとの対応）：

| 役割 | AWS のサービス | 対応するリソース |
|---|---|---|
| 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_object.index_html`・`config_js`・`frontend[...]` |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod` など |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
| 回答の生成（呼び出す権限） | Bedrock | `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel` など） |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |

  - **月額試算**（推論の料金のみ）：
    - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
    - 1 回あたりのトークン数：STEP 5 のログの実測値（入力 11、出力 26）
    - 単価（us.amazon.nova-lite-v1:0）：入力 $0.06、出力 $0.24（いずれも 100 万トークンあたり）
    - 推論の月額 = 20,000 ×（11 × $0.06 ＋ 26 × $0.24）÷ 1,000,000 = 20,000 × $0.0000069 = **約 $0.14／月**
    - 前提と限界：実測は短い質問 1 回だけで、会話を続けるとそれまでの会話も入力に入るので、実際の入力トークンはもっと多くなる。仮に 1 回あたり入力 500・出力 200 とすると、20,000 ×（500 × $0.06 ＋ 200 × $0.24）÷ 1,000,000 = 約 $1.56／月。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と無料利用枠は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の案内、ログから必要な部分を取り出すコマンド、answer.md の下書きに AI（Claude）を使った。コマンドはすべて自分で実行し、plan の件数と Lambda の設定、apply の結果、画面での回答、`curl` の 401、ログの値は、自分の画面の表示で確かめた。Nova Lite の単価は AI が料金比較サイトから調べたもので、公式の料金ページで確かめた。
- 気づき・疑問：
  - plan を保存して apply に渡すことで、読んだ計画だけが適用される。apply の前に「作成のみか」「権限は想定どおりか」を確かめる手順は、業務の変更管理（変更の承認と実施を分ける）と同じ考え方だと感じた。
  - 推論の料金は、短い質問なら月 1 ドルに満たない一方、片付けるまではリソースの料金がかかり続ける。Codespaces を止めても AWS の料金は止まらない点に注意が必要。
  - 実行時間 2.7 秒のほとんどは、Bedrock の応答を待つ時間だと考えられる。応答時間を詰めるには、Lambda の設定よりもモデルや生成量を見直すほうが効きそうだと考えた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。 -->

- 片付けの状況：済（2026-12-07）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versions 8 件、DeleteMarkers 4 件も削除）