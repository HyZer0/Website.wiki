<h1>Another app is currently holding the yum lock</h1>
yumコマンド実行時、Another app is currently the yum lock;...<br>
と表示されることがある。<br>
これは、他でyumが実行されており、yumコマンドが一時的にロックされている。<br>

手動でyumのタスクを停止される。
まずpsコマンドで、起動しているyumのタスクを表示する。


