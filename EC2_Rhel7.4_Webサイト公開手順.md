<h2>1. AmazonEC2でRhel7.4の仮想サーバを構築</h2>
<h3>1.</h3>
<h2>2. Webサーバ構築</h2>
<h3>2-1.パッケージのインストール（Apache/firewall)</h3>
<code>$ yum install -y httpd firewalld </code>
<h3>2-2.firewallの設定</h3>
・firewalldのサービス起動<br>
<code>$ systemctl start firewalld</code><br><br>
・firewalldのサービス常時起動(再起動後も自動的に起動)<br>
<code>$ systemctl enable firewalld</code>
<h2>3. ドメイン取得</h2><br>
<h2>4. Amazonが提供するDNSサービス（Route64)を用いて名前解決</h2><br>