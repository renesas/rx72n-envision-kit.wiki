# <a name="purpose"></a>目的
* 液晶ディスプレイを介した対話的なGUIアプリケーションの作成方法を紹介する
  * [QE for Display[RX]](https://www.renesas.com/products/software-tools/tools/solution-toolkit/qe-qe-for-display.html)を使用して下記ソフトウェアの組み込み/設定を行う
  * [Draw2D](http://www.draw2d.org/draw2d/home.html)やSEGGER社の[emWin](https://www.segger.com/products/user-interface/emwin/)を使用し、液晶ディスプレイに文字や図形を表示する
  * GUIデザインツール[AppWizard](https://www.embitek.co.jp/download/ps/emWin_forFREE.pdf)を使用し、液晶ディスプレイに対話的なGUIを設置する
  * 液晶ディスプレイへ表示させたボタンのタッチ操作によってLEDの点灯を制御する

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
   * 本稿では、[新規プロジェクト作成方法](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95)で作成したLED0.1秒周期点滅プログラムに対し、QE for Displayを活用したLCDコントローラやGUI描画のコードを追加する形で実装する
  * 最新の[RX Driver Package](https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-driver-package.html)(FITモジュール)を使用すること


# <a name="preparation"></a>QE for Display使用のための事前準備
* 初回のみ実施
  * [インストール方法](https://www.renesas.com/software/D4001360.html)に従ってQE for Displayをダウンロード/インストールする
  * [Draw2D FITモジュール](https://github.com/renesas/rx-driver-package/tree/master/FITModules)、及び、[emWin FITモジュール](https://www.renesas.com/software/D4800346.html)をダウンロードし、[FITモジュールの保存先フォルダ](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%BB%E3%82%B3%E3%83%B3%E3%83%95%E3%82%A3%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#stored_fit_folder)に配置する
    > Draw2D FITモジュール、及び、emWin FITモジュールはRX Driver Package V1.26時点には同梱されていないため

# <a name="circuit"></a>回路確認
* 静電容量方式タッチコントローラ（FT5260）がRX72N Envision Kitに実装されている
* RX72NマイコンはI2Cシリアルインタフェースにて静電容量方式タッチコントローラとデータ通信を行い、コントローラの動作を制御する
  * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/083_circuit_touch.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/083_circuit_touch.png" width="480px" target="_blank"></a>

# BDF確認
* プロジェクトにBDF`EnvisionRX72N`が適用されていることを確認する（[スマート・コンフィグレータの使い方#ボード設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#board_setting)を参照）
  * 適用されていない場合、[スマート・コンフィグレータの使い方#ボード設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#board_setting) を参照

# QE for Displayによるドライバソフトウェア/ミドルソフトウェアの設定
## 適用先プロジェクトの設定
* `Renesas Views` -> `Renesas QE` -> `LCD メイン RX (QE)`を実行しQE for Displayを開く
* QE for Displayの`プロジェクトの選択`のプルダウンメニューからQE for Displayを適用するプロジェクト`rx72n_envision_kit`を選択する
* 選択後、`評価ボード`が`EnvisionRX72N (V.x.xx)`になることを確認する
  * プロジェクトにBDF`EnvisionRX72N`が適用されているため、`プロジェクトの選択`でプロジェクトを選択した際に`評価ボード`が自動で切り替わる
* `GUI描画ツールの選択`で`emWinを使用する`を選択する
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/084_qe_main1.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/084_qe_main1.png" width="480px" target="_blank"></a>

## LCDコントローラの設定
* 詳細は`LCD メイン RX (QE)` -> `LCDコントローラの導入` -> `導入方法`を参照
* 導入方法の要点を以下に記載する
  * スマート・コンフィグレータ（SC）を使用してGLCDC FITモジュールをプロジェクトに追加
    * スマート・コンフィグレータ（SC）を開き、`r_glcdc_rx`を[コンポーネント追加](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#add_component)する
    * `LCD メイン RX (QE)` -> `LCDコントローラの導入` -> `導入済み`になっていることを確認する
  * LCDコントローラの設定を実施する
    * （工事中）
    * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/087_qe_lcd.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/087_qe_lcd.png" width="480px" target="_blank"></a>
    * QE for Displayを使用する場合、SCの[コンポーネント設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#component_setting)は**不要**
  * LCDコントローラのファイル（コード）を生成する
     * `LCD メイン RX (QE)` -> `LCDの表示調整` -> `ファイル出力`を実行
       * デフォルトの出力先は`.\rx72n_envision_kit\src`直下である
       * `フォルダ指定`をチェックして`ファイル出力`を実行すると、出力先を選択可能
       * ただし、`.\rx72n_envision_kit\src\smc_gen`配下は避ける
         * SCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)によって出力されたファイルが削除される恐れがあるため
     * QE for Displayを使用する場合、SCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)は**不要**
     * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/085_qe_main2.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/085_qe_main2.png" width="480px" target="_blank"></a>

## GUI描画ツールの設定
* 詳細は`LCD メイン RX (QE)` -> `GUI描画ツールの導入` -> `導入方法`を参照
* 導入方法の要点を以下に記載する
  * SCを使用してemWin FITモジュールをプロジェクトに追加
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
    * `LCD メイン RX (QE)` -> `GUI描画ツールの導入` -> `導入済み`になっていることを確認する
  * emWinの設定を実施する
    * `フレームバッファ2アドレス`：`0x00840000`
      * RAM領域に配置する
    * `GUIで使用する最大メモリサイズ`：`81920`
    * `IICで使用するチャネル`：`6`
    * `DRW2Dの使用`：`使用する`
    * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/088_qe_emwin.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/088_qe_emwin.png" width="480px" target="_blank"></a>
    * QE for Displayを使用する場合、SCの[コンポーネント設定](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#component_setting)は**不要**
  * emWinのファイル（コード）を生成する
     * `LCD メイン RX (QE)` -> `GUI描画ツールの初期設定` -> `ファイル出力`を実行
       * デフォルトの出力先は`.\rx72n_envision_kit\src`直下である
       * `フォルダ指定`をチェックして`ファイル出力`を実行すると、出力先を選択可能
       * ただし、`.\rx72n_envision_kit\src\smc_gen`配下は避ける
         * SCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)によって出力されたファイルが削除される恐れがあるため
     * QE for Displayを使用する場合、SCの[コード生成](https://github.com/renesas/rx72n-envision-kit/wiki/スマート・コンフィグレータの使用方法#code_generation)は**不要**
     * <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/086_qe_main3.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/086_qe_main3.png" width="480px" target="_blank"></a>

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

# AppWizardによる対話的なGUIの設置
(工事中)
## AppWizardのインストール
* 初回のみ

## GUIの設置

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

void main(void);
void touch_detection(void);

void main (void)
{
    R_Pins_Create();
    GUI_Init();

    while(1)
    {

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
