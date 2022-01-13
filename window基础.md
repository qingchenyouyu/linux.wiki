1、win10激活
slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX
slmgr /skms kms.03k.org
slmgr /ato

2、window安装openssh
下载openSSH，解压到C:\Program Files\OpenSSH
cmd到openssh 
安装sshd服务
powershell.exe -ExecutionPolicy Bypass -File install-sshd.ps1
开放22端口
netsh advfirewall firewall add rule name=sshd dir=in action=allow protocol=TCP localport=22

3、关闭用户账户通知提示
win+R打开运行->msconfig->工具->更改UAC设置->不通知