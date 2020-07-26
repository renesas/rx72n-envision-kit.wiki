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

# 前提条件
* [[新規プロジェクト作成方法(FreeRTOS)]] を完了すること
    * 本稿では、[[新規プロジェクト作成方法(FreeRTOS)]]で作成したLED0.1秒周期点滅プログラムにSCI(Serial Communication Interface)のUARTモードを用いてPCと通信するためのコードを追加する形で実装する

# シリアライズとは
* シリアル(連続的)に要求を並べること
* その実装体として適切なデータ構造は キュー(queue) である
* ハードウェアが1個であるのに対し、そのハードウェアを使用するタスクが複数存在する場合に有効な手法
* 代表例として、printデバッグのシリアライズを説明する
    * 複数タスクからの文字列送信要求を キュー(queue) で受け、SCIの送信関数に流し込む
    * SCIの送信関数はノンブロッキングコールであるため関数終了時に処理自体は完了していない
    * 処理完了はコールバック関数で通知される形式である
    * SCIの送信関数終了後にセマフォ(semaphore)を取り(take)待ち状態とする
    * SCIの送信完了通知のコールバック時にセマフォ(semaphore)を与え(give)待ち状態を解除する

# 回路確認
* [参考](https://github.com/renesas/rx72n-envision-kit/wiki/1-SCI#%E5%9B%9E%E8%B7%AF%E7%A2%BA%E8%AA%8D)

# スマートコンフィグレータによるSCI用ドライバソフトウェアの設定
## コンポーネント追加
* [参考](https://github.com/renesas/rx72n-envision-kit/wiki/1-SCI#%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E8%BF%BD%E5%8A%A0)
## コンポーネント設定
* r_sci_rx
    * [参考](https://github.com/renesas/rx72n-envision-kit/wiki/1-SCI#r_sci_rx)
    * 上記参考に含まれていない設定として、「送信完了時に割り込みを発生させる設定」を有効にする
        * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/061_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/061_e2_studio_sc.png" width="480px" target="_blank"></a>
* FreeRTOS_Object
    * タスク登録
        * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/059_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/059_e2_studio_sc.png" width="480px" target="_blank"></a>
        * FreeRTOS_Object -> Taskを選択
        * Task CodeとTask Nameに task_2, task_3, print_task と入力
    * セマフォ登録
        * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/060_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/060_e2_studio_sc.png" width="480px" target="_blank"></a>
        * FreeRTOS_Object -> Semaphores を選択
        * Semaphore Type に binaryを選択
    * キュー登録
        * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/061_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/061_e2_studio_sc.png" width="480px" target="_blank"></a>
        * FreeRTOS_Object -> Queues を選択
        * Queue Length に 16 を入力
        * Item Size に 256 を入力
            * 256文字のデータを16個まで行列を作ることができる、という設定
# 端子設定
* [参考](https://github.com/renesas/rx72n-envision-kit/wiki/1-SCI#%E7%AB%AF%E5%AD%90%E8%A8%AD%E5%AE%9A)


