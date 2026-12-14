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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2XHO9YYW96XPP`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T05:23:17.766000+00:00 2026/12/14/[$LATEST]ee47d42b04824ac79a56fd0e77ff7bb3 Using model: us.amazon.nova-lite-v1:0
2026-12-14T05:23:19.233000+00:00 2026/12/14/[$LATEST]ee47d42b04824ac79a56fd0e77ff7bb3 Bedrock response: {"output": {"message": {"content": [{"text": "サーバーレスは、開発者がサーバーの管理をせず、アプリケーションのコードに集中できるクラウドコンピューティングの実行モデルです。サービスプロバイダーが動的にリソースをスケーリングし、実行時にアプリケーションのバックエンドを管理します。開発者は関数やイベントトリガーにコードを書くだけで、インフラストラクチャーの運用は自動で行われます。これにより、コスト効率が向上し、アプリケーションの展開が迅速化します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 115, "totalTokens": 129, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T05:23:19.244000+00:00 2026/12/14/[$LATEST]ee47d42b04824ac79a56fd0e77ff7bb3 REPORT RequestId: 828780f2-70e5-4399-80f3-20d6604976d6    Duration: 3175.73 ms    Billed Duration: 3449 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 272.98 ms
```

- 気づき・疑問：Terraform で 36 個の AWS リソースをまとめて構築でき、事前 `plan` で作成対象と権限を確認したうえで適用できる安全性・再現性を実感した。認証なしの API 呼び出しは API Gateway（Cognito オーソライザー）で `HTTP/2 401` として遮断され、ログイン後のみ Lambda 経由で Bedrock が実行される仕組みをログとあわせて確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：基礎（デプロイしたチャットアプリの動作・公開範囲・構成・コストの整理）に加え、実装として `simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更し、`terraform plan` での差分確認・再デプロイ・同一質問での応答とログ比較・元のモデルへの切り戻しまでを実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：ブラウザから CloudFront 経由でログイン画面を開き、Cognito 仮パスワードでの初回サインインとパスワード変更後にチャット送信を行うと、Amazon Bedrock（`us.amazon.nova-lite-v1:0`）から回答が返り、CloudWatch Logs にトークン使用量と実行時間が記録されることを確認した。
  - 公開範囲：フロントエンド配信用 CloudFront は HTTPS で公開されているが、API Gateway の `/chat` エンドポイントは Cognito 認証で保護されており、未ログインの `curl` リクエストは `HTTP/2 401` で拒否される。利用ユーザーは `terraform.tfvars` の `allowed_emails` に登録した事前作成ユーザーのみに限定される。
  - 構成：静的フロントエンド（React ビルド成果物）を S3 に配置して CloudFront から配信し、認証を Cognito、API 受付を API Gateway、推論呼び出しを AWS Lambda（Python 3.14 / 128 MB / 30秒タイムアウト）＋ Amazon Bedrock で行うサーバーレス構成。Terraform の state は別途作成した暗号化済み S3 バケットで管理している。
  - 月額試算：完全サーバーレスの従量課金構成であり、常時起動サーバーを持たないためアイドル時の固定費はほぼ $0（S3 や CloudWatch Logs のわずかな保管料のみ）。今回の実測値（1質問あたり入力 14・出力 115 トークン、Lambda 128 MB・課金時間 3.45 秒）に基づくと、個人〜少人数での検証利用（月数百〜数千リクエスト規模）では各 AWS サービスの無料利用枠と Bedrock の低単価なトークン課金により、月額 $1 未満〜数ドル程度に収まる見込み。
- AI ツールを使った箇所と、自分で確かめた範囲：手順整理・コマンド確認・差分やログの読み取り補助および `answer.md` の下書き整理に AI ツール（Gemini）を使用した。実際の AWS SSO ログイン、`terraform.tfvars` 編集、`terraform plan` / `apply` / `destroy` の実行、ブラウザでのチャット応答確認、`curl` による 401 確認、CloudWatch Logs の取得、および提出ファイルにアカウント ID・メールアドレス・URL が含まれないことの確認はすべて自分の手元で実施した。
- 気づき・疑問：アプリ全体を作り直さず環境変数1か所の差分だけでモデルを切り替え、同じ質問（会話クリア後の同一入力 14 トークン）で応答時間・出力トークン数・回答の詳しさのトレードオフを実測できた。環境変数を更新した直後は Lambda の実行環境が入れ替わりコールドスタート（`Init Duration`）が再発生することもログから確認できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から軽量な `us.amazon.nova-micro-v1:0` に変更した。インフラの最小変更（Lambda 環境変数のインプレース更新のみ）でモデルを切り替えた際の応答速度・出力トークン数・回答内容の変化と、安全な切り戻し手順を確認するため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるリソースは `aws_lambda_function.chat`（`simplechat-chat`）のみで、`environment.variables["MODEL_ID"]` が `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` にインプレース更新（`~`）され、Outputs の `model_id` も同様に更新されることを確認した。
- 変更の前後の結果（同じ質問での違い）：チャット画面で「会話をクリア」したうえで同一の質問「サーバーレスとは何ですか？4行で説明してください。」を送信した。
  - 変更前（`us.amazon.nova-lite-v1:0`）：入力 14 / 出力 115 / 合計 129 トークン、Lambda Duration 3175.73 ms（Init 272.98 ms、ログ時刻差による Bedrock 応答約 1.47 秒）。4文で「関数やイベントトリガー」など具体例を含め丁寧に回答。
  - 変更後（`us.amazon.nova-micro-v1:0`）：入力 14 / 出力 87 / 合計 101 トークン、Lambda Duration 2796.40 ms（Init 356.72 ms、ログ時刻差による Bedrock 応答約 0.92 秒）。3文で要点を絞った簡潔な回答になり、出力トークン数が 28 減少し、実行時間も約 379 ms 短縮された。
- 戻し方と、戻した結果：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き戻し、`terraform plan -out=day7.tfplan` → `terraform apply day7.tfplan` を実行した。結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`、Outputs の `model_id = "us.amazon.nova-lite-v1:0"` となり、元の設定へ安全に復元できた。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
