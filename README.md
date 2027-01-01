# 免拆机破解：初代小米 AI 音箱（S12A）1.76.54 降级与获取 root 教程

> 全程免拆机：不需要 UART 串口或拆机，只通过云端 OTA 与改版 rootfs 完成降级和 root。  
> 适用设备：小米 AI 音箱一代（MDZ-25-DA / S12A），目标固件 1.76.54。  
> 仅用于自有设备的研究与维护。降级、改版固件和刷机存在变砖风险，请提前备份并准备恢复手段。  
> 文中所有 `<...>` 均为占位符；不要把自己的账号登录态、设备编号、IP、MAC、SSH 私钥或公钥指纹写入公开文档。

## 免责声明

- 本教程由 AI 根据公开资料与实测过程整理，可能存在错误、遗漏或过时内容，不构成官方说明或任何形式的保证。
- 建议由 AI 自动实施并逐步校验，人工操作容易因命令遗漏、时序错误或固件不匹配导致失败。
- 本教程仅面向自有设备的合法研究、维护与学习，与小米官方无关；请自行确认所在地法律法规与设备授权。
- 按本教程操作存在设备损坏、数据丢失、保修失效、服务中断等风险，相关后果由操作者自行承担；操作前请完整备份并确认可恢复。
- <span style="font-size: 1.3em; font-weight: 600;">本教程唯一有价值的内容，是从最高版本 1.76.54 降级到可利用漏洞的版本 1.44.4 并取得权限；其他步骤都是多余的，网上都有公开教程。</span>

## 一、原理

- 1.76.54 自带的 `/bin/miso` 已修补验签问题，不能直接刷改版包，但仍允许刷入官方签名的 1.44.4 旧版整机包。
- 1.44.4 仍可接受对应的 ROP 改版包。
- 小米设备云的 v1 OTA 接口 `POST https://api2.mina.mi.com/remote/ota` 可以下发官方签名的 1.44.4 旧包，因此路线是：**先官方降级到 1.44.4，再立刻推 1.44.4 的 ROP 改版包**。
- v2 接口对 URL 和固件校验更严，实测会返回 `601 Invalid url`；本流程不要使用 v2。
- 22 端口不会因为刷改版包自动打开；改版 rootfs 里必须同时处理 `dropbear` 启动门禁并写入自己的 SSH 公钥。

## 二、准备清单

1. 官方 1.44.4 签名整机包。必须保留官方原始签名，下载后核对文件大小和真实 MD5。
2. 1.44.4 的 ROP 改版包：基于 1.44.4 rootfs 自行构建，已内置下一步的 SSH 修改，版本号设为 `1.44.5`（高于 1.44.4 即可）。
3. 同网段电脑，能起临时 HTTP 服务供音箱下载固件；也可使用官方 CDN 直链，但局域网服务更可控。
4. 你本人账号的有效登录态：`<USER_ID>` 与 `micoapi` 的 `<SERVICE_TOKEN>`，在本机拼成 Cookie 使用，不要公开。
5. 当前正确的 `<DEVICE_ID>`：从云端设备列表实时获取，恢复出厂会更换 deviceId。
6. 兼容 `ssh-rsa` 的 SSH 客户端，以及一把专用测试密钥。
7. 可用的恢复方案（串口、备份分区或救砖工具）。

## 三、先处理改版 rootfs 的 22 端口

在生成 1.44.4 ROP 改版包之前，对 1.44.4 rootfs 做三处修改：

### 1. 去掉 dropbear 的 release 启动门禁

打开 `etc/init.d/dropbear`，`start_service()` 中有类似逻辑：

```sh
ssh_en=$(cat /tmp/ssh_en 2>/dev/null)
channel=$(uci -q get /usr/share/mico/version.version.CHANNEL)
if [ "$ssh_en" != "1" -a "$channel" = "release" ]; then
    return 0
fi
```

删除这段门禁，或改成始终允许启动。否则 release 渠道设备重启后不会启动 dropbear，22 端口不会开放。

### 2. 写入自己的 SSH 公钥

把自己的公钥写入：

```text
etc/dropbear/authorized_keys
```

权限设为 `600`，属主 `root`。不要使用镜像作者的公钥或私钥。

### 3. 检查 dropbear 配置

`etc/config/dropbear` 中至少确认：

```text
option Port '22'
option enable '1'
option RootLogin '1'
option PasswordAuth '0'
```

然后重新打包 rootfs，套用 1.44.4 的 ROP 改版方案，生成 `<ROP_1445_IMAGE>`，并计算其 MD5。

> 官方 1.44.4 还有触控手势入口：同时按住静音区 + CH 约 14 秒会调用 `/usr/bin/ssh_enable`，临时启动 dropbear 并开放 22 端口。但官方镜像里的 `authorized_keys` 不是你的，空密码也会被 Dropbear 拒绝；它只能开端口，不能直接登录，重启后 `/tmp/ssh_en` 也会丢失。正常降级路线不需要按组合键。

## 四、升级流程

### 1. 确认设备信息与云端登录态

使用自己的登录态查询云端设备列表，记录：

- `<DEVICE_ID>`：目标音箱当前的 deviceId；恢复出厂后必须重新获取，用旧值会返回 `code:1 "invalid admin"`。
- `<CURRENT_VERSION>`：应为 `1.76.54`。
- 设备状态：在线。
- `<USER_ID>`、`<SERVICE_TOKEN>`：仅在本机保存，拼成 `userId=<USER_ID>; serviceToken=<SERVICE_TOKEN>`。
- `<MICO_APP_UA>`：与当前小米音箱 App 匹配的客户端 User-Agent。

### 2. 准备固件、校验值和下载服务

1. 计算官方 1.44.4 包的真实 MD5，记为 `<OFFICIAL_1444_MD5>`；必须与推送参数完全一致。
2. 确认 `<ROP_1445_IMAGE>` 已按第三部分修改并打包，计算 MD5，记为 `<ROP_1445_MD5>`。
3. 在 PC 上启动临时局域网 HTTP 服务，例如：

```sh
python -m http.server <PORT> --bind 0.0.0.0 --directory <FIRMWARE_DIR>
```

4. 确认音箱所在网段可以访问：

```text
http://<PC_LAN_IP>:<PORT>/<OFFICIAL_1444_FILE>
http://<PC_LAN_IP>:<PORT>/<ROP_1445_IMAGE>
```

分别验证返回 200、文件字节数和 MD5 一致。也可以把官方包换成官方 CDN 地址 `<OFFICIAL_1444_URL>`，但局域网 HTTP 更容易确认设备是否真的拉取成功。

### 3. 先推官方 1.44.4

调用 v1 OTA 接口，使用你自己的登录态，表单参数：

```text
POST https://api2.mina.mi.com/remote/ota
Content-Type: application/x-www-form-urlencoded
Cookie: userId=<USER_ID>; serviceToken=<SERVICE_TOKEN>
User-Agent: <MICO_APP_UA>
```

```text
deviceId=<DEVICE_ID>
hardware=S12A
version=1.44.4
url=<OFFICIAL_1444_URL>
checksum=<OFFICIAL_1444_MD5>
extra=
requestId=<REQUEST_ID>
```

说明：

- 返回 `200 {"code":0,"message":"Success"}` 只代表云端受理，不代表设备已经刷完。必须观察 HTTP 日志确认音箱拉取固件，并等待设备重启。
- 刷写期间设备可能离线并亮橙灯。重启上线后查询云端设备列表，确认 `romVersion = 1.44.4` 且在线。
- 有时刷完后设备会长时间停在橙灯，云端版本却已经变成 1.44.4；此时断电重插并重新配网即可恢复上线。
- 实测中曾出现降级后又被云端推回 1.76.54 的情况。确认版本为 1.44.4 后不要等待，立即执行下一步。

### 4. 立即推 ROP 改版包

降级窗口很短，**不要等**。马上再次调用同一个 v1 接口：

```text
deviceId=<DEVICE_ID>
hardware=S12A
version=1.44.5
url=<ROP_1445_URL>
checksum=<ROP_1445_MD5>
extra=
requestId=<REQUEST_ID>
```

只推一次，不要并发或重复推送。观察 HTTP 日志，确认音箱拉取 `<ROP_1445_IMAGE>` 并重启。期间不要重启设备，也不要点 App 升级。

### 5. 验证 root 与重启持久化

1. 检查音箱 22 端口已开放。
2. 用你的测试私钥登录。
3. 执行 `id`，确认返回 `uid=0(root)`。
4. 再重启一次，确认重启后 22 端口仍开放且能继续登录，证明 dropbear 门禁已真正解除。
5. 设备版本号可能仍显示 1.44.4，但 rootfs 已是你的改版 rootfs。

SSH 客户端如果报主机键或签名算法不匹配，需显式启用 `ssh-rsa` 兼容选项。

### 6. 收尾

- 停止临时 HTTP 服务，清理共享目录和下载日志。
- 清理本机上的登录态、调试日志和截图，避免 Cookie、token、设备编号外泄。
- 验证通过后恢复音箱的外网管控，只保留局域网控制与 SSH。

## 五、常见坑

| 坑 | 说明 |
| --- | --- |
| 在 1.76.54 直接推改版包 | `miso` 会验签失败；必须先推官方签名的 1.44.4 整机包 |
| 用 v2 接口 | v2 对 URL/固件校验更严，实测返回 `601 Invalid url`；本流程只用 v1 |
| 只看 `needUpgrade:false` | 它只表示官方检查接口认为无需升级，不代表 v1 不能手动下发旧版官方包 |
| 把 `code:0` 当成刷完 | 云端受理不等于设备刷写成功；要看 HTTP 拉取日志和重启后的 `romVersion` |
| 用错 deviceId | 恢复出厂会更换 deviceId，继续用旧 ID 会返回 `invalid admin` |
| checksum 不是真实 MD5 | 设备侧下载或校验会失败；推送前必须本地核对 |
| 降级后久等 | 设备可能自动升回 1.52.4 再升到 1.76.54；确认 1.44.4 后立即推 ROP，期间不要重启，也不要点 App 升级 |
| 刷完一直橙色灯 | 先在云端确认 `romVersion` 已是 1.44.4；确认后可断电重插并重新配网 |
| 并发或重复推送 | `flash.sh` 有重入锁，多个请求会共用临时文件并互相破坏；一次只推一个 |
| 只改 `authorized_keys` | 不去掉 dropbear 门禁，重启后 22 端口仍不会开放 |
| 只做触控手势 | 只能临时开端口；没有匹配私钥仍登录不了，且重启失效 |
| SSH 客户端不兼容 | 新版客户端默认可能禁用 `ssh-rsa`，需显式开启兼容选项 |
| 把登录态写进日志/截图 | Cookie、token、userId、deviceId、IP、MAC、密钥都不要公开 |
| 临时 HTTP 服务不关 | 用完关闭；下载地址和文件不要长期暴露 |
| 没有恢复准备 | 刷机失败可能无法启动，先备份并准备串口或恢复手段 |

## 六、发布前脱敏检查

- [ ] 无 Cookie、token、userId、deviceId、SN
- [ ] 无 IP、MAC、局域网地址、端口映射
- [ ] 无 SSH 私钥、公钥指纹、`authorized_keys` 内容
- [ ] 无本机目录、个人文件名、截图中的账号信息
- [ ] 所有镜像地址、MD5、校验值、请求 ID 均改为占位符
- [ ] 不包含任何真实账号登录态、设备 ID 或临时 HTTP 地址

## 七、官方固件存档

官方 1.44.4 签名整机包已作为 Release 附件存档，避免官方通道关闭后无法获取：

- [v1.44.4 官方 1.44.4 签名固件存档](https://github.com/xuwugui2013/xiaomi-ai-speaker-s12a-root/releases/tag/v1.44.4)

下载后请核对文件大小与校验值，再用于本教程的降级流程。
