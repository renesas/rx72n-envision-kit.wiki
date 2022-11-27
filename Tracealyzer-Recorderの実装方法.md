# 準備する物
* 必須
    * RX72N Envision Kit × 1台
    * USBケーブル(USB Micro-B --- USB Type A) × 2 本
    * [USB-シリアル変換 PMODモジュール](https://store.digilentinc.com/pmod-usbuart-usb-to-uart-interface/) × 1 台
    * Windows PC × 1 台
        * Windows PC にインストールするツール
            * [e2 studio 2022-10](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.04以降
            * [Tracealyzer v4.6.6](https://percepio.com/tracealyzer/)
* ![image](https://user-images.githubusercontent.com/37968119/204113795-2aa37adf-519e-458f-8ac3-9853ab41afb2.png)

# 前提条件
* [[Tracealyzer使用方法]] を完了すること
* [[新規プロジェクト作成方法(FreeRTOS)]] を完了すること
    * 本稿では、[[新規プロジェクト作成方法(FreeRTOS)]]で作成したLED0.1秒周期点滅プログラムに[Tracealyzer Recorder](https://github.com/percepio/TraceRecorderSource)を実装し[Tracealyzer](https://percepio.com/tracealyzer/)によるFreeRTOS内部動作状態のモニタを実現する
    * なお、本稿の内容はRX72N Envision Kitを題材に解説しているが、RXファミリ全般で応用可能であり、モニタデータを出力する機能の端子設定等のボード依存の設定を[スマートコンフィグレータで設定変更](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%BB%E3%82%B3%E3%83%B3%E3%83%95%E3%82%A3%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)することで、任意のRXファミリのボードを題材とした解説としても利用可能である
    * 単にFreeRTOSやRXファミリの技術習得が目的の場合、RX72N Envision Kitより廉価に購入でき、かつ、マイコン機能を任意にボード外部に接続しやすい [RX-Family-Target-Board](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx-family-target-board-target-board-rx-family) シリーズを推奨する

# 前提知識
* [[Tracealyzer使用方法]]の[動作解説](https://github.com/renesas/rx72n-envision-kit/wiki/Tracealyzer%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E5%8B%95%E4%BD%9C%E8%A7%A3%E8%AA%AC)で解説している内容を理解すること
* Tracealyzer for FreeRTOSのTracealyzer Recorder部分の詳細な解説は以下ページが参考になる
  * https://percepio.com/docs/FreeRTOS/manual%20old/Recorder.html
* いくつかのデータ取得方法があるが、本稿ではデバッグで最も強力なリアルタイムでFreeRTOS内部状態をモニタ出来る[Streaming mode](https://percepio.com/docs/FreeRTOS/manual%20old/Recorder.html#Trace_Recorder_Library_Streaming_Mode) を実装する
* モニタデータは 20-200 KB/s (160 - 1600 kbps) のレートで生成されると記載がある
  * 実際にいくつかのケースでどのくらいのレートが必要になるかを例示する
    * [RX72N@240MHzでFreeRTOSで0.1秒周期でLEDを点滅させるプログラム](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95%28FreeRTOS%29)を実行した場合: 28.9 KB/s = 231.2 Kbps
      * ![image](https://user-images.githubusercontent.com/37968119/204113698-6731326c-ef8b-4882-b25c-cb0c379f078c.png)
    * [RX72N@240MHzでFreeRTOSで20個程度のタスクを並列で実行し画面表示機能を含むIoT装置的なシステムを実現するプログラム](https://github.com/renesas/rx72n-envision-kit/releases/tag/v2.0.0) : 224.8 KB/s = 1798.4 Kbps
      * ![image](https://user-images.githubusercontent.com/37968119/204113298-c194cbe9-4599-4c30-ba1f-fb90ec2b0d05.png)
* 本稿で利用するモニタ用の通信路はUART(900 Kbps設定)なので、上記のうちこの数値を超える例の場合はUARTではモニタデータを出力しきれない
  * この場合、Tracealyzer画面上では `missed event` が検出され、モニタデータが欠落した状態となり、モニタ結果の正確さが損なわれる
  * よって、`missed event` が検出された際には、通信速度に余裕がある通信路に変更することを推奨する
    * ネットワークスタックと高速な通信路(例えばEthernet)を利用するシステムの場合(例: [[新規プロジェクト作成方法(FreeRTOS(with IoT Libraries))]]) はこの問題が解消される
      * このケースの場合、ネットワークスタックと高速な通信路(例えばEthernet)を利用した[[複雑なシステムのTracealyzer Recorder実装方法]] 参照
* なお、RX72N Envision Kitに標準で搭載されるUSBシリアル変換チップはボーレート上限が 115200 bps であり、モニタデータの最小レートである20 KB/s (160 Kbps)を満たすことができないため、使えない
  * よって、高速な [USB-シリアル変換 PMODモジュール](https://store.digilentinc.com/pmod-usbuart-usb-to-uart-interface/) をボード上のPMODコネクタに増設して利用することとする

# プロジェクトを新規作成する
* [[新規プロジェクト作成方法(FreeRTOS)]] を参考に e2 studio で新規プロジェクトを作成する
* 利用するFreeRTOSのバージョンは 10.4.3-rx-1.0.6 とする
  * ![image](https://user-images.githubusercontent.com/37968119/204114662-97e96be9-4e84-4a8a-abbf-0b900390b67a.png)
* [[新規プロジェクト作成方法(FreeRTOS)]] の記事を作成した当時と比較し、ボードに依存する設定項目の多くが自動化されたため、[クロック設定](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%BB%E3%82%B3%E3%83%B3%E3%83%95%E3%82%A3%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E3%82%AF%E3%83%AD%E3%83%83%E3%82%AF%E8%A8%AD%E5%AE%9A) は不要になった
  * が、システム開発上、クロック設定値によりCPUクロック(ICLK)や周辺クロック(PCLK)が何MHzで動作しているのか、また、クロック源が何MHzでPLL(逓倍回路)の設定で何逓倍されていて、どのような分配器を経て各機能のクロックソースとなっているかなどを理解するためには、マイコンのハードウェアマニュアルを参照し、[クロック設定](https://github.com/renesas/rx72n-envision-kit/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%BB%E3%82%B3%E3%83%B3%E3%83%95%E3%82%A3%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E3%82%AF%E3%83%AD%E3%83%83%E3%82%AF%E8%A8%AD%E5%AE%9A)の項目及び出力コードを改めて確認することを推奨する
* また、[[新規プロジェクト作成方法(FreeRTOS)]] ではヒープサイズを 8KB で設定しているが、Tracealyzerの利用時は 128KB 以上を推奨する
  * モニタするFreeRTOSのリソース(タスクやセマフォなど)の量やシステムコールを呼び出す頻度に依存して必要になるバッファ量を柔軟に調整するため、多めのサイズ設定としている
  * 必要に応じてヒープサイズは調整すること
    * ![image](https://user-images.githubusercontent.com/37968119/204114762-34e53536-c108-419a-83e9-6ff5e60aeaa2.png)

# デバッガ設定と動作確認
* [[新規プロジェクト作成方法(FreeRTOS)]]の[デバッガ設定](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95%28FreeRTOS%29#%E3%83%87%E3%83%90%E3%83%83%E3%82%AC%E8%A8%AD%E5%AE%9A)と[動作確認](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95%28FreeRTOS%29#%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)の項目を実行
  * なお、[デバッガ設定](https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95%28FreeRTOS%29#%E3%83%87%E3%83%90%E3%83%83%E3%82%AC%E8%A8%AD%E5%AE%9A)の項目において、デバッガの設定項目の多く(メイン・クロック・ソース -> EXTAL に変更等)は、最新のe2 studio 2022-10 では自動化されており不要
* 実機上の青色LEDが点滅することを確認する

# Tracealyzer Recorder を e2 studio のプロジェクトに登録する
* 大まかなメカニズム、データフローを理解する
  * https://percepio.com/tracealyzer/freertostrace/gettingstarted-freertos/
* TracealyzerのヘルプからTraceRecorderフォルダを開く
  * ![image](https://user-images.githubusercontent.com/37968119/204116983-fac0b180-8d0b-4595-b24b-02016d4b39e7.png)
    * e2 studio のプロジェクトエクスプローラ上で「src」フォルダを右クリックし、「system explorer」を選択
      * ![image](https://user-images.githubusercontent.com/37968119/204117100-49526c08-f2b7-4fe2-acf7-d8d6d6b9aaa8.png)
        * Tracealyzerのヘルプから開いたTraceRecorderフォルダをすべて「src」フォルダにコピーする
    * TraceRecorderフォルダは以下のようにプロジェクト登録される
      * エクスプローラ上でstreamports 以下はすべて消しておき、代わりに「Renesas_RX_UART」フォルダとその内部にconfigフォルダ、includeフォルダを作って、「trcStreamPort.c」「trcStreamPort.h」「trcStreamPortConfig.h」「Readme-Streamport.txt」をそれぞれ空のファイルを作って置いておく
        * ![image](https://user-images.githubusercontent.com/37968119/204117072-9a27f3ae-24c5-47f1-9f37-815add42f09b.png)
* trcStreamPort.c に以下をコピーペーストする

```c
#include <string.h>

#include "trcRecorder.h"
#include "r_sci_rx_if.h"
#include "r_sci_rx_pinset.h"

#if (TRC_CFG_RECORDER_MODE == TRC_RECORDER_MODE_STREAMING)
#if (TRC_USE_TRACEALYZER_RECORDER == 1)

static uint8_t string[1024];
static uint8_t sci_buffer[1024];
static uint32_t sci_current_received_size = 0;
static volatile uint32_t wait_sending = 0;

extern sci_hdl_t sci_handle_tracealyzer;

void sci_callback_tracealyzer(void *arg);

traceResult xTraceStreamPortInitialize(TraceStreamPortBuffer_t* pxBuffer)
{
	TRC_ASSERT_EQUAL_SIZE(TraceStreamPortBuffer_t, TraceStreamPortUSBBuffers_t);

	if (pxBuffer == 0)
	{
		return TRC_FAIL;
	}

	return xTraceInternalEventBufferInitialize(pxBuffer->buffer, sizeof(pxBuffer->buffer));
}

traceResult prvTraceUARTTransmit(void* pvData, uint32_t uiSize, int32_t* piBytesSent)
{
	int32_t error_code = -1;

	while(1)
	{
		if(wait_sending)
		{
			xTraceKernelPortDelay(1);
		}
		else
		{
			break;
		}
	}

	if(uiSize < sizeof(string))
	{
		memcpy(string, pvData, uiSize);
		if(SCI_SUCCESS == R_SCI_Send(sci_handle_tracealyzer, string, uiSize))
		{
			wait_sending = 1;
			*piBytesSent = uiSize;
			error_code = 0;
		}
	}
	return error_code;
}

traceResult prvTraceUARTReceive(void* data, uint32_t uiSize, int32_t* piBytesReceived)
{
	if(sci_current_received_size == uiSize)
	{
		memcpy(data, sci_buffer, sci_current_received_size);
		*piBytesReceived = sci_current_received_size;
		sci_current_received_size = 0;
	}
	return 0;
}

void sci_callback_tracealyzer(void *arg)
{
	sci_cb_args_t   *p_args;
	p_args = (sci_cb_args_t *)arg;

	if (SCI_EVT_RX_CHAR == p_args->event)
	{
		R_SCI_Receive(p_args->hdl, &sci_buffer[sci_current_received_size], 1);
		if(sci_current_received_size == (sizeof(sci_buffer) - 1)) /* -1 means string terminator after "\n" */
		{
			sci_current_received_size = 0;
		}
		else
		{
			sci_current_received_size++;
		}
	}
	else if(SCI_EVT_TEI == p_args->event)
	{
		wait_sending = 0;
	}
}
```

* trcStreamPortConfig.h に以下をコピーペーストする

```c
#ifndef TRC_STREAM_PORT_CONFIG_H
#define TRC_STREAM_PORT_CONFIG_H

#ifdef __cplusplus
extern "C" {
#endif

/*******************************************************************************
* Configuration Macro: TRC_CFG_STREAM_PORT_INTERNAL_BUFFER_SIZE
*
* Specifies the size of the internal buffer.
******************************************************************************/
#define TRC_CFG_STREAM_PORT_INTERNAL_BUFFER_SIZE 1024

#ifdef __cplusplus
}
#endif

#endif /* TRC_STREAM_PORT_CONFIG_H */
```

* trcStreamPort.h に以下をコピーペーストする

```c
#ifndef TRC_STREAM_PORT_H
#define TRC_STREAM_PORT_H

#include <trcTypes.h>
#include <trcStreamPortConfig.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct TraceStreamPortBuffer
{
	uint8_t buffer[(TRC_CFG_STREAM_PORT_INTERNAL_BUFFER_SIZE) + sizeof(TraceUnsignedBaseType_t)];
} TraceStreamPortBuffer_t;

traceResult prvTraceUARTReceive(void* data, uint32_t uiSize, int32_t* piBytesReceived);

traceResult prvTraceUARTTransmit(void* pvData, uint32_t uiSize, int32_t* piBytesSent);

/**
 * @internal Stream port initialize callback.
 *
 * This function is called by the recorder as part of its initialization phase.
 *
 * @param[in] pxBuffer Buffer
 *
 * @retval TRC_FAIL Initialization failed
 * @retval TRC_SUCCESS Success
 */
traceResult xTraceStreamPortInitialize(TraceStreamPortBuffer_t* pxBuffer);

/**
 * @brief Allocates data from the stream port.
 *
 * @param[in] uiSize Allocation size
 * @param[out] ppvData Allocation data pointer
 *
 * @retval TRC_FAIL Allocate failed
 * @retval TRC_SUCCESS Success
 */
#define xTraceStreamPortAllocate(uiSize, ppvData) ((void)uiSize, xTraceStaticBufferGet(ppvData))

/**
 * @brief Commits data to the stream port, depending on the implementation/configuration of the
 * stream port this data might be directly written to the stream port interface, buffered, or
 * something else.
 *
 * @param[in] pvData Data to commit
 * @param[in] uiSize Data to commit size
 * @param[out] piBytesCommitted Bytes committed
 *
 * @retval TRC_FAIL Commit failed
 * @retval TRC_SUCCESS Success
 */
#define xTraceStreamPortCommit xTraceInternalEventBufferPush

/**
 * @brief Writes data through the stream port interface.
 *
 * @param[in] pvData Data to write
 * @param[in] uiSize Data to write size
 * @param[out] piBytesWritten Bytes written
 *
 * @retval TRC_FAIL Write failed
 * @retval TRC_SUCCESS Success
 */
#define xTraceStreamPortWriteData prvTraceUARTTransmit

/**
 * @brief Reads data through the stream port interface.
 *
 * @param[in] pvData Destination data buffer
 * @param[in] uiSize Destination data buffer size
 * @param[out] piBytesRead Bytes read
 *
 * @retval TRC_FAIL Read failed
 * @retval TRC_SUCCESS Success
 */
#define xTraceStreamPortReadData prvTraceUARTReceive

#define xTraceStreamPortOnEnable(uiStartOption) ((void)(uiStartOption), TRC_SUCCESS)

#define xTraceStreamPortOnDisable() (TRC_SUCCESS)

#define xTraceStreamPortOnTraceBegin() (TRC_SUCCESS)

#define xTraceStreamPortOnTraceEnd() (TRC_SUCCESS)

#ifdef __cplusplus
}
#endif

#endif /* TRC_STREAM_PORT_H */
```

* Readme-Streamport.txt は空のままでよい
