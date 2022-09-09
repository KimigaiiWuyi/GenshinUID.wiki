## [NoneBot2](https://github.com/nonebot/nonebot2)

1. 在插件目录文件夹下执行（Alpha16 版本及以下执行上面那一条，Beta1 版本执行下面一条）

   ```sh
   # Nonebot2 <= alpha-16
   $ git clone -b nonebot2 https://github.com/KimigaiiWuyi/GenshinUID.git --depth=1
   # Nonebot2 >= beta-1
   $ git clone -b nonebot2-beta1 https://github.com/KimigaiiWuyi/GenshinUID.git --depth=1
   ```

2. 进入 GenshinUID 文件夹内，安装依赖库

   ```sh
   pip3 install -r requirements.txt
   ```

3. 在 Nonebot2 的 Bot.py 文件中，添加 GenshinUID 的插件目录加载代码。

4. 启动 NoneBot2 后，私聊机器人，发送`添加 cookies`(方法：[获取米游社 Cookies](https://github.com/KimigaiiWuyi/GenshinUID/wiki/File3%E3%80%8CCK%E5%92%8CSK%E7%9A%84%E8%8E%B7%E5%8F%96%E6%96%B9%E6%B3%95%E3%80%8D))

5. 进入机器人在的群聊，即可正常使用本插件。