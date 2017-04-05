## 下载docker1.13.1

Docker在1.13.1版本，开始支持docker stack应用集群创建<br>
[官方文档](https://docs.docker.com/engine/installation/linux/centos/)

## 编写stackfile

以APM为例，APM应用包括两个服务：mysql数据库服务、apm服务<br/>
apm.yml：
```
version: "3"  ##使用docker composefile 3.0版本解析
services: ##该stack中的service列表
  db:  ##自定义名称，数据库service
    image: mysql
    ports:
      - "3306"
    volumes: ##挂在宿主主机文件到container
      - /dstack/apm/init.sql:/docker-entrypoint-initdb.d/init.sql  ##apm数据库创建、表创建sql，添加到mysql容器的/docker-entrypoint-initdb.d目录下，在mysql容器启动后，会自动执行该目录下的所有sql文件
      - /dstack/apm/apm_bi.sql:/docker-entrypoint-initdb.d/apm_bi.sql ##APM BI表以及数据初始化sql
    environment:
      - "MYSQL_ROOT_PASSWORD=root" ##mysql root用户密码
  web:  ##apm引用
    image: apm
    links: ##与其他container建立连接
      - "db:database"
    ports: ##暴露端口
      - "8080:8080"
    depends_on: ##依赖service，只有当db service启动后，才启动该web service
      - db
    environment:
      - "DB_HOST=db" ##指定apm应用所使用mysql数据库的主机名
      - "DB_PWD=root" ##指定apm数据库的root访问密码
```
## 发布stack

发布名为apm的stack，该stack有两个service：apm_db、apm_web
```
docker stack deploy -c apm.yml apm
```
## 验证

浏览器访问:http://192.168.56.31:8080/apm