Welcome to the rx72n-envision-kit wiki!
* Following contents are for English only.
    * Japanese page is here: [[ホーム]]


----

# Outline (以下英訳中)
* RX72N Envision Kit 初期ファームウェアの動作を確認することでRX72Nの性能面、機能面を確認することができます
* 性能面
    * SDHI(SD Host Interface)を用いたSDカードに対するR/W性能
    * SDカードに更新用ファームウェアを格納し、SDカードからファームウェアアップデートする際の実効性能
* 機能面
    * DRW2DやGLCDCを用いた画面表示機能
    * Segger社のemWinを用いた画面描画機能
* RX72N Envision Kitに書き込まれているファームウェアを更新することで以下性能面の確認用デモを追加することができます
    * Amazon Web Services に更新用ファームウェアを格納し、OTAによりファームウェアアップデートする際の実効性能
    * 以下開発中
        * RX72N Envision Kit搭載の各種デバイスを用いたソリューション
            * D2 Audioチップ(ルネサス製)とMEMSマイクを用いたオーディオ活用ソリューション
            * ESP32(Espressif製)を用いた無線LAN活用ソリューション
            * QSPI接続のシリアルフラッシュ(Macronix製)を用いた外部ストレージソリューション
* ルネサスのFreeRTOSに関する情報は以下も合わせて参照ください。
    * https://github.com/renesas/amazon-freertos

# Quick Start Guide
1. [[Confirm factory image behavior]]
1. [[Update firmware from SD card]]
1. [[Revert to factory image]]
1. [[Custom firmware]]
# Additional
1. [[AWS with FreeRTOS demos]]
1. [[OTA via AWS with FreeRTOS]]
1. [[D2 audio]]
1. [[ESP32]]
1. [[SSL acceleration by Trusted Secure IP(TSIP)]]
1. [[Macronix serial flash]]
1. [[Segger emWin]]
1. [[Benchmark]]
