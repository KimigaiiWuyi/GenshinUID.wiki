# 丨简介
一个原神信息查询Bot插件，该插件不包括本体，应该配合以下Bot并结合[Go-CQhttp](https://github.com/Mrs4s/go-cqhttp)使用：
+ [HoshinoBot](https://github.com/Ice-Cirno/HoshinoBot) 
+ [NoneBot2](https://github.com/nonebot/nonebot2)

## 已实现的功能列表如下：
### 【查询模块】
*基于米游社提供的API*
+ 原神信息查询（可使用米游社ID、UID、Cookies查询基本信息/深渊信息）
+ 原神个人信息（每月统计（获取原石、摩拉数量），当前状态（树脂、宝钱、派遣））
+ 原神签到和每日自动签到，以及推送树脂提醒、洞天宝钱提醒、派遣状态提醒（支持群聊、私聊）
+ 御神签（每日随机）
+ 查询词云功能（基于深渊信息、角色信息等输出属于自己的关键词）

### 【Wiki模块】
*基于[minigg](https://www.minigg.cn/)提供的Api*
*除了语音查询暂时不能模糊查询以外，其他都可以模糊查询*
+ 武器查询（包括查询固定等级的武器信息）
+ 角色查询（包括查询固定等级的角色基础属性）
+ 材料查询（支持以'材料黄金'类型查询使用黄金天赋书的所有角色）
+ 命座查询
+ 天赋查询
+ 语音查询
+ 原魔查询
+ 圣遗物查询
+ 食物查询

### 【数据模块】
*内部实现以及缓存*
+ 添加Cookies
+ 查询调用Cookies缓存列表
+ 校验全部Cookies
+ 绑定uid/mysid（以此支持@群友查询他的信息）
+ 全部重签

# 丨安装（[HoshinoBot](https://github.com/Ice-Cirno/HoshinoBot) ）
1. 在hoshino/modules目录下执行
```sh
$ git clone https://github.com/KimigaiiWuyi/GenshinUID.git
```
2. 进入GenshinUID文件夹内，安装依赖库
```sh
$ pip3 install -r requirements.txt
```
3. 在hoshino/config的__bot__.py文件中，添加GenshinUID

4. 启动HoshinoBot后，私聊机器人，发送`添加 cookies`(方法：[获取米游社Cookies](#丨获取米游社Cookies))

注意事项：可以添加多条，但一次只能添加一条，添加两个字的之后必须带有空格，cookies填入你自己的，并且不要泄露给任何人，如果添加了错误的cookies，会导致一系列问题，如果想删除错误的cookies，请操作sqlite数据库完成，目前已实现Cookies校验，如果校验失败，请检查Cookies是否按照格式输入。

5. 进入机器人在的群聊，即可正常使用本插件。

# 丨安装（[NoneBot2](https://github.com/nonebot/nonebot2)）
1. 在插件目录文件夹下执行
```sh
$ git clone -b nonebot2 https://github.com/KimigaiiWuyi/GenshinUID.git
```
2. 进入GenshinUID文件夹内，安装依赖库
```sh
$ pip3 install -r requirements.txt
```
3. 在Nonebot2的Bot.py文件中，添加GenshinUID的插件目录加载代码。

4. 启动NoneBot2后，私聊机器人，发送`添加 cookies`(方法：[获取米游社Cookies](#丨获取米游社Cookies))

注意事项：可以添加多条，但一次只能添加一条，添加两个字的之后必须带有空格，cookies填入你自己的，并且不要泄露给任何人，如果添加了错误的cookies，会导致一系列问题，如果想删除错误的cookies，请操作sqlite数据库完成，目前已实现Cookies校验，如果校验失败，请检查Cookies是否按照格式输入。

5、进入机器人在的群聊，即可正常使用本插件。

# 丨获取米游社Cookies（[#92](https://github.com/KimigaiiWuyi/GenshinUID/issues/92) [@RemKeeper](https://github.com/RemKeeper)）
```sh
var cookie=document.cookie;
var Str_Num = cookie.indexOf('_MHYUUID=');
cookie ='添加 '+cookie.substring(Str_Num);
var ask=confirm('Cookie:'+cookie+'\n\n按确认，然后粘贴发送给机器人');
if(ask==true)
    {copy(cookie);
        msg=cookie}
else
    {msg='Cancel'}
```

1. 复制上面全部代码，然后打开https://bbs.mihoyo.com/ys/
2. 在页面上右键检查或者Ctrl+Shift+i
3. 选择控制台（Console），粘贴，回车，在弹出的窗口点确认（点完自动复制）
4. 然后在和机器人的私聊窗口，粘贴发送即可

# 丨查询模块指令列表
| <div style="width:10px">触发词</div> | <div style="width:100px">效果</div> | <div style="width:100px">举例</div> | <div style="width:100px">备注</div> |
|:--:|:----------:|:----------:|:----------:|
| uid    | 获取角色信息一览（带武器信息）     | uid123456789       | 由于米游社限制<br />完整信息需要绑定Cookies |
| uid（上期）深渊（9/10/11/12） | 获取角色深渊总览或单层配队 | uid123456789深渊<br />uid123456789上期深渊<br />uid123456789上期深渊11<br />uid123456789深渊12 | 由于米游社限制<br />完整配队需要绑定Cookies |
| mys    | 角色信息（带武器信息，冒险等级）   | mys123456          | mysid为米游社通行证<br />由于米游社限制<br />完整信息需要绑定Cookies |
| mys（上期）深渊(9/10/11/12) | 获取角色深渊总览或单层配队 | mys123456深渊<br />mys123456上期深渊<br />mys123456上期深渊11<br />mys123456深渊12 | mysid为米游社通行证<br />由于米游社限制<br />完整配队需要绑定Cookies |
| 查询（@群友） | 查询自己（或者@到的人）角色信息一览 | 查询<br />查询@Wuyi无疑 | **必须**绑定过mys/uid<br />由于米游社限制<br />完整信息需要绑定Cookies |
| 查询（上期）深渊(9/10/11/12)（@群友） | 获取自己（或者@到的人）角色深渊总览或单层配队 | 查询上期深渊@Wuyi<br />查询深渊<br />查询深渊12 | **必须**绑定过mys/uid<br />由于米游社限制<br />完整配队需要绑定Cookies |
| 查询词云（@群友） | 查询绑定角色（或者@到的人）的词云 | 查询词云 | 必须绑定过UID/MYSID<br />由于米游社限制<br />完整配队需要绑定Cookies |
| 当前状态 | 获取树脂、每日委托、派遣等信息 | 当前状态 | **必须**绑定过CK和uid |
| 每月统计 | 查询当前绑定账号的每月/每日的原石/莫拉 | 每月统计 | 仅限群聊，**必须**绑定Cookies和uid |
| 签到 | 直接进行米游社签到 | 签到 | **必须**绑定过CK和uid |
| 开启自动签到（@群友） | 开启每日米游社签到 | 开启自动签到 | 群聊/私聊都可 **必须**绑定过CK和uid<br />使用@开启关闭的人必须为超级管理员 |
| 关闭自动签到（@群友） | 关闭每日米游社签到 | 关闭自动签到 | 群聊/私聊都可 **必须**绑定过CK和uid<br />使用@开启关闭的人必须为超级管理员 |
| 开启推送（@群友） | 开启推送，超过140树脂提醒旅行者 | 开启推送 | 群聊/私聊都可 **必须**绑定过CK和uid<br />使用@开启关闭的人必须为超级管理员 |
| 关闭推送（@群友） | 关闭树脂快满的提醒 | 关闭推送 | 都可以<br />使用@开启关闭的人必须为超级管理员 |
# 丨Wiki模块指令列表
# 丨管理模块指令列表
# 丨常见问题Q&A
### 为何添加Cookies一直提示失败？
1. 确认是按照[获取米游社Cookies](#丨获取米游社Cookies)的方法拿到的CK；
2. 确认该Cookies对应的米游社账号登陆过`原神`和`米游社`
3. 确认获取到的Cookies内包括`account_id = xxxxxx`和`cookie_token = xxxxxx`这两条参数
4. 如果以上均正确，截图后台报错，开issues