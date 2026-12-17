Windows PowerShell 5.1
Copyright (C) Microsoft Corporation.All rights reserved.

PS C:\Users\kuta6> ssh root@192.168.0.12
The authenticity of host '192.168.0.12 (192.168.0.12)' can't be established.
ED25519 key fingerprint is SHA256:uFZEanfKJpfmhgdzoRFZjpIRPHDBC8VgqWuLB+Qq4I0.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.0.12' (ED25519) to the list of known hosts.
root@192.168.0.12's password:
Last login: Tue Dec 15 21:41:58 2026
[root@localhost ~]# timedatectl
               Local time: Tue 2026-12-15 21:58:52 JST
           Universal time: Tue 2026-12-15 12:58:52 UTC
                 RTC time: Tue 2026-12-15 12:56:17
                Time zone: Asia/Tokyo (JST, +0900)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
[root@localhost ~]# grep -E "^(pool|server)" /etc/chrony.conf
pool 2.almalinux.pool.ntp.org iburst
[root@localhost ~]# sed -i 's/^pool /#pool /' /etc/chrony.conf
cat << 'EOF' >> /etc/chrony.conf
server ntp1.jst.mfeed.ad.jp iburst
server ntp2.jst.mfeed.ad.jp iburst
server ntp3.jst.mfeed.ad.jp iburst
EOF
[root@localhost ~]# systemctl restart chronyd
chronyc sources
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
[root@localhost ~]# grep -E "^(#?pool|server)" /etc/chrony.conf
#pool 2.almalinux.pool.ntp.org iburst
server ntp1.jst.mfeed.ad.jp iburst
server ntp2.jst.mfeed.ad.jp iburst
server ntp3.jst.mfeed.ad.jp iburst
[root@localhost ~]# chronyc sources
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^+ ntp1.jst.mfeed.ad.jp          2   6    77    31   -212us[ -212us] +/-   33ms
^* ntp2.jst.mfeed.ad.jp          2   6    77    31   -750us[-1681us] +/-   34ms
^+ ntp3.jst.mfeed.ad.jp          2   6    77    30    -68us[  -68us] +/-   53ms
[root@localhost ~]# systemctl status firewalld
● firewalld.service - firewalld - dynamic firewall daemon
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-15 21:38:51 JST; 31min ago
       Docs: man:firewalld(1)
   Main PID: 721 (firewalld)
      Tasks: 2 (limit: 10634)
     Memory: 38.3M (peak: 40.3M)
        CPU: 640ms
     CGroup: /system.slice/firewalld.service
             └─721 /usr/bin/python3 -s /usr/sbin/firewalld --nofork --nopid

Dec 15 21:38:43 localhost systemd[1]: Starting firewalld - dynamic firewall daemon...
Dec 15 21:38:51 localhost systemd[1]: Started firewalld - dynamic firewall daemon.
[root@localhost ~]# systemctl enable --now firewalld
[root@localhost ~]# systemctl status firewalld
● firewalld.service - firewalld - dynamic firewall daemon
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-15 21:38:51 JST; 32min ago
       Docs: man:firewalld(1)
   Main PID: 721 (firewalld)
      Tasks: 2 (limit: 10634)
     Memory: 38.3M (peak: 40.3M)
        CPU: 640ms
     CGroup: /system.slice/firewalld.service
             └─721 /usr/bin/python3 -s /usr/sbin/firewalld --nofork --nopid

Dec 15 21:38:43 localhost systemd[1]: Starting firewalld - dynamic firewall daemon...
Dec 15 21:38:51 localhost systemd[1]: Started firewalld - dynamic firewall daemon.
Dec 15 22:11:05 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
[root@localhost ~]# getenforce
sed -i 's/^SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
grep "^SELINUX=" /etc/selinux/config
Enforcing
SELINUX=disabled
[root@localhost ~]# reboot
[root@localhost ~]# Connection to 192.168.0.12 closed by remote host.
Connection to 192.168.0.12 closed.
PS C:\Users\kuta6> ssh root@192.168.0.12
root@192.168.0.12's password:
Last login: Tue Dec 15 21:56:35 2026 from 192.168.0.7
[root@localhost ~]# getenforce
chronyc sources
Disabled
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^+ ntp1.jst.mfeed.ad.jp          2   6    77    15  +2353us[ -550us] +/-   34ms
^* ntp2.jst.mfeed.ad.jp          2   6    77    14  +2080us[ -824us] +/-   34ms

## 3. OSインストール後の初期設定

### 3-1. タイムゾーンの設定（JST）
* **作業の目的**
  * サーバのシステム時刻を日本標準時（JST）に統一し、ログのタイムスタンプや定期実行処理のズレを防ぐため。
* **参照した一次情報源**
  * `man timedatectl`
* **実行したコマンドと結果**
```text
timedatectl
```
* **結果の確認・気づき**
  * OSインストール時に「日本」を選択していたため、初期状態で `Time zone: Asia/Tokyo (JST, +0900)` に設定されていることを確認した。

---

### 3-2. NTPサーバとの時刻同期（chrony）
* **作業の目的**
  * 指定されたNTPサーバ（`ntp1.jst.mfeed.ad.jp` 〜 `ntp3.jst.mfeed.ad.jp`）と時刻同期を行い、サーバ間の時刻誤差による認証エラーやログ不整合を防ぐため。
* **参照した一次情報源**
  * `man chronyd` / `man chronyc`
  * chrony 公式ドキュメント https://chrony-project.org/
* **実行したコマンドと結果**
```text
grep -E "^(pool|server|#pool)" /etc/chrony.conf
systemctl restart chronyd
chronyc sources
```
* **結果の確認・気づき**
  * デフォルトの `pool 2.almalinux.pool.ntp.org iburst` をコメントアウトし、指定の3つのNTPサーバを追記して `chronyd` を再起動した。
  * `chronyc sources` の出力で指定サーバが参照され、先頭に `^*`（同期中）が付与されていることを確認した。

---

### 3-3. ファイアウォールの有効化（firewalld）
* **作業の目的**
  * 不要なポートへの外部アクセスを遮断し、必要な通信のみを許可する基本的なセキュリティ対策を有効にするため。
* **参照した一次情報源**
  * `man firewall-cmd` / `man systemctl`
  * firewalld 公式ドキュメント https://firewalld.org/
* **実行したコマンドと結果**
```text
systemctl status firewalld --no-pager
firewall-cmd --list-all
```
* **結果の確認・気づき**
  * `Loaded: loaded (...; enabled; ...)` かつ `Active: active (running)` となっており、起動およびOS再起動時の自動起動が有効であることを確認した（以降のWeb公開時に `http` サービスの許可設定を追加する）。

---

### 3-4. SELinuxの無効化
* **作業の目的**
  * 課題要件に基づき、検証環境でのWebサーバ・データベース構築時のアクセス権限制限による予期せぬ動作ブロックを回避するため。
* **参照した一次情報源**
  * `man getenforce` / `man selinux`
* **実行したコマンドと結果**
```text
getenforce
grep "^SELINUX=" /etc/selinux/config
```
* **結果の確認・気づき**
  * 初期状態が `Enforcing` であることを確認したうえで、`/etc/selinux/config` の `SELINUX=enforcing` を `SELINUX=disabled` に変更した。
  * 設定反映にはOSの再起動が必要なため `reboot` を実行し、再ログイン後の `getenforce` で `Disabled` になっていることを確認した。


PS C:\Users\kuta6> ssh root@192.168.0.12
root@192.168.0.12's password:
Last login: Tue Dec 15 22:15:41 2026 from 192.168.0.7
[root@localhost ~]# firewall-cmd --add-service=http --permanent
firewall-cmd --reload
firewall-cmd --list-all
success
success
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: enp0s3
  sources:
  services: cockpit dhcpv6-client http ssh
  ports:
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
[root@localhost ~]# mkdir -p /var/www/kuroda-hbtask.local
mkdir -p /var/www/taiji-hbtask.local

echo "<h1>Welcome to kuroda-hbtask.local</h1>" > /var/www/kuroda-hbtask.local/index.html
echo "<h1>Welcome to taiji-hbtask.local</h1>" > /var/www/taiji-hbtask.local/index.html
[root@localhost ~]# cat /var/www/kuroda-hbtask.local/index.html /var/www/taiji-hbtask.local/index.html
<h1>Welcome to kuroda-hbtask.local</h1>
<h1>Welcome to taiji-hbtask.local</h1>
[root@localhost ~]# cat << 'EOF' > /etc/httpd/conf.d/vhost.conf
<VirtualHost *:80>
    ServerName kuroda-hbtask.local
    DocumentRoot /var/www/kuroda-hbtask.local
    ErrorLog /var/log/httpd/kuroda-hbtask.local-error.log
    CustomLog /var/log/httpd/kuroda-hbtask.local-access.log combined
</VirtualHost>

<VirtualHost *:80>
    ServerName taiji-hbtask.local
    DocumentRoot /var/www/taiji-hbtask.local
    ErrorLog /var/log/httpd/taiji-hbtask.local-error.log
    CustomLog /var/log/httpd/taiji-hbtask.local-access.log combined
</VirtualHost>
EOF
-bash: /etc/httpd/conf.d/vhost.conf: No such file or directory
[root@localhost ~]# httpd -t
systemctl restart httpd
-bash: httpd: command not found
Failed to restart httpd.service: Unit httpd.service not found.
[root@localhost ~]# dnf install -y httpd
Last metadata expiration check: 0:32:00 ago on Tue Dec 15 22:11:24 2026.
Dependencies resolved.
========================================================================================================================
 Package                            Architecture        Version                            Repository              Size
========================================================================================================================
Installing:
 httpd                              x86_64              2.4.62-13.el9_9.10                 appstream               47 k
Installing dependencies:
 almalinux-logos-httpd              noarch              90.7-1.el9                         appstream               18 k
 apr                                x86_64              1.7.0-12.el9_3                     appstream              122 k
 apr-util                           x86_64              1.6.1-23.el9_8.1                   appstream               94 k
 apr-util-bdb                       x86_64              1.6.1-23.el9_8.1                   appstream               12 k
 httpd-core                         x86_64              2.4.62-13.el9_9.10                 appstream              1.4 M
 httpd-filesystem                   noarch              2.4.62-13.el9_9.10                 appstream               15 k
 httpd-tools                        x86_64              2.4.62-13.el9_9.10                 appstream               81 k
 mailcap                            noarch              2.1.49-5.el9                       baseos                  32 k
Installing weak dependencies:
 apr-util-openssl                   x86_64              1.6.1-23.el9_8.1                   appstream               14 k
 mod_http2                          x86_64              2.0.26-7.el9_9.2                   appstream              164 k
 mod_lua                            x86_64              2.4.62-13.el9_9.10                 appstream               61 k

Transaction Summary
========================================================================================================================
Install  12 Packages

Total download size: 2.0 M
Installed size: 6.1 M
Downloading Packages:
(1/12): almalinux-logos-httpd-90.7-1.el9.noarch.rpm                                     117 kB/s |  18 kB     00:00
(2/12): apr-util-1.6.1-23.el9_8.1.x86_64.rpm                                            498 kB/s |  94 kB     00:00
(3/12): apr-util-bdb-1.6.1-23.el9_8.1.x86_64.rpm                                        281 kB/s |  12 kB     00:00
(4/12): apr-1.7.0-12.el9_3.x86_64.rpm                                                   619 kB/s | 122 kB     00:00
(5/12): apr-util-openssl-1.6.1-23.el9_8.1.x86_64.rpm                                    331 kB/s |  14 kB     00:00
(6/12): httpd-2.4.62-13.el9_9.10.x86_64.rpm                                             1.1 MB/s |  47 kB     00:00
(7/12): httpd-filesystem-2.4.62-13.el9_9.10.noarch.rpm                                  244 kB/s |  15 kB     00:00
(8/12): httpd-tools-2.4.62-13.el9_9.10.x86_64.rpm                                       1.2 MB/s |  81 kB     00:00
(9/12): mod_lua-2.4.62-13.el9_9.10.x86_64.rpm                                           1.3 MB/s |  61 kB     00:00
(10/12): httpd-core-2.4.62-13.el9_9.10.x86_64.rpm                                       7.7 MB/s | 1.4 MB     00:00
(11/12): mailcap-2.1.49-5.el9.noarch.rpm                                                895 kB/s |  32 kB     00:00
(12/12): mod_http2-2.0.26-7.el9_9.2.x86_64.rpm                                          1.4 MB/s | 164 kB     00:00
------------------------------------------------------------------------------------------------------------------------
Total                                                                                   1.2 MB/s | 2.0 MB     00:01
AlmaLinux 9 - AppStream                                                                 472 kB/s | 3.1 kB     00:00
Importing GPG key 0xB86B3716:
 Userid     : "AlmaLinux OS 9 <packager@almalinux.org>"
 Fingerprint: BF18 AC28 7617 8908 D6E7 1267 D36C B86C B86B 3716
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-AlmaLinux-9
Key imported successfully
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                1/1
  Installing       : apr-1.7.0-12.el9_3.x86_64                                                                     1/12
  Installing       : apr-util-bdb-1.6.1-23.el9_8.1.x86_64                                                          2/12
  Installing       : apr-util-openssl-1.6.1-23.el9_8.1.x86_64                                                      3/12
  Installing       : apr-util-1.6.1-23.el9_8.1.x86_64                                                              4/12
  Installing       : httpd-tools-2.4.62-13.el9_9.10.x86_64                                                         5/12
  Installing       : mailcap-2.1.49-5.el9.noarch                                                                   6/12
  Running scriptlet: httpd-filesystem-2.4.62-13.el9_9.10.noarch                                                    7/12
  Installing       : httpd-filesystem-2.4.62-13.el9_9.10.noarch                                                    7/12
  Installing       : httpd-core-2.4.62-13.el9_9.10.x86_64                                                          8/12
  Installing       : mod_lua-2.4.62-13.el9_9.10.x86_64                                                             9/12
  Installing       : almalinux-logos-httpd-90.7-1.el9.noarch                                                      10/12
  Installing       : mod_http2-2.0.26-7.el9_9.2.x86_64                                                            11/12
  Installing       : httpd-2.4.62-13.el9_9.10.x86_64                                                              12/12
  Running scriptlet: httpd-2.4.62-13.el9_9.10.x86_64                                                              12/12
  Verifying        : almalinux-logos-httpd-90.7-1.el9.noarch                                                       1/12
  Verifying        : apr-1.7.0-12.el9_3.x86_64                                                                     2/12
  Verifying        : apr-util-1.6.1-23.el9_8.1.x86_64                                                              3/12
  Verifying        : apr-util-bdb-1.6.1-23.el9_8.1.x86_64                                                          4/12
  Verifying        : apr-util-openssl-1.6.1-23.el9_8.1.x86_64                                                      5/12
  Verifying        : httpd-2.4.62-13.el9_9.10.x86_64                                                               6/12
  Verifying        : httpd-core-2.4.62-13.el9_9.10.x86_64                                                          7/12
  Verifying        : httpd-filesystem-2.4.62-13.el9_9.10.noarch                                                    8/12
  Verifying        : httpd-tools-2.4.62-13.el9_9.10.x86_64                                                         9/12
  Verifying        : mod_http2-2.0.26-7.el9_9.2.x86_64                                                            10/12
  Verifying        : mod_lua-2.4.62-13.el9_9.10.x86_64                                                            11/12
  Verifying        : mailcap-2.1.49-5.el9.noarch                                                                  12/12

Installed:
  almalinux-logos-httpd-90.7-1.el9.noarch                   apr-1.7.0-12.el9_3.x86_64
  apr-util-1.6.1-23.el9_8.1.x86_64                          apr-util-bdb-1.6.1-23.el9_8.1.x86_64
  apr-util-openssl-1.6.1-23.el9_8.1.x86_64                  httpd-2.4.62-13.el9_9.10.x86_64
  httpd-core-2.4.62-13.el9_9.10.x86_64                      httpd-filesystem-2.4.62-13.el9_9.10.noarch
  httpd-tools-2.4.62-13.el9_9.10.x86_64                     mailcap-2.1.49-5.el9.noarch
  mod_http2-2.0.26-7.el9_9.2.x86_64                         mod_lua-2.4.62-13.el9_9.10.x86_64

Complete!
[root@localhost ~]# systemctl enable --now httpd
systemctl status httpd
Created symlink /etc/systemd/system/multi-user.target.wants/httpd.service → /usr/lib/systemd/system/httpd.service.
● httpd.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; preset: disabled)
     Active: active (running) since Tue 2026-12-15 22:43:39 JST; 20ms ago
       Docs: man:httpd.service(8)
   Main PID: 12026 (httpd)
     Status: "Started, listening on: port 80"
      Tasks: 58 (limit: 10634)
     Memory: 9.1M (peak: 9.2M)
        CPU: 50ms
     CGroup: /system.slice/httpd.service
             ├─12026 /usr/sbin/httpd -DFOREGROUND
             ├─12027 /usr/sbin/httpd -DFOREGROUND
             ├─12028 /usr/sbin/httpd -DFOREGROUND
             ├─12030 /usr/sbin/httpd -DFOREGROUND
             └─12031 /usr/sbin/httpd -DFOREGROUND

Dec 15 22:43:39 localhost.localdomain systemd[1]: Starting The Apache HTTP Server...
Dec 15 22:43:39 localhost.localdomain httpd[12026]: AH00558: httpd: Could not reliably determine the server's fully qua>
Dec 15 22:43:39 localhost.localdomain httpd[12026]: Server configured, listening on: port 80
Dec 15 22:43:39 localhost.localdomain systemd[1]: Started The Apache HTTP Server.
[root@localhost ~]# cat << 'EOF' > /etc/httpd/conf.d/vhost.conf
<VirtualHost *:80>
    ServerName kuroda-hbtask.local
    DocumentRoot /var/www/kuroda-hbtask.local
    ErrorLog /var/log/httpd/kuroda-hbtask.local-error.log
    CustomLog /var/log/httpd/kuroda-hbtask.local-access.log combined
</VirtualHost>

<VirtualHost *:80>
    ServerName taiji-hbtask.local
    DocumentRoot /var/www/taiji-hbtask.local
    ErrorLog /var/log/httpd/taiji-hbtask.local-error.log
    CustomLog /var/log/httpd/taiji-hbtask.local-access.log combined
</VirtualHost>
EOF
[root@localhost ~]# httpd -t
systemctl restart httpd
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using localhost.localdomain. Set the 'ServerName' directive globally to suppress this message
Syntax OK
[root@localhost ~]# curl -H "Host: kuroda-hbtask.local" http://127.0.0.1
curl -H "Host: taiji-hbtask.local" http://127.0.0.1
<h1>Welcome to kuroda-hbtask.local</h1>
<h1>Welcome to taiji-hbtask.local</h1>
[root@localhost ~]# httpd -t
systemctl restart httpd
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using localhost.localdomain. Set the 'ServerName' directive globally to suppress this message
Syntax OK
[root@localhost ~]# curl -H "Host: kuroda-hbtask.local" [http://127.0.0.1](http://127.0.0.1)
curl -H "Host: taiji-hbtask.local" [http://127.0.0.1](http://127.0.0.1)
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `('
[root@localhost ~]# 192.168.0.12 kuroda-hbtask.local taiji-hbtask.local
-bash: 192.168.0.12: command not found

## 4. Webサーバ（Apache）のインストールとVirtualHost設定

### 4-1. Apache（httpd）のインストールと起動
* **作業の目的**
  * WebサーバソフトウェアであるApacheを導入し、HTTPリクエストを受け付けてWebページを公開できるようにするため。
* **調べたコマンド・オプションの意味**
  * `dnf install -y httpd`
    * `install` サブコマンド：【指定したパッケージ（今回はApacheの `httpd`)を新規インストールする命令】
    * `-y` オプション：（`--assumeyes`）：実行途中の確認メッセージすべてに自動で「yes」と回答する設定。
  * `systemctl enable --now httpd`
    * `enable`：OS起動時に自動でサービスが立ち上がるように設定（有効化）する命令。
    * `--now`：オプション：自動起動の設定と同時に、今すぐサービスを起動（`start`）するオプション。
* **参考にした一次情報源**
  * `man dnf` / `man httpd` / `man systemctl`
  * Apache HTTP Server 2.4 公式ドキュメント https://httpd.apache.org/docs/2.4/
* **実行したコマンドと結果**
```text
[root@localhost ~]# dnf list installed httpd
Installed Packages
httpd.x86_64                                        2.4.62-13.el9_9.10                                        @appstream
[root@localhost ~]# systemctl status httpd --no-pager
● httpd.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; preset: disabled)
     Active: active (running) since Tue 2026-12-15 22:47:28 JST; 1h 30min ago
       Docs: man:httpd.service(8)
   Main PID: 12410 (httpd)
     Status: "Total requests: 16; Idle/Busy workers 100/0;Requests/sec: 0.00294; Bytes served/sec:   2 B/sec"
      Tasks: 230 (limit: 10634)
     Memory: 17.9M (peak: 18.4M)
        CPU: 1min 21.029s
     CGroup: /system.slice/httpd.service
             ├─12410 /usr/sbin/httpd -DFOREGROUND
             ├─12411 /usr/sbin/httpd -DFOREGROUND
             ├─12412 /usr/sbin/httpd -DFOREGROUND
             ├─12413 /usr/sbin/httpd -DFOREGROUND
             ├─12414 /usr/sbin/httpd -DFOREGROUND
             └─12783 /usr/sbin/httpd -DFOREGROUND

Dec 15 22:47:28 localhost.localdomain systemd[1]: Starting The Apache HTTP Server...
Dec 15 22:47:28 localhost.localdomain httpd[12410]: AH00558: httpd: Could not reliably determine the server's fu…message
Dec 15 22:47:28 localhost.localdomain httpd[12410]: Server configured, listening on: port 80
Dec 15 22:47:28 localhost.localdomain systemd[1]: Started The Apache HTTP Server.
Hint: Some lines were ellipsized, use -l to show in full.
```

---

### 4-2. つまずいたことと解決策（設定ファイル作成時のエラー）
* **起きたエラー・事象**
  * Apache（`httpd`）をインストールする前に、先にVirtualHost設定ファイル（`/etc/httpd/conf.d/vhost.conf`）を作成しようとしたところ、`No such file or directory` および `Unit httpd.service not found` のエラーが発生した。
* **実行した際のエラーログ**
```text
-bash: /etc/httpd/conf.d/vhost.conf: No such file or directory、-bash: httpd: command not found、Failed to restart httpd.service: Unit httpd.service not found.
```
* **原因と解決策**
  * **原因**：`httpd` パッケージが未インストールだったため、設定ディレクトリ（`/etc/httpd/conf.d/`）やサービス自体がまだ存在していなかった。
  * **解決策**：先に `dnf install -y httpd` と `systemctl enable --now httpd` を実行してApacheを導入・起動したあと、再度設定ファイルを作成することで解決した。

---

### 4-3. ファイアウォール許可とVirtualHost設定
* **作業の目的**
  * 外部（ホストPC）からのHTTP通信を許可したうえで、1台のサーバで2つのドメイン（`kuroda-hbtask.local` / `taiji-hbtask.local`）ごとに異なるWebページを表示させるため。
* **調べた設定値（ディレクティブ）の意味**
  * `ServerName`：リクエストを振り分けるために、そのVirtualHostが受け持つドメイン名（ホスト名）とポート番号を指定する設定。
  * `DocumentRoot`：Webブラウザからアクセスされたときに公開するファイル（HTMLなど）を置く基準フォルダを指定する設定。
* **参考にした一次情報源**
  * Apache VirtualHost ドキュメント https://httpd.apache.org/docs/2.4/vhosts/
  * Apache Core ディレクティブ https://httpd.apache.org/docs/2.4/mod/core.html
* **実行したコマンドと結果**
```text
[root@localhost ~]# firewall-cmd --list-all | grep -E "public|services:"
httpd -t
curl -H "Host: kuroda-hbtask.local" http://127.0.0.1
curl -H "Host: taiji-hbtask.local" http://127.0.0.1
public (active)
  services: cockpit dhcpv6-client http ssh
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using localhost.localdomain. Set the 'ServerName' directive globally to suppress this message
Syntax OK
<h1>Welcome to kuroda-hbtask.local</h1>
<h1>Welcome to taiji-hbtask.local</h1>
```
* **結果の確認・気づき**
  * `httpd -t` で `Syntax OK` となることを確認し、`curl` コマンドおよびホストPCのブラウザ（`hosts` 設定後）から両ドメインにアクセスして、それぞれ異なる `index.html` が表示されることを確認した。

[root@localhost ~]# grep -E "ServerName|DocumentRoot" /etc/httpd/conf.d/vhost.conf
    ServerName kuroda-hbtask.local
    DocumentRoot /var/www/kuroda-hbtask.local
    ServerName taiji-hbtask.local
    DocumentRoot /var/www/taiji-hbtask.local
[root@localhost ~]# cat << 'EOF' > /var/www/kuroda-hbtask.local/index.html
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="UTF-8"><title>kuroda-hbtask.local</title></head>
<body>こんにちは。ありがとう。</body>
</html>
EOF

cat << 'EOF' > /var/www/taiji-hbtask.local/index.html
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="UTF-8"><title>taiji-hbtask.local</title></head>
<body>ありがとう。こんにちは。</body>
</html>
EOF
[root@localhost ~]# cat /var/www/kuroda-hbtask.local/index.html && echo "---" && cat /var/www/taiji-hbtask.local/index.html
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="UTF-8"><title>kuroda-hbtask.local</title></head>
<body>こんにちは。ありがとう。</body>
</html>
---
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="UTF-8"><title>taiji-hbtask.local</title></head>
<body>ありがとう。こんにちは。</body>
</html>


[root@localhost ~]# dnf module list php
AlmaLinux 9 - AppStream                                                                 5.6 kB/s | 4.2 kB     00:00
AlmaLinux 9 - AppStream                                                                  16 MB/s |  18 MB     00:01
AlmaLinux 9 - BaseOS                                                                    5.4 kB/s | 3.8 kB     00:00
AlmaLinux 9 - BaseOS                                                                     17 MB/s |  19 MB     00:01
AlmaLinux 9 - Extras                                                                    5.4 kB/s | 3.3 kB     00:00
AlmaLinux 9 - AppStream
Name                Stream                Profiles                                  Summary
php                 8.1                   common [d], devel, minimal                PHP scripting language
php                 8.2                   common [d], devel, minimal                PHP scripting language
php                 8.3                   common [d], devel, minimal                PHP scripting language
php                 8.4                   common [d], devel, minimal                PHP scripting language

Hint: [d]efault, [e]nabled, [x]disabled, [i]nstalled
[root@localhost ~]# dnf module enable php:8.4 -y
Last metadata expiration check: 0:01:49 ago on Thu Dec 17 17:31:23 2026.
Dependencies resolved.
========================================================================================================================
 Package                     Architecture               Version                       Repository                   Size
========================================================================================================================
Enabling module streams:
 php                                                    8.4

Transaction Summary
========================================================================================================================

Complete!
[root@localhost ~]# dnf install php php-mysqlnd -y
Last metadata expiration check: 0:02:00 ago on Thu Dec 17 17:31:23 2026.
Dependencies resolved.
========================================================================================================================
 Package                    Architecture     Version                                          Repository           Size
========================================================================================================================
Installing:
 php                        x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream            11 k
 php-mysqlnd                x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream           149 k
Installing dependencies:
 capstone                   x86_64           4.0.2-13.el9_8                                   appstream           755 k
 libxslt                    x86_64           1.1.34-16.el9                                    appstream           240 k
 nginx-filesystem           noarch           2:1.20.1-32.el9_9.2.alma.2                       appstream            12 k
 php-common                 x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream           777 k
 php-pdo                    x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream            95 k
Installing weak dependencies:
 php-cli                    x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream           3.9 M
 php-fpm                    x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream           2.0 M
 php-mbstring               x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream           534 k
 php-opcache                x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream           515 k
 php-xml                    x86_64           8.4.28-1.module_el9.9.0+368+a23ce5eb             appstream           724 k

Transaction Summary
========================================================================================================================
Install  12 Packages

Total download size: 9.6 M
Installed size: 51 M
Downloading Packages:
(1/12): nginx-filesystem-1.20.1-32.el9_9.2.alma.2.noarch.rpm                            178 kB/s |  12 kB     00:00
(2/12): php-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                             335 kB/s |  11 kB     00:00
(3/12): libxslt-1.1.34-16.el9.x86_64.rpm                                                1.6 MB/s | 240 kB     00:00
(4/12): capstone-4.0.2-13.el9_8.x86_64.rpm                                              4.2 MB/s | 755 kB     00:00
(5/12): php-common-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                      8.7 MB/s | 777 kB     00:00
(6/12): php-mbstring-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                     11 MB/s | 534 kB     00:00
(7/12): php-fpm-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                          17 MB/s | 2.0 MB     00:00
(8/12): php-cli-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                          18 MB/s | 3.9 MB     00:00
(9/12): php-mysqlnd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                     4.0 MB/s | 149 kB     00:00
(10/12): php-opcache-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                     15 MB/s | 515 kB     00:00
(11/12): php-pdo-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                        3.7 MB/s |  95 kB     00:00
(12/12): php-xml-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                         18 MB/s | 724 kB     00:00
------------------------------------------------------------------------------------------------------------------------
Total                                                                                    10 MB/s | 9.6 MB     00:00
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                1/1
  Installing       : php-common-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                        1/12
  Installing       : php-pdo-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           2/12
  Installing       : php-cli-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           3/12
  Installing       : php-mbstring-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                      4/12
  Running scriptlet: nginx-filesystem-2:1.20.1-32.el9_9.2.alma.2.noarch                                            5/12
  Installing       : nginx-filesystem-2:1.20.1-32.el9_9.2.alma.2.noarch                                            5/12
  Installing       : php-fpm-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           6/12
  Running scriptlet: php-fpm-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           6/12
  Installing       : libxslt-1.1.34-16.el9.x86_64                                                                  7/12
  Installing       : php-xml-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           8/12
  Installing       : capstone-4.0.2-13.el9_8.x86_64                                                                9/12
  Installing       : php-opcache-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                      10/12
  Installing       : php-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                              11/12
  Installing       : php-mysqlnd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                      12/12
  Running scriptlet: php-mysqlnd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                      12/12
  Verifying        : capstone-4.0.2-13.el9_8.x86_64                                                                1/12
  Verifying        : libxslt-1.1.34-16.el9.x86_64                                                                  2/12
  Verifying        : nginx-filesystem-2:1.20.1-32.el9_9.2.alma.2.noarch                                            3/12
  Verifying        : php-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                               4/12
  Verifying        : php-cli-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           5/12
  Verifying        : php-common-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                        6/12
  Verifying        : php-fpm-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           7/12
  Verifying        : php-mbstring-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                      8/12
  Verifying        : php-mysqlnd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                       9/12
  Verifying        : php-opcache-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                      10/12
  Verifying        : php-pdo-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                          11/12
  Verifying        : php-xml-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                          12/12

Installed:
  capstone-4.0.2-13.el9_8.x86_64                             libxslt-1.1.34-16.el9.x86_64
  nginx-filesystem-2:1.20.1-32.el9_9.2.alma.2.noarch         php-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64
  php-cli-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64        php-common-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64
  php-fpm-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64        php-mbstring-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64
  php-mysqlnd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64    php-opcache-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64
  php-pdo-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64        php-xml-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64

Complete!
[root@localhost ~]# php -v
systemctl restart httpd
PHP 8.4.28 (cli) (built: Nov 17 2026 20:29:32) (NTS gcc x86_64)
Copyright (c) The PHP Group
Built by AlmaLinux
Zend Engine v4.4.28, Copyright (c) Zend Technologies
    with Zend OPcache v8.4.28, Copyright (c), by Zend Technologies
[root@localhost ~]# cat << 'EOF' > /var/www/kuroda-hbtask.local/phpinfo.php
<?php
phpinfo();
?>
EOF

選択したPHPのバージョン（8.4）と選んだ理由（8.1は終了済み、8.2も2026年12月31日で終了予定のため、AlmaLinux 9標準リポジトリ内で最も新しいサポート版の8.4を選択）

参考にした公式URL（[https://www.php.net/supported-versions.php](https://www.php.net/supported-versions.php)）

phpinfo.php の表示確認結果（PHP Version 8.4.28）


[root@localhost ~]# dnf module list mysql
Last metadata expiration check: 0:10:56 ago on Thu Dec 17 17:31:23 2026.
AlmaLinux 9 - AppStream
Name                  Stream                 Profiles                                        Summary
mysql                 8.4                    api, client, filter, server [d]                 MySQL Module

Hint: [d]efault, [e]nabled, [x]disabled, [i]nstalled
[root@localhost ~]# dnf module enable mysql:8.4 -y
dnf install mysql-server -y
Last metadata expiration check: 0:11:59 ago on Thu Dec 17 17:31:23 2026.
Dependencies resolved.
========================================================================================================================
 Package                     Architecture               Version                       Repository                   Size
========================================================================================================================
Enabling module streams:
 mysql                                                  8.4

Transaction Summary
========================================================================================================================

Complete!
Last metadata expiration check: 0:11:59 ago on Thu Dec 17 17:31:23 2026.
Dependencies resolved.
========================================================================================================================
 Package                             Architecture  Version                                       Repository        Size
========================================================================================================================
Installing:
 mysql-server                        x86_64        8.4.13.1-1.module_el9.9.0+373+a0bae566        appstream         18 M
Installing dependencies:
 checkpolicy                         x86_64        3.6-1.el9                                     appstream        351 k
 libtirpc                            x86_64        1.3.3-9.el9                                   baseos            93 k
 mariadb-connector-c-config          noarch        3.2.6-2.el9_8                                 appstream        7.6 k
 mecab                               x86_64        0.996-3.module_el9.6.0+152+8cbce00c.4         appstream        346 k
 mysql                               x86_64        8.4.13.1-1.module_el9.9.0+373+a0bae566        appstream        2.5 M
 mysql-common                        noarch        8.4.13.1-1.module_el9.9.0+373+a0bae566        appstream         68 k
 mysql-errmsg                        noarch        8.4.13.1-1.module_el9.9.0+373+a0bae566        appstream        522 k
 mysql-selinux                       noarch        1.0.18-1.el9                                  appstream         37 k
 perl-AutoLoader                     noarch        5.74-484.el9_8                                appstream         20 k
 perl-B                              x86_64        1.80-484.el9_8                                appstream        178 k
 perl-Carp                           noarch        1.50-460.el9                                  appstream         29 k
 perl-Class-Struct                   noarch        0.66-484.el9_8                                appstream         21 k
 perl-Data-Dumper                    x86_64        2.174-462.el9                                 appstream         55 k
 perl-Digest                         noarch        1.19-4.el9                                    appstream         25 k
 perl-Digest-MD5                     x86_64        2.58-4.el9                                    appstream         36 k
 perl-Encode                         x86_64        4:3.08-462.el9                                appstream        1.7 M
 perl-Errno                          x86_64        1.30-484.el9_8                                appstream         14 k
 perl-Exporter                       noarch        5.74-461.el9                                  appstream         31 k
 perl-Fcntl                          x86_64        1.13-484.el9_8                                appstream         19 k
 perl-File-Basename                  noarch        2.85-484.el9_8                                appstream         16 k
 perl-File-Path                      noarch        2.18-4.el9                                    appstream         35 k
 perl-File-Temp                      noarch        1:0.231.100-4.el9                             appstream         59 k
 perl-File-stat                      noarch        1.09-484.el9_8                                appstream         16 k
 perl-FileHandle                     noarch        2.03-484.el9_8                                appstream         14 k
 perl-Getopt-Long                    noarch        1:2.52-4.el9                                  appstream         59 k
 perl-Getopt-Std                     noarch        1.12-484.el9_8                                appstream         14 k
 perl-HTTP-Tiny                      noarch        0.076-462.el9                                 appstream         53 k
 perl-IO                             x86_64        1.43-484.el9_8                                appstream         85 k
 perl-IO-Socket-IP                   noarch        0.41-5.el9                                    appstream         42 k
 perl-IO-Socket-SSL                  noarch        2.073-2.el9                                   appstream        214 k
 perl-IPC-Open3                      noarch        1.21-484.el9_8                                appstream         21 k
 perl-MIME-Base64                    x86_64        3.16-4.el9                                    appstream         30 k
 perl-Mozilla-CA                     noarch        20200520-6.el9                                appstream         12 k
 perl-Net-SSLeay                     x86_64        1.94-4.el9                                    appstream        390 k
 perl-POSIX                          x86_64        1.94-484.el9_8                                appstream         95 k
 perl-PathTools                      x86_64        3.78-461.el9                                  appstream         85 k
 perl-Pod-Escapes                    noarch        1:1.07-460.el9                                appstream         20 k
 perl-Pod-Perldoc                    noarch        3.28.01-461.el9                               appstream         83 k
 perl-Pod-Simple                     noarch        1:3.42-4.el9                                  appstream        215 k
 perl-Pod-Usage                      noarch        4:2.01-4.el9                                  appstream         40 k
 perl-Scalar-List-Utils              x86_64        4:1.56-462.el9                                appstream         70 k
 perl-SelectSaver                    noarch        1.02-484.el9_8                                appstream         10 k
 perl-Socket                         x86_64        4:2.031-4.el9                                 appstream         54 k
 perl-Storable                       x86_64        1:3.21-460.el9                                appstream         95 k
 perl-Symbol                         noarch        1.08-484.el9_8                                appstream         13 k
 perl-Term-ANSIColor                 noarch        5.01-461.el9                                  appstream         48 k
 perl-Term-Cap                       noarch        1.17-460.el9                                  appstream         22 k
 perl-Text-ParseWords                noarch        3.30-460.el9                                  appstream         16 k
 perl-Text-Tabs+Wrap                 noarch        2013.0523-460.el9                             appstream         22 k
 perl-Time-Local                     noarch        2:1.300-7.el9                                 appstream         33 k
 perl-URI                            noarch        5.09-4.el9_9                                  appstream        107 k
 perl-Unicode-Normalize              x86_64        1.27-461.el9                                  appstream         90 k
 perl-base                           noarch        2.27-484.el9_8                                appstream         15 k
 perl-constant                       noarch        1.33-461.el9                                  appstream         23 k
 perl-if                             noarch        0.60.800-484.el9_8                            appstream         13 k
 perl-interpreter                    x86_64        4:5.32.1-484.el9_8                            appstream         69 k
 perl-libnet                         noarch        3.13-4.el9                                    appstream        125 k
 perl-libs                           x86_64        4:5.32.1-484.el9_8                            appstream        2.0 M
 perl-mro                            x86_64        1.23-484.el9_8                                appstream         27 k
 perl-overload                       noarch        1.31-484.el9_8                                appstream         44 k
 perl-overloading                    noarch        0.02-484.el9_8                                appstream         11 k
 perl-parent                         noarch        1:0.238-460.el9                               appstream         14 k
 perl-podlators                      noarch        1:4.14-460.el9                                appstream        111 k
 perl-subs                           noarch        1.03-484.el9_8                                appstream         10 k
 perl-vars                           noarch        1.05-484.el9_8                                appstream         12 k
 policycoreutils-python-utils        noarch        3.6-9.el9                                     appstream         70 k
 protobuf-lite                       x86_64        3.14.0-17.el9_7                               appstream        232 k
 python3-audit                       x86_64        3.1.5-9.el9                                   appstream         82 k
 python3-distro                      noarch        1.5.0-7.el9                                   appstream         36 k
 python3-libsemanage                 x86_64        3.6-5.el9_6                                   appstream         78 k
 python3-policycoreutils             noarch        3.6-9.el9                                     appstream        2.0 M
 python3-setools                     x86_64        4.4.4-1.el9                                   baseos           551 k
 python3-setuptools                  noarch        53.0.0-15.el9                                 baseos           831 k
Installing weak dependencies:
 perl-NDBM_File                      x86_64        1.15-484.el9_8                                appstream         21 k

Transaction Summary
========================================================================================================================
Install  75 Packages

Total download size: 33 M
Installed size: 212 M
Downloading Packages:
(1/75): mariadb-connector-c-config-3.2.6-2.el9_8.noarch.rpm                             109 kB/s | 7.6 kB     00:00
(2/75): checkpolicy-3.6-1.el9.x86_64.rpm                                                2.1 MB/s | 351 kB     00:00
(3/75): mysql-common-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch.rpm                  2.5 MB/s |  68 kB     00:00
(4/75): mysql-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64.rpm                          15 MB/s | 2.5 MB     00:00
(5/75): mysql-errmsg-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch.rpm                  9.4 MB/s | 522 kB     00:00
(6/75): mysql-selinux-1.0.18-1.el9.noarch.rpm                                           1.4 MB/s |  37 kB     00:00
(7/75): perl-AutoLoader-5.74-484.el9_8.noarch.rpm                                       368 kB/s |  20 kB     00:00
(8/75): perl-B-1.80-484.el9_8.x86_64.rpm                                                4.7 MB/s | 178 kB     00:00
(9/75): perl-Carp-1.50-460.el9.noarch.rpm                                               818 kB/s |  29 kB     00:00
(10/75): perl-Class-Struct-0.66-484.el9_8.noarch.rpm                                    691 kB/s |  21 kB     00:00
(11/75): perl-Data-Dumper-2.174-462.el9.x86_64.rpm                                      1.7 MB/s |  55 kB     00:00
(12/75): perl-Digest-1.19-4.el9.noarch.rpm                                              663 kB/s |  25 kB     00:00
(13/75): perl-Digest-MD5-2.58-4.el9.x86_64.rpm                                          1.2 MB/s |  36 kB     00:00
(14/75): perl-Encode-3.08-462.el9.x86_64.rpm                                             14 MB/s | 1.7 MB     00:00
(15/75): perl-Errno-1.30-484.el9_8.x86_64.rpm                                           386 kB/s |  14 kB     00:00
(16/75): mysql-server-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64.rpm                  34 MB/s |  18 MB     00:00
(17/75): perl-Exporter-5.74-461.el9.noarch.rpm                                          328 kB/s |  31 kB     00:00
(18/75): perl-Fcntl-1.13-484.el9_8.x86_64.rpm                                           675 kB/s |  19 kB     00:00
(19/75): perl-File-Basename-2.85-484.el9_8.noarch.rpm                                   586 kB/s |  16 kB     00:00
(20/75): perl-File-Path-2.18-4.el9.noarch.rpm                                           1.2 MB/s |  35 kB     00:00
(21/75): perl-File-Temp-0.231.100-4.el9.noarch.rpm                                      2.0 MB/s |  59 kB     00:00
(22/75): perl-File-stat-1.09-484.el9_8.noarch.rpm                                       605 kB/s |  16 kB     00:00
(23/75): perl-FileHandle-2.03-484.el9_8.noarch.rpm                                      543 kB/s |  14 kB     00:00
(24/75): perl-Getopt-Long-2.52-4.el9.noarch.rpm                                         2.1 MB/s |  59 kB     00:00
(25/75): perl-Getopt-Std-1.12-484.el9_8.noarch.rpm                                      506 kB/s |  14 kB     00:00
(26/75): perl-HTTP-Tiny-0.076-462.el9.noarch.rpm                                        889 kB/s |  53 kB     00:00
(27/75): perl-IO-1.43-484.el9_8.x86_64.rpm                                              1.4 MB/s |  85 kB     00:00
(28/75): perl-IO-Socket-IP-0.41-5.el9.noarch.rpm                                        1.5 MB/s |  42 kB     00:00
(29/75): perl-IO-Socket-SSL-2.073-2.el9.noarch.rpm                                      6.5 MB/s | 214 kB     00:00
(30/75): perl-IPC-Open3-1.21-484.el9_8.noarch.rpm                                       794 kB/s |  21 kB     00:00
(31/75): perl-MIME-Base64-3.16-4.el9.x86_64.rpm                                         1.1 MB/s |  30 kB     00:00
(32/75): perl-Mozilla-CA-20200520-6.el9.noarch.rpm                                      444 kB/s |  12 kB     00:00
(33/75): perl-NDBM_File-1.15-484.el9_8.x86_64.rpm                                       766 kB/s |  21 kB     00:00
(34/75): perl-POSIX-1.94-484.el9_8.x86_64.rpm                                           3.2 MB/s |  95 kB     00:00
(35/75): perl-Net-SSLeay-1.94-4.el9.x86_64.rpm                                          8.9 MB/s | 390 kB     00:00
(36/75): perl-PathTools-3.78-461.el9.x86_64.rpm                                         2.9 MB/s |  85 kB     00:00
(37/75): perl-Pod-Escapes-1.07-460.el9.noarch.rpm                                       700 kB/s |  20 kB     00:00
(38/75): perl-Pod-Perldoc-3.28.01-461.el9.noarch.rpm                                    2.7 MB/s |  83 kB     00:00
(39/75): perl-Pod-Simple-3.42-4.el9.noarch.rpm                                          6.4 MB/s | 215 kB     00:00
(40/75): perl-Pod-Usage-2.01-4.el9.noarch.rpm                                           1.6 MB/s |  40 kB     00:00
(41/75): perl-Scalar-List-Utils-1.56-462.el9.x86_64.rpm                                 2.5 MB/s |  70 kB     00:00
(42/75): perl-SelectSaver-1.02-484.el9_8.noarch.rpm                                     396 kB/s |  10 kB     00:00
(43/75): perl-Socket-2.031-4.el9.x86_64.rpm                                             2.3 MB/s |  54 kB     00:00
(44/75): perl-Storable-3.21-460.el9.x86_64.rpm                                          3.7 MB/s |  95 kB     00:00
(45/75): perl-Symbol-1.08-484.el9_8.noarch.rpm                                          364 kB/s |  13 kB     00:00
(46/75): perl-Term-ANSIColor-5.01-461.el9.noarch.rpm                                    1.9 MB/s |  48 kB     00:00
(47/75): perl-Term-Cap-1.17-460.el9.noarch.rpm                                          830 kB/s |  22 kB     00:00
(48/75): perl-Text-ParseWords-3.30-460.el9.noarch.rpm                                   586 kB/s |  16 kB     00:00
(49/75): perl-Text-Tabs+Wrap-2013.0523-460.el9.noarch.rpm                               898 kB/s |  22 kB     00:00
(50/75): perl-Time-Local-1.300-7.el9.noarch.rpm                                         1.2 MB/s |  33 kB     00:00
(51/75): perl-URI-5.09-4.el9_9.noarch.rpm                                               3.9 MB/s | 107 kB     00:00
(52/75): perl-Unicode-Normalize-1.27-461.el9.x86_64.rpm                                 3.2 MB/s |  90 kB     00:00
(53/75): perl-base-2.27-484.el9_8.noarch.rpm                                            594 kB/s |  15 kB     00:00
(54/75): perl-constant-1.33-461.el9.noarch.rpm                                          838 kB/s |  23 kB     00:00
(55/75): perl-if-0.60.800-484.el9_8.noarch.rpm                                          503 kB/s |  13 kB     00:00
(56/75): perl-interpreter-5.32.1-484.el9_8.x86_64.rpm                                   2.6 MB/s |  69 kB     00:00
(57/75): perl-libnet-3.13-4.el9.noarch.rpm                                              3.9 MB/s | 125 kB     00:00
(58/75): perl-mro-1.23-484.el9_8.x86_64.rpm                                             922 kB/s |  27 kB     00:00
(59/75): perl-libs-5.32.1-484.el9_8.x86_64.rpm                                           31 MB/s | 2.0 MB     00:00
(60/75): perl-overload-1.31-484.el9_8.noarch.rpm                                        1.5 MB/s |  44 kB     00:00
(61/75): perl-overloading-0.02-484.el9_8.noarch.rpm                                     459 kB/s |  11 kB     00:00
(62/75): perl-parent-0.238-460.el9.noarch.rpm                                           535 kB/s |  14 kB     00:00
(63/75): perl-podlators-4.14-460.el9.noarch.rpm                                         3.5 MB/s | 111 kB     00:00
(64/75): perl-subs-1.03-484.el9_8.noarch.rpm                                            342 kB/s |  10 kB     00:00
(65/75): perl-vars-1.05-484.el9_8.noarch.rpm                                            446 kB/s |  12 kB     00:00
(66/75): policycoreutils-python-utils-3.6-9.el9.noarch.rpm                              2.4 MB/s |  70 kB     00:00
(67/75): protobuf-lite-3.14.0-17.el9_7.x86_64.rpm                                       6.9 MB/s | 232 kB     00:00
(68/75): python3-distro-1.5.0-7.el9.noarch.rpm                                          876 kB/s |  36 kB     00:00
(69/75): python3-audit-3.1.5-9.el9.x86_64.rpm                                           1.1 MB/s |  82 kB     00:00
(70/75): python3-libsemanage-3.6-5.el9_6.x86_64.rpm                                     2.5 MB/s |  78 kB     00:00
(71/75): python3-policycoreutils-3.6-9.el9.noarch.rpm                                    31 MB/s | 2.0 MB     00:00
(72/75): libtirpc-1.3.3-9.el9.x86_64.rpm                                                1.8 MB/s |  93 kB     00:00
(73/75): python3-setools-4.4.4-1.el9.x86_64.rpm                                          12 MB/s | 551 kB     00:00
(74/75): python3-setuptools-53.0.0-15.el9.noarch.rpm                                     17 MB/s | 831 kB     00:00
(75/75): mecab-0.996-3.module_el9.6.0+152+8cbce00c.4.x86_64.rpm                          47 kB/s | 346 kB     00:07
------------------------------------------------------------------------------------------------------------------------
Total                                                                                   3.8 MB/s |  33 MB     00:08
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                1/1
  Installing       : python3-setuptools-53.0.0-15.el9.noarch                                                       1/75
  Installing       : mariadb-connector-c-config-3.2.6-2.el9_8.noarch                                               2/75
  Installing       : mysql-common-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch                                    3/75
  Installing       : mysql-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64                                           4/75
  Installing       : mysql-errmsg-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch                                    5/75
  Installing       : python3-distro-1.5.0-7.el9.noarch                                                             6/75
  Installing       : python3-setools-4.4.4-1.el9.x86_64                                                            7/75
  Installing       : perl-Digest-1.19-4.el9.noarch                                                                 8/75
  Installing       : perl-Digest-MD5-2.58-4.el9.x86_64                                                             9/75
  Installing       : perl-B-1.80-484.el9_8.x86_64                                                                 10/75
  Installing       : perl-FileHandle-2.03-484.el9_8.noarch                                                        11/75
  Installing       : perl-Unicode-Normalize-1.27-461.el9.x86_64                                                   12/75
  Installing       : perl-Data-Dumper-2.174-462.el9.x86_64                                                        13/75
  Installing       : perl-libnet-3.13-4.el9.noarch                                                                14/75
  Installing       : perl-base-2.27-484.el9_8.noarch                                                              15/75
  Installing       : perl-URI-5.09-4.el9_9.noarch                                                                 16/75
  Installing       : perl-AutoLoader-5.74-484.el9_8.noarch                                                        17/75
  Installing       : perl-Mozilla-CA-20200520-6.el9.noarch                                                        18/75
  Installing       : perl-if-0.60.800-484.el9_8.noarch                                                            19/75
  Installing       : perl-IO-Socket-IP-0.41-5.el9.noarch                                                          20/75
  Installing       : perl-Time-Local-2:1.300-7.el9.noarch                                                         21/75
  Installing       : perl-File-Path-2.18-4.el9.noarch                                                             22/75
  Installing       : perl-Pod-Escapes-1:1.07-460.el9.noarch                                                       23/75
  Installing       : perl-Text-Tabs+Wrap-2013.0523-460.el9.noarch                                                 24/75
  Installing       : perl-IO-Socket-SSL-2.073-2.el9.noarch                                                        25/75
  Installing       : perl-Net-SSLeay-1.94-4.el9.x86_64                                                            26/75
  Installing       : perl-Class-Struct-0.66-484.el9_8.noarch                                                      27/75
  Installing       : perl-POSIX-1.94-484.el9_8.x86_64                                                             28/75
  Installing       : perl-Term-ANSIColor-5.01-461.el9.noarch                                                      29/75
  Installing       : perl-IPC-Open3-1.21-484.el9_8.noarch                                                         30/75
  Installing       : perl-subs-1.03-484.el9_8.noarch                                                              31/75
  Installing       : perl-File-Temp-1:0.231.100-4.el9.noarch                                                      32/75
  Installing       : perl-Term-Cap-1.17-460.el9.noarch                                                            33/75
  Installing       : perl-Pod-Simple-1:3.42-4.el9.noarch                                                          34/75
  Installing       : perl-HTTP-Tiny-0.076-462.el9.noarch                                                          35/75
  Installing       : perl-Socket-4:2.031-4.el9.x86_64                                                             36/75
  Installing       : perl-SelectSaver-1.02-484.el9_8.noarch                                                       37/75
  Installing       : perl-Symbol-1.08-484.el9_8.noarch                                                            38/75
  Installing       : perl-File-stat-1.09-484.el9_8.noarch                                                         39/75
  Installing       : perl-podlators-1:4.14-460.el9.noarch                                                         40/75
  Installing       : perl-Pod-Perldoc-3.28.01-461.el9.noarch                                                      41/75
  Installing       : perl-Fcntl-1.13-484.el9_8.x86_64                                                             42/75
  Installing       : perl-Text-ParseWords-3.30-460.el9.noarch                                                     43/75
  Installing       : perl-mro-1.23-484.el9_8.x86_64                                                               44/75
  Installing       : perl-IO-1.43-484.el9_8.x86_64                                                                45/75
  Installing       : perl-overloading-0.02-484.el9_8.noarch                                                       46/75
  Installing       : perl-Pod-Usage-4:2.01-4.el9.noarch                                                           47/75
  Installing       : perl-Errno-1.30-484.el9_8.x86_64                                                             48/75
  Installing       : perl-File-Basename-2.85-484.el9_8.noarch                                                     49/75
  Installing       : perl-Getopt-Std-1.12-484.el9_8.noarch                                                        50/75
  Installing       : perl-MIME-Base64-3.16-4.el9.x86_64                                                           51/75
  Installing       : perl-Scalar-List-Utils-4:1.56-462.el9.x86_64                                                 52/75
  Installing       : perl-constant-1.33-461.el9.noarch                                                            53/75
  Installing       : perl-Storable-1:3.21-460.el9.x86_64                                                          54/75
  Installing       : perl-overload-1.31-484.el9_8.noarch                                                          55/75
  Installing       : perl-parent-1:0.238-460.el9.noarch                                                           56/75
  Installing       : perl-vars-1.05-484.el9_8.noarch                                                              57/75
  Installing       : perl-Getopt-Long-1:2.52-4.el9.noarch                                                         58/75
  Installing       : perl-Carp-1.50-460.el9.noarch                                                                59/75
  Installing       : perl-Exporter-5.74-461.el9.noarch                                                            60/75
  Installing       : perl-NDBM_File-1.15-484.el9_8.x86_64                                                         61/75
  Installing       : perl-PathTools-3.78-461.el9.x86_64                                                           62/75
  Installing       : perl-Encode-4:3.08-462.el9.x86_64                                                            63/75
  Installing       : perl-libs-4:5.32.1-484.el9_8.x86_64                                                          64/75
  Installing       : perl-interpreter-4:5.32.1-484.el9_8.x86_64                                                   65/75
  Installing       : libtirpc-1.3.3-9.el9.x86_64                                                                  66/75
  Installing       : python3-libsemanage-3.6-5.el9_6.x86_64                                                       67/75
  Installing       : python3-audit-3.1.5-9.el9.x86_64                                                             68/75
  Installing       : protobuf-lite-3.14.0-17.el9_7.x86_64                                                         69/75
  Installing       : mecab-0.996-3.module_el9.6.0+152+8cbce00c.4.x86_64                                           70/75
  Installing       : checkpolicy-3.6-1.el9.x86_64                                                                 71/75
  Installing       : python3-policycoreutils-3.6-9.el9.noarch                                                     72/75
  Installing       : policycoreutils-python-utils-3.6-9.el9.noarch                                                73/75
  Running scriptlet: mysql-selinux-1.0.18-1.el9.noarch                                                            74/75
  Installing       : mysql-selinux-1.0.18-1.el9.noarch                                                            74/75
  Running scriptlet: mysql-selinux-1.0.18-1.el9.noarch                                                            74/75
libsemanage.semanage_direct_install_info: Overriding mysql module at lower priority 100 with module at priority 200.

  Running scriptlet: mysql-server-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64                                   75/75
  Installing       : mysql-server-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64                                   75/75
  Running scriptlet: mysql-server-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64                                   75/75
  Running scriptlet: mysql-selinux-1.0.18-1.el9.noarch                                                            75/75
  Running scriptlet: mysql-server-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64                                   75/75
  Verifying        : checkpolicy-3.6-1.el9.x86_64                                                                  1/75
  Verifying        : mariadb-connector-c-config-3.2.6-2.el9_8.noarch                                               2/75
  Verifying        : mecab-0.996-3.module_el9.6.0+152+8cbce00c.4.x86_64                                            3/75
  Verifying        : mysql-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64                                           4/75
  Verifying        : mysql-common-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch                                    5/75
  Verifying        : mysql-errmsg-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch                                    6/75
  Verifying        : mysql-selinux-1.0.18-1.el9.noarch                                                             7/75
  Verifying        : mysql-server-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64                                    8/75
  Verifying        : perl-AutoLoader-5.74-484.el9_8.noarch                                                         9/75
  Verifying        : perl-B-1.80-484.el9_8.x86_64                                                                 10/75
  Verifying        : perl-Carp-1.50-460.el9.noarch                                                                11/75
  Verifying        : perl-Class-Struct-0.66-484.el9_8.noarch                                                      12/75
  Verifying        : perl-Data-Dumper-2.174-462.el9.x86_64                                                        13/75
  Verifying        : perl-Digest-1.19-4.el9.noarch                                                                14/75
  Verifying        : perl-Digest-MD5-2.58-4.el9.x86_64                                                            15/75
  Verifying        : perl-Encode-4:3.08-462.el9.x86_64                                                            16/75
  Verifying        : perl-Errno-1.30-484.el9_8.x86_64                                                             17/75
  Verifying        : perl-Exporter-5.74-461.el9.noarch                                                            18/75
  Verifying        : perl-Fcntl-1.13-484.el9_8.x86_64                                                             19/75
  Verifying        : perl-File-Basename-2.85-484.el9_8.noarch                                                     20/75
  Verifying        : perl-File-Path-2.18-4.el9.noarch                                                             21/75
  Verifying        : perl-File-Temp-1:0.231.100-4.el9.noarch                                                      22/75
  Verifying        : perl-File-stat-1.09-484.el9_8.noarch                                                         23/75
  Verifying        : perl-FileHandle-2.03-484.el9_8.noarch                                                        24/75
  Verifying        : perl-Getopt-Long-1:2.52-4.el9.noarch                                                         25/75
  Verifying        : perl-Getopt-Std-1.12-484.el9_8.noarch                                                        26/75
  Verifying        : perl-HTTP-Tiny-0.076-462.el9.noarch                                                          27/75
  Verifying        : perl-IO-1.43-484.el9_8.x86_64                                                                28/75
  Verifying        : perl-IO-Socket-IP-0.41-5.el9.noarch                                                          29/75
  Verifying        : perl-IO-Socket-SSL-2.073-2.el9.noarch                                                        30/75
  Verifying        : perl-IPC-Open3-1.21-484.el9_8.noarch                                                         31/75
  Verifying        : perl-MIME-Base64-3.16-4.el9.x86_64                                                           32/75
  Verifying        : perl-Mozilla-CA-20200520-6.el9.noarch                                                        33/75
  Verifying        : perl-NDBM_File-1.15-484.el9_8.x86_64                                                         34/75
  Verifying        : perl-Net-SSLeay-1.94-4.el9.x86_64                                                            35/75
  Verifying        : perl-POSIX-1.94-484.el9_8.x86_64                                                             36/75
  Verifying        : perl-PathTools-3.78-461.el9.x86_64                                                           37/75
  Verifying        : perl-Pod-Escapes-1:1.07-460.el9.noarch                                                       38/75
  Verifying        : perl-Pod-Perldoc-3.28.01-461.el9.noarch                                                      39/75
  Verifying        : perl-Pod-Simple-1:3.42-4.el9.noarch                                                          40/75
  Verifying        : perl-Pod-Usage-4:2.01-4.el9.noarch                                                           41/75
  Verifying        : perl-Scalar-List-Utils-4:1.56-462.el9.x86_64                                                 42/75
  Verifying        : perl-SelectSaver-1.02-484.el9_8.noarch                                                       43/75
  Verifying        : perl-Socket-4:2.031-4.el9.x86_64                                                             44/75
  Verifying        : perl-Storable-1:3.21-460.el9.x86_64                                                          45/75
  Verifying        : perl-Symbol-1.08-484.el9_8.noarch                                                            46/75
  Verifying        : perl-Term-ANSIColor-5.01-461.el9.noarch                                                      47/75
  Verifying        : perl-Term-Cap-1.17-460.el9.noarch                                                            48/75
  Verifying        : perl-Text-ParseWords-3.30-460.el9.noarch                                                     49/75
  Verifying        : perl-Text-Tabs+Wrap-2013.0523-460.el9.noarch                                                 50/75
  Verifying        : perl-Time-Local-2:1.300-7.el9.noarch                                                         51/75
  Verifying        : perl-URI-5.09-4.el9_9.noarch                                                                 52/75
  Verifying        : perl-Unicode-Normalize-1.27-461.el9.x86_64                                                   53/75
  Verifying        : perl-base-2.27-484.el9_8.noarch                                                              54/75
  Verifying        : perl-constant-1.33-461.el9.noarch                                                            55/75
  Verifying        : perl-if-0.60.800-484.el9_8.noarch                                                            56/75
  Verifying        : perl-interpreter-4:5.32.1-484.el9_8.x86_64                                                   57/75
  Verifying        : perl-libnet-3.13-4.el9.noarch                                                                58/75
  Verifying        : perl-libs-4:5.32.1-484.el9_8.x86_64                                                          59/75
  Verifying        : perl-mro-1.23-484.el9_8.x86_64                                                               60/75
  Verifying        : perl-overload-1.31-484.el9_8.noarch                                                          61/75
  Verifying        : perl-overloading-0.02-484.el9_8.noarch                                                       62/75
  Verifying        : perl-parent-1:0.238-460.el9.noarch                                                           63/75
  Verifying        : perl-podlators-1:4.14-460.el9.noarch                                                         64/75
  Verifying        : perl-subs-1.03-484.el9_8.noarch                                                              65/75
  Verifying        : perl-vars-1.05-484.el9_8.noarch                                                              66/75
  Verifying        : policycoreutils-python-utils-3.6-9.el9.noarch                                                67/75
  Verifying        : protobuf-lite-3.14.0-17.el9_7.x86_64                                                         68/75
  Verifying        : python3-audit-3.1.5-9.el9.x86_64                                                             69/75
  Verifying        : python3-distro-1.5.0-7.el9.noarch                                                            70/75
  Verifying        : python3-libsemanage-3.6-5.el9_6.x86_64                                                       71/75
  Verifying        : python3-policycoreutils-3.6-9.el9.noarch                                                     72/75
  Verifying        : libtirpc-1.3.3-9.el9.x86_64                                                                  73/75
  Verifying        : python3-setools-4.4.4-1.el9.x86_64                                                           74/75
  Verifying        : python3-setuptools-53.0.0-15.el9.noarch                                                      75/75

Installed:
  checkpolicy-3.6-1.el9.x86_64                               libtirpc-1.3.3-9.el9.x86_64
  mariadb-connector-c-config-3.2.6-2.el9_8.noarch            mecab-0.996-3.module_el9.6.0+152+8cbce00c.4.x86_64
  mysql-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64        mysql-common-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch
  mysql-errmsg-8.4.13.1-1.module_el9.9.0+373+a0bae566.noarch mysql-selinux-1.0.18-1.el9.noarch
  mysql-server-8.4.13.1-1.module_el9.9.0+373+a0bae566.x86_64 perl-AutoLoader-5.74-484.el9_8.noarch
  perl-B-1.80-484.el9_8.x86_64                               perl-Carp-1.50-460.el9.noarch
  perl-Class-Struct-0.66-484.el9_8.noarch                    perl-Data-Dumper-2.174-462.el9.x86_64
  perl-Digest-1.19-4.el9.noarch                              perl-Digest-MD5-2.58-4.el9.x86_64
  perl-Encode-4:3.08-462.el9.x86_64                          perl-Errno-1.30-484.el9_8.x86_64
  perl-Exporter-5.74-461.el9.noarch                          perl-Fcntl-1.13-484.el9_8.x86_64
  perl-File-Basename-2.85-484.el9_8.noarch                   perl-File-Path-2.18-4.el9.noarch
  perl-File-Temp-1:0.231.100-4.el9.noarch                    perl-File-stat-1.09-484.el9_8.noarch
  perl-FileHandle-2.03-484.el9_8.noarch                      perl-Getopt-Long-1:2.52-4.el9.noarch
  perl-Getopt-Std-1.12-484.el9_8.noarch                      perl-HTTP-Tiny-0.076-462.el9.noarch
  perl-IO-1.43-484.el9_8.x86_64                              perl-IO-Socket-IP-0.41-5.el9.noarch
  perl-IO-Socket-SSL-2.073-2.el9.noarch                      perl-IPC-Open3-1.21-484.el9_8.noarch
  perl-MIME-Base64-3.16-4.el9.x86_64                         perl-Mozilla-CA-20200520-6.el9.noarch
  perl-NDBM_File-1.15-484.el9_8.x86_64                       perl-Net-SSLeay-1.94-4.el9.x86_64
  perl-POSIX-1.94-484.el9_8.x86_64                           perl-PathTools-3.78-461.el9.x86_64
  perl-Pod-Escapes-1:1.07-460.el9.noarch                     perl-Pod-Perldoc-3.28.01-461.el9.noarch
  perl-Pod-Simple-1:3.42-4.el9.noarch                        perl-Pod-Usage-4:2.01-4.el9.noarch
  perl-Scalar-List-Utils-4:1.56-462.el9.x86_64               perl-SelectSaver-1.02-484.el9_8.noarch
  perl-Socket-4:2.031-4.el9.x86_64                           perl-Storable-1:3.21-460.el9.x86_64
  perl-Symbol-1.08-484.el9_8.noarch                          perl-Term-ANSIColor-5.01-461.el9.noarch
  perl-Term-Cap-1.17-460.el9.noarch                          perl-Text-ParseWords-3.30-460.el9.noarch
  perl-Text-Tabs+Wrap-2013.0523-460.el9.noarch               perl-Time-Local-2:1.300-7.el9.noarch
  perl-URI-5.09-4.el9_9.noarch                               perl-Unicode-Normalize-1.27-461.el9.x86_64
  perl-base-2.27-484.el9_8.noarch                            perl-constant-1.33-461.el9.noarch
  perl-if-0.60.800-484.el9_8.noarch                          perl-interpreter-4:5.32.1-484.el9_8.x86_64
  perl-libnet-3.13-4.el9.noarch                              perl-libs-4:5.32.1-484.el9_8.x86_64
  perl-mro-1.23-484.el9_8.x86_64                             perl-overload-1.31-484.el9_8.noarch
  perl-overloading-0.02-484.el9_8.noarch                     perl-parent-1:0.238-460.el9.noarch
  perl-podlators-1:4.14-460.el9.noarch                       perl-subs-1.03-484.el9_8.noarch
  perl-vars-1.05-484.el9_8.noarch                            policycoreutils-python-utils-3.6-9.el9.noarch
  protobuf-lite-3.14.0-17.el9_7.x86_64                       python3-audit-3.1.5-9.el9.x86_64
  python3-distro-1.5.0-7.el9.noarch                          python3-libsemanage-3.6-5.el9_6.x86_64
  python3-policycoreutils-3.6-9.el9.noarch                   python3-setools-4.4.4-1.el9.x86_64
  python3-setuptools-53.0.0-15.el9.noarch

Complete!
[root@localhost ~]# systemctl enable --now mysqld
Created symlink /etc/systemd/system/multi-user.target.wants/mysqld.service → /usr/lib/systemd/system/mysqld.service.
[root@localhost ~]# mysqld --version
systemctl is-enabled mysqld
systemctl is-active mysqld
/usr/libexec/mysqld  Ver 8.4.13 for Linux on x86_64 (Source distribution)
enabled
active
[root@localhost ~]# mysql -u root
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.4.13 Source distribution

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
mysql> CREATE DATABASE hbtask CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
er INT,
  username VARCHAR(100)
);
INSERT INTO meibo (number, username) VALUES (1, 'Kuroda Taiji');
SELECT * FROM meibo;Query OK, 1 row affected (0.00 sec)

mysql> USE hbtask;
Database changed
mysql> CREATE TABLE meibo (
    ->   number INT,
    ->   username VARCHAR(100)
    -> );
Query OK, 0 rows affected (0.00 sec)

mysql> INSERT INTO meibo (number, username) VALUES (1, 'Kuroda Taiji');
Query OK, 1 row affected (0.14 sec)

mysql> SELECT * FROM meibo;exit;
+--------+--------------+
| number | username     |
+--------+--------------+
|      1 | Kuroda Taiji |
+--------+--------------+
1 row in set (0.00 sec)

Bye
[root@localhost ~]# cat << 'EOF' > /var/www/taiji-hbtask.local/mysql.php
<?php
header('Content-Type: text/html; charset=UTF-8');

$dsn = 'mysql:host=localhost;dbname=hbtask;charset=utf8mb4';
$user = 'root';
$password = '';

try {
    $pdo = new PDO($dsn, $user, $password, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);

    $stmt = $pdo->prepare('SELECT username FROM meibo WHERE number = :number');
    $stmt->execute([':number' => 1]);
    $row = $stmt->fetch(PDO::FETCH_ASSOC);

    if ($row) {
        echo '私の名前は ' . htmlspecialchars($row['username'], ENT_QUOTES, 'UTF-8') . ' です。';
    } else {
        echo 'データが見つかりませんでした。';
    }
} catch (PDOException $e) {
    echo 'データベース接続エラー: ' . htmlspecialchars($e->getMessage(), ENT_QUOTES, 'UTF-8');
}
?>
EOF

## 課題6：MySQLの構築とPHP連携

### 1. バージョン選定と一次情報の確認
* **参考にした公式ドキュメント**：
  * https://dev.mysql.com/doc/refman/9.7/en/mysql-releases.html
* **確認した内容**：
  * MySQLには「イノベーションリリース」と「LTS（長期サポート）」の2つのトラックがあった。
  * LTSは動作変更に伴うリスクが抑えられており、5年間のプレミアサポート＋3年間の延長サポートがある。
* **選択したバージョン**：`MySQL 8.4.13`（LTS版）
* **選定理由**：
  * AlmaLinux 9の標準リポジトリ（AppStream）にLTS版の `mysql 8.4` が用意されていたため、外部リポジトリを追加せず標準機能で導入できる。
  * 安定性が高く、課題7（WordPress）との相性も良いため。

### 2. MySQL 8.4 LTS のインストールと自動起動設定
```bash
# 標準リポジトリで利用できるMySQLのバージョンを確認
dnf module list mysql

# MySQL 8.4ストリームを有効化してインストール
dnf module enable mysql:8.4 -y
dnf install mysql-server -y

# MySQLを起動し、OS再起動時にも自動起動するように設定
systemctl enable --now mysqld

# バージョンと起動・自動起動の状態を確認
mysqld --version
systemctl is-enabled mysqld
systemctl is-active mysqld


[root@localhost ~]# dnf install -y tar php-gd php-mbstring php-xml php-intl php-zip
systemctl restart httpd
Last metadata expiration check: 0:25:39 ago on Thu Dec 17 17:31:23 2026.
Package php-mbstring-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64 is already installed.
Package php-xml-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64 is already installed.
Dependencies resolved.
========================================================================================================================
 Package                         Architecture    Version                                       Repository          Size
========================================================================================================================
Installing:
 php-gd                          x86_64          8.4.28-1.module_el9.9.0+368+a23ce5eb          appstream           50 k
 php-intl                        x86_64          8.4.28-1.module_el9.9.0+368+a23ce5eb          appstream          185 k
 php-pecl-zip                    x86_64          1.22.7-2.module_el9.9.0+305+241c80e2          appstream           61 k
 tar                             x86_64          2:1.34-13.el9_8                               baseos             878 k
Installing dependencies:
 dejavu-sans-fonts               noarch          2.37-18.el9                                   baseos             1.3 M
 fontconfig                      x86_64          2.14.0-2.el9_1                                appstream          274 k
 fonts-filesystem                noarch          1:2.0.5-7.el9.1                               baseos             9.0 k
 freetype                        x86_64          2.10.4-10.el9_5                               baseos             385 k
 gd                              x86_64          2.3.2-3.el9_8.1                               appstream          130 k
 graphite2                       x86_64          1.3.14-9.el9                                  baseos              94 k
 harfbuzz                        x86_64          2.7.4-10.el9                                  baseos             623 k
 jbigkit-libs                    x86_64          2.1-23.el9                                    appstream           52 k
 langpacks-core-font-en          noarch          3.0-16.el9                                    appstream          9.4 k
 libX11                          x86_64          1.8.12-1.el9_9.1                              appstream          647 k
 libX11-common                   noarch          1.8.12-1.el9_9.1                              appstream          144 k
 libXau                          x86_64          1.0.9-8.el9                                   appstream           30 k
 libXpm                          x86_64          3.5.13-10.el9                                 appstream           57 k
 libjpeg-turbo                   x86_64          2.0.90-7.el9                                  appstream          174 k
 libpng                          x86_64          2:1.6.37-17.el9                               baseos             116 k
 libtiff                         x86_64          4.4.0-18.el9_8.1                              appstream          196 k
 libwebp                         x86_64          1.2.0-8.el9_3                                 appstream          276 k
 libxcb                          x86_64          1.13.1-9.el9                                  appstream          225 k
 libzip                          x86_64          1.7.3-8.el9                                   appstream           61 k
 xml-common                      noarch          0.6.3-58.el9                                  appstream           31 k

Transaction Summary
========================================================================================================================
Install  24 Packages

Total download size: 5.9 M
Installed size: 20 M
Downloading Packages:
(1/24): jbigkit-libs-2.1-23.el9.x86_64.rpm                                              399 kB/s |  52 kB     00:00
(2/24): gd-2.3.2-3.el9_8.1.x86_64.rpm                                                   939 kB/s | 130 kB     00:00
(3/24): fontconfig-2.14.0-2.el9_1.x86_64.rpm                                            1.8 MB/s | 274 kB     00:00
(4/24): langpacks-core-font-en-3.0-16.el9.noarch.rpm                                    348 kB/s | 9.4 kB     00:00
(5/24): libXau-1.0.9-8.el9.x86_64.rpm                                                   946 kB/s |  30 kB     00:00
(6/24): libX11-common-1.8.12-1.el9_9.1.noarch.rpm                                       2.2 MB/s | 144 kB     00:00
(7/24): libX11-1.8.12-1.el9_9.1.x86_64.rpm                                              7.9 MB/s | 647 kB     00:00
(8/24): libXpm-3.5.13-10.el9.x86_64.rpm                                                 1.8 MB/s |  57 kB     00:00
(9/24): libjpeg-turbo-2.0.90-7.el9.x86_64.rpm                                           5.9 MB/s | 174 kB     00:00
(10/24): libtiff-4.4.0-18.el9_8.1.x86_64.rpm                                            6.9 MB/s | 196 kB     00:00
(11/24): libxcb-1.13.1-9.el9.x86_64.rpm                                                 7.8 MB/s | 225 kB     00:00
(12/24): libzip-1.7.3-8.el9.x86_64.rpm                                                  1.7 MB/s |  61 kB     00:00
(13/24): libwebp-1.2.0-8.el9_3.x86_64.rpm                                               3.8 MB/s | 276 kB     00:00
(14/24): php-gd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                         1.5 MB/s |  50 kB     00:00
(15/24): php-intl-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64.rpm                       5.8 MB/s | 185 kB     00:00
(16/24): php-pecl-zip-1.22.7-2.module_el9.9.0+305+241c80e2.x86_64.rpm                   2.3 MB/s |  61 kB     00:00
(17/24): xml-common-0.6.3-58.el9.noarch.rpm                                             1.1 MB/s |  31 kB     00:00
(18/24): fonts-filesystem-2.0.5-7.el9.1.noarch.rpm                                      264 kB/s | 9.0 kB     00:00
(19/24): dejavu-sans-fonts-2.37-18.el9.noarch.rpm                                        22 MB/s | 1.3 MB     00:00
(20/24): freetype-2.10.4-10.el9_5.x86_64.rpm                                            7.4 MB/s | 385 kB     00:00
(21/24): graphite2-1.3.14-9.el9.x86_64.rpm                                              3.5 MB/s |  94 kB     00:00
(22/24): libpng-1.6.37-17.el9.x86_64.rpm                                                3.1 MB/s | 116 kB     00:00
(23/24): harfbuzz-2.7.4-10.el9.x86_64.rpm                                                12 MB/s | 623 kB     00:00
(24/24): tar-1.34-13.el9_8.x86_64.rpm                                                    13 MB/s | 878 kB     00:00
------------------------------------------------------------------------------------------------------------------------
Total                                                                                   3.1 MB/s | 5.9 MB     00:01
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                1/1
  Installing       : libpng-2:1.6.37-17.el9.x86_64                                                                 1/24
  Installing       : fonts-filesystem-1:2.0.5-7.el9.1.noarch                                                       2/24
  Installing       : dejavu-sans-fonts-2.37-18.el9.noarch                                                          3/24
  Installing       : libwebp-1.2.0-8.el9_3.x86_64                                                                  4/24
  Installing       : libjpeg-turbo-2.0.90-7.el9.x86_64                                                             5/24
  Installing       : langpacks-core-font-en-3.0-16.el9.noarch                                                      6/24
  Installing       : graphite2-1.3.14-9.el9.x86_64                                                                 7/24
  Installing       : harfbuzz-2.7.4-10.el9.x86_64                                                                  8/24
  Installing       : freetype-2.10.4-10.el9_5.x86_64                                                               9/24
  Running scriptlet: xml-common-0.6.3-58.el9.noarch                                                               10/24
  Installing       : xml-common-0.6.3-58.el9.noarch                                                               10/24
  Installing       : fontconfig-2.14.0-2.el9_1.x86_64                                                             11/24
  Running scriptlet: fontconfig-2.14.0-2.el9_1.x86_64                                                             11/24
  Installing       : libzip-1.7.3-8.el9.x86_64                                                                    12/24
  Installing       : libXau-1.0.9-8.el9.x86_64                                                                    13/24
  Installing       : libxcb-1.13.1-9.el9.x86_64                                                                   14/24
  Installing       : libX11-common-1.8.12-1.el9_9.1.noarch                                                        15/24
  Installing       : libX11-1.8.12-1.el9_9.1.x86_64                                                               16/24
  Installing       : libXpm-3.5.13-10.el9.x86_64                                                                  17/24
  Installing       : jbigkit-libs-2.1-23.el9.x86_64                                                               18/24
  Installing       : libtiff-4.4.0-18.el9_8.1.x86_64                                                              19/24
  Installing       : gd-2.3.2-3.el9_8.1.x86_64                                                                    20/24
  Installing       : php-gd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           21/24
  Installing       : php-pecl-zip-1.22.7-2.module_el9.9.0+305+241c80e2.x86_64                                     22/24
  Installing       : tar-2:1.34-13.el9_8.x86_64                                                                   23/24
  Installing       : php-intl-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                         24/24
  Running scriptlet: fontconfig-2.14.0-2.el9_1.x86_64                                                             24/24
  Running scriptlet: php-intl-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                         24/24
  Verifying        : fontconfig-2.14.0-2.el9_1.x86_64                                                              1/24
  Verifying        : gd-2.3.2-3.el9_8.1.x86_64                                                                     2/24
  Verifying        : jbigkit-libs-2.1-23.el9.x86_64                                                                3/24
  Verifying        : langpacks-core-font-en-3.0-16.el9.noarch                                                      4/24
  Verifying        : libX11-1.8.12-1.el9_9.1.x86_64                                                                5/24
  Verifying        : libX11-common-1.8.12-1.el9_9.1.noarch                                                         6/24
  Verifying        : libXau-1.0.9-8.el9.x86_64                                                                     7/24
  Verifying        : libXpm-3.5.13-10.el9.x86_64                                                                   8/24
  Verifying        : libjpeg-turbo-2.0.90-7.el9.x86_64                                                             9/24
  Verifying        : libtiff-4.4.0-18.el9_8.1.x86_64                                                              10/24
  Verifying        : libwebp-1.2.0-8.el9_3.x86_64                                                                 11/24
  Verifying        : libxcb-1.13.1-9.el9.x86_64                                                                   12/24
  Verifying        : libzip-1.7.3-8.el9.x86_64                                                                    13/24
  Verifying        : php-gd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                           14/24
  Verifying        : php-intl-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64                                         15/24
  Verifying        : php-pecl-zip-1.22.7-2.module_el9.9.0+305+241c80e2.x86_64                                     16/24
  Verifying        : xml-common-0.6.3-58.el9.noarch                                                               17/24
  Verifying        : dejavu-sans-fonts-2.37-18.el9.noarch                                                         18/24
  Verifying        : fonts-filesystem-1:2.0.5-7.el9.1.noarch                                                      19/24
  Verifying        : freetype-2.10.4-10.el9_5.x86_64                                                              20/24
  Verifying        : graphite2-1.3.14-9.el9.x86_64                                                                21/24
  Verifying        : harfbuzz-2.7.4-10.el9.x86_64                                                                 22/24
  Verifying        : libpng-2:1.6.37-17.el9.x86_64                                                                23/24
  Verifying        : tar-2:1.34-13.el9_8.x86_64                                                                   24/24

Installed:
  dejavu-sans-fonts-2.37-18.el9.noarch                     fontconfig-2.14.0-2.el9_1.x86_64
  fonts-filesystem-1:2.0.5-7.el9.1.noarch                  freetype-2.10.4-10.el9_5.x86_64
  gd-2.3.2-3.el9_8.1.x86_64                                graphite2-1.3.14-9.el9.x86_64
  harfbuzz-2.7.4-10.el9.x86_64                             jbigkit-libs-2.1-23.el9.x86_64
  langpacks-core-font-en-3.0-16.el9.noarch                 libX11-1.8.12-1.el9_9.1.x86_64
  libX11-common-1.8.12-1.el9_9.1.noarch                    libXau-1.0.9-8.el9.x86_64
  libXpm-3.5.13-10.el9.x86_64                              libjpeg-turbo-2.0.90-7.el9.x86_64
  libpng-2:1.6.37-17.el9.x86_64                            libtiff-4.4.0-18.el9_8.1.x86_64
  libwebp-1.2.0-8.el9_3.x86_64                             libxcb-1.13.1-9.el9.x86_64
  libzip-1.7.3-8.el9.x86_64                                php-gd-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64
  php-intl-8.4.28-1.module_el9.9.0+368+a23ce5eb.x86_64     php-pecl-zip-1.22.7-2.module_el9.9.0+305+241c80e2.x86_64
  tar-2:1.34-13.el9_8.x86_64                               xml-common-0.6.3-58.el9.noarch

Complete!
[root@localhost ~]# mysql -u root << 'EOF'
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY '＊＊＊＊＊＊＊＊＊＊＊＊＊';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
SHOW DATABASES;
EOF
Database
hbtask
information_schema
mysql
performance_schema
sys
wordpress
[root@localhost ~]# cd /tmp
curl -O https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
mv wordpress /var/www/kuroda-hbtask.local/blog
chown -R apache:apache /var/www/kuroda-hbtask.local/blog
ls -la /var/www/kuroda-hbtask.local/blog
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 40.1M  100 40.1M    0     0  11.2M      0  0:00:03  0:00:03 --:--:-- 11.2M
total 240
drwxr-xr-x  5 apache apache  4096 Dec  9 00:21 .
drwxr-xr-x  3 root   root      55 Dec 17 18:01 ..
-rw-r--r--  1 apache apache   405 Feb  6  2020 index.php
-rw-r--r--  1 apache apache 19903 Jan  1  2026 license.txt
-rw-r--r--  1 apache apache  7407 Nov 11 06:07 readme.html
-rw-r--r--  1 apache apache  7799 Oct  2 09:36 wp-activate.php
drwxr-xr-x  9 apache apache  4096 Dec  5 00:04 wp-admin
-rw-r--r--  1 apache apache   351 Feb  6  2020 wp-blog-header.php
-rw-r--r--  1 apache apache  2323 Jun 14  2023 wp-comments-post.php
-rw-r--r--  1 apache apache  3339 Nov 17 09:29 wp-config-sample.php
drwxr-xr-x  4 apache apache    52 Dec  8 20:33 wp-content
-rw-r--r--  1 apache apache  5617 Aug  3  2024 wp-cron.php
drwxr-xr-x 35 apache apache 12288 Dec  9 00:21 wp-includes
-rw-r--r--  1 apache apache  2493 Apr 30  2025 wp-links-opml.php
-rw-r--r--  1 apache apache  3938 Oct 17 13:59 wp-load.php
-rw-r--r--  1 apache apache 52420 Sep 25 21:14 wp-login.php
-rw-r--r--  1 apache apache  8774 Oct  3 08:30 wp-mail.php
-rw-r--r--  1 apache apache 34697 Nov 17 09:29 wp-settings.php
-rw-r--r--  1 apache apache 35164 Nov 12 13:00 wp-signup.php
-rw-r--r--  1 apache apache  5545 Oct  3 08:30 wp-trackback.php
-rw-r--r--  1 apache apache  3205 Nov  9  2024 xmlrpc.php


## 課題7：WordPressの構築と記事投稿

### 1. 参考にした一次情報
* WordPress公式サイト：https://wordpress.org/
* （インストール手順の参考）：https://wordpress.org/documentation/article/how-to-install-wordpress/

### 2. WordPress用のPHP拡張モジュールとツールの導入
```bash
dnf install -y tar php-gd php-mbstring php-xml php-intl php-zip
systemctl restart httpd
```
作業の意図：

WordPressの画像処理やマルチバイト文字（日本語）処理、ZIP解凍などに必要なPHP拡張モジュールを導入し、Apacheを再起動して反映させた。

なお、php-json はPHP 8.4では本体に標準搭載されているため個別インストールは不要だった。

CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY '<設定したパスワード>';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
SHOW DATABASES;

※セキュリティ配慮のため、パスワード部分は伏せ字で記載しています。

作業の意図：

課題6で作成した hbtask データベースとは分離し、WordPress専用のデータベースと最小権限のユーザーを作成した。


cd /tmp
curl -O [https://wordpress.org/latest.tar.gz](https://wordpress.org/latest.tar.gz)
tar -xzf latest.tar.gz
mv wordpress /var/www/kuroda-hbtask.local/blog
chown -R apache:apache /var/www/kuroda-hbtask.local/blog

作業の意図：

課題仕様に従い、パッケージ管理ではなく公式サイトから最新版アーカイブを取得・展開した。

Apache（apache ユーザー）からファイル操作や設定保存ができるよう、所有権を apache:apache に変更した。

セットアップと動作確認
ブラウザで http://kuroda-hbtask.local/blog/ にアクセスし、初期セットアップ画面からデータベース接続情報・サイト情報・管理アカウントを設定した。

管理画面からテスト記事を投稿し、http://kuroda-hbtask.local/blog/ 上に記事が正常に表示されることを確認した。




## 振り返り

* **必須課題完了までの取り組み時間の合計**：
  * 約10時間半
* **取り組んでみて、特に苦労したこと・楽しかったこと**：
  * 苦労したこと：コマンドの意味や英語表記のドキュメントが多く、翻訳して内容を正しく理解しながら進める点に苦戦しました。
  コマンドの叩き台作成や翻訳の補助としてAIを活用し、一次情報の確認と動作検証は自分で行ったが苦戦しました。
  * 楽しかったこと：公式ドキュメントや `man` で一次情報を確認しながら根拠を持って進められたこと、そしてVirtualHostやデータベース連携の設定が実際にブラウザ画面に表示された瞬間がとても楽しかった。
* **全体を通して学んだこと**：
  * Webサーバー（Apache）・PHP・MySQLそれぞれの役割分担と、それらが連携してWebページを表示するまでの流れ。
  * 各ミドルウェアの公式サポート期間やLTS（長期サポート版）を確認したうえで、バージョンを選定する重要性。
* **次回試してみたいこと**：
  * 発展課題への挑戦や、セキュリティ設定のさらなる深掘り。
* **課題に取り組む前と後で、インフラエンジニアの仕事へのイメージに変化はあったか**：
  * 取り組む前はコマンドを暗記して打つ仕事というイメージがあったが、実際は原理や一次情報を根拠にしながら構成を組み立て、問題が起きたときに原因を切り分けて解決していく、とても面白くて奥深い仕事だと感じた。
