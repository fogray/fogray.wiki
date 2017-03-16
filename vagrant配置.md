##问题一：host-only网络无效
修改/etc/sysconfig/network-scripts/ifcfg-eth1配置文件
添加如下：
```
NAME="eth1"
```
##问题二：导入自定义的box文件出错
在启动虚拟机时。问题现象：
```
 flkn2: SSH address: 127.0.0.1:2201
 flkn2: SSH username: vagrant
 flkn2: SSH auth method: private key
 flkn2: Warning: Remote connection disconnect. Retrying...
 flkn2: Warning: Authentication failure. Retrying...
```
SSH登录该虚拟机(如上提示：127.0.0.1:2201)，使用vagrant用户，执行以下命令
```
wget --no-check-certificate https://raw.githubusercontent.com/mitchellh/vagrant/master/keys/vagrant.pub -O .ssh/authorized_keys
```
执行完成后，即可正常启动该虚拟机