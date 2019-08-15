```
docker pull rabbitmq:management
```
```
docker run -di --name=tensquare_rabbitmq -p 5671:5617 -p 5672:5672 -p 4369:4369 -p 15671:15671 -p 15672:15672 -p 25672:25672 rabbitmq:management
```
.说明
```
rabbitmq需要有映射以下端口: 5671 5672 4369 15671 15672 25672
.15672 (if management plugin is enabled)
.15671 management监听端口
.5672, 5671 (AMQP 0-9-1 without and with TLS)
.4369 (epmd) epmd 代表 Erlang 端口映射守护进程
.25672 (Erlang distribution)

http://134.175.91.16:15672/#/
登陆用户名密码：guest  guest
```