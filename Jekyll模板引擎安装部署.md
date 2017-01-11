#Windows
##1、安装ruby环境
下载ruby安装包[官网](http://rubyinstaller.org/downloads/)
```
ruby -v #查看ruby版本
```
##2、安装Ruby DevKit
DevKit 是windows平台下编译和使用本地C/C++扩展包的工具。它就是用来模拟Linux平台下的make, gcc, sh来进行编译。
下载：[http://rubyinstaller.org/downloads/](http://rubyinstaller.org/downloads/)页面下的[DEVELOPMENT KIT]模块，选择合适版本下载
安装完成后，执行以下命令：
```
ruby dk.rb init
ruby dk.rb install
```
##3、安装jekyll
替换gem源
```
gem sources --add http://gems.ruby-china.org/ --remove https://rubygems.org/  // 删除官方链接, 添加国内镜像链接
gem sources -l                              // 查询是否替换成功
```
安装
```
gem install jekyll
jekyll -v
```