# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 1 本
    * Windows PC × 1 台
        * Windows PC にインストールするツール
            * [e2 studio 2020-07](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.02以降

# e2 studio を起動し、新規プロジェクトを作成する
* ファイル -> 新規 -> プロジェクト
    * ウィザード -> C/C++ -> C/C++ プロジェクト -> 次へ
        * All -> Renesas CC-RX C/C++ Executable Project
            * プロジェクト名 = rx72n_envision_kit を入力 -> 次へ
                * Toolchain Settings
                    * RTOS -> FreeRTOS(Kernel Only)
                    * RTOS Version に何も表示されない場合は "Manage RTOS Versions..." リンクからRTOSパッケージを入手
                * Device Settings 
                    * Target Board -> EnvisionRX72N
                        * EnvisionRX72Nが選択できる場合：ターゲット・デバイスが自動選択される
                        * EnvisionRX72Nが選択できない場合：ターゲット・デバイスが自動選択されない。
                            * この場合、Customを選びプロジェクト作成後に[RX72N Envision Kit の ボードコンフィグレーションファイル(BDF)をインストール](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95(FreeRTOS)#rx72n-envision-kit-%E3%81%AE-%E3%83%9C%E3%83%BC%E3%83%89%E3%82%B3%E3%83%B3%E3%83%95%E3%82%A3%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%95%E3%82%A1%E3%82%A4%E3%83%ABbdf%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を実施

                            * Device Settings -> ターゲット・デバイス -> ...ボタン -> RX700 -> RX72N -> RX72N - 144pin -> R5F572NNHxFB (ファームウェアアップデートも試そうと考えている場合は、R5F572NNHxFB_DUALを選択)
                            * ★将来改善★ プロジェクト新規作成時もBDFインストールができるようにする
                * Configuration -> Hardware Debug 構成を生成 -> E2 Lite (RX) -> 次へ
                    * スマート・コンフィグレータを使用する にチェック -> 終了

# RX72N Envision Kit の ボードコンフィグレーションファイル(BDF)をインストール
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/044_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/044_e2_studio_sc.png" width="480px" target="_blank"></a>

# RX72N Envision Kit の ボードコンフィグレーションファイル(BDF)を読み込む
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/045_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/045_e2_studio_sc.png" width="480px" target="_blank"></a>

# RX72N Envision Kitに合わせてスマートコンフィグレータでクロック設定を施す 
* ★将来改善★ BDF連携により e2 studio 2020-xx (将来バージョン)で不要になる見込み。e2 studio 2020-07以前では必要
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/022_e2_studio_sc1.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/022_e2_studio_sc1.png" width="480px" target="_blank"></a>
    * スマートコンフィグレータの下部、「クロック」タブを押す
        * メインクロック -> 周波数 -> 16 (MHz) に変更
        * PLL回路 -> 逓倍比 を x15.0 に変更
        * PPLL回路 -> 分周比を x1/2、逓倍比 を x25.0 に変更
            * FlashIFクロック、システムクロック等が上記変更に連動して、自動的に変更されることを確認
    * スマートコンフィグレータ右上の「コード生成」ボタンを押すとスマートコンフィグレータで設定した内容に応じたスケルトンプログラムが出力される
    * e2 studio画面上部のプロジェクト -> すべてをビルド を実行し、コンソールにエラー表示されないことを確認
