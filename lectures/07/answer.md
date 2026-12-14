# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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

- STEP 4 の apply の最後の行： `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`： `E2DE1ID8IQZEH7`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T02:13:25.577000+00:00 2026/12/14/[$LATEST]ed574a3f627f4d22a27fa154b7746c13 Using model: us.amazon.nova-lite-v1:0
2026-12-14T02:13:26.747000+00:00 2026/12/14/[$LATEST]ed574a3f627f4d22a27fa154b7746c13 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、何でもどうぞ。日本語でお話しすることもできますよ。何か特定のことを調べたいですか、それとも何か特別なプロジェクトを手伝いたいですか？ご相談ください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 59, "totalTokens": 61, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T02:13:26.756000+00:00 2026/12/14/[$LATEST]ed574a3f627f4d22a27fa154b7746c13 REPORT RequestId: 925926e5-fff0-4220-a87c-f5a61695f0dd    Duration: 2927.17 ms    Billed Duration: 3284 ms     Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 355.97 ms
2026-12-14T02:13:44.997000+00:00 2026/12/14/[$LATEST]ed574a3f627f4d22a27fa154b7746c13 Using model: us.amazon.nova-lite-v1:0
2026-12-14T02:13:48.498000+00:00 2026/12/14/[$LATEST]ed574a3f627f4d22a27fa154b7746c13 Bedrock response: {"output": {"message": {"content": [{"text": "人生とは、非常に広範で複雑な概念であり、その定義は人によって異なります。しかし、いくつかの一般的な視点を紹介します。\n\n1. **生物学的な観点**：\n   - 人生は生命の旅であり、誕生から死に至るまでの一連のプロセスです。生物学的には、成長、発達、生殖、そして老衰が人生のサイクルを形成します。\n\n2. **哲学的な観点**：\n   - 人生は存在の意味や目的を探求することです。人生に目的があるのか、それとも私たち自身が目的を創造するのか、といった問いが哲学的に議論されます。\n\n3. **心理学的な観点**：\n   - 心理学では、人生は個人の経験や感情、認識を通じて形成されるプロセスと捉えられます。心理的幸福や自己実現が人生の目標の一つとして挙げられます。\n\n4. **社会学的な観点**：\n   - 人生は社会的コンテキストの中で形成されます。家族、友人、文化、社会制度などが個人の人生に影響を与えます。\n\n5. **宗教的・精神的観点**：\n   - 多くの宗教や精神的信念体系では、人生は神聖な旅であり、魂の成長や精神的発達の過程とされます。人生は生死を超えた何かの試練や目的の一部として捉えられることが多いです。\n\n人生を理解するには、これらの異なる視点を総合的に考慮することが重要です。人生は多面的であり、個人によってその意味や価値が異なります。自分自身が人生にどのような意味を見出すか、そしてどのように生きるかは、あなた次第です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 74, "outputTokens": 409, "totalTokens": 483, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T02:13:48.500000+00:00 2026/12/14/[$LATEST]ed574a3f627f4d22a27fa154b7746c13 REPORT RequestId: f12c4e5d-cecc-4210-b30d-3c3029244f5f    Duration: 3503.65 ms    Billed Duration: 3504 ms     Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

- Terraformを使うことで、インフラの構成やデプロイ手順をコードとしてGitに残せる
- AWS CLIを使うことで、ローカルからBedrockなどのAWSサービスを操作・実行できる

## 宿題

<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装に取り組んだ場合だけ書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方（実際に戻した場合はその結果）：

### 発展1 の記録

<!-- 発展1 に取り組んだ場合だけ書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：

### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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
