## 米游社CK和SK的获取方法

### 丨获取米游社 Cookies（[#92](https://github.com/KimigaiiWuyi/GenshinUID/issues/92) [@RemKeeper](https://github.com/RemKeeper)）

1. 复制下面全部代码，然后打开<https://bbs.mihoyo.com/ys/>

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

### 丨获取米游社 Stoken（[AutoMihoyoBBS](https://github.com/Womsxd/AutoMihoyoBBS#%E8%8E%B7%E5%8F%96%E7%B1%B3%E6%B8%B8%E7%A4%BECookie)）

**前提**：已经添加过米游社 Cookies，并且已经绑定过 uid(仅用于米游社币的获取)

1. 复制下面全部代码，然后打开<http://user.mihoyo.com/>

   ```js
   var cookie = document.cookie;
   var ask = confirm(
     'Cookie:' + cookie + '\n\nDo you want to copy the cookie to the clipboard?'
   );
   if (ask == true) {
     copy('添加 stoken' + cookie);
   }
   ```

2. 在页面上右键检查或者 Ctrl+Shift+i

3. 选择控制台（Console），粘贴，回车，在弹出的窗口点确认（点完自动复制）

4. 然后在和机器人的私聊窗口，粘贴发送即可