## 概述
Docker应用商店，基于Docker1.13.1开发，满足开发者打包Docker镜像、编排发布Stack应用、安装调试应用等功能
## 开发者发布应用
### 打包应用镜像
1、github上创建代码仓库，并上传程序编译文件；<br>
2、在创建的代码根目录下，创建两个文件：Dockerfile（Docker镜像构建文件）和build.sh（镜像自动构建调用Shell脚本）；<br>
3、Dockerfile编写<br>
[Dockerfile说明文档](http://www.docker.org.cn/article/114.html)
Dockerfile内容：
```
FROM tomcat:latest
ADD . /usr/local/tomcat/webapps/apm/
```
在该Dockerfile中包含了基础镜像：tomcat:latest、构建打包的内容(根目录下所有内容)<br>
4、build.sh自动构建脚本编写：
```
#!/bin/bash

#1 创建构建日志文件
CURDATE=$(date '+%Y-%m-%d_%H%M%S')
buildlog=/var/owncloud/data/admin/files/apm/logs/build_$CURDATE.log
touch $buildlog
echo "*******************start**************" >> $buildlog
#2 构建image
docker build -t apm . | tee -a $buildlog
echo "*******************end**************" >> $buildlog
```
### 配置Webhook
在建立的github仓库，选择"Settings"-"Webhooks & services"-"Add Webhook"按钮，在"Payload URL"输入框输入“http://dev.imaicloud.com/lswebhook” (Logstash Docker镜像自动构建服务)，"Content type"选择"application/json"选项,保存。
设置完成后，当该库下任意文件被修改并push后，就会触发Webhook设置的构建服务。

### 创建应用
打开Docker云平台[https://dev.imaicloud.com](https://dev.imaicloud.com)并登录，登录成功后打开应用商店[http://dev.imaicloud.com/dc-web/](http://dev.imaicloud.com/dc-web/)，点击发布应用按钮。
![](https://fogray.github.io/fogray/images/appstore/appstore.png)

## 用户安装部署应用
登录Docker云平台，应用商店中选择要部署的应用，进入应用详情页面，点击安装，等待安装完成后，自动跳转到应用列表页面。
![](https://fogray.github.io/fogray/images/appstore/appdeploy.png)