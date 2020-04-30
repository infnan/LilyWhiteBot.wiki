与Telegram、IRC不同的是，QQ机器人不受官方支持。如果水量过大，机器人账号就有可能被腾讯封杀。

本文提出一种解决方案：在QQ群中使用多个传话机器人，借助负载均衡软件HAProxy实现机器人轮流转发，以降低每个机器人的发言量。

## 准备工作
1. 注册多个QQ号，分别挂机挂到太阳，并且全部绑定手机（以免被风控无法登录）。下面假设用了三个QQ，第一个QQ是主账号。
2. 将这些QQ号全部加入到同一QQ群中。
3. 为避免迷惑，这些QQ号可采用相同头像、相同群名片与相同头衔。但只有主账号能响应消息与命令。

## 目录文件结构
```
bot:
  docker-compose.yaml
  haproxy.cfg
  LilyWhiteBot:
    config.yml
    badwords.yml
    ...
  coolq1:
    app:
     io.github.richardchien.coolqhttpapi.cpk
     io.github.richardchien.coolqhttpapi:
       config.json
    ...
  coolq2:
    app:
     io.github.richardchien.coolqhttpapi.cpk
     io.github.richardchien.coolqhttpapi:
       config.json
    ...
  coolq3:
    app:
     io.github.richardchien.coolqhttpapi.cpk
     io.github.richardchien.coolqhttpapi:
       config.json
    ...
```

## 配置文件
### LilyWhiteBot 配置文件
LilyWhiteBot/config.yml，`qq.apiRoot`设置为`http://haproxy`。

`plugins`中追加`filter`
```yaml
plugins:
  - transport
  ...
  - filter
```
在配置文件尾部追加
```yaml
filter:
  filters:
    - event: receive
      from: qq/第一个QQ号
    - event: receive
      from: qq/第二个QQ号
    - event: receive
      from: qq/第三个QQ号
```
过滤传话机器人的消息，否则传话机器人之间会互相传话。

其他设置参见[README](https://github.com/infnan/LilyWhiteBot/blob/master/README_Docker.md)。

### CoolQ HTTP API 配置
三个CoolQ需使用三个config.json，分别输入不同的QQ号。

注意，config.json中有一个post_url，只有第一个QQ设置，其他的QQ都要留空，否则一条消息会转发多遍。

### haproxy.cfg
```
global
    log 127.0.0.1 local0 info

defaults
    mode http
    log global
    option httplog
    option http-server-close
    option dontlognull
    option forwardfor
    option httpclose
    option redispatch

    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
    maxconn 1

frontend main
    bind *:80
    default_backend  coolq

backend coolq
    balance     roundrobin

    server coolq1 coolq1:5700 check inter 2000 rise 2 fall 3
    server coolq2 coolq2:5700 check inter 2000 rise 2 fall 3
    server coolq3 coolq3:5700 check inter 2000 rise 2 fall 3
```

### docker-compose.yaml
```yaml
version: "3"

services:
  haproxy:
    # 如需借助docker logs命令看日志，可使用mminks/haproxy-docker-logging
    image: haproxy
    restart: always
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg

  coolq1:
    image: coolq/wine-coolq
    restart: always
    volumes:
      - ./coolq1:/home/user/coolq
    ports:
      - "9001:9000"
    environment:
      VNC_PASSWD: VNC密码
      COOLQ_ACCOUNT: 第一个QQ号

  coolq2:
    image: coolq/wine-coolq
    restart: always
    volumes:
      - ./coolq2:/home/user/coolq
    ports:
      - "9002:9000"
    environment:
      VNC_PASSWD: VNC密码
      COOLQ_ACCOUNT: 第二个QQ号

  coolq3:
    image: coolq/wine-coolq
    restart: always
    volumes:
      - ./coolq3:/home/user/coolq
    ports:
      - "9003:9000"
    environment:
      VNC_PASSWD: VNC密码
      COOLQ_ACCOUNT: 第三个QQ号

  lilywhitebot:
    build: ./LilyWhiteBot
    restart: always
    working_dir: /home/node/app
    volumes:
      - ./LilyWhiteBot:/home/node/app
    command: "npm run install-start"
```

## 注意事项
1. 只有第一个QQ开启了HTTP API的消息上报功能，因此务必要保障第一个酷Q正常运行。
2. 第二个QQ、第三个QQ无法接收消息和命令。
3. 建议只在水量大的群组使用该机制，并与其他互联群组运行环境隔离，以免相互干扰。