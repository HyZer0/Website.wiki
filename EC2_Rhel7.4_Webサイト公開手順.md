<h2>1. AmazonEC2でRhel7.4の仮想サーバを構築</h2>
<h3>1.</h3>
<h2>2. Webサーバ構築</h2>
<h3>2-1.パッケージのインストール（Apache/FireWall/PHP)</h3>
<code>$ yum install -y httpd firewalld php</code>
<h3>2-2.firewallの設定</h3>
・firewalldのサービス起動<br>
<code>$ systemctl start firewalld</code><br><br>
・firewalldのサービス常時起動(再起動後も自動的に起動)<br>
<code>$ systemctl enable firewalld</code><br><br>
・firewalldの状態確認<br>
<code>$ systemctl status firewalld</code><br>
Runningと表示されていれば正常に起動している。<br><br>
・firewallの現状設定確認<br>
<code>$ firewall-cmd --list-all</code><br><br>
・httpサービスの追加<br>
<code>$ firewall-cmd --permanent --add-service=http</code><br>
"--permanent"は常時サービス追加するためのoption<br>

<h3>2-3.iptablesの停止</h3>
iptablesを起動していると、firewalldと競合してしまう可能性があるので、<br>
iptablesは停止しておく。<br>
<code>$ iptables -F</code><br>

<h3>2-4.SELinuxの停止</h3>
サービスレベルでの細かいアクセス制御ができるSELinuxだが、<br>
SELinuxの難解さと、余計な挙動が起きる可能性があるので、停止しておく。<br>
<code>$ setenforce Permissive</code><br>
以下で確認。Permissiveと表示されれば停止している。<br>
<code>$ getenforce</code>

<h2>3. ドメイン取得</h2><br>
<h2>4. Amazonが提供するDNSサービス（Route53)を用いて名前解決</h2><br>
Route53はAmazonが提供するDNSサービス。
