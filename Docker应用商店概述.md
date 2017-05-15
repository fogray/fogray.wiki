## 概述
Docker应用商店，基于Docker1.13.1开发，满足开发者打包Docker镜像、编排发布Stack应用、部署应用等功能
## 开发者发布应用
### 构建应用镜像
使用[Docker官方镜像仓库](https://hub.docker.com)<br>
步骤：<br>
1、github上创建代码仓库，并上传程序编译文件；<br>
2、在代码库根目录下，创建文件：Dockerfile（Docker镜像构建文件）；<br>
3、Dockerfile编写<br>
[Dockerfile说明文档](http://www.docker.org.cn/article/114.html)
Dockerfile例子：
```
FROM tomcat:latest
ADD . /usr/local/tomcat/webapps/apm/
```
在该Dockerfile中包含了基础镜像：tomcat:latest、打包的内容(Dockerfile所在目录下所有内容)<br>
4、登录Docker官方镜像仓库，并创建自动构建任务(Create Automated Build);
5、选择github项目构建，选择要构建的github项目，设置要构建的项目分支(默认为master)，点击创建任务；
6、创建成功后，当github项目有文件修改或提交时，会自动触发构建任务，在任务详情页面可以查看构建状态

### 创建应用
打开Docker云平台[https://dev.imaicloud.com](https://dev.imaicloud.com)并登录，登录成功后打开应用商店[http://dev.imaicloud.com/dc-web/](http://dev.imaicloud.com/dc-web/)，点击“发布应用”按钮。
![](https://fogray.github.io/fogray/images/appstore/appstore.png)

## 用户安装部署应用
登录Docker云平台，应用商店中选择要部署的应用，进入应用详情页面，点击安装，等待安装完成后，自动跳转到应用列表页面。
![](https://fogray.github.io/fogray/images/appstore/appdeploy.png)
## 访问
部署成功后，针对应用的每个Service后台均会根据应用的Stack名称、Service名称、租户生成唯一的访问url，如：http://apm_web_bxjko3rdqjevxxrxjxm63q.swarm.imaicloud.com