# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 2 本
    * Windows PC × 1 台
        * Windows PC にインストールするツール
            * [e2 studio 2020-04](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
                * 初回起動時に時間がかかることがある
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.01以降

# 前提条件
* Amazon FreeRTOSチュートリアル [デバイスをAWS IoTに登録する](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B) を完了すること
    * 自分のAWSアカウントのIoTエンドポイントの文字列が入手出来ていること
        * 例: a164xxxxxxxxxx-ats.iot.ap-northeast-1.amazonaws.com
    * 自分のRX72N Envision Kit用の「モノの名前」の文字列が入手出来ていること
        * 例: rx72n_envision_kit
    * 自分のRX72N Envision Kit用の「モノ」がAWSにアクセスするための証明書/パブリックキー/プライベートキーのファイルが入手出来ていること
