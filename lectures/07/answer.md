# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
  plan のファイル（day7.tfplan）は宿題の実装で作り直して上書きしたため、代わりに作成後の設定を
  `terraform state show -no-color aws_lambda_function.chat` で表示し、STEP 3 の手順 5 と同じ sed でアカウント ID とメールアドレスを伏せたものを貼る。
  plan の時点で `(known after apply)` だった値（arn・logging_config など）も、ここでは実際の値になっている。

```text
# aws_lambda_function.chat:
resource "aws_lambda_function" "chat" {
    architectures                  = [
        "x86_64",
    ]
    arn                            = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat"
    code_sha256                    = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    code_signing_config_arn        = null
    description                    = null
    filename                       = "./.build/chat_lambda.zip"
    function_name                  = "simplechat-chat"
    handler                        = "index.lambda_handler"
    id                             = "simplechat-chat"
    image_uri                      = null
    invoke_arn                     = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/invocations"
    kms_key_arn                    = null
    last_modified                  = "2026-12-05T05:29:21.626+0000"
    layers                         = []
    memory_size                    = 128
    package_type                   = "Zip"
    publish                        = false
    qualified_arn                  = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST"
    qualified_invoke_arn           = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST/invocations"
    region                         = "us-east-1"
    reserved_concurrent_executions = -1
    response_streaming_invoke_arn  = "arn:aws:apigateway:us-east-1:lambda:path/2021-11-15/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/response-streaming-invocations"
    role                           = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-chat-lambda-role"
    runtime                        = "python3.14"
    signing_job_arn                = null
    signing_profile_version_arn    = null
    skip_destroy                   = false
    source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    source_code_size               = 4171
    source_kms_key_arn             = null
    tags                           = {}
    tags_all                       = {
        "Environment" = "Dev"
        "ManagedBy"   = "Terraform"
        "Project"     = "simplechat"
    }
    timeout                        = 30
    version                        = "$LATEST"

    environment {
        variables = {
            "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
        }
    }

    ephemeral_storage {
        size = 512
    }

    logging_config {
        application_log_level = null
        log_format            = "Text"
        log_group             = "/aws/lambda/simplechat-chat"
        system_log_level      = null
    }

    tracing_config {
        mode = "PassThrough"
    }
}
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2TT2NSGZ8VEZY
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T05:37:36.411000+00:00 2026/12/05/[$LATEST]81fbd5ef5ef04af29b5b5c7f14ed6d46 Using model: us.amazon.nova-lite-v1:0
2026-12-05T05:37:39.598000+00:00 2026/12/05/[$LATEST]81fbd5ef5ef04af29b5b5c7f14ed6d46 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大きな言語モデルの能力を調整したり、新しいタスクに適応させるための技術です。…（回答本文は省略）…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 416, "totalTokens": 433, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T05:37:39.612000+00:00 2026/12/05/[$LATEST]81fbd5ef5ef04af29b5b5c7f14ed6d46 REPORT RequestId: e6253243-47c8-46cc-ad0c-b541ed5bd5e5      Duration: 5015.58 ms    Billed Duration: 5362 ms        Memory Size: 128 MB     Max Memory Used: 90 MB    Init Duration: 345.65 ms
```

- 気づき・疑問：
  - 自分のアカウントの Bedrock が使え、共有の Bedrock への切り替えは起きなかった（STEP 1 の converse で返事が返り、ログに Switching の行もない）。
  - 回答の中の `###` や `####` が、画面では記号のまま表示された。モデルは Markdown で書いているが、画面が Markdown を変換していない（宿題の実装で扱った）。
  - 入力が 17 トークンしかなく、質問文だけが送られていて、システムプロンプト（役割や表示形式の指示）がないと分かった。
  - 実行時間 5.0 秒のうち、約 3.2 秒が Bedrock の応答待ちだった（Using model から Bedrock response まで）。初回の起動（Init Duration）は 0.35 秒。
  - ログインせずに API を呼ぶと 401 になり、この場合 Lambda は呼ばれないのでログにも出ない。認証を API Gateway の段階で止めている。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
  演習の STEP 5 までを終え、ログ・公開範囲・構成・月額試算を記録した（基礎）。
  そのあと、回答の Markdown が記号のまま表示される問題を直すため、画面（App.jsx）を 1 か所変更して再デプロイし、元に戻した（実装）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 14:37（日本時間）に画面から「LoRAとはなんですか？できれば中学生にもわかるように教えてください。」と質問し、回答が返った。
    ログでは、モデル us.amazon.nova-lite-v1:0、入力 17 ／出力 416 トークン、実行時間 5,015 ms（課金 5,362 ms）、メモリ 128 MB 中 90 MB 使用。
  - 公開範囲：
    - 画面の URL（CloudFront）：URL を知っていれば誰でも画面のファイル（HTML・JS）を読み込めるが、ログインしないとチャットは使えない。
      S3 のバケットは一般公開を禁止しており、CloudFront（Origin Access Control）からだけ読める。
    - API：URL には誰でもアクセスできるが、Cognito のトークンがないと API Gateway が 401 を返す（ログイン前の curl で確認）。
      Lambda は API Gateway からだけ呼べる（aws_lambda_permission）。
    - サインアップ：画面からはできない。ログインできるのは、terraform.tfvars の allowed_emails に書いたアドレス（Terraform が Cognito に登録したユーザー）だけ。
    - ログインしないとできないこと：質問の送信と回答の取得（Lambda と Bedrock の呼び出し）。
  - 構成（terraform state list の 36 リソース。data. で始まる 8 行は読み取りだけで、作るリソースには含まない）：

    | 役割 | サービス | 主なリソース |
    |---|---|---|
    | 画面の配信 | CloudFront | aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website |
    | 画面ファイルの保存 | S3 | aws_s3_bucket.website と設定（public_access_block・bucket_policy・cors_configuration）、画面のファイル 4 つ（index_html・config_js・CSS・JS） |
    | 利用者の認証 | Cognito | aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0] |
    | API の入口 | API Gateway | aws_api_gateway_rest_api.chatbot ほか 17 個（/chat の POST、CORS 用の OPTIONS、authorizer.cognito、stage.prod など） |
    | アプリの処理 | Lambda | aws_lambda_function.chat、aws_lambda_permission.api_gateway |
    | 回答の生成 | Bedrock | aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock（Bedrock を呼ぶ権限。Bedrock 自体は作らない） |
    | ログ | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda、aws_iam_role_policy_attachment.chat_lambda_basic |

  - 月額試算（推論）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回あたり入力 17 トークン、出力 416 トークン（STEP 5 のログ）。
    - 単価：Amazon Nova Lite（us.amazon.nova-lite-v1:0）、Standard Tier、米国東部（バージニア北部）
      入力 $0.06／100 万トークン、出力 $0.24／100 万トークン（2026-12-05 に Amazon Bedrock の料金ページで確認）。
    - 計算：20,000 ×（17 × 0.06 ＋ 416 × 0.24）／ 1,000,000 ≒ 20,000 × $0.000101 ≒ 月 約 $2.02
    - 注意：会話を続けると、それまでのやり取りが毎回の入力に含まれる。同じ長さの質問と回答で 5 往復すると、入力は合計約 4,400 トークンになる。
      また、費用のほとんどは出力側で、回答を短くするほうが効く。Nova Pro（入力 $0.80、出力 $3.20）にすると、同じ前提で月 約 $27 になる。
      Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：
  手順の確認、ログの読み取り、構成の対応表、月額の計算、実装の App.jsx の変更案に AI（Claude）を使った。
  コマンドの実行結果、画面での動作（変更前・変更後・戻した後）、401 の確認、plan の差分、単価（料金ページの Standard Tier の表）は自分で確かめた。
  AI は最初、別の料金区分の表の値と取り違えかけたので、料金ページで行と区分を確認した。
- 気づき・疑問：
  - plan に destroy が出ても、すぐに危険とは限らない。実装では古いビルドのファイルを消すだけの意図した削除だった。
    削除されるのが何かを確かめ、ほかのリソースに影響がないことを読むのが大事だと分かった。
  - 費用のほとんどは出力トークンで、利用者の使い方（長い説明を頼むなど）で大きく変わる。モデルを Nova Pro にすると、同じ前提で約 13 倍になる。
  - 表示は直せたが、回答の中身は「LoRA は大きなモデルを小さくする技術」という誤りを、別の実行でも繰り返していた。
    このアプリは用語集や講義資料を参照していない。正しさを上げるには、第5回の RAG のように資料を参照させる必要がある。
  - 疑問：Lambda で資料の検索まで行うと、費用と応答時間はどう変わるか。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  演習で、回答の中の `###` や `####` が画面に記号のまま表示された。モデルは Markdown で回答しているが、
  画面（simplechat/frontend/src/App.jsx）は回答を改行ごとに `<p>` で区切って表示しているだけだったため。
  回答（assistant）だけを react-markdown で Markdown として表示するように変更した（`npm install react-markdown@^10`）。
  react-markdown は既定で生の HTML を表示しないので、LLM の出力に HTML が混ざっても実行されない。利用者の質問は今までどおり表示する。
- plan の差分（最後の行と、変わるリソース）：
  Plan: 1 to add, 1 to change, 1 to destroy.
  - aws_s3_object.frontend["assets/index-CYFpDAYK.js"] will be created（新しいビルドの JS）
  - aws_s3_object.frontend["assets/index-Y9S7VBKr.js"] will be destroyed（because key ["assets/index-Y9S7VBKr.js"] is not in for_each map）
  - aws_s3_object.index_html will be updated in-place（新しい JS のファイル名を読み込む）

  ビルドの JS はファイル名に中身のハッシュが付き、frontend_upload.tf はビルドのフォルダにあるファイルの一覧（for_each）から S3 のオブジェクトを作るため、
  JS が新しい名前で作成され、一覧から外れた古い JS が削除される。削除は古いビルドのファイルだけで、Lambda・Cognito・CloudFront などに変更はないことを確かめてから適用した。
  Apply complete! Resources: 1 added, 1 changed, 1 destroyed.
- 変更の前後の結果（同じ質問での違い）：
  質問「LoRAとはなんですか？できれば中学生にもわかるように教えてください。」
  - 変更前：「### 中学生にもわかるように説明すると」「#### 1. 大きな言語モデルとは？」のように、見出しの記号がそのまま表示された。
  - 変更後：「中学生向けの説明」「さらに詳しく」が見出しとして大きな太字で表示され、番号付きのリストや太字も整形された。

  ただし、変更後の回答は「LoRA は大きなモデルを小さくして、簡単に使えるようにする技術」と説明しており、第2回で学んだ内容
  （元の重みを固定し、小さな差分だけを学習する）とは違う。表示は直ったが、中身の正しさは別の問題で、このアプリは用語集や資料を参照していない。
- 戻し方と、戻した結果：
  `git checkout -- simplechat/frontend/src/App.jsx simplechat/frontend/package.json simplechat/frontend/package-lock.json` でコードを戻し、
  `npm ci` と `npm run build` でビルドし直してから plan・apply した。
  Plan: 1 to add, 1 to change, 1 to destroy.
  - aws_s3_object.frontend["assets/index-CYFpDAYK.js"] will be destroyed
  - aws_s3_object.frontend["assets/index-Y9S7VBKr.js"] will be created
  - aws_s3_object.index_html will be updated in-place

  Apply complete! Resources: 1 added, 1 changed, 1 destroyed.
  変更のときとちょうど逆向きの差分になり、作り直された JS は元と同じ index-Y9S7VBKr.js だった（同じコードからは同じファイルができる）。
  画面も元に戻り、同じ質問で「### 詳しい説明：」「**AIモデルの大きさと学習**」のように、見出しや太字の記号がそのまま表示されることを確かめた。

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

- 片付けの状況：後で行う（予定の時期：2026-12-05 中。提出後に片付けて、この欄を書き直して push する）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
