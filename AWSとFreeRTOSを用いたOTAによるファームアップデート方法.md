# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 3 本 
    * LANケーブル(インターネット接続可能なネットワークに接続されていること) × 1 本
    * [USB-シリアル変換 PMODモジュール](https://store.digilentinc.com/pmod-usbuart-usb-to-uart-interface/) × 1 台
    * Windows PC × 1 台
        * Windows PC にインストールするツール
            * [e2 studio 2020-04](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
                * 初回起動時に時間がかかることがある
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.01以降
            * [Tera Term](https://osdn.net/projects/ttssh2/) 4.105で動作確認済み
                * [シリアル接続における高速なファイル転送](https://ttssh2.osdn.jp/manual/4/ja/setup/teraterm-trans.html#FileSendHighSpeedMode) を OFF にする
                    * Tera Term -> 設定 -> 設定の読み込み -> TERATERM.INI を テキストエディタで開く -> 設定を変更 -> 保存 -> Tera Term再起動

# 前提条件
* FreeRTOSチュートリアル [デバイスをAWS IoTに登録する](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B) を完了すること
    * 自分のAWSアカウントのIoTエンドポイントの文字列が入手出来ていること
        * 例: a164xxxxxxxxxx-ats.iot.ap-northeast-1.amazonaws.com
    * 自分のRX72N Envision Kit用の「モノの名前」の文字列が入手出来ていること
        * 例: rx72n_envision_kit
    * 自分のRX72N Envision Kit用の「モノ」がAWSにアクセスするための証明書/パブリックキー/プライベートキーのファイルが入手出来ていること
* [FreeRTOS 無線による更新](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/freertos-ota-dev.html) の各前提条件を完了すること
    * ここでは各項目における実際の操作について2020/06/14時点の注意事項を中心に紹介する

# キーワード
* [FreeRTOS 無線による更新](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/freertos-ota-dev.html) では以下キーワードが出てくる
* キーワードに対し入力が求められる名前や、予めアカウント毎に決まっている値がある
* テキストエディタにキーワードを張り付けておき、手順を進める毎にその名前や値を列挙しておくとよい
* 特にアクセスポリシー用のコードには、これらキーワードを代名詞とした状態で解説されており、ポリシー適用前に自力でコード書き換えが必要である
* 本稿ではキーワードに対し以下のように名前や値を定義する
* 各項で名前入力が求められた場合、ここで定義する名前を入力するとよい
```
AWSアカウントID: 211xxxxxxxxx (x=伏字)
IAMユーザ: rx72n-envision-kit
S3バケット: rx72n-envision-kit
OTAサービスロール: rx72n-envision-kit-ota
OTAサービスロースIAMアクセスポリシー: rx72n-envision-kit-ota-iam
OTAサービスロースS3バケットアクセスポリシー: rx72n-envision-kit-ota-s3
OTAユーザーポリシー: rx72n-envision-kit-ota-user-policy
IAMユーザコード署名オペレーションアクセスポリシー：rx72n-envision-kit-iam-code-signer
```

# AWSアカウントIDの調べ方
* [IAMコンソール](https://console.aws.amazon.com/iam/home) にて画面左下に表示されている数列がAWSアカウントID

# [FreeRTOS 無線による更新](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/freertos-ota-dev.html) の各前提条件
* [更新を保存する Amazon S3 バケットを作成する](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/dg-ota-bucket.html)
    * 5.「[Next (次へ)] を選択して、デフォルトのアクセス許可を受け入れます。」については特に設定項目なし
* [OTA 更新サービスロールを作成する](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/create-service-role.html)
    * 7.「[Next: Tags (次の手順: タグ)] を選択します。」の前に「[Next: Access Control (次の手順: アクセス制限)] 」が必要なようだがここでは何も設定しなくてよい
* [OTA ユーザーポリシーの作成](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/create-ota-user-policy.html)
    * 予めIAMユーザを登録しておく必要がある
        * [IAMコンソール](https://console.aws.amazon.com/iam/home) にて「ユーザ」を選択し「ユーザを追加」ボタンを押す
        * IAMユーザ名は rx72n-envision-kit とする
        * アクセスの種類で「プログラムによるアクセス」を選んでおく
        * 他はデフォルトでOK
        * あとは [OTA ユーザーポリシーの作成](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/create-ota-user-policy.html) に従って進めていく
* [コード署名証明書の作成](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/ota-code-sign-cert.html)
    * ルネサスはRX65NにてOTA込みの認証を取得中であり、まだAWS公式に紹介記事やAWS上の設定項目に現れない
    * [カスタムハードウェアのコード署名証明書の作成](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/ota-code-sign-cert-other.html) の項目に従って署名証明書の作成とAWS Certificate Managerへの登録を実施する
        * [署名証明書の作成](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#openssl%E3%81%A7%E3%81%AEecdsasha256%E7%94%A8%E3%81%AE%E9%8D%B5%E3%83%9A%E3%82%A2%E7%94%9F%E6%88%90%E6%96%B9%E6%B3%95)
            * RX72N Envision Kit用に作成済のサンプルを用意した: [link](https://github.com/renesas/rx72n-envision-kit/tree/master/sample_keys)
        * [カスタムハードウェアのコード署名証明書の作成](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/ota-code-sign-cert-other.html) では AWS Certificate Manager へ証明書の登録方法としてコマンドラインが紹介されているが、AWS IoT Coreの画面上からもインポート可能なため、ここでは何もしなくてよい
            * [AWS Certificate Manager](https://ap-northeast-1.console.aws.amazon.com/acm/home?region=ap-northeast-1) を開く
* [Code Signing for AWS IoT へのアクセスの許可](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/code-sign-policy.html)
    * 特筆事項無し
* [OTA ライブラリで FreeRTOS をダウンロードする](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/ota-download-freertos.html)
    * 以降はAWS認証済みの環境での話であり、RX72N Envision KitはAWS認証未取得のため、以下手順で進む

# OTAによるファームアップデート手順
* ルネサスの Amazon FreeRTOS wikiのOTA解説ページの[実機動作確認方法](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#%E5%AE%9F%E6%A9%9F%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95) の「手順まとめ」の8以降を参照
    * 注意事項
        * RX65N RSK は RX72N Envision Kit、RX65NはRX72Nに読み替える
        * user_application は aws_demos に読み替える
