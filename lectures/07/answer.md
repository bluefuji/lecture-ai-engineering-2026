# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EGHLVJ7EMG2SP"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T10:12:59.645000+00:00 2026/12/06/[$LATEST]429ac15f7970493e8f6c579330c38e99 Using model: us.amazon.nova-lite-v1:0
2026-12-06T10:13:00.458000+00:00 2026/12/06/[$LATEST]429ac15f7970493e8f6c579330c38e99 Bedrock response: {"output": {"message": {"content": [{"text": "おはようございます！今日も素晴らしい一日になりますように。何か特別なことを計画していますか、それとも今日はゆっくりとした休日を過ごす予定ですか？お手伝いできることがあれば、お気軽にお申し付けください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 55, "totalTokens": 58, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T10:13:00.465000+00:00 2026/12/06/[$LATEST]429ac15f7970493e8f6c579330c38e99 REPORT RequestId: d327e2f7-1902-412b-a4fd-7367739d57d1  Duration: 2564.95 ms    Billed Duration: 2894 ms        Memory Size: 128 MB   Max Memory Used: 90 MB  Init Duration: 328.96 ms
2026-12-06T10:13:10.943000+00:00 2026/12/06/[$LATEST]429ac15f7970493e8f6c579330c38e99 Using model: us.amazon.nova-lite-v1:0
2026-12-06T10:13:13.420000+00:00 2026/12/06/[$LATEST]429ac15f7970493e8f6c579330c38e99 Bedrock response: {"output": {"message": {"content": [{"text": "AWSは確かに多くの機能とサービスを提供しており、初めて使う人にとっては複雑に感じることがあります。しかし、少しずつ学んでいくとその強力な機能と柔軟性に気づくはずです。以下にいくつかのヒントを紹介します：\n\n1. **公式ドキュメントを活用する**：AWSの公式ドキュメントは非常に詳細で、初心者向けのチュートリアルや例も豊富です。\n\n2. **無料Tierを利用する**：AWS Free Tierを利用して、1年間限定で一部のサービスを無料で試すことができます。これにより、コストをかけずに学習できます。\n\n3. **コミュニティやフォーラムに参加する**：Stack Overflow、AWS Forums、Redditなど、コミュニティに参加して質問や回答を探すことができます。\n\n4. **ウェビナーやコースを受講する**：AWSは定期的にウェビナーやオンラインコースを開催しています。これらは無料で参加できることが多いです。\n\n5. **実践を通じて学ぶ**：小さなプロジェクトを始めて実践してみることが最も効果的な学習方法です。例えば、簡単なウェブアプリケーションをデプロイしてみるのもいいでしょう。\n\n6. **CLIとSDKを使う**：コマンドラインインターフェース（CLI）やソフトウェア開発キット（SDK）は、サービスを自動化し効率的に管理するのに役立ちます。\n\n7. **サードパーティのリソースを利用する**：Udemy、Coursera、edXなどのオンライン学習プラットフォームでは、AWSに関する多くのコースが提供されています。\n\n学習には時間が必要ですが、一歩一歩進んでいけば必ず上達します。AWSのコミュニティは活発で、質問に答えてくれる人が多いので、わからないことがあればどんどん質問してみてください。頑張ってください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 67, "outputTokens": 392, "totalTokens": 459, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T10:13:13.425000+00:00 2026/12/06/[$LATEST]429ac15f7970493e8f6c579330c38e99 REPORT RequestId: 7a229577-8cba-47e3-9859-8a58e005195e  Duration: 2482.37 ms    Billed Duration: 2483 ms        Memory Size: 128 MB   Max Memory Used: 90 MB
```

- 気づき・疑問：AWSは生半可な理解では何をしているかわからないことに気づかされた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：演習のSTEP5までを終え、ログと動作・公開範囲・構成・月額試算を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
| 動作 | 時刻	2026-12-06 19:12:59	2026-12-06 19:13:10
使ったモデル　us.amazon.nova-lite-v1:0
トークン数（入力/出力）　3/55　、67/392
実行時間　2,564.95 ms	2,482.37 ms |
| 公開範囲 |URL を知っていれば誰でも開ける。ただしログインしなければチャットボットとのやりとりを行うことはできない。サインアップは認証されたメールアドレスの人のみ可能。APIは不明|
| 構成 | terraform state list で表示された 44 行のうち、data. で始まる 8 行を除いた 36 個のリソース（apply の 36 added と同じ数）を、「演習で作るアプリ」の表の役割ごとに分けた。
役割	AWS のサービス	リソース（terraform state list の名前）	数
画面の配信（CDN）	CloudFront	aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website	2
画面ファイルの保存	S3	aws_s3_bucket.website、aws_s3_bucket_public_access_block.website、aws_s3_bucket_policy.website、aws_s3_bucket_cors_configuration.website、aws_s3_object.index_html、aws_s3_object.config_js、aws_s3_object.frontend["assets/index-CcxwEGk7.css"]、aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]	8
利用者の認証	Cognito	aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]	3
API の入口	API Gateway	aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_authorizer.cognito、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_method.options["root"]・["chat"]、aws_api_gateway_integration.options["root"]・["chat"]、aws_api_gateway_method_response.options["root"]・["chat"]、aws_api_gateway_integration_response.options["root"]・["chat"]、aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]・["DEFAULT_5XX"]、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod、aws_lambda_permission.api_gateway（API Gateway から Lambda を呼ぶ許可）	18
アプリの処理	Lambda	aws_lambda_function.chat、aws_iam_role.chat_lambda（Lambda の実行ロール）	2
回答の生成	Bedrock（Nova Lite）	aws_iam_role_policy.chat_lambda_bedrock（bedrock:InvokeModel などと、共有の Bedrock のロールを引き受ける sts:AssumeRole の許可）。モデル ID は aws_lambda_function.chat の環境変数 MODEL_ID	1
ログ	CloudWatch Logs	aws_cloudwatch_log_group.chat_lambda（保持 7 日）、aws_iam_role_policy_attachment.chat_lambda_basic（ログを書く権限 AWSLambdaBasicExecutionRole）	2
		合計	36 |
| 月額試算 | 
- 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月
- 1 回あたりのトークン数：STEP 5 のログの usage の平均。入力 35、出力 223.5
- 単価（us.amazon.nova-lite-v1:0、米国東部のオンデマンド）：入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン
- 計算：20,000 ×（35 × $0.06/1M ＋ 223.5 × $0.24/1M）= 20,000 × $0.0000557 ≒ 月 $1.11 |

- AI ツールを使った箇所と、自分で確かめた範囲：構成と月額計算はAIツールを行って作成した。ただし構成はlist表示などは自身で行った。またAIツールを用いたところ以外は自身のみで行った。
- 気づき・疑問：なぜサーバーレスが楽に運用できるのかの理由は、この何を使っているかわからない環境に放り込まれる認知負債にあると気づかされた。AIがあるとはいえ、運用する側がコントロールするには多大な学習コストが必要になると分かる。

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

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-***********-us-east-1 を削除しました。
