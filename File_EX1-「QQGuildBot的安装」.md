### 1.安装Nonebot2
 - `adapter`选择`qqguild`

### 2.安装插件和依赖
 - 参照 [File2 「Nonebot2的安装」](https://github.com/KimigaiiWuyi/GenshinUID/wiki/File2%E3%80%8CNonebot2%E7%9A%84%E5%AE%89%E8%A3%85%E3%80%8D)

### 3.配置`.env`
`.env`的配置参考如下(部分敏感信息以`*`代替)
```yaml
HOST=127.0.0.1
PORT=8080
LOG_LEVEL=DEBUG
FASTAPI_RELOAD=false
DRIVER=~fastapi+~websockets+~httpx
SUPERUSERS=[7689493**07987945**]
COMMAND_START=["","/"]
QQGUILD_BOTS=[{"id":10*****1,"token":"T3an********QQebo","secret":"c8b91********940","intent":{"direct_message": true}}]
QQGUILD_IS_SANDBOX=false
```

### 4.在Bot目录内输入`nb run`