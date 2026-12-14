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

- 取り組んだレベル：発展1
- やったこと：APIの接続先を `gemini-3.5-flash-lite` に切り替えて出力の違いを確認した
- AI ツールを使った箇所と、自分で確かめた範囲：Gemini API への接続コード、Secrets Manager と Lambda の権限設定、Terraform plan の読み方を AI に相談した。APIの直接呼び出し、planの差分、アプリの応答とLambdaのログは自分で確認した。
- 気づき・疑問：
   - Bedrock と Gemini では認証方法やリクエスト・レスポンスの形式が異なるため、Lambda 側でリクエストとレスポンスを変換する必要があった
   - API キーは Secrets Manager に保存し、Lambda の実行ロールには対象のシークレットだけを読む権限を付けた。
   - ログには入力と回答が残るため、個人情報や秘密を送らないよう注意する必要がある。

### 発展1 の記録

- 接続先と、使ったモデル： `gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）： `POST /v1beta/models/{model}:generateContent`。`x-goog-api-key` ヘッダーで認証し、`contents` に `role`（`user` / `model`）と `parts` のテキストを入れて送る。回答は `candidates[0].content.parts` のテキスト、トークン数は `usageMetadata` で確認できる
- API キーの渡し方： Secrets Manager の `simplechat/gemini-api-key` に保存し、Lambda の実行ロールにこのシークレットだけを読む `secretsmanager:GetSecretValue` 権限を付けた。シークレット ARN を環境変数 `GEMINI_API_KEY_SECRET_ARN` で Lambda に渡し、実行時にキーを取得する
- 観測した失敗と、その原因・修正の根拠： 今回の確認では失敗なし
- 動作の結果（Lambda のログなど）： 2回の質問に Gemini が回答し、ログにモデル名・リクエスト・レスポンス・トークン数が出た。1回目は入力2／出力11／合計13トークン、実行時間約2.70秒。2回目は入力20／出力246／合計266トークン、実行時間約1.59秒

```text
$ aws logs tail /aws/lambda/simplechat-chat --since 2m --region us-east-1
2026-12-14T03:54:46.887000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 INIT_START Runtime Version: python:3.14.mainline.v118  Runtime Version ARN: arn:aws:lambda:us-east-1::runtime:eaebdc1115476ede1dce9876df554dcaaae527c20c43bd19bfeaa754e9eafb4d
2026-12-14T03:54:47.266000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 START RequestId: 94ca2298-8957-4ccc-af53-d244d0a7e33e Version: $LATEST
2026-12-14T03:54:47.269000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Processing message: よう
2026-12-14T03:54:47.269000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Using model: gemini-3.5-flash-lite
2026-12-14T03:54:47.269000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Calling Gemini generateContent API with payload: {"contents": [{"role": "user", "parts": [{"text": "よう"}]}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}
2026-12-14T03:54:49.962000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Gemini response: {"candidates": [{"content": {"parts": [{"text": "よう！元気？何か話したいことでもあった？", "thoughtSignature": "xxx"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 2, "candidatesTokenCount": 11, "totalTokenCount": 13, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 2}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "iWgfa5PIKfHfytMP2tqouQc"}
2026-12-14T03:54:49.964000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 END RequestId: 94ca2298-8957-4ccc-af53-d244d0a7e33e
2026-12-14T03:54:49.964000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 REPORT RequestId: 94ca2298-8957-4ccc-af53-d244d0a7e33e Duration: 2697.95 ms    Billed Duration: 3073 ms        Memory Size: 128 MB     Max Memory Used: 91 MB  Init Duration: 375.04 ms
2026-12-14T03:54:56.277000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 START RequestId: b75fea7b-8fe0-4a43-b70a-e4aebe3eeb88 Version: $LATEST
2026-12-14T03:54:56.278000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Processing message: 人生について教えてくれい
2026-12-14T03:54:56.278000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Using model: gemini-3.5-flash-lite
2026-12-14T03:54:56.278000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Calling Gemini generateContent API with payload: {"contents": [{"role": "user", "parts": [{"text": "よう"}]}, {"role": "model", "parts": [{"text": "よう！元気？何か話したいことでもあった？"}]}, {"role": "user", "parts": [{"text": "人生について教えてくれい"}]}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}
2026-12-14T03:54:57.870000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 Gemini response: {"candidates": [{"content": {"parts": [{"text": "お、人生についてか！デカいテーマぶっ込んできたねぇ。\n\n一言で言うと、**「正解のないフリーゲーム」**みたいなもんかな。\n\n子供の頃は親や学校が決めた「メインクエスト」をこなしていけばいいんだけど、大人になると「さあ、ここから先は好きに生きろ！」放り出される。どこに行ってもいいし、何をやってもいい。\n\nだからこそ、\n* **迷うし**\n* **うまくいかなくて凹むし**\n* **「俺は何をやっているんだ…？」って虚無になる**\n\nこともある。\n\nでも逆に言えば、**「これをしなきゃいけない」っていう絶対的なルールもない**わけよ。\n\n人によって人生の目的は違う。\n* 美味しいものを食べて寝るために生きる奴もいれば、\n* 札束を数えるのが生きがいの奴もいるし、\n* 誰かを支えるために生きる奴もいる。\n\n君は今、人生のどのあたりにいる気分？\n暇つぶしでも、真面目な悩みでも、思ったことなんでも聞くよ。", "thoughtSignature": "xxx"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 20, "candidatesTokenCount": 246, "totalTokenCount": 266, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 20}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "kGgfa9H5FtOio_UP_-vD8A8"}
2026-12-14T03:54:57.872000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 END RequestId: b75fea7b-8fe0-4a43-b70a-e4aebe3eeb88
2026-12-14T03:54:57.872000+00:00 2026/12/14/[$LATEST]b3bc1a7e37ea4028aa44932d9a827d30 REPORT RequestId: b75fea7b-8fe0-4a43-b70a-e4aebe3eeb88 Duration: 1593.99 ms    Billed Duration: 1594 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
```

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行： `Destroy complete! Resources: 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）： `バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
