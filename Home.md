# Serial updatable sample for nRF9160

## 概要
本サンプルはnRF9160でnRF Connect SDKでプログラムを作成した際にシリアルポート(UART)経由でアプリケーションの更新(以降、シリアルアップデートと記載)が行えるように構成する方法の提示と、シリアルアップデート可能なアプリケーションを作成する際のテンプレートとして使用していただくことを想定しています。

本サンプルは以下の2部構成となっています。

* シリアルアップデートを有効にしたブートローダー
* シリアルアップデートに対応したLED明滅アプリケーション

本サンプルをテンプレートとして作成したアプリケーションはJ-Link等のデバッガを使用せずにアプリケーションの更新が可能となります。

## ターゲット環境

### ターゲットボード

| ボード名 | 説明 |
|----|----|
| SCM-LTEM1NRF | [さくらのモノプラットフォーム開発キット DIP型LTEモジュール基板](https://iot.sakura.ad.jp/platform/service/dev-kit/) |

### 開発環境

本サンプルではnRF9160のSDKであるnRF Connect SDKのv2.1.1を使用しています。  
ビルド環境のインストール、ソースコードの取得、ビルド方法については[Getting Started](Getting Started)を参照してください。

## シリアルアップデートの実行

### 準備

PCからイメージをターゲットボードに送るために[mcumgr](https://docs.zephyrproject.org/latest/services/device_mgmt/mcumgr.html)を使用します。  

### 実行

シリアルアップデートを受け付けるMCUbootモードで起動するためSCM-LTEM1NRFの`PIN20`(`WAKE_IN`)をGNDに接続した状態で電源を入れます。
MCUbootモードで起動するとLED Aが点灯します。

mcumgrの接続定義を作成します

```
mcumgr ....
```

mcumgr image uploadコマンドでアプリケーションのイメージファイル(app_update.bin)を送ります

```
mcumgr -c comX image upload ....
```

```

```

アップロードが完了したら電源を再投入するかmcumgr resetコマンドでソフトウェアリセットをかけます

```
mcumgr -c comX reset
```