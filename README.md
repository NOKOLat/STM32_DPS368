# DPS368 STM32 HAL Library

Infineon DPS368 気圧・温度センサー用のSTM32 HALライブラリです。
Arduino向けのオリジナルライブラリをSTM32 HAL I2C/SPI用に移植しました。

[元ライブラリのリンク](https://github.com/Infineon/arduino-xensiv-dps3xx)

## 特徴

- STM32 HAL I2C/SPIドライバーを使用
- 3線式・4線式SPI対応
- FIFO機能対応
- 連続測定モード対応
- 単発測定モード対応

## 使用方法

### I2C接続の場合

```cpp
#include "DPS368/Dps3xx.h"
#include "i2c.h"

// センサーオブジェクトの作成
Dps3xx dps368;

// 初期化（デフォルトアドレス0x77）
dps368.begin(&hi2c1);

// または、カスタムアドレスで初期化
dps368.begin(&hi2c1, 0x76);

// プロダクトID、リビジョンIDの取得
uint8_t productId = dps368.getProductId();
uint8_t revisionId = dps368.getRevisionId();

// 単発測定
float temperature, pressure;
dps368.measureTempOnce(temperature);
dps368.measurePressureOnce(pressure);

// 連続測定の開始
dps368.startMeasureBothCont(
    DPS__MEASUREMENT_RATE_4,      // 温度測定レート: 4回/秒
    DPS__OVERSAMPLING_RATE_8,     // 温度オーバーサンプリング: 8倍
    DPS__MEASUREMENT_RATE_4,      // 圧力測定レート: 4回/秒
    DPS__OVERSAMPLING_RATE_8      // 圧力オーバーサンプリング: 8倍
);

// FIFOからデータを読み取り
float tempBuffer[DPS__FIFO_SIZE];
float prsBuffer[DPS__FIFO_SIZE];
uint8_t tempCount = DPS__FIFO_SIZE;
uint8_t prsCount = DPS__FIFO_SIZE;
dps368.getContResults(tempBuffer, tempCount, prsBuffer, prsCount);

// スタンバイモードに移行
dps368.standby();
```

### SPI接続の場合（4線式）

```cpp
#include "DPS368/Dps3xx.h"
#include "spi.h"
#include "gpio.h"

// センサーオブジェクトの作成
Dps3xx dps368;

// 初期化（4線式SPI）
dps368.begin(&hspi1, GPIOA, GPIO_PIN_4);

// 以降の使い方はI2Cと同じ
```

## 測定レートとオーバーサンプリングレート

以下の値が使用できます：

### 測定レート（Measurement Rate）
- `DPS__MEASUREMENT_RATE_1` - 1回/秒
- `DPS__MEASUREMENT_RATE_2` - 2回/秒
- `DPS__MEASUREMENT_RATE_4` - 4回/秒
- `DPS__MEASUREMENT_RATE_8` - 8回/秒
- `DPS__MEASUREMENT_RATE_16` - 16回/秒
- `DPS__MEASUREMENT_RATE_32` - 32回/秒
- `DPS__MEASUREMENT_RATE_64` - 64回/秒
- `DPS__MEASUREMENT_RATE_128` - 128回/秒

### オーバーサンプリングレート（Oversampling Rate）
- `DPS__OVERSAMPLING_RATE_1` - 1倍（オーバーサンプリングなし）
- `DPS__OVERSAMPLING_RATE_2` - 2倍
- `DPS__OVERSAMPLING_RATE_4` - 4倍
- `DPS__OVERSAMPLING_RATE_8` - 8倍
- `DPS__OVERSAMPLING_RATE_16` - 16倍
- `DPS__OVERSAMPLING_RATE_32` - 32倍
- `DPS__OVERSAMPLING_RATE_64` - 64倍
- `DPS__OVERSAMPLING_RATE_128` - 128倍

**注意:** 測定レートとオーバーサンプリングレートの組み合わせによっては、
センサーの動作時間が1秒を超えてしまう場合があります。
詳細はデータシートを参照してください。

## エラーコード

- `DPS__SUCCEEDED` (0) - 成功
- `DPS__FAIL_UNKNOWN` (-1) - 不明なエラー
- `DPS__FAIL_INIT_FAILED` (-2) - 初期化失敗
- `DPS__FAIL_TOOBUSY` (-3) - センサーがビジー状態
- `DPS__FAIL_UNFINISHED` (-4) - 測定未完了

## ファイル構成

- `Dps3xx.h/cpp` - DPS368/DPS310用のクラス
- `DpsClass.h/cpp` - ベースクラス（共通機能）
- `util/dps_config.h` - レジスタ定義と設定
- `util/dps3xx_config.h` - DPS3xx固有の設定
- `util/DpsRegister.h` - レジスタアドレス定義

## 移植元

このライブラリは以下のArduinoライブラリをSTM32 HAL用に移植したものです：
- Infineon DPS368 Arduino Library

## ライセンス

元のライブラリのライセンスに従います。
