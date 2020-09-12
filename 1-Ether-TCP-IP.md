# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 2 本
    * LANケーブル x 2 本
    * インターネット接続されたルータ(Ethernet接続対応品) x 1台
    * Windows PC × 1 台
        * Windows PC にインストールするツール
            * [e2 studio 2020-07](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.02以降
            * [Tera Term](https://osdn.net/projects/ttssh2/) 4.105以降

# 前提条件
* [[新規プロジェクト作成方法]] を完了すること
* [[1+SCI]] を完了すること
    * 本稿では、[[新規プロジェクト作成方法]]で作成したLED0.1秒周期点滅プログラムに[[1+SCI]]で作成したログ表示機構にTCP/IPスタック([組み込み用TCP/IP M3S-T4-Tiny](https://www.renesas.com/products/software-tools/software-os-middleware-driver/protocol-stack/m3s-t4-tiny-for-rx.html)を追加する形で実装する

# 組み込み用TCP/IP M3S-T4-Tiny の特性
* OSレス環境で動作する軽量のTCP/IPプロトコルスタック
    * 20KB程度のROM、数KB程度のRAM、タイマ1本で動作する
* [筆者](https://github.com/HirokiIshiguro) がスクラッチ開発
* 開発開始は2003年
* 通称T4 "ティーフォー" と呼ばれる
* 過去R8C、H8、M16C、SH2A等をサポートし、2020年時点ではRXをサポート
* ソースコードは以下に格納 (改築を繰り返しスパゲッティ状態のため作り直したいが機会に恵まれず)
    * https://github.com/renesas/rx-driver-package/tree/master/source/r_t4_rx/r_t4_rx_vx.xx/r_t4_rx/make_lib
* RXファミリを中心に多くの量産製品に搭載されている
* OS環境を利用する場合、[AWS社のFreeRTOS](https://aws.amazon.com/freertos/) 等のOSベンダが提供するTCP/IPスタックを利用することを推奨
    * FreeRTOSはリアルタイムOSのカーネル部分のみならず、AWS接続に必要なTCP/IPスタック、SSL、MQTTなど各種プロトコルも包含するようになった


# 回路確認
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/063_board_ether.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/063_board_ether.png" width="480px" target="_blank"></a>
    * EtherC/EDMACとは、上記回路のPC4/ET0_TX_CLK~PC3/ET-INTn のようにデータ信号線ET0_ETXD0-3(送信)、ET0_ERXD0-3(受信)の8本を使用、送信と受信それぞれにET0_TX_CLK、ET0_RX_CLKの2本の転送クロック、ET0_TX_ENなどの制御用信号を合わせた[Media Independ Interface(MII)](https://ja.wikipedia.org/wiki/Media-independent_interface#:~:text=media%2Dindependent%20interface%EF%BC%88MII%E3%80%81,%E3%81%9F%E6%A8%99%E6%BA%96%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%95%E3%82%A7%E3%83%BC%E3%82%B9%E3%81%A7%E3%81%82%E3%82%8B%E3%80%82)で接続されている
    * MIIの信号はPHYチップ(KSZ8041NL)に接続されている
    * MIIで規定される信号以外に以下が接続されている
        * P56/CLKOUT25M: RX72NからPHYチップに供給するクロックであり25MHzが供給される
            * MIIではこの25MHzが転送クロックとなり、送信受信それぞれ4本ずつのデータラインにより1クロックあたり4ビットの転送、つまり100Mbpsを実現する
    * PHYチップとの通信は、MDC/MDIOの2本線によるクロック同期シリアル通信で行う
        * PHYチップはI2C通信のようにPHYアドレスを持つ
        * PHYアドレスはPHYチップリセット時の端子状態により確定する
        * 回路図上、PHYAD0="Hi-Z", PHYAD1="Hi-Z"、PHYAD2="Hi-Z"となっている
            * 回路図上プルアップ/プルダウンされているように見えるが（DNF）であり未接続
            * PHYチップ内部でデフォルト値が保持されており、PHYAD[2:0] = "001"となる
            * またPHYチップ内部でPHYAD3="L", PHYAD4="L"と固定されておりPHYAD[4:3] = "00"となる
                * つまりPHYアドレスは、PHYAD[4:0] = "00001" である
        * [PHYチップ(KSZ8041NL) datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/00002245B.pdf)
            * 2.2 STRAP-IN OPTION – KSZ8041NL 参照

# スマートコンフィグレータによるEtherC/EDMAC用ドライバソフトウェアおよびTCP/IPの設定
## コンポーネント追加
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/064_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/064_e2_studio_sc.png" width="480px" target="_blank"></a>
    * 上記のようにT4のコンポーネントを追加する
        * r_t4_rx (上記スクリーンショットで説明)
    * 依存関係にある以下コンポーネントが自動で登録される
        * r_ether_rx, r_sys_time_rx, r_t4_driver_rx
## コンポーネント設定
### r_t4_rx
* 特に設定は不要
    * 主要設定項目には以下のようなものがある
        * DHCPのON/OFF
        * DHCPがOFFの時の固定IPアドレス
        * 通信端点(ソケットという呼称のほうが通りが良い)の設定
            * デフォルトでTCPの通信端点が6個定義されている
            * 通信端点毎にデフォルト設定値は1460バイトの受信ウィンドウを抱える必要がありその分RAMが必要
            * 通信端点は同時に通信が必要な最低限の分を定義するとよい

### r_ether_rx
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/065_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/065_e2_studio_sc.png" width="480px" target="_blank"></a>
    * PHYアドレスを "0" から "1" に変更
    * "The register bus of PHY0/1 for ETHER0/1" を "Use ETHER1" から "Use ETHER0" に変更
    * "The link status is detected" を "Used" から "Unused" に変更
        * ET_LINKSTA端子とPHYチップのリンク状態出力信号を繋いである回路であれば、リンク状態の変化を割り込みとしてキャッチすることが可能
        * リンク状態の変化はLANケーブルの挿抜のことであり、直ちに処理が必要になるケースが少なく、ET_LINKSTA端子は使われないことが多い
        * この設定を"Unused"にすると、MDC/MIDOを使用して定期的にPHYチップにリンク状態を問いかけに行く実装(10ms周期のポーリング)に切り替わる
            * この10ms周期の制御はr_t4_driver.c の以下コードにより行われる
                * https://github.com/renesas/rx-driver-package/blob/ebfbb6d89e6d4229a5ce524128499c9fe6b41377/source/r_t4_driver_rx/r_t4_driver_rx_vx.xx/r_t4_driver_rx/src/t4_driver.c#L484

### r_sys_time_rx
* 無し

### r_t4_driver_rx
* 無し

## 端子設定
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/066_e2_studio_sc.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/066_e2_studio_sc.png" width="480px" target="_blank"></a>
    * RX72N マイコンは、1個の端子に複数機能が割り当たっているため、どの機能を使用するかの設定をソフトウェアにより施す必要がある
    * 上記のようにスマートコンフィグレータ上で端子設定を行い、コード生成する
    * ボードコンフィグレーションファイル(BDF)を読み込むことで、スマートコンフィグレータ上の「端子設定」が自動化される

***
以下工事中
***

## main()関数のコーディング
* 以下のように rx72n_envision_kit.c にコード追加を行う
* このコードでは、printf()の出力をSCIチャネル2に出力する
* my_sw_charput_function()の実装は「送信バッファが空であることを確認→送信実行→送信完了を待たずに終了」となっている
* printf()を実行中は割り込み処理を除く他のソフトウェアの実行がブロックされることに注意が必要
* これを避けるためにはR_SCI_Send()とコールバック(sci_callback)を直接ハンドリングする方法、またはリアルタイムOSを使用する方法がある
* タイミングにシビアでない処理をmain()に実装することを前提にprintf()をmain()でのみ使用することとし、ここではprintf()を使用する

```rx72n_envision_kit.c
#include <stdio.h>

#include "r_smc_entry.h"
#include "platform.h"
#include "r_cmt_rx_if.h"
#include "r_sci_rx_if.h"

#include "Pin.h"
#include "r_sci_rx_pinset.h"

void main(void);
void cmt_callback(void *arg);
void sci_callback(void *arg);
void my_sw_charput_function(char *data);
char my_sw_charget_function(void);

static sci_hdl_t sci_handle;

void main(void)
{
    uint32_t cmt_channel;
    R_CMT_CreatePeriodic(10, cmt_callback, &cmt_channel);
    sci_cfg_t   my_sci_config;

    /* Set up the configuration data structure for asynchronous (UART) operation. */
    my_sci_config.async.baud_rate    = 115200;
    my_sci_config.async.clk_src      = SCI_CLK_INT;
    my_sci_config.async.data_size    = SCI_DATA_8BIT;
    my_sci_config.async.parity_en    = SCI_PARITY_OFF;
    my_sci_config.async.parity_type  = SCI_EVEN_PARITY;
    my_sci_config.async.stop_bits    = SCI_STOPBITS_1;
    my_sci_config.async.int_priority = 15; /* disable 0 - low 1 - 15 high */

    R_Pins_Create();
    R_SCI_Open(SCI_CH2, SCI_MODE_ASYNC, &my_sci_config, sci_callback, &sci_handle);
    R_SCI_PinSet_SCI2();

    printf("Hello World\n");

    while(1);
}

void cmt_callback(void *arg)
{
	if(PORT4.PIDR.BIT.B0 == 1)
	{
		PORT4.PODR.BIT.B0 = 0;
	}
	else
	{
		PORT4.PODR.BIT.B0 = 1;
	}
}

void sci_callback(void *arg)
{

}

void my_sw_charput_function(char *data)
{
    uint32_t arg = 0;
    /* do not call printf()->charput in interrupt context */
    do
    {
        R_SCI_Control(sci_handle, SCI_CMD_TX_Q_BYTES_FREE, (void*)&arg);
    }
    while (SCI_CFG_CH2_TX_BUFSIZ != arg);
    R_SCI_Send(sci_handle, (uint8_t*)&data, 1);
}

char my_sw_charget_function(void)
{
	return 0;
}
```

