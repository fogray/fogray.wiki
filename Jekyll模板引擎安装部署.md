#Windows
##1、安装ruby环境
下载ruby安装包[官网](http://rubyinstaller.org/downloads/)
```
ruby -v #查看ruby版本
```
##2、安装Ruby DevKit
DevKit 是windows平台下编译和使用本地C/C++扩展包的工具。它就是用来模拟Linux平台下的make, gcc, sh来进行编译。<br>
下载：[http://rubyinstaller.org/downloads/](http://rubyinstaller.org/downloads/)页面下的[DEVELOPMENT KIT]模块，选择合适版本下载<br>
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
##4、使用jekyll（Windows10 Powershell）
```
mkdir jekyllworkspace
cd jekyworkspace
jekyll new myblog //创建自己的项目
```
启动jekyll服务
```
jekyll serv
```
启动后，通过浏览器访问：[http://localhost:4000](http://localhost:4000)。<br>
通过jekyll new 创建新项目后，默认采用的模板theme是minima，theme路径是：ruby安装目录\lib\ruby\gems\2.3.0\gems\minima-2.1.0<br>