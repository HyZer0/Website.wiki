やりたいこと。
CentOS7をインストールしたゲストOSをインターネットに接続させる。

環境
VMware Workstation 14 Player
ゲストOS：CentOS7
ホストOS:Windows10


HostOS側の設定・確認
１．「スタートメニュー＞設定＞Windowsの設定＞ネットワークとインターネット＞状態＞アダプターのオプションを変更する」の順に押下
２．「VMWare Network Adapter VMnet8」に設定されているIPを確認
　　　　「詳細」またはコマンドプロントを開いて「ipconfig」で確認

VMware workstationで設定
VMware Workstationを開き、対象のゲストOSの「仮想マシン設定の編集」を押下
タブ「ハードウエア」　内のネットワークアダプタを選択
NAT:ホストのIPアドレスを共有して使用（N)を選択してOKを押下
ゲストOSを起動

ゲストOS側の設定
システムツール＞設定＞ネットワーク＞
有線＞IPv4> 
　IPv4 オン
　アドレス　自動（DHCP)
　DNS　　　オフ
　サーバー　ホスト側の設定で確認した、Vmnet8のアドレスを入力
　ルート　オフ

適用　

terminalを開いて、ネットワークをリスタート。
　Systemctl restart NetworkManager

ブラウザを開いてインターネットと接続できたか確認。
