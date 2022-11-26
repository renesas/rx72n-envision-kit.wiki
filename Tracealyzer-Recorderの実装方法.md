# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 2 本
    * [USB-シリアル変換 PMODモジュール](https://store.digilentinc.com/pmod-usbuart-usb-to-uart-interface/) × 1 台
    * Windows PC × 1 台
        * Windows PC にインストールするツール
            * [e2 studio 2022-07](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.04以降
            * [Tracealyzer v4.6.6](https://percepio.com/tracealyzer/)

# 前提条件
* [[Tracealyzer使用方法]] を完了すること
* [[新規プロジェクト作成方法(FreeRTOS)]] を完了すること
    * 本稿では、[[新規プロジェクト作成方法(FreeRTOS)]]で作成したLED0.1秒周期点滅プログラムに[Tracealyzer Recorder](Tracealyzer Recorder)を実装し[Tracealyzer](https://percepio.com/tracealyzer/)によるFreeRTOS内部動作状態のモニタを実現する
    * なお、本稿の内容はRX72N Envision Kitを題材に解説しているが、RXファミリ全般で応用可能であり、モニタデータを出力する機能の端子設定等のボード依存の設定を[スマートコンフィグレータで設定変更](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%BB%E3%82%B3%E3%83%B3%E3%83%95%E3%82%A3%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)することで、任意のRXファミリのボードを題材とした解説としても利用可能である

# 前提知識
* [[Tracealyzer使用方法]]の[動作解説](https://github.com/renesas/rx72n-envision-kit/wiki/Tracealyzer%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E5%8B%95%E4%BD%9C%E8%A7%A3%E8%AA%AC)で解説している情報
* Tracealyzer for FreeRTOSのTracealyzer Recorder部分の詳細な解説は以下ページが参考になる
  * https://percepio.com/docs/FreeRTOS/manual%20old/Recorder.html
* いくつかのデータ取得方法があるが、本稿ではデバッグで最も強力なリアルタイムでFreeRTOS内部状態をモニタ出来る[Streaming mode](https://percepio.com/docs/FreeRTOS/manual%20old/Recorder.html#Trace_Recorder_Library_Streaming_Mode) を実装する


