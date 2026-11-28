> 亲爱的读者, 不要浪费你宝贵的摸鱼的时间, 让你的 Agent 来读这篇文章然后引导你操作. 

# 极米 NEW Z6X（第四代 / XH30L）开启网络 ADB

> **2026-11-29 实测可用 · 截止本文发布为最新方案**
> 适配固件 `v12.15.214`（2026 年 11 月最新 OTA）· 不刷机 · 不 root · 不删应用

> **完整排查过程与踩坑细节见博客：** <https://szhshp.org/post/xgimi-new-z6x-adb>


## 为什么值得开 ADB

- **拿回控制权**：不用等厂商给开关，直接拿到 shell 级操作能力
- **去掉不需要的东西**：关闭 OTA、广告服务，批量禁用预装 app
- **锁住当前版本**：防止自动升级把可用配置顶掉
- **扩展用途**：装第三方应用、换桌面、自动化脚本、抓日志排障
- **全程可逆**：不刷机、不 root，禁用的应用随时 `pm enable` 恢复

## 适用机型

| 项目 | 值 |
|---|---|
| 型号 | **NEW Z6X 第四代** |
| 硬件代号 | **XH30L** |
| 工厂型号 / board | N111 / ironman |
| 系统版本 | **v12.15.214**（2026-11 升级，本文实测版本） |
| Android | 8.0.0 / API 26 |
| SELinux | Permissive（固件原生状态，未修改） |
| `ro.adb.secure` | 1（因此需要重启一次框架完成密钥授权） |
| 结果 | `adb shell` → `uid=2000(shell)` |

系统指纹：

```text
Xgimi/ironman/ironman:8.0.0/OPR5.170623.014/v12.15.214:user/dev-keys
```

> 版本对不上就别照做。旧工具都锁在 `v12.15.180`，而 214 是 2026 年 11 月推送的最新固件 —— 本文针对的就是它。

## 为什么需要这篇

- 系统里没有开发者选项，工厂菜单也没有 ADB 开关
- 现成的「Z6X ADB 助手」APK 把固件指纹写死为 `v12.15.180`，214 直接拒绝写入
- 本地终端受权限与环境限制，不适合执行长命令

## 走过的弯路（都没成）

**① 现成的「Z6X ADB 助手」APK**

思路正确（改 `persist.sys.usb.config` + 拉起 adbd），但源码把指纹写死成 v12.15.180：

```java
private static final String VERIFIED_FINGERPRINT =
  "Xgimi/ironman/ironman:8.0.0/OPR5.170623.014/v12.15.180:user/dev-keys";
```

214 上写操作一律拒绝：`仅允许本次已核实的 ironman / v12.15.180 / 完整 fingerprint 固件`。

**② App Manager 终端执行脚本**

```text
sh: /sdcard/b.sh: Permission denied
```

应用 UID `10026` 不在 `1015(sdcard_rw)` 组，`/sdcard` 整体不可读；脚本属主是 root，改权限也改不动。GMUI 4.x 又把存储权限入口藏得很深，翻不到。

**③ 用 `am start` 打开设置页授权限**

```text
SecurityException: Permission Denial: starting Intent ... not exported from uid 10026
Permission Denial: startActivity asks to run as user -2 ... INTERACT_ACROSS_USERS_FULL
```

应用身份既越不过 Settings 的导出检查，也改不了 `am` 默认的 `user -2`。

**④ SSHelper 做 SSH 通道**

剪贴板服务 `8081` 起来了，日志 `8080` 被别的应用占着，但 **SSH 的 `2222` 始终是关的**——服务端在跑，dropbear 没起来。点「启用文件写入授权」还会直接退出。

> 结论：这些路都依赖"应用自身能读文件 / 能开系统页面 / 能起守护进程"的假设，而这台机器三条全否。最后可行的只有 **把命令送到设备上执行**（远程 SSH），再让它去改属性。

## 最短路径

**① 装 SimpleSSHD**（F-Droid `org.galexander.sshd`），打开后监听 `2222`

**② 两段式登录**：先挂起 SSH 连接，屏幕会打印一次性密码（每次连接生成），抄下来喂进去

**③ 执行三条**

```sh
setprop persist.sys.usb.config adb
setprop sys.usb.config adb
setprop ctl.start adbd
getprop init.svc.adbd        # running
```

**④ 电脑连接；若 unauthorized，回 SSH 重启一次框架**

电脑上：

```bash
adb connect <投影仪IP>:5555
```

若显示 `unauthorized`，回到投影仪的 SSH 会话里执行（不是在电脑上）：

```sh
setprop ctl.restart zygote
```

**⑤ 框架重启会带走 SSH 和 adbd，重新拉起**

重开 SimpleSSHD → 重新登录 → 再执行：

```sh
setprop persist.sys.usb.config adb
setprop sys.usb.config adb
setprop ctl.start adbd
```

然后轮询 `adb connect`，本次实测约 **28 秒** 后变 `device`：

```bash
adb devices -l
adb -s <投影仪IP>:5555 shell id   # uid=2000(shell)
```

## 四个必读坑

1. **一次性密码是"连接时生成"**，先连后抄，一个会话只能用一次
2. **`init.svc.adbd=running` 不代表电脑能用**，唯一判据是 `adb devices` 显示 `device`
3. **`ctl.restart zygote` 会杀掉前台 app 和 adbd**，重启后必须重新拉起两边
4. **app 身份能 `setprop` 是因为 SELinux 是 Permissive**，别的机型别照抄

## 重启后还有效吗

有效。`persist.*` 属性与 `adb_keys` 都跨重启保留。实测重启后约 28 秒自动恢复 `device`，无需重新授权。

常用回滚：

```bash
adb -s <投影仪IP>:5555 shell setprop service.adb.tcp.port -1
adb -s <投影仪IP>:5555 shell setprop persist.sys.usb.config none
adb -s <投影仪IP>:5555 shell setprop sys.usb.config none
```

## 开完 ADB 可以做什么

✅ = 本文已在本机实测且未发现问题；⬜ = 命令通用，但未在本机验证。

| 能力 | 状态 | 备注 |
|---|---|---|
| 获取 shell（`uid=2000(shell)`） | ✅ | 本文全部操作的前提 |
| 关闭系统 OTA | ✅ | `com.xgimi.upgrade`，并 `pm clear` 清掉已下载的更新 |
| 禁用广告服务 | ✅ | `com.xgimi.adservice` |
| 批量精简预装 app | ✅ | 已禁 11 个：百度 OASES、京东 SDK、数据上报、夸克、银河奇异果、豆瓣 FM、K歌 SDK、橙子视频、未来电视等 |
| 卸载第三方辅助 app | ✅ | SSHelper / App Manager / Termux（SimpleSSHD 保留） |
| 重启后 ADB 自恢复 | ✅ | 实测约 28 秒自动回到 `device`，无需重新授权 |
| 安装 / 卸载 APK | ⬜ | `adb install` / `adb uninstall`，风险低 |
| 截图 / 录屏 | ⬜ | `screencap` / `screenrecord` |
| 命令模拟遥控器 | ⬜ | `input keyevent` / `input text` |
| 文件传输 | ⬜ | `adb push` / `adb pull` |
| 抓日志排障 | ⬜ | `logcat -d` / `dumpsys` |
| 替换桌面 / 调整 DPI | ⬜ | 风险中等，需逐个验证与语音键、默认桌面的兼容性 |

## 安全边界

该固件会自动放行有效公钥，没有 RSA 确认弹窗。**只能在可信局域网使用，绝不做公网端口映射。**

---

完整排查过程见博客：<https://szhshp.org/post/xgimi-new-z6x-adb>

那边记录了本文省略的细节：每种失败方案背后的判断依据、`ctl.restart zygote` 的连带损失、逐个验证的预装精简清单、验证阶段的原始输出，以及一份可复用的 10 步 checklist。
