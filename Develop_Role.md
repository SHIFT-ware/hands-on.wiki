# SHIFT ware ハンズオン - ロール開発編 -
SHIFT wareにロールを追加してみましょう。

## ハンズオンの目標
* 監視ツールmonitの設定・テストを行うロールを作成する
* 作成したロールを用いて、ターゲットのhttpdプロセスの監視を開始する

![academy-03.png](images/academy-03.png)

## ハンズオン手順
### Serverspecロールを開発する
* 次のコマンドでロール用のディレクトリを作成します。

```
# mkdir Serverspec/spec/1-0199_monit/
```

* 新規ファイル`main_spec.rb`を開きます。

```
# vi Serverspec/spec/1-0199_monit/main_spec.rb
```

* 以下のように記載します。

```
describe ("1-0199_monit") do
  describe package("epel-release") do
    it { should be_installed }
  end
  describe package("monit") do
    it { should be_installed }
  end

  if property[:monit][:conf_files] != nil
    property[:monit][:conf_files].each do |conf_file|
      describe file("/etc/monit.d/#{ conf_file[:name] }") do
        it { should be_file }
      end
    end
  end

  describe service("monit") do
    if property[:monit][:state] == "started"
      it { should be_running }
    elsif property[:monit][:state] == "stopped"
      it { should_not be_running }
    end

    if property[:monit][:enabled] == true
      it { should be_enabled }
    elsif property[:monit][:enabled] == false
      it { should_not be_enabled }
    end
  end
end
```

* `:wq`を入力し、ファイルを保存して閉じます。

### Ansibleロールを開発する
* 以下のコマンドでロール用のディレクトリと必要なサブディレクトリを作成します。

```
# mkdir -p Ansible/roles/1-0199_monit/{tasks,templates,handlers}
```

* タスクファイルを作成します。新規に`main.yml`ファイルを開きます。

```
# vi Ansible/roles/1-0199_monit/tasks/main.yml
```

* 以下のように記載します。

```
---
- name: install epel repository
  yum:
    name: epel-release
    state: installed

- name: install package
  yum:
    name: monit
    state: installed

- name: put monitoring setting file
  template:
    src: template.conf.j2
    dest: "/etc/monit.d/{{ item.name }}.conf"
  notify: restart monit
  with_items: "{{ monit.targets }}"

- name: manage monit service
  service:
    name: monit
    state: "{{ monit.state | default(omit) }}"
    enabled: "{{ monit.enabled | default(omit) }}"
```

* `:wq`を入力し、ファイルを保存して閉じます。

* テンプレートファイルを作成します。新規に`template.conf.j2`ファイルを開きます。

```
# vi Ansible/roles/1-0199_monit/templates/template.conf.j2
```

* 以下のように記載します。

```
check process {{ item.name }} with pidfile {{ item.pid_file }}
start program = "/sbin/service {{ item.name }} start"
stop program = "/sbin/service {{ item.name }} stop"
if 5 restarts within 5 cycles then unmonitor
```

* `:wq`を入力し、ファイルを保存して閉じます。

* ハンドラーファイルを作成します。新規に`main.yml`ファイルを開きます。

```
# vi Ansible/roles/1-0199_monit/handlers/main.yml
```

* 以下のように記載します。

```
---
- name: restart monit
  service:
    name: monit
    state: restarted
```

* `:wq`を入力し、ファイルを保存して閉じます。

* Playbookを修正します。既存の`site.yml`ファイルを開きます。

```
# vi Ansible/site.yml
```

* `1-0108_Pgpool-II`のエントリの直下に`1-0199_monit`のエントリを追加します。

◆変更前
```
- name: 1-0108_Pgpool-II
  hosts: 1-0108_Pgpool-II_GROUP
  become: yes
  roles:
    - 1-0108_Pgpool-II
```

◆変更後
```
- name: 1-0108_Pgpool-II
  hosts: 1-0108_Pgpool-II_GROUP
  become: yes
  roles:
    - 1-0108_Pgpool-II

- name: 1-0199_monit
  hosts: 1-0199_monit_GROUP
  become: yes
  roles:
    - 1-0199_monit
```

* `:wq`を入力し、ファイルを保存して閉じます。

### Excel2YAMLの編集
新規ロールに対する設定項目をExcel2YAMLに追加しましょう。

**ここでは、コントローラではなくクライアントPCにて作業します。**

* Microsoft Excelにて`Excel2YAML_sample_02.xlsm`を開きます。開いたら`編集を有効にする`ボタンをクリック、その後`コンテンツの有効化`ボタンをクリックして、編集可能な状態にします。

* `Inventory`シートを表示し、T列およびU列をコピーします。その後、V列を右クリックし`コピーしたセルの挿入`を選択します。

![academy-04.png](images/academy-04.png)

* 挿入した列の18行目に`1-0199_monit`と入力します。

* 挿入した列の20行目に`○`と入力します。

* `<targetIP>シート`を表示します。

* M列上の`+`ボタンをクリックして、管理者用パラメータを表示させます。

![academy-05.png](images/academy-05.png)

* 589行目から594行目をコピーします。その後、607行目を右クリックし`コピーしたセルの挿入`を選択します。

![academy-06.png](images/academy-06.png)

* コピーした行のC列からO列、およびV列の内容を削除します。

* コピーした行のN列に以下の内容をコピー&ペーストします。(一度メモ帳にコピーしてから、メモ帳の内容をペーストするとうまく張ることができます)

```
monit
  state
  enabled
  targets
    - name
      pid_file
```

![academy-07.png](images/academy-07.png)

* コピーした行のO列に以下の内容をコピー&ペーストします。

```
Object
String
Boolean
Object
String
String
```

* コピーした行のV列に以下の内容をコピー&ペーストします。

```
1-0199_monit
1-0199_monit
1-0199_monit
1-0199_monit
1-0199_monit
1-0199_monit
```

* M列上の`-`ボタンをクリックして、管理者用パラメータを閉じます。

![academy-08.png](images/academy-08.png)

* 607行C列目を選択して、以下の内容をコピー&ペーストします。

```
monit		
起動状態		
自動起動設定		
監視対象		
	名前	
	PIDファイルパス	
```

* 608行J列目を選択して、以下の内容をコピー&ペーストします。

```
started	started
yes	yes
	
httpd	httpd
/var/run/httpd.pid	/var/run/httpd.pid
```

### Excel2YAMLの実行
新規ロールに対する設定を付加した、設定ファイルを生成しましょう。

**引き続き、クライアントPCにて作業します。**

* `Inventory`シートを表示し、`<targetIP>`にターゲットのIP、`<targetPass>`にターゲットのrootパスワードを入力します。その後左上の`インベントリファイルを作成`ボタンをクリックします。

* `インベントリファイルを出力しました`と表示されたら、`OK`をクリックします。

* `<targetIP>`シートを表示し、`<targetIP>`にターゲットのIPを入力します。その後左上の`サーバ設定ファイルを作成`ボタンをクリックします。

* `サーバ設定ファイルを出力しました`と表示されたら、`OK`をクリックします。

* SCPクライアントを利用し、コントローラに接続します。その後以下のファイルをコントローラにコピーします。

|コピー元|コピー先|
|---|---|
|inventory/Ansible.1.inventory|Shift_Env/Ansible.1.inventory|
|inventory/Serverspec.1.inventory|Shift_Env/Serverspec.1.inventory|
|property/host_vars/\<targetIP\>.yml|Shift_Env/host_vars/\<targetIP\>.yml|
|property/properties.yml|Shift_Env/properties.yml|

### SHIFT wareの実行
SHIFT wareを実行し、監視設定が有効になっていることを確認しましょう。

**ここでは再びコントローラで作業します。**

* 以下のコマンドを実行し、Serverspecを実行します。まだ設定は行っていないため、`NG=4`と表示されれば成功です。

```
# Shift_Bin/Spec-play.sh run
```

* 以下のコマンドを実行し、Ansibleを実行します。PreDevツールと同様、`unreachable=0`、`failed=0`となれば設定は成功です。

```
# Shift_Bin/Ansible-play.sh run
```

* 以下のコマンドを実行し、Serverspecを実行します。今度は設定後となるため、`OK=26`と表示されれば成功です。

```
# Shift_Bin/Spec-play.sh run
```

* 以下のコマンドで`<targetIP>/academy/`にアクセスできているか、監視します。

```
# watch -n 1 curl <targetIP>/academy/
```

* 新しくSSHクライアントを起動し、ターゲットにログインします。その後以下のコマンドで、monitがhttpdを監視していることを確認します。`monitoring status`が`Monitored`になっていれば監視が行われている状態です。

```
# monit status
The Monit daemon 5.14 uptime: 5h 46m

Process 'httpd'
  status                            Running
  monitoring status                 Monitored
...
```

* ターゲットで以下のコマンドを入力し、httpdを異常終了させます。

```
# kill `cat /var/run/httpd.pid`
```

* コントローラで`<targetIP>/academy/`へのアクセスが出来なくなったことを確認します。しかし約1分後、自動的にアクセス可能な状態に復旧することを確認します。

## 以上でSHIFT ware ハンズオンは終了です！
SHIFT wareの使用感を感じていただくことが出来ましたでしょうか？
是非、実環境でもSHIFT wareをご活用ください。
お疲れ様でした！

[トップページへ](Home)

