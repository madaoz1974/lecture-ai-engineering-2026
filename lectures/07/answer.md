# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

* STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
* STEP 4 の `cloudfront_distribution_id`：`E2D4L81NA4ENEE`
* STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
* STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T03:49:50.796000+00:00 2026/12/06/[$LATEST]1a360451770c4fdda4a165f7dd118259 Using model: us.amazon.nova-lite-v1:0 2026-12-06T03:49:51.509000+00:00 2026/12/06/[$LATEST]1a360451770c4fdda4a165f7dd118259 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば、いつでもどうぞ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 23, "totalTokens": 25, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:49:51.511000+00:00 2026/12/06/[$LATEST]1a360451770c4fdda4a165f7dd118259 REPORT RequestId: 54c30a83-c31f-4fc8-a801-a3b6040761cd    Duration: 2460.01 ms Billed Duration: 2831 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 370.50 ms

```

* 気づき・疑問：
* `terraform plan -out=day7.tfplan` で作成リソース数（36件）や IAM ポリシーの権限範囲（`bedrock:InvokeModel` 等）を事前に確認してから `apply` することで、意図しない変更や過剰な権限付与を防げることを実感した。
* Cognito と API Gateway の連携により、未認証リクエストが Lambda に到達する前の入口で `401` として遮断されるため、不要な Lambda 実行や Bedrock 課金を防げる構成になっている点が合理的だと感じた。

## 宿題

* どこまで進んだか：基礎
* やったこと：
* AWSアクセスポータルへの初回ログインおよび Codespaces（コンテナ Rebuild 後）での AWS SSO プロファイル設定・実行先アカウント確認
* state 保存用 S3 バケット作成と React フロントエンドのビルド
* `terraform.tfvars` に自分のアカウントID・メールアドレスを設定し、`terraform plan` で差分と権限を確認したうえで初回デプロイ（`terraform apply`）を実施
* 公開 URL から Cognito の仮パスワードでログイン・パスワード変更を行い、「こんにちは」と送信して回答が返ることを確認
* 未ログイン状態の別ブラウザでの画面表示（Create Account タブがないこと）、未認証 `curl` での `401` 応答、CloudWatch Logs の出力、`terraform state list` による構成、および月額推論費用の試算を確認・記録

* 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
* **動作**：
* 確認時刻：`2026-12-06T03:49:50Z`〜`03:49:51Z`（JST `2026-12-06 12:49:50`〜`12:49:51`）
* 使用モデル：`us.amazon.nova-lite-v1:0`（`Using model:` 行で確認）
* トークン数：入力 `2` tokens、出力 `23` tokens、合計 `25` tokens（`Bedrock response:` の `usage` で確認。質問は「こんにちは」）
* 実行時間・メモリ：`Duration: 2460.01 ms`、`Billed Duration: 2831 ms`、`Init Duration: 370.50 ms`（コールドスタート）、`Max Memory Used: 90 MB` / `Memory Size: 128 MB`（`REPORT` 行で確認）

* **公開範囲**：
* 画面の URL（CloudFront）：URL を知っていればログイン画面自体はアクセス可能だが、未ログイン状態ではチャット画面・機能を利用できない（別ブラウザで確認）。
* サインアップ：Cognito の `allow_admin_create_user_only = true` によりセルフサインアップが無効化されており（画面に Create Account タブがない）、`allowed_emails` に登録したメールアドレスのみが利用可能。
* API（API Gateway）：Cognito Authorizer による認証が必須であり、トークンなしで直接 `curl` リクエストを送ると `HTTP/2 401`（`UnauthorizedException`）が返り、Lambda は起動されない。


* **構成**（`terraform state list` の結果と各役割の対応）：
* 画面の配信（CDN）：Amazon CloudFront（`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`）
* 画面ファイルの保存：Amazon S3（`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`）
* 利用者の認証：Amazon Cognito（`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`）
* API の入口：Amazon API Gateway（`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、および CORS 用の `options` / `cors` 系リソース）
* アプリの処理：AWS Lambda（`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`、`aws_lambda_permission.api_gateway`）
* 回答の生成：Amazon Bedrock（`aws_iam_role_policy.chat_lambda_bedrock` で `bedrock:InvokeModel` / `bedrock:InvokeModelWithResponseStream` を付与し、`us.amazon.nova-lite-v1:0` を呼び出し）
* ログ：Amazon CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）
* ※上記とは別に、Terraform の state 保存用 S3 バケット（`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`）を作成。

* **月額試算**（無料利用枠を引く前の推論費用）：
* 単価（Amazon Nova Lite / `us-east-1` Standard 従量料金）：入力 `$0.06 / 1M tokens`、出力 `$0.24 / 1M tokens`
* 前提（利用量）：利用者 100人 × 1日 10回 × 月 20日 = 月間 `20,000` 回
* **ケース①：今回の単発実測値（入力 2 tokens、出力 23 tokens）で試算した場合**
* 入力合計：`20,000 × 2 = 40,000 tokens`（`0.04M`）→ `0.04 × $0.06 = $0.0024`
* 出力合計：`20,000 × 23 = 460,000 tokens`（`0.46M`）→ `0.46 × $0.24 = $0.1104`
* **推論の月額合計：約 `$0.11` / 月**（`$0.1128`）

* **ケース②：会話履歴が入力に含まれる実運用を想定（入力 2,000 tokens、出力 500 tokens）した場合**
* 入力合計：`20,000 × 2,000 = 40,000,000 tokens`（`40M`）→ `40 × $0.06 = $2.40`
* 出力合計：`20,000 × 500 = 10,000,000 tokens`（`10M`）→ `10 × $0.24 = $2.40`
* **推論の月額合計：`$4.80` / 月**

* 補足：上記に加えて Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用量に応じた従量課金が発生する（無料利用枠の条件は別途確認が必要）。

* AI ツールを使った箇所と、自分で確かめた範囲：
* AI ツールを使った箇所：実施手順の整理、月額試算の計算確認、`answer.md` の記述構成の整理。
* 自分で確かめた範囲：Codespaces のコンテナ Rebuild、AWS SSO ログイン、`terraform plan` / `apply` の実行と出力確認、ブラウザでのログイン・チャット送受信、別ブラウザでの未ログイン画面確認、未認証 `curl` での `401` 確認、CloudWatch Logs からの実測値取得、`terraform state list` の確認、機密情報のマスキング確認。

* 気づき・疑問：
* 初回リクエストのログから `Init Duration: 370.50 ms` のコールドスタートと `Max Memory Used: 90 MB` のメモリ使用量を実測で確認できた。
* 単発の短い挨拶であれば月 2 万回でも約 `$0.11` と非常に安価だが、会話履歴が蓄積すると入力トークンが大きく増えるため、本番運用では履歴の上限設定や予算アラート・レート制限が重要になると感じた。

### 実装 の記録

* 変更したところと理由：
* plan の差分（最後の行と、変わるリソース）：
* 変更の前後の結果（同じ質問での違い）：
* 戻し方と、戻した結果：

### 発展1 の記録

* 接続先と、使ったモデル：
* API の仕様（認証・リクエストとレスポンスの形）：
* API キーの渡し方：
* 観測した失敗と、その原因・修正の根拠：
* 動作の結果（Lambda のログなど）：
* 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

* 2-1 判断の基準（Green を出す前に決めたもの）：
* 2-1 Green の変更：
* 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
* 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
* 2-1 切り替えたか、切り戻したか、その理由：
* 2-1 切り戻しにかかった時間：
* 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
* 2-2 使った AI と、指示（貼り付け）：
* 2-2 ① デプロイの報告と、自分の判断：
* 2-2 ② カナリアの状況の報告と、自分の判断：
* 2-2 ③ 切り替えの報告と、自分の判断：
* 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

* 片付けの状況：後で行う（予定の時期：2026年12月中） ※ここで終了する場合は「済」に変更して下の2行を埋めます
* `terraform destroy` の最後の行：
* state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：