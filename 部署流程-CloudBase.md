# gxzx 网站更新 · 部署流程（给 Codex 自己更新用）

## 关键信息

- 本地页面：`C:\Users\yyqju\Documents\Codex\2026-12-15\10s\outputs\gxzx-site\index.html`
  - （`outputs\广信中学·校园漫游.html` 是同一个文件的副本；改完记得把它复制成 `gxzx-site\index.html`）
- 打包用的 zip：`C:\Users\yyqju\Documents\deepseek-harness\default-workspace\gxzx-site.zip`
- CloudBase 环境 ID：`gxzx-d6ganqm4jbee29b17`
- 静态托管服务名：`gxzx-campus`
- 线上地址：https://gxzx-d6ganqm4jbee29b17-1487738350.tcloudbaseapp.com/
- 控制台「更新服务」页：
  `https://tcb.cloud.tencent.com/dev?envId=gxzx-d6ganqm4jbee29b17#/static-hosting/service/update?serverName=gxzx-campus`
- Edge 专用调试 profile（里面登录过 CloudBase）：`C:\Users\yyqju\Documents\deepseek-harness\default-workspace\edge-debug-profile`
- 工作区里已有的 CDP 小工具：`cdp.mjs` / `cdp-file.mjs` / `cdp-setfile.mjs` / `cdp-clicktext.mjs`（都在 `C:\Users\yyqju\Documents\deepseek-harness\default-workspace`）
  - `node cdp.mjs "<JS>" "<url子串>"`：在 9222 端口对应页面里 eval
  - `node cdp-file.mjs expr.js "<url子串>"`：同上，JS 从文件读
  - `node cdp-setfile.mjs "<文件路径>" "<url子串>"`：给页面上的 file input 塞文件

## 步骤

### 1. 打包（先确认 index.html 已是最新）

```powershell
$out = "C:\Users\yyqju\Documents\Codex\2026-12-15\10s\outputs"
Compress-Archive -Path "$out\gxzx-site\index.html" -DestinationPath "C:\Users\yyqju\Documents\deepseek-harness\default-workspace\gxzx-site.zip" -Force
```

（zip 里 `index.html` 必须在根目录；不要整个文件夹套一层）

### 2. 开 Edge 调试窗口（端口 9222）并打开 CloudBase 更新页

```powershell
$edge = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
$ud   = "C:\Users\yyqju\Documents\deepseek-harness\default-workspace\edge-debug-profile"
Start-Process $edge -ArgumentList "--user-data-dir=$ud","--remote-debugging-port=9222","--no-first-run"
Start-Sleep 5

cd "C:\Users\yyqju\Documents\deepseek-harness\default-workspace"
node cdp.mjs "location.href='https://tcb.cloud.tencent.com/dev?envId=gxzx-d6ganqm4jbee29b17#/static-hosting/service/update?serverName=gxzx-campus'; 'nav'" "tcb.cloud.tencent.com"
Start-Sleep 5
```

> 如果 Start-Process 带的网址被转义乱了（页面 URL 变成一串 %2F 编码），别管，用上面那句 `node cdp.mjs "location.href=..."` 导航过去就行。

### 3. 上传 + 部署

```powershell
# 选「压缩包」
node cdp-file.mjs _expr.js "tcb.cloud.tencent.com"   # _expr.js 内容: (()=>{const b=[...document.querySelectorAll('button')].find(e=>e.offsetParent!==null && e.textContent.trim()==='压缩包'); if(!b) return 'no zip btn'; b.click(); return 'clicked 压缩包';})()
# 给 file input 塞 zip
node cdp-setfile.mjs "C:\Users\yyqju\Documents\deepseek-harness\default-workspace\gxzx-site.zip" "tcb.cloud.tencent.com"
# 点 部署（页面上可能有多个「部署」按钮，取最后一个）
#   (()=>{const b=[...document.querySelectorAll('button')].filter(e=>e.offsetParent!==null && e.innerText.trim()==='部署'); b[b.length-1].click();})()
# 弹窗里点 确认部署
#   (()=>{const b=[...document.querySelectorAll('button')].find(e=>e.offsetParent!==null && e.innerText.trim()==='确认部署'); b.click();})()
```

- 部署后页面会自动跳到 `#/static-hosting/service/deploy/detail?...versionName=gxzx-campus-00N`（N 每次 +1）
- 等页面里的 **「状态 成功」**（一般 5~10 秒）
- ⚠️ 偶尔会弹 `tcb/DescribeCloudAppCosInfo 请求失败 [NETWORK_ERROR] 网络异常` —— 再点一次「部署」→「确认部署」就好

### 4. 线上校验

```powershell
& curl.exe -s --ssl-no-revoke -o "$env:TEMP\gxzx_online.html" -w "HTTP %{http_code} size %{size_download}`n" --max-time 30 "https://gxzx-d6ganqm4jbee29b17-1487738350.tcloudbaseapp.com/?v=$([DateTime]::Now.Ticks)"
(Get-FileHash "$env:TEMP\gxzx_online.html" -Algorithm MD5).Hash
(Get-FileHash "C:\Users\yyqju\Documents\Codex\2026-12-15\10s\outputs\gxzx-site\index.html" -Algorithm MD5).Hash
```

两个 md5 相同 → 部署成功。

### 5. 收尾：关掉这个调试 Edge

```powershell
Get-CimInstance Win32_Process -Filter "Name='msedge.exe'" | Where-Object { $_.CommandLine -like '*edge-debug-profile*' } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
```

## 注意 / 坑

- **CloudBase 登录会过期**（大约几小时）。如果页面变成腾讯云登录页（扫码 / 微信登录），就没办法自动：要用户微信扫码登录（截图二维码给用户扫）。登录成功后它会跳回 `#/static-hosting/service/update` 页面，接着就能部署。
- 已经登录时，`tcb.cloud.tencent.com` 的 `update` 页直接就是「更新服务」表单。
- 每一版的版本名自增：gxzx-campus-006 → 007 → 008 …
- 上线后浏览器要 Ctrl+F5 才能看到新页面（CDN 缓存）。
- 这个站点是纯静态 HTML（单文件），没有后端；CloudBase 环境本身有 云函数 / 云数据库 / HTTP 网关，若以后要做留言板之类的后端，可以走 云函数。


## ⚠️ 部署路径坑（19:12 实测）
- 点「部署」弹出的「部署配置确认」里，**「部署路径」必须是 /**。
- 19:10 那次它显示 /gxzx-campus（不知道哪里带的）→ 部署成功但内容传到了 /gxzx-campus/ 子目录，首页没变（线上 md5 还是旧的）。
- 处理：回到更新页重新传 → 点部署 → 把表单里那个 value 为 /gxzx-campus 的 input 改回 / → 确认部署 → 看 log 出现 ile path: tcb hosting list / 才算对。
