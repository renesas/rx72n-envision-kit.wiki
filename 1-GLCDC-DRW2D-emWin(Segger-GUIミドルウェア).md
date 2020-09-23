# <a name="purpose"></a>目的
* 液晶ディスプレイを介した対話的なGUIアプリケーションの作成方法を紹介する
  1. [QE for Display[RX]](https://www.renesas.com/products/software-tools/tools/solution-toolkit/qe-qe-for-display.html)を使用して下記のドライバやソフトウェアの組み込み/設定を行う
       > 組み込み/設定方法はQE for Display[RX]の[アプリケーションノート（R20AN0582xxxxxx）](https://www.renesas.com/jp/ja/software/D4800348.html)も参照のこと
  2. RX72Nマイコン周辺機能のグラフィックLCD コントローラ(GLCDC)や2D 描画エンジン(DRW2D)、
及び、SEGGER社の[emWin](https://www.segger.com/products/user-interface/emwin/)ソフトを使用し、液晶ディスプレイに文字や図形を表示する
  3. GUIデザインツール[AppWizard](https://www.segger.com/products/user-interface/emwin/tools/tools-overview/#AppWizard)を使用し、液晶ディスプレイに対話的なGUIを設置する
  4. 液晶ディスプレイへ表示させたボタンのタッチ操作によってLEDの点灯を制御する

# <a name="things_to_prepare"></a>準備するもの
* 必須
  * RX72N Envision Kit × 1台
  * USBケーブル(USB Micro-B --- USB Type A) × 1 本
  * Windows PC × 1 台
    * Windows PC にインストールするツール
      * e2 studio 2020-07以降
        * 初回起動時に時間がかかることがある
          * CC-RX V3.02以降

# <a name="prerequisites"></a>前提条件
 * [新規プロジェクト作成方法](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95)を完了すること
   * 本稿では、[新規プロジェクト作成方法](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95)で作成したLED0.1秒周期点滅プログラムに対し、以下の内容を追加する形で実装する
      1. QE for Displayを活用し、GLCDドライバ、DRW2Dドライバ、emWinを手軽に組み込み/設定
      2. AppWizardを使用してGUIを設置
      3. GUIを制御するコードを追加
  * 最新の[RX Driver Package](https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-driver-package.html)(FITモジュール)を使用すること


# <a name="preparation"></a>QE for Display使用のための事前準備
* 初回のみ実施
  * [インストール方法](https://www.renesas.com/software/D4001360.html)に従ってQE for Displayをダウンロード/インストールする
  * [DRW2D FITモジュール](https://github.com/renesas/rx-driver-package/tree/master/FITModules)、及び、[emWin FITモジュール](https://www.renesas.com/software/D4800346.html)をダウンロードし、[FITモジュールの保存先フォルダ](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%BB%E3%82%B3%E3%83%B3%E3%83%95%E3%82%A3%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#stored_fit_folder)に配置する
    > DRW2D FITモジュール、及び、emWin FITモジュールはRX Driver Package V1.26時点には同梱されていないため

# <a name="circuit"></a>回路確認
* LCDに関連する回路を以下のとおり確認する
## LCDグラフィックLCDコントローラ(GLCDC)
* RX72N Envision Kitには4.3インチWQVGA TFT-LCDが実装されている
  * 出力データフォーマットはRGB565形式（パラレル16ビット）
    * RGB565とは、RとBがそれぞれ5bit、Gが6bitの計16bit（65,536色）で色を表現する形式
      * ちなみに、GがRやBに比べて1bit分大きい理由は、緑色が人間の目に最も反応しやすいため
  * RGB565の場合、LCDにデータを出力する端子（LCD信号出力端子）はLCD_DATA15～LCD_DATA0の16bitバス
    > RX72N [ハードウェアマニュアル（R01UH0824xxxxxx）](https://www.renesas.com/search/keyword-search.html#q=R01UH0824)の51.1.5章 (3)を参照
  * その他、パネルクロック出力端子（LCD_CLK）や同期信号出力端子（LCD_TCON3～LCD_TCON0）を使用
    > RX72N [ハードウェアマニュアル（R01UH0824xxxxxx）](https://www.renesas.com/search/keyword-search.html#q=R01UH0824)の51.1章 表51.2を参照
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/096_circuit_glcdc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/096_circuit_glcdc.png" width="480px" target="_blank"></a>

## 静電容量方式タッチコントローラ
* 静電容量方式タッチコントローラ（FT5260）がRX72N Envision Kitに実装されている
* RX72NマイコンはI2Cシリアルインタフェースにて静電容量方式タッチコントローラとデータ通信を行い、<br>コントローラの動作を制御する
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/083_circuit_touch.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/083_circuit_touch.png" width="480px" target="_blank"></a>

# BDF確認
* プロジェクトにBDF`EnvisionRX72N`が適用されていることを確認する
  * [スマート・コンフィグレータの使い方#ボード設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#board_setting)を参照
  * 適用されていない場合、上記リンク先に対処法が記載

# QE for Displayによるドライバソフトウェア/ミドルソフトウェアの設定
## 適用先プロジェクトの設定
* `Renesas Views` -> `Renesas QE` -> `LCD メイン RX (QE)`を実行しQE for Displayを開く
* QE for Displayの`プロジェクトの選択`のプルダウンメニューからQE for Displayを適用するプロジェクト`rx72n_envision_kit`を選択する
* 選択後、`評価ボード`が`EnvisionRX72N (V.x.xx)`になることを確認する
  * プロジェクトにBDF`EnvisionRX72N`が適用されているため、`プロジェクトの選択`でプロジェクトを選択した際に`評価ボード`が自動で切り替わる
* `GUI描画ツールの選択`で`emWinを使用する`を選択する
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/084_qe_main1.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/084_qe_main1.png" width="480px" target="_blank"></a>

## LCDコントローラの設定
* LCDコントローラの設定方法を以下に記載する
  * スマート・コンフィグレータ（SC）を使用してLCDコントローラ（GLCDC FITモジュール）をプロジェクトに導入する
    * SCを開き、`r_glcdc_rx`を[コンポーネント追加](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#add_component)する
      * FITモジュールの依存関係でエラーになる場合は、各種FITモジュールのバージョンが適切でない可能性がある
        * エラー内容に従って各種FITモジュールの[バージョンを変更](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#change_component_version)すること
    * SCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)を一旦実行する
  * `LCD メイン RX (QE)` -> `LCDコントローラの導入` -> `導入済み`になっていることを確認する
  * `LCD メイン RX (QE)` -> `LCDの表示調整` -> `表示タイミング調整`LCDコントローラの設定を実施する
    * デフォルトの`タイミング設定`ではエラーが発生しているので、エラーを解消する
      * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/093_qe_lcd_error.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/093_qe_lcd_error.png" width="480px" target="_blank"></a>
      
      * `リフレッシュレート[Hz]`と`水平周波数[kHz]`がそれぞれ設定可能な値を満たし、かつ、`差分`が`0.0`になるように設定する（以下は例）
        * `PLL回路周波数[MHz]`：`240`
          * PLL回路周波数をSCの[クロック設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#clock_setting)と同値に変更する
            * ★将来改善★ SCのクロック設定から値を自動的に取得するように改善する見込み
        * `パネルクロック周波数[MHz]`：`10.000000`
          * パネルクロック周波数はPCLKA未満の値に設定する
        * `HPW`：`30`
        * `HBP`：`54`
        * `HFP`：`20`
        * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/087_qe_lcd.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/087_qe_lcd.png" width="480px" target="_blank"></a>
    * QE for Displayを使用する場合、r_glcdc_rxに関するSCの[コンポーネント設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#component_setting)は**不要**
  * LCDコントローラの設定ファイルを**QE for Displayから**生成する
     * `LCD メイン RX (QE)` -> `LCDの表示調整` -> `ファイル出力`を実行
       * デフォルトの出力先は`.\rx72n_envision_kit\src`直下である
       * `フォルダ指定`をチェックして`ファイル出力`を実行すると、出力先を選択可能
       * ただし、`.\rx72n_envision_kit\src\smc_gen`配下は避ける
         * 出力されたファイルがSCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)によって削除される恐れがあるため
     * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/085_qe_main2.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/085_qe_main2.png" width="480px" target="_blank"></a>
* 導入方法の詳細は`LCD メイン RX (QE)` -> `LCDコントローラの導入` -> `導入方法`を参照

## GUI描画ツールの設定
* GUI描画ツールの設定方法を以下に記載する
  * SCを使用してGUI描画ツール（emWin FITモジュール）をプロジェクトに導入する
    * SCを開き、`r_emwin_rx`を[コンポーネント追加](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#add_component)する
      * SCの機能により、emWin FITと依存関係をもつ以下のFITモジュールも自動でプロジェクトに追加される
        * r_cmt_rx
        * r_dmaca_rx
        * r_drw2d_rx
        * r_glcdc_rx
        * r_gpio_rx
        * r_sci_iic_rx
      * FITモジュールの依存関係でエラーになる場合は、各種FITモジュールのバージョンが適切でない可能性がある
        * エラー内容に従って各種FITモジュールの[バージョンを変更](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#change_component_version)すること
    * SCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)を一旦実行する
  * `LCD メイン RX (QE)` -> `GUI描画ツールの導入` -> `導入済み`になっていることを確認する
  * emWinの設定を実施する
    * `フレームバッファ2アドレス`：`0x00840000`
        * 本稿では[新規プロジェクト作成方法](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95)からセクション設定を変更しないので、上記の値でよい
        * ただし、このバッファアドレスがセクションのアドレスと重複している場合は、セクションのアドレスを変更する
    * `GUIで使用する最大メモリサイズ`：`81920`
    * `IICで使用するチャネル`：`6`
    * `DRW2Dの使用`：`使用する`
    * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/088_qe_emwin.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/088_qe_emwin.png" width="480px" target="_blank"></a>
    * QE for Displayを使用する場合、r_emwin_rxに関するSCの[コンポーネント設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#component_setting)は**不要**
  * emWinの設定ファイルを**QE for Displayから**生成する
     * `LCD メイン RX (QE)` -> `GUI描画ツールの初期設定` -> `ファイル出力`を実行
       * デフォルトの出力先は`.\rx72n_envision_kit\src`直下である
       * `フォルダ指定`をチェックして`ファイル出力`を実行すると、出力先を選択可能
       * ただし、`.\rx72n_envision_kit\src\smc_gen`配下は避ける
         * 出力されたファイルがSCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)によって削除される恐れがあるため
     * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/086_qe_main3.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/086_qe_main3.png" width="480px" target="_blank"></a>
* 導入方法の詳細は`LCD メイン RX (QE)` -> `GUI描画ツールの導入` -> `導入方法`を参照

# スマート・コンフィグレータ(SC)によるドライバソフトウェア/ミドルソフトウェアの設定
## コンポーネント追加
* QE for Displayにて必要なコンポーネントは追加済みなので、操作不要

## コンポーネント設定
* QE for Displayでの設定にてカバーされないコンポーネントに対し、設定を施す
### r_bsp
  * `Heap size`：`0x4000`
    * BSP FITモジュールで定義されているデフォルトの`Heap size`の値はGUI描画には不十分なサイズなので、サイズをより大きく取る
    * `Heap size`は`LCD メイン RX (QE)` -> `GUI描画ツールの設定` -> `GUIで使用する最大メモリサイズ`の値より大きく取る
    * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/089_emwin_bsp.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/089_emwin_bsp.png" width="480px" target="_blank"></a>
### r_cmt_rx
  * デフォルトで問題なし
### r_dmaca_rx
  * デフォルトで問題なし
### r_drw2d_rx
  * 無し
### r_glcdc_rx
  * QE for Displayにて設定するので操作不要
### r_gpio_rx
  * デフォルトで問題なし
### r_sci_iic_rx
  * `MCU supported channels for CH6`：`Supported`
  * `SCI6` -> `SSCL6端子`：`使用する`
  * `SCI6` -> `SSDA6端子`：`使用する`
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/090_emwin_iic1.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/090_emwin_iic1.png" width="480px" target="_blank"></a>
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/091_emwin_iic2.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/091_emwin_iic2.png" width="480px" target="_blank"></a>
### r_emwin_rx
  * QE for Displayにて設定するので操作不要

## 端子設定
* RX72N マイコンは、1個の端子に複数機能が割り当たっているため、どの機能を使用するかの設定をソフトウェアにより施す必要がある
* RX72N Envision KitのBDFを使用している場合、すでに端子を設定済みであるため、作業不要
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/092_emwin_pin_iic.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/092_emwin_pin_iic.png" width="480px" target="_blank"></a>

## コード生成
* 上記の設定をすべて完了後、SCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)を実行する

# AppWizardによるGUIオブジェクトの設置
## <a name="appwizard_install"></a>AppWizardのインストール
* 初回のみ実施
* `LCD メイン RX (QE)` -> `GUIの作成` -> `設定`を押し、`AppWizardの設定`ウィンドウを表示する
* `AppWizardはインストールされていません`と表示されている場合、<br>`AppWizardインストールフォルダ`にインストールしたいファイルパスを入力 -> <br>`AppWizaradをインストールする`を押す
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/094_appwizard_install.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/094_appwizard_install.png" width="480px" target="_blank"></a>
* インストールウィザードが表示されるので、画面内容に従ってAppWizardをインストールする
* `AppWizardの設定`ウィンドウを閉じる
## AppWizardの設定
* `LCD メイン RX (QE)` -> `GUIの作成` -> `設定`を押し、`AppWizardの設定`ウィンドウを表示する
* `AppWizardはインストールされています`と表示されている場合、`OK`を押す
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/095_appwizard_ok.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/095_appwizard_ok.png" width="480px" target="_blank"></a>
* `AppWizardはインストールされていません`と表示されている場合、以下のどちらかの対応を行う
  * `AppWizardインストールフォルダ`にAppWizardがインストールされているファイルパスを入力する -> <br>`AppWizardはインストールされています`に表示が変われば`OK`を押す
  * [AppWizardのインストール](#appwizard_install)を実施する
## GUIオブジェクトの設置
### AppWizardの起動
* `LCD メイン RX (QE)` -> `GUIの作成` -> `GUI描画ツール起動`を押し、AppWizardを起動する
* AppWizardの起動後、e2 studioのプロジェクトツリーから`./aw/Resource`と`./aw/Source`が作成されることを確認する
### GUIオブジェクトの画面設計
* AppWizardの画面設計の基本的な流れは以下のとおり
  1. `Add objects`ペインから配置したいオブジェクトを選択する
  2. `Hierarchc tree`ペインに選択したオブジェクトが追加されたことを確認する
  3. `Hierarchc tree`ペインでオブジェクトの階層を変更する
  4. `Hierarchc tree`ペインでオブジェクトの位置や大きさを変更する
  5. `Properties`ペインでオブジェクトのプロパティを変更する
  6. `Interactions`ペインでオブジェクトのイベントを登録する
  7. 1.~6. を繰り返す
  8. `File` -> `Export & Save`を実行
     * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" width="480px" target="_blank"></a>
* `Hierarchc tree`のトップにはオブジェクト`Screen`を必ず配置すること
#### `Screen` オブジェクト
* まず最初にオブジェクト`Screen`を配置する
  * `Add objects` -> `Screen`を選択する
  * `Hierarchc tree`のトップにオブジェクト`Screen`が追加されたことを確認する
  * `Editor`にオブジェクト`Screen`が追加されたことを確認する
  * `Properties`は特に変更する必要はない
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" width="480px" target="_blank"></a>
#### `Box` オブジェクト
* 背景用にオブジェクト`Box`を画面一杯に配置する
  * `Add objects` -> `Box`を選択する
  * `Hierarchc tree`でオブジェクト`Screen`の下にオブジェクト`Box`が追加されたことを確認する
  * `Editor`にオブジェクト`Box`が追加されたことを確認する
    * サイズは変更しない（フルサイズとする）
  * `Properties` -> `Set color`で長方形のエリアを押し、色選択画面を表示する
  * 背景にしたい色を選択する（RGBA = (75, 75, 75, 255)）-> `OK`
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" width="480px" target="_blank"></a>
#### `Switch` オブジェクト
* LEDのスイッチ用にオブジェクト`Switch`を配置する
  * `Add objects` -> `Switch`を選択する
  * `Hierarchc tree`でオブジェクト`Box`の下にオブジェクト`Switch`が追加されたことを確認する
  * `Editor`にオブジェクト`Switch`が追加されたことを確認する
  * `Editor`上のオブジェクト`Switch`の大きさを変更する
    * `Properties` -> `Size`：`150`, `50`
  * `Editor`上のオブジェクト`Switch`をドラッグアンドドロップし、画面の真ん中に移動させる
    * `Properties` -> `Position`：`165`, `111`
  * `Properties`を変更する
    * `Id`：`ID_SWITCH_0`
    * `Set Bitmaps` -> `BG-Left`： `Left_80x30.png` -> `Select`
    * `Set Bitmaps` -> `BG-Right`： `Right_80x30.png` -> `Select`
    * `Set Bitmaps` -> `BG-Disabled`： `Disabled_80x30.png` -> `Select`
    * `Set Bitmaps` -> `Thumb-Left`： `ThumbLeft_80x30.png` -> `Select`
    * `Set Bitmaps` -> `Thumb-Right`： `ThumbRight_80x30.png` -> `Select`
    * `Set Bitmaps` -> `Thumb-Disabled`： `Disabled_80x30.png` -> `Select`
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" width="480px" target="_blank"></a>

#### `Text` オブジェクト
* スイッチの用途を示す文字列用のオブジェクト`Text`を配置する
  * `Add objects` -> `Text`を選択する
  * `Hierarchc tree`でオブジェクト`Switch`の下にオブジェクト`Text`が追加されたことを確認する
  * `Editor`にオブジェクト`Text`が追加されたことを確認する
  * `Editor`上のオブジェクト`Text`の大きさを変更する
    * `Properties` -> `Size`：`150`, `32`
  * `Editor`上のオブジェクト`Text`をドラッグアンドドロップし、<br>オブジェクト`ID_SWITCH_00`の真上に移動させる
    * `Properties` -> `Position`：`165`, `79`
  * `Properties`を変更する
    * `Id`：`ID_TEXT_LED_WITCH`
    * `Set text color`： RGBA = (255, 255, 255, 255) -> `OK`
    * `Set text` ：`ID_TEXT_LED_SWITCH_TXT` -> `Select`
      * [Text定義](#text_definition)で新しく`ID_TEXT_LED_SWITCH_TXT`を作成する
        * `Id`："ID_TEXT_LED_SWITCH_TXT"、`English`："LED Switch"
    * `Set text alignment`：Center
    * `Set font`： `NettoOT_24_Normal_EXT_AA4` -> `Select`

#### イベント登録
* スイッチ状態に合わせてLED状態を表示させるためのイベントを登録する
  * 最初にLED状態を表示させるための`Text` オブジェクトを配置する
    * `Properties` -> `Id`："ID_TEXT_LED_STATE"
    * `Properties` -> `Position`：`165`, `166`
    * `Properties` -> `Size`：`150`, `32`
    * `Set text alignment`：Center
    * `Set font`： `NettoOT_24_Normal_EXT_AA4` -> `Select`
* スイッチの状態変化イベントを登録する
  * `Interactions` -> `+`を押す
    * `Emitter`(イベント発生元)：`ID_SWITCH_00`
    * `Signal`(イベント種類)：`VALUE_CHANGED`(値の変化のイベント)
    * `Job`(イベント発生によって連動するタスク)：`SETTEXT`(テキストの設定を実行)
    * `Receiver`(連動するタスクの宛先)：`ID_TEXT_LED_STATE`
  * ポップアップされる`Set interaction parameters`ウィンドウ -> `Use custom defined value`を押す
  * 

(工事中)

#### <a name="text_definition"></a>Text定義
* 初回のみ言語を追加する
  * `New language` -> "English"を入力 -> `OK`
* Text定義を追加する
  * `Add text`を押すと、新規にText定義が追加される
  * 新規に追加されたText定義を押す -> `Id`を任意の識別文字に変更する -> <br>`English`項（`New language`で作成した項目）で定義したい文字列を入力する
* `Applay`でText定義を更新する

#### GUIオブジェクトのプレビュー
* `Editor`ペインの再生マークを押し、配置したオブジェクトのプレビューができる
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/.png" width="480px" target="_blank"></a>

#### GUIオブジェクトのソースコード出力
* `File` -> `Export & Save`を実行する
* `./aw/Source`にソースが出力されたことを確認する


# <a name="code"></a>ユーザアプリケーション部のコーディング
(工事中)
## ソースコード全体
* ```rx72n_envision_kit.c```のソースコード全体を以下に記載する（説明は後述）
```rx72n_envision_kit.c
#include "platform.h"
#include "r_smc_entry.h"
#include "Pin.h"
#include "GUI.h"
#include "r_emwin_rx_config.h"
#include "Generated/Resource.h"

void main(void);
void touch_detection(void);

void main (void)
{
    APPW_X_Setup();
    APPW_Init(APPW_PROJECT_PATH);
    APPW_CreateRoot(APPW_INITIAL_SCREEN, WM_HBKWIN);
    while (1)
    {
        while (GUI_Exec1())
        {
            APPW_Exec();
        }
        APPW_Exec();
        GUI_Delay(5);
    }
}

void touch_detection(void)
{
    int32_t touch_result = 0;
    GUI_PID_STATE p_state;
    static uint8_t touch_value = 0;

    touch_result = GUI_TOUCH_GetState(&p_state);
    if(1 == touch_result)
    {
        touch_value ^= 0x01;
    }

    if(0 == touch_value)
    {
        GUI_Clear();
        GUI_DispString("OFF");
        GUI_Delay(100);
    }
    else
    {
        GUI_Clear();
        GUI_SetColor(GUI_ORANGE);
        GUI_DispString("ON");
        GUI_Delay(100);
    }
}
```
## main()関数
* 以下の処理を実行する

***



# <a name="additional"></a>追加情報
