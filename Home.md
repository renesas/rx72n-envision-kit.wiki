Welcome to the rx72n-envision-kit wiki!
* Now we are trying translating this documents to English.
* Currently, following contents are for English only.
    * Japanese page is here: [[日本語ページ]]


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

# クイックスタートガイド
1. [[初期ファームウェアの動作確認]]
1. [[初期ファームウェアに戻す方法]]
1. ソースコードをカスタムする方法
    * [[開発環境を揃える]]
    * [[開発環境を使う]]
    * [[CS+を使う]]

# 設計メモ
1. [[設計メモ]]
