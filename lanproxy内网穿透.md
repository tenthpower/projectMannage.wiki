_spring 微服务可以实现微服务之间的互相调用；前提是在微服务之间可以相互可见的前提下。
如果有个微服务在内网，而注册中心及其它的微服务都在外网，那么在外网的注册中心虽然可以看到此内网微服务务，但外网的微服务依然无法调用 内网的服务。解决微服务的可见性，可以打通内外网服务。_

### 本文采用lanproxy 来实现
``` 下载lanproxy地址：https://github.com/ffay/lanproxy.git ```
``` 编译生成运行包： mvn clean package ```
然后会出现\distribution 文件目录，里面有server和client 两个 文件夹
###### 修改service 配置,server的配置文件放置在conf目录中，配置 config.properties
```
server.bind=0.0.0.0
#与代理客户端通信端口
server.port=4900
#ssl相关配置
server.ssl.enable=true
server.ssl.bind=0.0.0.0
server.ssl.port=4993
server.ssl.jksPath=test.jks
server.ssl.keyStorePassword=123456
server.ssl.keyManagerPassword=123456
server.ssl.needsClientAuth=false
#WEB在线配置管理相关信息
config.server.bind=0.0.0.0
config.server.port=8090
config.admin.username=admin
config.admin.password=admin
```
服务端运行，如果是window则运行bin/startup.bat，如果是linux则运行bin/startup.sh
```
linux 上运行 sh报command not found.
于是采用 cd 到bin/目录下 执行 sudo sh startup.sh
报错： enexpected end of file
原因是Linux下的文件结束符和Windows下的文件结束符不一样，于是将文件修改为unix格式
然后启动成功，但发现访问地址访问不到。
于是发现linux 上面没有安装jdk。
下载jdk，yum install -y java-1.8.0-openjdk-devel.x86_64
执行java -version 看是否安装成功
重启sudo sh startup.sh
ok.
```


然后打开http://ip:8090/ ：会跳转到登陆页面
``` 详情配置：https://www.oschina.net/p/lanproxy  ```


###### 修改client配置,client的配置文件放置在conf目录中，配置 config.properties
```
#与在proxy-server配置后台创建客户端时填写的秘钥保持一致；没有服务器可以登录 https://lanproxy.org/ 创建客户端获取秘钥
client.key=
ssl.enable=true
ssl.jksPath=test.jks
ssl.keyStorePassword=123456
#这里填写实际的proxy-server地址；没有服务器默认即可，自己有服务器的更换为自己的proxy-server（IP）地址
server.host=134.175.91.16
#proxy-server ssl默认端口4993，默认普通端口4900
#ssl.enable=true时这里填写ssl端口，ssl.enable=false时这里填写普通端口
server.port=4993
```

运行
_一台内网pc或服务器（运行proxy-client）；一台公网服务器（运行proxy-server）_
_安装java运行环境_
_linux（mac）环境中运行bin目录下的 startup.sh_
_windows环境中运行bin目录下的 startup.bat_

