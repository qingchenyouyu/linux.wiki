1、虚拟机
/etc/sysconfig/network-scripts
BOOTPROTO=static
IPADDR=192.168.1.188
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
ONBOOT=yes
systemctl restart network
------------------------------------------------
#!/bin/bash
#configure for new virtual box
cd /etc/sysconfig/network-scripts
sed -i '/BOOTPROTO/s/dhcp/static/' ifcfg-ens33
sed -i '/ONBOOT/s/no/yes/' ifcfg-ens33
sed -i '/BOOTPROTO/a IPADDR=192.168.4.5\nNETMASK=255.255.255.0\nGATEWAY=192.168.4.2' ifcfg-ens33
systemctl restart network
IP_SET=`ip a |grep '192.168.4.5'|wc -l`
[ $IP_SET -ge 1 ] && echo 'ip set ok' || echo 'ip set fail'

echo 'nameserver 114.114.114.114' > /etc/resolv.conf
ping -c2 -w0.1 www.baidu.com &> /dev/null
[ $? -eq 0 ] && echo 'net set ok' || echo 'net set fail'

ZONE_SET=`ls -l /etc/localtime |grep 'Asia/Shanghai' |wc -l`
if [ $ZONE_SET -eq 0 ];then
rm -rf /etc/localtime
ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
fi
ZONE_SET=`ls -l /etc/localtime |grep 'Asia/Shanghai' |wc -l`
if [ $ZONE_SET -eq 1 ];then
echo 'zone set ok'
fi
-------------------------------------------------------

2、磁盘管理
df -h 查看磁盘使用
lsblk 大小分区挂载
blkid 查看文件系统
pvs 物理卷
vgs 卷组
lvs 逻辑卷
pvcreate /dev/sda1 添加逻辑卷
pvdisplay pvs
vgcreate centos /dev/sda1 创建卷组
vgdisplay vgs
lvcreate -n root -L 50G centos  创建逻辑卷
lvdisplay lvs
mkfs.ext4 /dev/centos/root 创建ext4类型文件系统
mkfs.xfs /dev/centos/root 创建xfs类型文件系统
cat /etc/fstab
UUID 挂载点 ext4 defaults 0 0
mount -a 挂载
扩容
vgextend centos /dev/sdb1 扩容卷组
lvextend -L 200G /dev/centos/root 扩容逻辑卷
resize2fs /dev/centos/root 扩容ext4类型文件系统
xfs_growfs /dev/centos/root 扩容xfs类型文件系统
缩容
#xfs不支持缩容，需要先转换成ext4类型缩容后再转换成xfs类型
umount /dev/mapper/centos-home 卸载挂载点
mkfs.ext4 /dev/mapper/centos-home 转换成ext4类型
e2fsck -f /dev/mapper/centos-home 检查磁盘状态是否正常
resize2fs /dev/mapper/centos-home 20G 指定磁盘大小，可能会有数据丢失
mount /dev/mapper/centos-home /home/ 重新挂载
lvreduce -L 20G /dev/mapper/centos-home 缩小逻辑卷
umount /dev/mapper/centos-home 卸载挂载点
mkfs.xfs -f /dev/mapper/centos-home 转换成xfs类型
mount /dev/mapper/centos-home /home
删除逻辑卷
umount /dev/mapper/centos-home 卸载挂载点
lvremove /dev/centos/home 删除逻辑卷
vgremove centos 删除卷组

3、时区不对问题
/etc/sysconfig/clock
ZONE="Asia/Shanghai"
UTC=false
ntpdate 192.43.244.18
ntpdate cn.pool.ntp.org
date
重新连接时间即可
ll /etc/localtime
rm -rf /etc/localtime
ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
echo 'nameserver 114.114.114.114' > /etc/resolv.conf

svn创建新目录
svnadmin create /application/svndata/testDoc
svnserve.conf
svnserve -d -r /application/svndata/
防火墙
防火墙知识
iptables和firewalld
iptables -L