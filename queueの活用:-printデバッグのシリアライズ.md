# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 2 本
    * Windows PC × 1 台
        * Windows PC にインストールするツール
            * [e2 studio 2020-07](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.02以降
            * [Tera Term](https://osdn.net/projects/ttssh2/) 4.105以降
                * [シリアル接続における高速なファイル転送](https://ttssh2.osdn.jp/manual/4/ja/setup/teraterm-trans.html#FileSendHighSpeedMode) を OFF にする
                    * Tera Term -> 設定 -> 設定の読み込み -> TERATERM.INI を テキストエディタで開く -> 設定を変更 -> 保存 -> Tera Term再起動

# シリアライズとは
* シリアル(連続的な)に要求を並べること
* その実装体として適切なデータ構造は queue である
* ハードウェアが1個であるのに対し、そのハードウェアを使用するタスクが複数存在する場合に有効な手法
* 代表例として、printデバッグのシリアライズを説明する

# 前提条件
* [[新規プロジェクト作成方法(FreeRTOS)]] を完了すること
    * 本稿では、[[新規プロジェクト作成方法(FreeRTOS)]]で作成したLED0.1秒周期点滅プログラムにSCI(Serial Communication Interface)のUARTモードを用いてPCと通信するためのコードを追加する形で実装する

# 回路確認
* [参考](https://github.com/renesas/rx72n-envision-kit/wiki/1-SCI#%E5%9B%9E%E8%B7%AF%E7%A2%BA%E8%AA%8D)

# スマートコンフィグレータによるSCI用ドライバソフトウェアの設定
## コンポーネント追加
* [参考](https://github.com/renesas/rx72n-envision-kit/wiki/1-SCI#%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E8%BF%BD%E5%8A%A0)
## コンポーネント設定
* r_sci_rx
    * [参考](https://github.com/renesas/rx72n-envision-kit/wiki/1-SCI#r_sci_rx)
