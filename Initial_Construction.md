# SHIFT ware ハンズオン - 初期構築編 -
SHIFT wareを使ってサーバの初期構築してみましょう。

## ハンズオンの目標
* SHIFT wareの設定対象(以降、ターゲット)にhttpd(Apache HTTP Server)をインストールする
* ターゲットのhttpdサービスを起動した状態にする
* ターゲットのhttpdサービスの自動起動設定を有効にする
* SHIFT wareコントロールマシン(以降、コントローラ)からターゲットのデフォルトページにアクセスする

![academy-01.png](images/academy-01.png)

## ハンズオン手順

### コントローラへのログイン
* 講師から提示されたアドレス、ポート番号を使って、SSHクライアントからコントローラへログインします。

### SHIFT wareのダウンロード
* 以下のコマンドを実行し、ホームディレクトリ直下にSHIFT wareをダウンロードします。

```
# git clone https://github.com/SHIFT-ware/shift_ware.git
```

* `shift_ware`ディレクトリに移動します。以降、このディレクトリで作業を行います。

```
# cd shift_ware
```

### PreDevツールの実行
まず、ターゲットをSHIFT wareが実行可能な状態にします。

* インベントリファイル(ターゲットへの接続情報を書くファイル)のサンプルをリネームし、有効化します。

```
# mv Shift_Env/tools/1-9901_PreDev.inventory.sample Shift_Env/tools/1-9901_PreDev.inventory
```

* インベントリファイルを開きます。

```
# vi Shift_Env/tools/1-9901_PreDev.inventory
```

* 以下のように修正します。ここで`<targetIP>`、`<targetPass>`にはそれぞれ「ターゲットのIPアドレス」、「ターゲットのrootパスワード」を講師に確認し、入力します。

```
[targethost]
<targetIP> ansible_ssh_pass=<targetPass>

[targethost:vars]
ansible_ssh_port=22
#全台共通の場合はここに記載
#ansible_ssh_pass=password
```

* `:wq`と入力してファイルを保存し、閉じます。

* 以下のコマンドでPreDevツールを実行します。`unreachable=0`、`failed=0`であればツールの実行は正常に完了しています。

```
# Shift_Bin/tools/1-9901_PreDev.sh run

~中略~

PLAY RECAP *********************************************************************
10.1.0.75                  : ok=15   changed=0    unreachable=0    failed=0
```

### Excel2YAMLの実行
ターゲットの設定内容を記載し、SHIFT wareが読み込める設定ファイルにしましょう。

**ここでは、コントローラではなくクライアントPCにて作業します。**

* 適当なディレクトリを作成します。

* [ここ](https://github.com/SHIFT-ware/hands-on/releases)からExcel2YAMLのサンプルファイル`Excel2YAML_sample_01.xlsm`をダウンロードし、先に作成したディレクトリに配置します。

* Microsoft Excelにて`Excel2YAML_sample_01.xlsm`を開きます。開いたら`編集を有効にする`ボタンをクリック、その後`コンテンツの有効化`ボタンをクリックして、編集可能な状態にします。

* `Inventory`シートを表示し、`<targetIP>`にターゲットのIP、`<targetPass>`にターゲットのrootパスワードを入力します。その後左上の`インベントリファイルを作成`ボタンをクリックします。

* `インベントリファイルを出力しました`と表示されたら、`OK`をクリックします。

* `<targetIP>`シートを表示し、`<targetIP>`にターゲットのIPを入力します。その後左上の`サーバ設定ファイルを作成`ボタンをクリックします。

* `サーバ設定ファイルを出力しました`と表示されたら、`OK`をクリックします。

* `Excel2YAML_sample_01.xlsm`を配置したディレクトリに以下のサブディレクトリが作成されたことを確認します。
  * inventory
  * property

* SCPクライアントを利用し、コントローラに接続します。その後以下のファイルをコントローラにコピーします。

|コピー元|コピー先|
|---|---|
|inventory/Ansible.1.inventory|Shift_Env/Ansible.1.inventory|
|inventory/Serverspec.1.inventory|Shift_Env/Serverspec.1.inventory|
|property/host_vars/\<targetIP\>.yml|Shift_Env/host_vars/\<targetIP\>.yml|
|property/properties.yml|Shift_Env/properties.yml|

### httpdパッケージの配置
httpdパッケージを`Shift_Env`に配置して、Shift wareが利用できるようにしましょう。

**ここでは再びコントローラで作業します。**

* 以下のコマンドでhttpdパッケージを含んだtarボールをダウンロードします。

```
# curl -O http://Shift-ware-Host/httpd-packages.tar.gz
```

* ダウンロードしたtarボールを解凍します。

```
# tar xvfz httpd-packages.tar.gz
```

* 以下のコマンドで解凍されたパッケージを全て`Shift_Env/files`の下に移動します。

```
# mv httpd-packages/* Shift_Env/files
```

### SHIFT wareの実行
SHIFT wareを実行し、httpdをターゲットにインストールしましょう。

* 以下のコマンドを実行し、Serverspecを実行します。まだ設定は行っていないため、`NG=5`と表示されれば成功です。

```
# Shift_Bin/Spec-play.sh run
```

* 以下のコマンドを実行し、Ansibleを実行します。PreDevツールと同様、`unreachable=0`、`failed=0`となれば設定は成功です。

```
# Shift_Bin/Ansible-play.sh run
```

* 以下のコマンドを実行し、Serverspecを実行します。今度は設定後となるため、`OK=5`と表示されれば成功です。

```
# Shift_Bin/Spec-play.sh run
```

* 最後にデフォルトページに以下のコマンドでアクセスできることを確認します。`It works!`と表示されれば成功です。

```
# curl <targetIP>
```

## 以上で初期構築編は終了です！
お疲れ様でした。一息ついてから[[設定変更編|Configure]]に進みましょう！

[トップページへ](Home)