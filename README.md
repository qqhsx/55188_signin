📌 使用方法（Usage）

这个项目用于自动在 55188论坛 签到。

✅ 第一步：Fork 本仓库

打开本项目页面

点击右上角 Fork 按钮（复制到你自己的 GitHub 账号下）

✅ 第二步：设置 Cookie

登录 https://www.55188.com

按 F12 打开开发者工具 → 切换到 网络（Network）

刷新页面（F5），点第一个请求 → Headers → 找到 Cookie: 字段

复制整串 Cookie 值（“Cookie:”后的字符）

示例：
```
55188_passport=xxx; cdb2_auth=yyy; passport2bbs=zzz; ...
```
回到你的 GitHub 仓库页面

在仓库 **Settings → Secrets and variables → Actions → New repository secret** 添加：

### 按下面格式填写（支持多账号）

| Secret | 说明 |
| --- | --- |
| `MY_COOKIE` | 粘贴复制的 Cookie1如：55188_passport=sdiq%2B0C5xU%2BzldSgOgEbKkJB.....，**支持多账号一个 Cookie 一行** |
| `WX_AGENTID` | 填你的企业微信应用ID （企业微信消息推送**选填**）|
| `WX_CORPID` | 填你的企业微信ID （企业微信消息推送**选填**）|
| `WX_CORPSECRET` | 填你的企业微信应用密钥 （企业微信消息推送**选填**）|


✅ 第三步：测试运行

点击上方 Actions

首次 Fork 在 Actions 页面点击 Enable workflows 以启用自动任务。

选择 Auto Sign-in for BBS

点击右侧 Run workflow → 等待运行完成

### 温馨提示：如果提示“登录失效”，请重新从浏览器复制 Cookie 并更新 GitHub Secrets
