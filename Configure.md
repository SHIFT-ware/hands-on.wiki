# SHIFT ware ハンズオン - 設定変更編 -
SHIFT wareでサーバの設定変更をしてみましょう。

## ハンズオンの目標
* ターゲットのhttpdサービスがハンズオン共有のAPサーバ(Tomcat)と連携するように設定する
* コントローラからターゲットの特定URL経由でAPサーバのアプリにアクセスする

![academy-02.png](images/academy-02.png)

## ハンズオン手順

### Excel2YAMLの実行
新たなターゲットの設定を記載し、設定ファイルを再生成しましょう。

**ここでは、コントローラではなくクライアントPCにて作業します。**

* [ここ](https://github.com/SHIFT-ware/hands-on/releases)からExcel2YAMLのサンプルファイル`Excel2YAML_sample_02.xlsm`をダウンロードし、`Excel2YAML_sample_01.xlsm`を配置したのと同じディレクトリに配置します。

* Microsoft Excelにて`Excel2YAML_sample_02.xlsm`を開きます。開いたら`編集を有効にする`ボタンをクリック、その後`コンテンツの有効化`ボタンをクリックして、編集可能な状態にします。

* `<targetIP>`シートを表示し、`<targetIP>`にターゲットのIPを入力します。その後左上の`サーバ設定ファイルを作成`ボタンをクリックします。

* `サーバ設定ファイルを出力しました`と表示されたら、`OK`をクリックします。

* SCPクライアントを利用し、コントローラに接続します。その後以下のファイルをコントローラにコピーします。

|コピー元|コピー先|
|---|---|
|property/host_vars/\<targetIP\>.yml|Shift_Env/host_vars/\<targetIP\>.yml|
|property/properties.yml|Shift_Env/properties.yml|

### SHIFT wareの実行
SHIFT wareを実行し、httpdの設定を変更しましょう。

**ここでは再びコントローラで作業します。**

* 以下のコマンドを実行し、Serverspecを実行します。まだ設定は行っていないため、`NG=16`と表示されれば成功です。

```
# Shift_Bin/Spec-play.sh run
```

* 以下のコマンドを実行し、Ansibleを実行します。PreDevツールと同様、`unreachable=0`、`failed=0`となれば設定は成功です。

```
# Shift_Bin/Ansible-play.sh run
```

* 以下のコマンドを実行し、Serverspecを実行します。今度は設定後となるため、`OK=22`と表示されれば成功です。

```
# Shift_Bin/Spec-play.sh run
```

* 最後に`<targetIP>/academy/`に以下のコマンドでアクセスできることを確認します。SHIFT wareの文字が表示されれば成功です。

```
# curl <targetIP>/academy/
```

## 以上で設定変更編は終了です！
慣れてきましたでしょうか？ 余力のある方は[[ロール開発編|Develop_Role]]に進みましょう！

[トップページへ](Home)