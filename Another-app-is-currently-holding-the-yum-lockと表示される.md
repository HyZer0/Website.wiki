<h1>Another app is currently holding the yum lock</h1>
yumコマンド実行時、Another app is currently the yum lock;...<br>
と表示されることがある。<br>
これは、他でyumが実行されており、yumコマンドが一時的にロックされている。<br>

手動でyumのタスクを停止される。<br>
まずpsコマンドで、起動しているyumのタスクを表示する。<br>

<code>$ ps aux | grep yum</code><br>
<br>
<code>root     2905  0.0 10.6 532488 108272 pts/1   T    Nov20   0:20 /usr/bin/python /bin/yum -y update</code><br>
<code>root     26934  0.0  2.5 363412 26256 pts/1   T    Nov20   0:00 /usr/bin/python /bin/yum install wget</code><br>
<code>root     27232  0.0  2.5 363356 26232 pts/1    T    02:33   0:00 /usr/bin/python /bin/yum install -y php</code><br>
<code>root     27239  0.0  0.2197608  2884 pts/1    T    02:34   0:00 sudo yum install -y php> </code><br>
<code>root     27240  0.0  2.5 363356 26232 pts/1    T    02:34   0:00 /usr/bin/python /bin/yum install -y php</code><br>
<code>root     27277  0.0  0.0 112660   964 pts/1    R+   02:40   0:00 grep --color=auto yum</code><br>


