# SHIFT ware ハンズオン - 初期構築編 -

## SHIFT wareコントロールマシンへのログイン
* 講師から提示されたアドレス、ポート番号に使って、SSHクライアントからSHIFT wareコントロールマシンへログインします。

## SHIFT wareのダウンロード
* 以下のコマンドを実行し、ホームディレクトリ直下にSHIFT wareをダウンロードします。

```
# git clone https://github.com/SHIFT-ware/shift_ware.git
```

* `shift_ware`ディレクトリに移動します。以降、このディレクトリで作業を行います。

```
# cd shift_ware
```

## PreDevツールの実行
まず、SHIFT wareの設定対象(以降、ターゲット)をSHIFT wareが実行可能な状態にします。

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

## Excel2YAMLの作成
## SHIFT wareの実行

[トップページへ](Home)