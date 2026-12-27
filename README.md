# 邵恒学字更新仓库（GitHub Pages）

这个仓库就是 APP 的更新服务器：`version.json` 管版本，`data.json` 管字库，`shaoheng-xuezi.apk` 是安装包。

## 你要做的（一次，约 5 分钟）

1. 打开 github.com 登录（没账号先 Sign up 注册，免费）。
2. 右上角「+」→ New repository，仓库名填 `shaoheng-xuezi-update`，选 Public，点 Create repository。
3. 进仓库点「uploading an existing file」（或 Add file → Upload files），把本文件夹里 5 个文件全部拖进去：`version.json`、`data.json`、`shaoheng-xuezi.apk`、`index.html`、`README.md`，点 Commit changes。
4. 仓库顶部 Settings → 左侧 Pages → Source 选「Deploy from a branch」，Branch 选 `main`、文件夹 `/ (root)`，点 Save。
5. 等 1–2 分钟，Pages 页会出现地址：`https://你的用户名.github.io/shaoheng-xuezi-update/`
6. 把这个地址发回给三宝。三宝把地址改进 APP 重打包，你装新包后，在线更新和 6 小时轮询推送就生效了。

## 以后发新版

1. 三宝给你新 APK，替换仓库里的 `shaoheng-xuezi.apk`（Add file → Upload files，同名覆盖）。
2. 打开 `version.json` 点铅笔编辑：`versionCode` 改大（1→2→3…），`versionName` 改新版本号，`notes` 写更新说明，Commit。
3. APP 启动或 6 小时内轮询到新版，会弹窗/通知提醒下载安装。

## 只更新字库

编辑 `data.json` 加字即可，格式：`[["组名",[["字","拼音","组词","图"],…]],…]`，APP 下次启动自动拉新字库，不用发新版。

## 注意

- `version.json` 里的「你的GitHub用户名」三宝改 APP 时会处理，你不用改。
- 仓库必须 Public，Private 的 Pages 免费版打不开，APP 拉不到。
- APK 是 debug 签名，自己装没问题；覆盖安装要同签名，三宝后续包都用同一把钥匙。
