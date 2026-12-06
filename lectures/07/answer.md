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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1Z24DTJBCNF74`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T02:13:22.027000+00:00 2026/12/06/[$LATEST]05a0d5bc0d82450d8eaf4f6cb0115fe4 Using model: us.amazon.nova-lite-v1:0
2026-12-06T02:13:22.960000+00:00 2026/12/06/[$LATEST]05a0d5bc0d82450d8eaf4f6cb0115fe4 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントというAIチャットボットです。あなたの質問に答え、情報を提供したり、対話を楽しんだりするのが私の役割です。何か質問や話したいことがありましたら、どうぞお気軽にお尋ねください。喜んでお手伝いします！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 68, "totalTokens": 78, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T02:13:22.968000+00:00 2026/12/06/[$LATEST]05a0d5bc0d82450d8eaf4f6cb0115fe4 REPORT RequestId: e65e5c51-7bba-48c5-8b78-7969dd63d9dc    Duration: 2748.46 ms    Billed Duration: 3117 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 367.59 ms
2026-12-06T02:19:51.263000+00:00 2026/12/06/[$LATEST]5c3fa28b95934dd485d17736dfd486d7 Using model: us.amazon.nova-lite-v1:0
2026-12-06T02:19:52.229000+00:00 2026/12/06/[$LATEST]5c3fa28b95934dd485d17736dfd486d7 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need help with something, feel free to ask. Whether it's about a specific topic, a task you're working on, or just a friendly chat, I'm here to help!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 83, "outputTokens": 56, "totalTokens": 139, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T02:19:52.244000+00:00 2026/12/06/[$LATEST]5c3fa28b95934dd485d17736dfd486d7 REPORT RequestId: 612458b3-5e7d-4f68-9a1d-1f2ec4671af1    Duration: 2927.99 ms    Billed Duration: 3313 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 384.44 ms
```

- 気づき・疑問：２回目のトークンが83に増えておりこれは、会話の履歴も送っているためと考えられる。また２回質問したがどちらも起動準備が走っており、会話の間が開いた場合には休止していることが分かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装
- やったこと：手元（WSL）で演習 STEP 1〜5 を行い、基礎の4項目（動作・公開範囲・構成・月額試算）を記録した。実装では、モデルを Nova Lite から Nova Micro に変えて同じ質問で比べ、Lite に戻した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**（STEP 5 のログ。時刻は UTC、括弧内は日本時間）

| | 時刻 | モデル | 入力トークン | 出力トークン | 実行時間（Duration） | 課金時間 | 起動準備（Init） |
|---|---|---|---|---|---|---|---|
| 1回目 | 02:13:22（11:13） | us.amazon.nova-lite-v1:0 | 10 | 68 | 2,748 ms | 3,117 ms | 368 ms |
| 2回目 | 02:19:52（11:19） | us.amazon.nova-lite-v1:0 | 83 | 56 | 2,928 ms | 3,313 ms | 384 ms |

- 2回目の入力が増えたのは、画面が1回目の質問と答えも一緒に送るため（10＋68＝78 に新しい質問が加わって 83）
- 2回とも Init Duration があり、どちらもコールドスタートだった（間が約6分あいた）
- メモリは 128 MB のうち 90 MB を使用

**公開範囲**

| 入口 | 誰が使えるか | 確かめたこと |
|---|---|---|
| 画面の URL（CloudFront） | 誰でも開ける。ただし配られるのはログイン画面などの静的ファイルだけ。HTTP は HTTPS に転送される | `viewer_protocol_policy = "redirect-to-https"` |
| 画面ファイルの S3 | 直接は誰も読めない。CloudFront からだけ読める | 公開ブロック4項目が true、Origin Access Control |
| API（API Gateway） | Cognito でログインしてトークンを持つ人だけ。ログインなしで送ると 401 | `curl` の結果 `HTTP/2 401`、`authorization = "COGNITO_USER_POOLS"` |
| サインアップ | 誰もできない。tfvars の `allowed_emails` に書いたアドレスに、管理者側から招待が送られるだけ | `AllowAdminCreateUserOnly = True`（describe-user-pool で確認） |

- ログインしないとできないこと：質問を送って答えをもらうこと（API の呼び出し）。画面を開くことはできるが、チャットは使えない
- CORS の下準備（OPTIONS）だけは認証なし（`authorization = "NONE"`）。中身を返さない応答なので、Bedrock は呼ばれない

**構成**（`terraform state list` の 36 リソース＋データソース 8）

| 役割 | AWS | リソース |
|---|---|---|
| 画面配信 | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイル | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（css・js の2つ） |
| 認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API 入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_gateway_response.cors[...]`（2つ）、OPTIONS 用の `method`・`integration`・`integration_response`・`method_response`（各2つ） |
| 処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway からの呼び出しを許可）、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 生成 | Bedrock（Nova Lite） | Bedrock 自体は作らない。呼ぶ権限だけ `aws_iam_role_policy.chat_lambda_bedrock`（InvokeModel・InvokeModelWithResponseStream、共有ロールへの AssumeRole） |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

- `data.` で始まる8つ（`data.archive_file.chat_lambda` など）は、作るものではなく、読み取って使う値（Lambda の zip 化、アカウント ID、既存のキャッシュ設定など）

**月額試算**

前提
- 質問数：利用者 100 人 × 1 日 10 回 × 20 日 ＝ **20,000 回／月**（problem.md の例のまま）
- 1回のトークン数：STEP 5 の2回の平均。**入力 46.5・出力 62**
- Lambda の課金時間：2回の平均 3,215 ms、メモリ 128 MB（0.125 GB）
- 画面の読み込み：1人1日1回 ＝ 2,000 回／月。1回あたり約 250 KB（ビルド結果の gzip 後の合計）、リクエスト4件（html・css・js・config.js）
- 単価は us-east-1・オンデマンド（12-06 に確認）。Bedrock は AWS の価格 API（`aws pricing get-products`）、ほかは各サービスの料金ページ。CloudFront は利用者が日本にいるとして日本の単価

| サービス | 計算 | 月額（無料枠を引く前） |
|---|---|---|
| Bedrock Nova Lite | 20,000 ×（46.5 × $0.06 ＋ 62 × $0.24）÷ 100万 | **$0.35** |
| Lambda | リクエスト 20,000 × $0.20／100万 ＝ $0.004、実行 20,000 × 3.215 秒 × 0.125 GB ＝ 8,038 GB秒 × $0.0000166667 ＝ $0.134 | $0.14 |
| API Gateway（REST） | 20,000 × $3.50／100万（OPTIONS も数えると 40,000 回で $0.14） | $0.07〜$0.14 |
| CloudFront | 転送 2,000 × 0.25 MB ＝ 約 0.49 GB × $0.114 ＝ $0.056、リクエスト 8,000 × $0.012／1万 ＝ $0.01 | $0.07 |
| CloudWatch Logs | 1回約 2 KB と仮定 → 約 0.04 GB × $0.50 | $0.02 |
| S3 | 保存約 1 MB、読み出しはほぼ CloudFront のキャッシュ | $0.01 未満 |
| Cognito（Essentials） | 月のアクティブユーザー 100 × $0.015 | $1.50 |
| **合計** | | **約 $2.2** |

- 推論（Bedrock）は **$0.35／月**。講義の例（入力 2,000・出力 500 トークンで $4.80）より小さいのは、今回の質問が短く、会話も2往復だけだったため。会話を続けるほど入力が積み上がるので、実際はこれより増える
- 無料利用枠：Cognito は月 10,000 MAU まで、Lambda は月 100万リクエスト・40万 GB秒、CloudFront は月 1 TB・1,000万リクエスト、CloudWatch Logs は月 5 GB まで無料（いずれも料金ページの記載）。API Gateway は新規アカウントの12か月だけ月 100万回。枠内に収まれば、実際に払うのはほぼ Bedrock だけになる
- 今回作ったものの中では、Bedrock 以外で一番大きいのは Cognito。ただし無料枠に収まる
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 自分で行ったこと：STEP 1〜5 のコマンドの実行（AWS のログイン、tfvars の記入、init・plan・apply、画面へのログインと質問、curl、ログの表示）。演習の「気づき・疑問」
  - AI（Claude Code）が行ったこと：手順の説明。AWS CLI・Terraform の導入と state 用バケットの初回作成（後で自分でもスクリプトを実行）。answer.md の演習欄の記入（値は自分の画面・ログから）。基礎の記録の下書き（Cognito の設定確認、料金ページ・価格 API での単価の確認、月額の計算）。実装の記録の下書き（Micro の単価の確認、前後比較の表と費用の計算）。実装の tfvars の書き換え・plan・apply・質問・ログの表示・Lite への戻しは自分で行った
  - 自分で確かめた範囲：AI に確認してもらった後に、自分で一通りコマンドを打って確認した。401 も curl で確認し、表の値も実際の目で確認した。
- 気づき・疑問：planからapplyまでの流れが分かった。モデルを変えても入力トークンはほぼ同じだったが、出力はMicroのほうが長く、応答時間は短くなったことを確認できた。内容については、それほどの差は感じなかった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。1行の変更で plan の差分が1か所に絞られ、戻すのも1行で済むため。また、モデルを安いものに替えたときに、答え・速さ・費用がどう変わるかを見たかった
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` だけで、作り直しではなくその場で書き換え（update in-place）。中身は環境変数 `MODEL_ID` の1つだけ。Lambda の Bedrock 権限はモデルを限定していない（`Resource = "*"`）ので、権限の追加は不要だった

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

- 変更の前後の結果（同じ質問での違い）：質問は「Terraform の plan と apply の違いを3行で説明して」。毎回、画面の「会話をクリア」を押してから送り、履歴が入力に入らないようにした

| | 時刻（UTC） | モデル | 入力 | 出力 | 実行時間 | 起動準備 | 答えの形 |
|---|---|---|---|---|---|---|---|
| 変更前 | 03:07:59 | Nova Lite | 17 | 72 | 752 ms | なし | 3文の段落 |
| 変更後1回目 | 03:12:34 | Nova Micro | 16 | 92 | 2,915 ms | あり（398 ms） | 4文の段落（「つまり〜」のまとめが加わる） |
| 変更後2回目 | 03:15:26 | Nova Micro | 16 | 86 | 612 ms | なし | 番号付きの3行 |

  - 変更後の1回目は、設定の変更で Lambda が新しい実行環境で起動し直した（ログの `[$LATEST]` の後ろの ID が変わり、Init Duration が出た）。速さは、温まった状態どうし（752 ms と 612 ms）で比べた。Micro のほうが速かったが、1回ずつなので傾向として見るにとどめる
  - 答えはどちらも内容は正しい。Micro は2回とも Lite より出力が長く、1回目は「3行で」をはみ出した。同じモデル・同じ質問でも、答えの形は毎回変わった
  - 単価（AWS の価格 API、us-east-1、100万トークンあたり）：Lite は入力 $0.06・出力 $0.24、Micro は入力 $0.035・出力 $0.14 で、Micro は Lite の約6割
  - 1回あたりの費用：Lite（17・72）は約 $0.0000183、Micro（16・92）は約 $0.0000134 で約7割。単価ほど下がらないのは、Micro の答えが長かったため。費用の大半は出力なので、答えの長さが効く
  - 基礎の月額試算の前提（20,000回、入力 46.5・出力 62）で計算すると、推論は Lite $0.35 → Micro $0.21。ただし、Micro の答えが長めになるなら差は縮まる
  - 先に「会話をクリア」せずに Lite へ質問したときは、それまでの会話が入力に入り、入力が 160 トークンになった（クリア後は 17）
- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き直し（このファイルは Git に入っていないので、`git restore` ではなく手で戻す）、`terraform plan -out=day7.tfplan` で `MODEL_ID` が micro → lite に戻る差分を確かめてから `terraform apply day7.tfplan`。戻したあと画面で質問し、ログに `Using model: us.amazon.nova-lite-v1:0`（03:21:48 UTC）が出たことを確認した。このときも `[$LATEST]` の後ろの ID が変わり、新しい実行環境になっていた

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
