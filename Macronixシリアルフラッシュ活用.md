# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 2 本
    * Windows PC × 1 台
* Windows PC にインストールするツール
    * [e2 studio 2020-04](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
        * 初回起動時に時間がかかることがある

# 前提条件
* [[デバッグ方法]] を完了すること
* [[新規プロジェクト作成方法]] を完了すること
    * 本稿では、[[新規プロジェクト作成方法]]で作成したLED0.1秒周期点滅プログラムにMacronixシリアルフラッシュアクセス方法のコードを追加する形で実装する

# 回路確認
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/027_board_serial_flash.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/027_board_serial_flash.png" width="480px" target="_blank"></a>
    * QSPI(Quad Serial Peripheral Interface)とは、上記回路のSIO0-SIO3のようにデータ信号線が4本、データ同期クロック信号線が1本、チップセレクト信号線が1本の計6本のインタフェースである
    * 通常SPIはデータ信号線が1本であり、それに対しQSPIではデータ信号線が4本である
    * 従ってQSPIはSPIに対し1クロックあたりの転送効率が4倍になっているため高速である

# スマートコンフィグレータによるQSPI用ドライバソフトウェアの設定
## コンポーネント追加
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/028_e2_studio_sc5.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/028_e2_studio_sc5.png" width="480px" target="_blank"></a>
    * 上記のように4個のコンポーネントを追加する
        * r_qspi_smstr_rx (上記スクリーンショットで説明)
        * r_flash_spi
        * r_memdrv_rx
        * r_sys_time_rx

## コンポーネント設定
### r_qspi_smstr_rx
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/029_e2_studio_sc6.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/029_e2_studio_sc6.png" width="480px" target="_blank"></a>

### r_flash_spi
* 無し（あとでソースコードの微調整が必要）

### r_memdrv_rx
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/032_e2_studio_sc9.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/032_e2_studio_sc9.png" width="480px" target="_blank"></a>

### r_sys_time_rx
* 無し

## 端子設定
* <a href="https://github.com/renesas/rx72n-envision-kit/wiki/data/030_e2_studio_sc7.png" target="_blank"><img src="https://github.com/renesas/rx72n-envision-kit/wiki/data/030_e2_studio_sc7.png" width="480px" target="_blank"></a>
    * RX72N マイコンは、1個の端子に複数機能が割り当たっているため、どの機能を使用するかの設定をソフトウェアにより施す必要がある
    * RX72N Envision KitではQSPIシリアルフラッシュはPD2, PD3, PD5, PD6, PD7の5本で制御を行う
    * PD4は#CS(チップセレクト)に繋いであり、この端子のみQSPI機能ではなく汎用ポート機能を用いて制御するため、r_flash_spi側のFITモジュールにより個別に設定を行う（要改善）
    * 上記のようにスマートコンフィグレータ上で端子設定を行い、コード生成する

### r_flash_spi (ソースコードの微調整)
* /src/smc_gen/r_config/r_flash_spi_pin_config.h
```
#define FLASH_SPI_CS_DEV0_CFG_PORTNO    'D'     /* Device 0 Port Number : FLASH SS#    */
#define FLASH_SPI_CS_DEV0_CFG_BITNO     '4'     /* Device 0 Bit Number  : FLASH SS#    */
```

## main()関数のコーディング
* 以下のように rx72n_envision_kit.c にコード追加を行う
* <工事中>
    * 以下コードをもってこればよいはず
        * ${base_folder}/rx72n-envision-kit/vendors/renesas/boards/rx72n-envision-kit/aws_demos/application_code/renesas_code/serial_flash_task.c
