## 米游社CK和SK的获取方法

前提：**已绑定 uid**

### 警告及免责声明

米游社 Cookie ＆ Stoken 属于**个人隐私**，其中 Stoken 相当于**米游社所有权限**

Cookie ＆ Stoken 不会进行加密，而是**明文储存**进数据库

在绑定 Cookie ＆ Stoken 前**请确保机器人所有者及可能查看到绑定记录的第三者（如无头客户端运营者）均为自己信任的人**

**GenshinUID 项目不承担因绑定 Cookie ＆ Stoken 造成的全部后果**

### 绑定 Cookie

#### 从观测枢获取米游社 Cookie（[#92](https://github.com/KimigaiiWuyi/GenshinUID/issues/92)） [@RemKeeper](https://github.com/RemKeeper)

> **Note**
>
> 该方法现在很可能失效，你应该从米游社网页的网络请求 Header 中获取 Cookie
>
> 建议使用绑定 Stoken，会同时绑定 Cookie

> **Warning**
>
> Cookie 应该携带 `cookie_token_v2` 参数

1. 复制下面全部代码，然后打开[观测枢](https://bbs.mihoyo.com/ys/obc/?bbs_presentation_style=no_header)

   ```js
   var cookie = document.cookie;
   var Str_Num = cookie.indexOf('_MHYUUID=');
   cookie = '添加 ' + cookie.substring(Str_Num);
   var ask = confirm('Cookie:' + cookie + '\n\n按确认，然后粘贴发送给机器人');
   if (ask == true) {
     copy(cookie);
   }
   ```

2. 在页面上右键检查或者 Ctrl+Shift+i（手机可以使用 Kiwi Browser 打开开发者工具）

3. 选择控制台（Console），粘贴，回车，在弹出的窗口点确认（点完自动复制）

4. 然后在和机器人的私聊窗口，粘贴发送即可

#### 使用 Stoken绑定

见下

### 绑定 Stoken

#### 从米游社获取（[AutoMihoyoBBS](https://github.com/Womsxd/AutoMihoyoBBS#%E8%8E%B7%E5%8F%96%E7%B1%B3%E6%B8%B8%E7%A4%BECookie)）

1. 复制下面全部代码，然后打开<http://user.mihoyo.com/>

   ```js
   var cookie = document.cookie;
   var ask = confirm(
     'Cookie:' + cookie + '\n\nDo you want to copy the cookie to the clipboard?'
   );
   if (ask == true) {
     copy('添加 ' + cookie);
   }
   ```

2. 在页面上右键检查或者 Ctrl+Shift+i

3. 选择控制台（Console），粘贴，回车，在弹出的窗口点确认（点完自动复制）

4. 然后在和机器人的私聊窗口，粘贴发送即可

#### 使用扫码登录

> **Warning**
>
> 此方式可能会导致机器人风控/冻结

私聊机器人，发送 `扫码登录`，使用**米游社/原神/云原神**扫描二维码登录即可