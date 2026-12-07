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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2JX7GYFC6SAIS
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T01:37:32.397000+00:00 2026/12/07/[$LATEST]68c10911772a405b8f7f5fc8ed567fd6 Using model: us.amazon.nova-lite-v1:0
2026-12-07T01:37:33.324000+00:00 2026/12/07/[$LATEST]68c10911772a405b8f7f5fc8ed567fd6 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I help you today? If you have any questions or topics you'd like to discuss, feel free to let me know. Whether it's about science, technology, a particular subject, or something else, I'm here to assist you."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 56, "totalTokens": 58, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:37:33.337000+00:00 2026/12/07/[$LATEST]68c10911772a405b8f7f5fc8ed567fd6 REPORT RequestId: c954f056-eace-4696-ae67-1abb691bd608    Duration: 2775.32 ms    Billed Duration: 3140 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 364.58 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：基礎でモデルをus.amazon.nova-micro-v1:0へ変更
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 時刻：2026-12-07T01:37:32.397000+00:00
     - 使ったモデル：us.amazon.nova-lite-v1:0
     - トークン数：58
     - 実行時間：2775.32 ms
     - 公開範囲：terraform.tfvarsファイル内で指定したアカウントのみ使用可能．ログインしないとチャット画面が開けないほか，APIでも呼び出せない．
     - 構成：
          - 画面の配信（CDN）：`aws_cloudfront_distribution.website`
          - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`
          - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
          - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、API Gateway のメソッド・統合・デプロイ・ステージ
          - アプリの処理：`aws_lambda_function.chat`
          - 回答の生成：Lambda から Amazon Bedrock を呼び出す。呼び出す権限は `aws_iam_role_policy.chat_lambda_bedrock` で、Bedrock 自体のリソースは state にない
          - ログ：`aws_cloudwatch_log_group.chat_lambda`
     - 月額試算：利用者1000人 × 1 日 10 回 × 20 日 = 200,000 回とし，input tokenが2，output tokenが56とした場合，料金がそれぞれ$0.525/1M tokensと$4.375/1M tokensなので，$49.3/monthと分かる．
- AI ツールを使った箇所と、自分で確かめた範囲：構成の回答は，`terraform state list`の結果をAIに渡し，確認した．それ以外は自分でログやコマンドの結果から記載した． 
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルをus.amazon.nova-micro-v1:0へ変更
- plan の差分（最後の行と、変わるリソース）：`aws_lambda_function.chat` の環境変数 `MODEL_ID` が `"us.amazon.nova-lite-v1:0"` から `"us.amazon.nova-micro-v1:0"` に更新（update in-place）．この変更だけの場合，plan の最後の行は `Plan: 0 to add, 1 to change, 0 to destroy.`．
- 変更の前後の結果（同じ質問での違い）：
```text
- 質問内容：
次の条件だけを使って答えてください。外部の知識は使わないでください。

講義の予定時間は合計90分です。内訳は、導入10分、発表A 20分、発表B 25分、発表C 15分、質疑応答15分、休憩10分です。
予定時間を超える場合、変更できるのは休憩時間だけで、休憩は5分以上必要です。

予定の合計時間、90分を超える場合は超過時間、条件を満たす変更後の休憩時間と最終合計時間を、計算式つきで箇条書き3点以内に答えてください。


- 回答1（us.amazon.nova-micro-v1:0）：
予定の合計時間は90分です。この予定時間を超える場合の対応を考えてみます。

1. **予定時間を超える場合の超過時間の計算：**

- 発表A：20分

- 発表B：25分

- 発表C：15分

- 導入：10分

- 質疑応答：15分

- 休憩：10分

- 合計：10 + 20 + 25 + 15 + 15 + 10 = 95分

超過時間 = 95分 - 90分 = 5分

2. **休憩時間を変更して超過時間を調整：**

- 予定の合計時間90分を超える場合、超過時間を調整するためには休憩時間を短縮する必要があります。

- 休憩時間を5分短縮すると、90分 - 5分 = 85分になります。


3. **条件を満たす変更後の休憩時間と最終合計時間：**

- 変更後の休憩時間：5分（5分以上必要という条件を満たすため）

- 最終合計時間：90分 - 5分 = 85分

したがって、予定時間を超える場合の超過時間、変更後の休憩時間、最終合計時間は以下の通りです：

- 超過時間：5分

- 変更後の休憩時間：5分

- 最終合計時間：85分


- 回答2（us.amazon.nova-lite-v1:0）
以下の条件で計算します。

* 合計時間は90分です。

* 休憩時間は5分以上です。

* 変更できるのは休憩時間のみです。

以上の条件を満たす計算をします。

* **予定の合計時間**は、合計時間は90分です。**休憩時間**を10分から5分に変更すると、休憩時間が**5分**となり、**5分**短縮できます。

* **休憩の変更**：**10分**→**5分**、**5分**の短縮です。

* **変更後の予定時間**は**85分**となります。

以上、3点です。
```

- 戻し方と、戻した結果：戻し方
     - `terraform.tvars`で変更箇所を戻した後，`terraform plan -out=day7.tfplan`にて変更を確認し，問題なkれ場`terraform apply day7.tfplan`を実行．その後，`terraform output`から公開URLを確認すればよい．
     - モデルを戻した結果：
          - Micro は合計95分と超過5分を計算できているが，最初に「合計90分」と述べ，最後も85分としており，回答内で矛盾．
          - Lite は内訳の合計を確認せず，最初から90分としている．超過を見落とし，最後も85分と誤り．
          - どちらのモデルも計算は誤っているが，Microでは箇条書き内に項目を作り，やや冗長な回答を出力した．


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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
