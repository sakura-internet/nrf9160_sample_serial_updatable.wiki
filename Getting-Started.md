本サンプルではnRF9160のSDKであるnRF Connect SDKのv2.1.1を使用しています。

nRF Connect SDK v2.1.1のインストールが済んでいない場合は[ビルド環境の構築](ビルド環境の構築)を参考にインストールを行ってください。

### 開発環境の起動

nRF DesktopからTootchain Managerを起動し、`nRF Connect SDK v2.1.1`の右側のドロップダウンリストから`Open bash`を選択します。

![image](https://user-images.githubusercontent.com/13743353/207214536-8c2cd6cc-a208-42f6-938d-72be43107f55.png)

### サンプルのソースコードを取得

```
git clone https://github.com/sakura-internet/nrf9160_sample_serial_updatable.git
```

### ビルド

サンプルプログラムのプロジェクトディレクトリへ移動しwest buildコマンドでビルドを実行します。

※ターゲットボードにSCM-LTEM1NRFを指定する場合
```
cd nrf9160_sample_serial_updatable
west build -b scm-ltem1nrf_nrf9160_ns
```

### 書き込み

J-Linkとターゲットボードを接続した状態でwest flashコマンドで書き込みを実行します。

```
west flash
```