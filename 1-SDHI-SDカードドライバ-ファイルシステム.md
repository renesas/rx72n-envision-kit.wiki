# 目的
* FATファイルシステム「[TFAT](https://www.renesas.com/products/software-tools/software-os-middleware-driver/file-system/m3s-tfat-tiny-for-rx.html)」を介し、SDHIを用いてSDモードmicro SDカードと通信する
* micro SDカード挿入時にはLEDを周期的に点滅させ、未挿入時にはLEDを消す
* micro SDカード挿入後、フォルダとファイルをmicro SDカードに自動作成する

# 準備するもの
* 必須
  * RX72N Envision Kit × 1台
  * USBケーブル(USB Micro-B --- USB Type A) × 1 本
  * Windows PC × 1 台
    * Windows PC にインストールするツール
      * e2 studio 2020-07以降
        * 初回起動時に時間がかかることがある
          * CC-RX V3.02以降
  * micro SDカード(SD、SDHI、SDXC規格のいずれか) × 1 個

# 前提条件
 * [新規プロジェクト作成方法](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95) を完了すること
   * 本稿では、[新規プロジェクト作成方法](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95)で作成したLED0.1秒周期点滅プログラムにFATファイルシステムTFATを介してmicro SDカードと通信するためのコードを追加する形で実装する
  * 最新の[RX Driver Package](https://www.renesas.com/products/software-tools/software-os-middleware-driver/software-package/rx-driver-package.html)(FITモジュール)を使用すること
  * 事前にmicro SDカードをFAT32でフォーマットしておくこと

# 回路確認
* micro SD スロットはSDHI インタフェースを介してMCU と接続される
* RX72N Envision Kitでは、micro SD スロットは以下の信号とポートが割り当てられている
![circuit_SDHI](https://user-images.githubusercontent.com/69192275/91703206-c893ee00-ebb4-11ea-9c78-fe02c297e94b.png)
![pin_assign_table_sd](https://user-images.githubusercontent.com/69192275/91703286-e5c8bc80-ebb4-11ea-9366-5ac6c92de00c.png)
* RX72N Envision Kitでは、電源管理回路を使用してMCU により電源出力を制御し、SDHI への3.3V 電源出力を過負荷および短絡から保護する
  * この回路における電源出力用の信号線は```P42_SD_ENABLE```(ポート42に割り当て)である

# スマート・コンフィグレータ(SC)によるドライバソフトウェア/ミドルソフトウェアの設定
## コンポーネント追加
![setting_component](https://user-images.githubusercontent.com/69192275/91710706-a9e72480-ebbf-11ea-96fa-a1b5b74a38a2.png)
* 上記のように5個のコンポーネントを追加する
  * r_sdhi_rx (上記スクリーンショットで説明)
  * r_sys_time_rx
  * r_sdc_sdmem_rx
  * r_tfat_driver_rx
  * r_tfat_rx
* r_sdhi_rx が表示されない場合、「ソフトウェアコンポーネントの選択」ウィンドウにおいて「基本設定」を選択し「すべてのFITモジュールを表示」にチェックを入れる
## コンポーネント設定
### r_sdhi_rx
* SDHI関連設定を施す
  * SDHIチャネル0を使用
    | 設定項目 | 値 |
    | ---- | ---- |
    | Use SDHI Channel 0 | Used |
  * ![setting_sdhi1](https://user-images.githubusercontent.com/69192275/91710888-f16db080-ebbf-11ea-8c07-93938b4bcd79.png)
* SDHI関連の端子を使用する設定にする
  * CLK, CMD, CD, WP, D0, D1, D2, D3端子を使用
    | 設定項目 | 値 |
    | ---- | ---- |
    | Use CH0 SDHI_CD pin | Used |
    | Use CH0 SDHI_WP pin | Used |
    | SDHI_CLK端子 | 使用する |
    | SDHI_CMD端子 | 使用する |
    | SDHI_CD端子 | 使用する |
    | SDHI_WP端子 | 使用する |
    | SDHI_D0端子 | 使用する |
    | SDHI_D1端子 | 使用する |
    | SDHI_D2端子 | 使用する |
    | SDHI_D3端子 | 使用する |
  * ![setting_sdhi2](https://user-images.githubusercontent.com/69192275/91710902-f599ce00-ebbf-11ea-8b39-84b4a9abaac0.png)
### r_sys_time_rx
* 無し
### r_sdc_sdmem_rx
* SDモードSDカード制御関連の設定を施す
  * プロトコルステータス確認方法：Hardware 割り込み、データ転送方式：Software 転送
    | 設定項目 | 値 |
    | ---- | ---- |
    | Status check mode | Hardware Interrupt |
    | Data transfer type | Software transfers |
  * ![setting_sdc_sdmem](https://user-images.githubusercontent.com/69192275/91711056-35f94c00-ebc0-11ea-89db-f83f64497d41.png)
### r_tfat_driver_rx
* TFAT driver I/F関連の設定を施す
  * SDカードに使用するドライブ数：1、SDカードに使用するドライブ：Drive 0
    | 設定項目 | 値 |
    | ---- | ---- |
    | Number of SD memory card drives | 1 |
    | Memory drive 0 | SD memory card |
  * ![setting_tfat_driver](https://user-images.githubusercontent.com/69192275/91711138-59bc9200-ebc0-11ea-9404-acb83032afc4.png)
### r_tfat_rx
* 無し
### r_bsp
  * デフォルトで問題なし
### r_cmt_rx
  * デフォルトで問題なし
## 端子設定
* RX72N マイコンは、1個の端子に複数機能が割り当たっているため、どの機能を使用するかの設定をソフトウェアにより施す必要がある
    | 設定項目 | 値 |
    | ---- | ---- |
    | SDHI_CD | P25 |
    | SDHI_CLK | P21 |
    | SDHI_CMD | P20 |
    | SDHI_D0 | P22 |
    | SDHI_D1 | P23 |
    | SDHI_D2 | P87 |
    | SDHI_D3 | P17 |
    | SDHI_WP | P24 |
![setting_pin](https://user-images.githubusercontent.com/69192275/91711193-748f0680-ebc0-11ea-8195-4df4806c8b08.png)
## コード生成
* 上記の設定をすべて完了後、SCのコード生成を実行する
![setting_code_generate](https://user-images.githubusercontent.com/69192275/91711341-b8820b80-ebc0-11ea-83f9-4d7ae266f973.png)

# main()関数のコーディング
## コード全容
* ```main()```関数に以下の内容を記載する（説明は後述）
```72n_envision_kit.c
#include "platform.h"
#include "r_smc_entry.h"
#include "r_sdhi_rx_pinset.h"
#include "r_cmt_rx_if.h"
#include "r_sys_time_rx_if.h"
#include "r_sdc_sd_rx_if.h"
#include "r_sdc_sd_rx_config.h"
#include "r_tfat_driver_rx_config.h"

/* **** The #defines specify the ports used for card power supply. **** */
/* ==== SDHI Card No. 0 ==== */
#define R_SDC_SD_CFG_POWER_CARD0_PORT   4   /* Port Number (Uppercase only) */
#define R_SDC_SD_CFG_POWER_CARD0_BIT    2   /* Bit Number  */

/* **** Definitions of string conversion to access I/O registers. **** */
#define SFR1_PDR( x,y )        PORT ## x.PDR.BIT.B ## y        /* String "PORTx.PDR.BIT.By"    */
#define SFR2_PDR( x,y )        SFR1_PDR( x , y )               /* Refer to __PDR( x )          */
#define SFR1_PIDR( x,y )       PORT ## x.PIDR.BIT.B ## y       /* String "PORTx.PIDR.BIT.By"   */
#define SFR2_PIDR( x,y )       SFR1_PIDR( x , y )              /* Refer to __PIDR( x )         */
#define SFR1_PODR( x,y )       PORT ## x.PODR.BIT.B ## y       /* String "PORTx.PODR.BIT.By"   */
#define SFR2_PODR( x,y )       SFR1_PODR( x , y )              /* Refer to __PODR( x )         */
#define SFR1_PMR( x,y )        PORT ## x.PMR.BIT.B ## y        /* String "PORTx.PMR.BIT.By"    */
#define SFR2_PMR( x,y )        SFR1_PMR( x , y )               /* Refer to __PMR( x )          */
#define SFR1_DSCR( x,y )       PORT ## x.DSCR.BIT.B ## y       /* String "PORTx.DCSR.BIT.By"   */
#define SFR2_DSCR( x,y )       SFR1_DSCR( x , y )              /* Refer to __DSCR( x )         */
#define SFR1_MPC( x,y )        MPC.P ## x ## y ## PFS.BYTE     /* String "MPC.PxyPFS.BYTE"     */
#define SFR2_MPC( x,y )        SFR1_MPC( x , y )               /* Refer to __MPC( x )          */
#define SFR1_PCR( x,y )        PORT ## x.PCR.BIT.B ## y        /* String "PORTx.PCR.BIT.By"    */
#define SFR2_PCR( x,y )        SFR1_PCR( x , y )               /* Refer to __PCR( x )          */

/* **** Definitions of I/O registers of ports used for SDHI. **** */
/* ==== SDHI Card_No 0 ==== */
/* ---- Registers of the port used as SDHI_POWER. ---- */
/* If do not need the port for the SD card power supply control,
 * please enable #define SDC_SD_CFG_POWER_PORT_NONE. */
#if !defined(SDC_SD_CFG_POWER_PORT_NONE)
#define SDHI_POWER_CARD0_PDR    SFR2_PDR(R_SDC_SD_CFG_POWER_CARD0_PORT, R_SDC_SD_CFG_POWER_CARD0_BIT)
#define SDHI_POWER_CARD0_PODR   SFR2_PODR(R_SDC_SD_CFG_POWER_CARD0_PORT, R_SDC_SD_CFG_POWER_CARD0_BIT)
#define SDHI_POWER_CARD0_PMR    SFR2_PMR(R_SDC_SD_CFG_POWER_CARD0_PORT, R_SDC_SD_CFG_POWER_CARD0_BIT)
#define SDHI_POWER_CARD0_PCR    SFR2_PCR(R_SDC_SD_CFG_POWER_CARD0_PORT, R_SDC_SD_CFG_POWER_CARD0_BIT)
#endif /* #if !defined(SDC_SD_CFG_POWER_PORT_NONE) */

/* ==== #define for the card power supply ==== */
//#define SDC_SD_CFG_POWER_PORT_NONE */
#if !defined(SDC_SD_CFG_POWER_PORT_NONE)
/* 0 : Supplies Low to a port controlling a card power supply circuit.
 * 1 : Supplies High to a port controlling a card power supply circuit. */
#define SDC_SD_CFG_POWER_HIGH_ACTIVE    (1)
#endif /* #if !defined(SDC_SD_CFG_POWER_PORT_NONE) */

/* **** #define for Supplies the Power to the SD Card and waits **** */
#define SDC_SD_CFG_POWER_ON_WAIT        (100)   /* Uint : ms */
#define SDC_SD_CFG_POWER_OFF_WAIT       (100)   /* Uint : ms */

/* Overhead of 20 cycles or 4 loops to call/return. */
#define SDC_SD_OVERHEAD_LOOP_COUNT     (4)
/* Known number (4) of CPU cycles required to execute the loop. */
#define SDC_SD_CPU_CYCLES_PER_LOOP     (4)

#define FILESIZE (8u)   /* 8 Bytes */

/* Available delay units. */
typedef enum
{
    SDC_SD_DELAY_MICROSECS = 1000000,  /* Requested delay amount is in microseconds */
    SDC_SD_DELAY_MILLISECS = 1000,     /* Requested delay amount is in milliseconds */
    SDC_SD_DELAY_SECS = 1              /* Requested delay amount is in seconds */
} sdc_sd_delay_units_t;

uint32_t g_sdc_sd_work[TFAT_SDMEM_DRIVE_NUM][50];
uint8_t g_drv_tbl[TFAT_SDMEM_DRIVE_NUM];
FATFS g_fatfs[TFAT_SDMEM_DRIVE_NUM];
FIL g_file[TFAT_SDMEM_DRIVE_NUM];
/* 8 bytes data: Renesas\n */
const uint8_t filebuffer[FILESIZE] =
{
    0x52, 0x65, 0x6E, 0x65, 0x73, 0x61, 0x73, 0x0a,
};

void main(void);
static void initialize_sdc_demo (void);
sdc_sd_status_t r_sdc_sd_cd_callback (int32_t cd);
void idle_sdc_detection (void);
sdc_sd_status_t r_sdc_sd_callback (int32_t channel);
void tfat_sample (void);
sdc_sd_status_t r_sdc_sdmem_demo_power_init(uint32_t card_no);
sdc_sd_status_t r_sdc_sdmem_demo_power_on(uint32_t card_no);
sdc_sd_status_t r_sdc_sdmem_demo_power_off(uint32_t card_no);
bool r_sdc_sdmem_demo_softwaredelay(uint32_t delay, sdc_sd_delay_units_t units);
static void error_trap_r_sdc_sd (uint32_t sdc_sd_card_no);
void cmt_callback(void *arg);

void main(void)
{
    /* Initialize for this demo program */
    initialize_sdc_demo();

    printf("!!! Attach SD card. !!!\n");

    /* Idle task for SD card detection, 
     * then process file system tasks when occurring some SD card event */
    idle_sdc_detection();
}

static void initialize_sdc_demo (void)
{
    uint32_t cmt_channel;
    SYS_TIME sys_time;
    sdc_sd_status_t sdc_sd_status = SDC_SD_SUCCESS;

    /* Initialize pin settings for SDHI.
     * This function is generated by SDHI FIT's pin settings of the Smart Configurator. */
    R_SDHI_PinSetInit();

    /* System timer settings */
    R_SYS_TIME_Open();
    sys_time.year = 2020;
    sys_time.month = 1;
    sys_time.day = 1;
    sys_time.hour = 0;
    sys_time.min = 0;
    sys_time.sec = 0;
    R_SYS_TIME_SetCurrentTime( &sys_time);

    /* SD card driver Initialization */
    r_sdc_sdmem_demo_power_init(SDC_SD_CARD_NO0);
    sdc_sd_status = R_SDC_SD_Open(SDC_SD_CARD_NO0, SDHI_CH0, &g_sdc_sd_work[SDC_SD_CARD_NO0]);
    if (SDC_SD_SUCCESS != sdc_sd_status)
    {
        /* Function error_trap_r_sdc_sd() can not called because R_SDC_SD_GetErrCode initially needs R_SDC_SD_Open. */
        printf("ERROR: R_SDC_SD_Open. Error code (sdc_sd_status_t) is %d.\n", sdc_sd_status);
        while (1)
        {
            R_BSP_NOP();
        }
    }

    /* Register callback when SD card is inserted/removed */
    sdc_sd_status = R_SDC_SD_CdInt(SDC_SD_CARD_NO0, SDC_SD_CD_INT_ENABLE, r_sdc_sd_cd_callback);
    if (SDC_SD_SUCCESS != sdc_sd_status)
    {
        error_trap_r_sdc_sd(SDC_SD_CARD_NO0);
    }

    /* Setting of internal timer of SD card driver */
    R_CMT_CreatePeriodic(1000, (void (*) (void *)) R_SDC_SD_1msInterval, &cmt_channel);

    /* Table between SD card number of SD card driver and dirve number of TFAT */
    g_drv_tbl[SDC_SD_CARD_NO0] = TFAT_DRIVE_NUM_0;
}

sdc_sd_status_t r_sdc_sd_cd_callback (int32_t cd)
{
    sdc_sd_status_t sdc_sd_status = SDC_SD_SUCCESS;

    sdc_sd_status = R_SDC_SD_CdInt(SDC_SD_CARD_NO0, SDC_SD_CD_INT_DISABLE, 0);
    if (SDC_SD_SUCCESS != sdc_sd_status)
    {
        error_trap_r_sdc_sd(SDC_SD_CARD_NO0);
    }
    return SDC_SD_SUCCESS;
}

void idle_sdc_detection (void)
{
    sdc_sd_status_t sdc_sd_status = SDC_SD_SUCCESS;
    static sdc_sd_status_t sdc_sd_card_detection = SDC_SD_SUCCESS;
    static sdc_sd_status_t previous_sdc_sd_card_detection = SDC_SD_SUCCESS;
    sdc_sd_cfg_t sdc_sd_config;
    uint32_t drv_sdmem_cnt;
    uint32_t cmt_channel;

    while (1)
    {
        for (drv_sdmem_cnt = 0; drv_sdmem_cnt < TFAT_SDMEM_DRIVE_NUM; drv_sdmem_cnt++)
        {
            sdc_sd_card_detection = R_SDC_SD_GetCardDetection(drv_sdmem_cnt);
            if (previous_sdc_sd_card_detection != sdc_sd_card_detection)
            {
                /* Detected attached SD card */
                previous_sdc_sd_card_detection = sdc_sd_card_detection;
                if (SDC_SD_SUCCESS == sdc_sd_card_detection)
                {
                    printf("Detected attached SD card.\n");

                    /* SD card initialization */
                    r_sdc_sdmem_demo_power_on(drv_sdmem_cnt);
                    R_SDHI_PinSetTransfer();
                    R_SDC_SD_IntCallback(drv_sdmem_cnt, r_sdc_sd_callback);
                    sdc_sd_config.mode = SDC_SD_CFG_DRIVER_MODE;
                    sdc_sd_config.voltage = SDC_SD_VOLT_3_3;
                    sdc_sd_status = R_SDC_SD_Initialize(drv_sdmem_cnt, &sdc_sd_config, SDC_SD_MODE_MEM);
                    if (SDC_SD_SUCCESS != sdc_sd_status)
                    {
                        while (1)
                        {
                            R_BSP_NOP();
                        }
                    }

                    /* Start of blinking LED */
                    R_CMT_CreatePeriodic(10, cmt_callback, &cmt_channel);

                    /* Process file system tasks */
                    if (TFAT_DRIVE_NUM_0 == g_drv_tbl[drv_sdmem_cnt])
                    {
                        tfat_sample();
                    }

                    /* SD card de-initialization */
                    sdc_sd_status = R_SDC_SD_End(drv_sdmem_cnt, SDC_SD_MODE_MEM);
                    if (SDC_SD_SUCCESS != sdc_sd_status)
                    {
                        error_trap_r_sdc_sd(drv_sdmem_cnt);
                    }

                    printf("!!! Detach SD card !!!.\n");
                }
                else /* if (SDC_SD_SUCCESS == sdc_sd_card_detection) */
                {
                    /* Detected detached SD card */
                    previous_sdc_sd_card_detection = sdc_sd_card_detection;
                    if (SDC_SD_SUCCESS != sdc_sd_card_detection)
                    {
                        printf("Detected detached SD card.\n");
                        r_sdc_sdmem_demo_power_off(drv_sdmem_cnt);

                        /* End of blinking LED */
                        R_CMT_Stop(cmt_channel);
                    }
                } /* if (SDC_SD_SUCCESS == sdc_sd_card_detection) */
            } /* if (previous_sdc_sd_card_detection != sdc_sd_card_detection) */
        } /* for (drv_sdmem_cnt = 0; drv_sdmem_cnt < TFAT_SDMEM_DRIVE_NUM; drv_sdmem_cnt++) */
    } /* while (1) */
}

sdc_sd_status_t r_sdc_sd_callback (int32_t channel)
{
    return SDC_SD_SUCCESS;
}

void tfat_sample (void)
{
    const char *drv0 = "0:";
    const char *path_fld = "0:FLD";
    const char *path_txt = "0:FLD/TEXT.TXT";
    uint8_t drv_no = TFAT_DRIVE_NUM_0;
    FRESULT rst;
    UINT file_rw_cnt;

    printf("Start TFAT sample.\n");

    /* Mount the file system (Note delayed mounting) */
    rst = f_mount( &g_fatfs[drv_no], drv0, 0);
    if (FR_OK != rst)
    {
        printf("TFAT Error: Drive mount.\n");
    }

    /* Create the directory */
    rst = f_mkdir(path_fld);
    if (FR_OK != rst)
    {
        printf("TFAT Error: Directory creation.\n");
    }

    /* Create the file to be written */
    rst = f_open( &g_file[drv_no], path_txt, FA_CREATE_ALWAYS | FA_WRITE);
    if (FR_OK != rst)
    {
        printf("TFAT Error: File creation and open.\n");
    }
    /* Complete file open */

    /* Copy the contents to the newly created file */
    rst = f_write( &g_file[drv_no], (void *) filebuffer, sizeof(filebuffer), &file_rw_cnt);
    if (rst != FR_OK || file_rw_cnt < sizeof(filebuffer))
    {
        printf("TFAT Error: File writing operation.\n");
    }
    /* file write complete */

    /* Close the file */
    rst = f_close( &g_file[drv_no]);
    if (FR_OK != rst)
    {
        printf("TFAT Error: File close.\n");
    }

    printf("End TFAT sample.\n");
}

sdc_sd_status_t r_sdc_sdmem_demo_power_init(uint32_t card_no)
{
    if (SDC_SD_CARD_NO0 == card_no)
    {
#if !defined(SDC_SD_CFG_POWER_PORT_NONE)
        SDHI_POWER_CARD0_PMR    = 0x00;
        SDHI_POWER_CARD0_PCR    = 0x00;
    #if (SDC_SD_CFG_POWER_HIGH_ACTIVE == 1)
        SDHI_POWER_CARD0_PODR   = 0x00;     /* SDHI_POWER off */
    #else
        SDHI_POWER_CARD0_PODR   = 0x01;     /* SDHI_POWER off */
    #endif  /* (SDC_SD_CFG_POWER_HIGH_ACTIVE == 1) */
        SDHI_POWER_CARD0_PDR    = 0x01;
#endif  /* #if !defined(SDC_SD_CFG_POWER_PORT_NONE) */
    }
    else
    {
        /* User must create processing for device number 1 or later. */
    }

    return SDC_SD_SUCCESS;
}

sdc_sd_status_t r_sdc_sdmem_demo_power_on(uint32_t card_no)
{
#if !defined(SDC_SD_CFG_POWER_PORT_NONE)
    /* ---- Power On ---- */
    if (SDC_SD_CARD_NO0 == card_no)
    {
#if (SDC_SD_CFG_POWER_HIGH_ACTIVE == 1)
        SDHI_POWER_CARD0_PODR   = 0x01;     /* SDHI_POWER on */
#else
        SDHI_POWER_CARD0_PODR   = 0x00;     /* SDHI_POWER on */
#endif  /* (SDC_SD_CFG_POWER_HIGH_ACTIVE == 1) */
        if (1 == SDHI_POWER_CARD0_PODR)
        {
            /* Wait for the write completion. */
            R_BSP_NOP();
        }
    }
    else
    {
        /* User must create processing for device number 1 or later. */
    }

    /* ---- Supplies the Power to the SD Card and waits. ---- */
    if (true != r_sdc_sdmem_demo_softwaredelay(SDC_SD_CFG_POWER_ON_WAIT, SDC_SD_DELAY_MILLISECS))
    {
        return SDC_SD_ERR;
    }
#endif  /* #if !defined(SDC_SD_CFG_POWER_PORT_NONE) */
    return SDC_SD_SUCCESS;
}

sdc_sd_status_t r_sdc_sdmem_demo_power_off(uint32_t card_no)
{
#if !defined(SDC_SD_CFG_POWER_PORT_NONE)
    /* ---- Power Off ---- */
    if (SDC_SD_CARD_NO0 == card_no)
    {
#if (SDC_SD_CFG_POWER_HIGH_ACTIVE == 1)
        SDHI_POWER_CARD0_PODR   = 0x00;     /* SDHI_POWER off */
#else
        SDHI_POWER_CARD0_PODR   = 0x01;     /* SDHI_POWER off */
#endif  /* (SDC_SD_CFG_POWER_HIGH_ACTIVE == 1) */
        if (1 == SDHI_POWER_CARD0_PODR)
        {
            /* Wait for the write completion. */
            R_BSP_NOP();
        }
    }
    else
    {
        /* User must create processing for device number 1 or later. */
    }

    /* ---- Stops the Power to the SD Card and waits. ---- */
    if (true != r_sdc_sdmem_demo_softwaredelay(SDC_SD_CFG_POWER_OFF_WAIT, SDC_SD_DELAY_MILLISECS))
    {
        return SDC_SD_ERR;
    }
#endif  /* #if !defined(SDC_SD_CFG_POWER_PORT_NONE) */
    return SDC_SD_SUCCESS;
}

R_BSP_PRAGMA_STATIC_INLINE_ASM(r_sdc_sdmem_demo_delaywait)
void r_sdc_sdmem_demo_delaywait (unsigned long loop_cnt)
{
    R_BSP_ASM_INTERNAL_USED(loop_cnt)
    R_BSP_ASM_BEGIN
    R_BSP_ASM(    BRA.B   R_BSP_ASM_LAB_NEXT(0)     )
    R_BSP_ASM(    NOP                               )
    R_BSP_ASM_LAB(0:                                )
    R_BSP_ASM(    NOP                               )
    R_BSP_ASM(    SUB     #01H, R1                  )
    R_BSP_ASM(    BNE.B   R_BSP_ASM_LAB_PREV(0)     )
    R_BSP_ASM_END
}

bool r_sdc_sdmem_demo_softwaredelay(uint32_t delay, sdc_sd_delay_units_t units)
{
    uint64_t loop_cnt;

    /* Calculate the number of loops, accounting for the overhead of 20 cycles (4 loops at 5 cycles/loop) */
    loop_cnt = (((uint64_t)delay * (uint64_t)BSP_ICLK_HZ) / (SDC_SD_CPU_CYCLES_PER_LOOP * units))
                - SDC_SD_OVERHEAD_LOOP_COUNT;

    /* Make sure the request is valid and did not result in an overflow. */
    if ((loop_cnt > 0xFFFFFFFF) || (loop_cnt == 0) ||
        ((units != SDC_SD_DELAY_MICROSECS) && (units != SDC_SD_DELAY_MILLISECS) && (units != SDC_SD_DELAY_SECS)))
    {
        return (false);
    }
    r_sdc_sdmem_demo_delaywait((uint32_t)loop_cnt);
    return (true);
}

static void error_trap_r_sdc_sd (uint32_t sdc_sd_card_no)
{
    sdc_sd_status_t err_code;

    err_code = R_SDC_SD_GetErrCode(sdc_sd_card_no);

    R_SDC_SD_Log(0x00000001, 0x0000003f, 0x0001ffff);

    printf("ERROR: error code (sdc_sd_status_t) is %d.\n", err_code);
    while (1)
    {
        R_BSP_NOP();
    }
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
```
# 追加情報

## USBメモリ/eMMCカード/Serial Flashメモリを接続したい
* TFATはSDカードだけでなく以下の記憶メディアにも対応している
  * USBメモリ
  * eMMCカード
  * Serial Flashメモリ
* SDカード、USBメモリ、及び、eMMCカードは同時接続可能である（将来的にはSerial Flashメモリも同時接続できる予定）
* USBメモリを用いたデモプロジェクト（ターゲットボードはRenesas Starter Kit+ for RX72M）を以下からダウンロードできる
  * [オープンソースFAT ファイルシステム M3S-TFAT-Tiny モジュールFirmware Integration Technology](https://www.renesas.com/software/D4800306.html)
* USBメモリを接続するためには以下のソースコードを変更する
  * (工事中)
* eMMCカードを接続するためには以下のソースコードを変更する
  * (工事中)
* Serial Flashメモリを接続するためには以下のソースコードを変更する
  * (工事中)

## FATファイルシステムをリアルタイムOS(RTOS)と共に使いたい
* TFATはFreeRTOS及び[RI600V4](https://www.renesas.com/products/software-tools/software-os-middleware-driver/itron-os/ri600v4-for-rx-family.html)(Renesas製RXファミリ用μITRON)に対応している
* FreeRTOS及びRI600V4用のSC対応プロジェクトをe2 studioから簡単に作成することができる
  * プロジェクト生成時にプルダウンメニューから使用したいRTOSを選択する
  * ![rtos_selection](https://user-images.githubusercontent.com/69192275/91711278-a011f100-ebc0-11ea-803b-7980783dcae3.png)
    * なお、RI600V4をインストール済みの場合のみRI600V4を選択できる
## FATファイルシステムのLong Filename形式(LFN)を使いたい
* TFATはデフォルトでShort Filename形式(SFN)、8.3形式とも呼ばれる、に設定されている
  * SFN(8.3形式)
    * ドットを除く拡張子以外に最大8バイト、拡張子に最大3バイト
    * 小文字は大文字に置換される
  * LFN
    * FATファイルシステムにおいてファイル名の最大長が250文字（パスの最大長は259文字）
    * 大文字/小文字の区別がある
* LFNを有効にするためには以下のソースコードを変更すればよい
  * TFAT FITの```ffconf.h```
    * ```FF_USE_LFN```：```1```、```2```、```3```のいずれか
    * ```FF_MAX_LFN``` ：```12```~```255```のいずれか（ただし、基本的にはデフォルトの```255```でよい）


## ファイルシステムの日時取得にはCMTではなくRTCを使いたい
* SCを使用してRTC FITモジュールをプロジェクトに組み込むことで、CMTからRTCに簡単に変更できる
* ソースコードは以下の箇所を変更すればよい（動作未確認）
  * TFAT driver FITの```r_tfat_drv_if.c```の```get_fattime()```関数
    * システムタイマ FITモジュールの代わりにRTC FITモジュールのAPIを使用して日時取得するように変更
  * ```rx72n_envidion_kit.c```の```initialize_sdc_demo()```関数
    * システムタイマ FITモジュールの代わりにRTC FITモジュールの初期化を実施
