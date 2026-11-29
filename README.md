> 亲爱的读者, 不要浪费你宝贵的摸鱼的时间, 让你的 Agent 来读这篇文章然后引导你操作.

# 极米投影仪开启网络 ADB：NEW Z6X 与 Z6X 第五代高亮版

![最短路径：安装 SimpleSSHD → 两段式登录 → setprop → adb connect](assets/flow.svg)

> **2026-11-29 实测可用 · 覆盖两台机型**
> NEW Z6X（`v12.15.214` / Android 8）· Z6X 第五代高亮版（`v1.0.12` / Android 13）
> 不刷机 · 不 root · 不删应用

> **完整排查过程与踩坑细节见博客：** <https://szhshp.org/post/xgimi-z6x-projector-adb>

## 为什么值得开 ADB

- **拿回控制权**：不用等厂商给开关，直接拿到 shell 级操作能力
- **去掉不需要的东西**：关闭 OTA、广告服务，批量禁用预装 app
- **锁住当前版本**：防止自动升级把可用配置顶掉
- **扩展用途**：装第三方应用、换桌面、自动化脚本、抓日志排障
- **全程可逆**：不刷机、不 root，禁用的应用随时 `pm enable` 恢复

## 适用机型

| 项目 | NEW Z6X 第四代 | Z6X 第五代高亮版 |
|---|---|---|
| 机型代号 | **XH30L**（m7221 / N111 / ironman） | **WK03C**（build 代号 goat_elegant / Product_falcon，`ro.hardware` = mt9660） |
| 固件 | **v12.15.214**（2026-11 OTA） | **v1.0.12**（`TP1A.220624.021.A1`） |
| Android | 8.0.0 / API 26 | 13 / API 33 |
| 系统指纹 | `Xgimi/ironman/ironman:8.0.0/OPR5.170623.014/v12.15.214:user/dev-keys` | `XGIMI/Product_falcon/goat_elegant:13/TP1A.220624.021.A1/v1.0.12:user/dev-keys` |
| SELinux | Permissive（固件原生，未修改） | Permissive |
| `ro.adb.secure` | **1**（需重启一次框架授权） | **0**（无授权环节） |
| `service.adb.tcp.port` | 未设（后续设为 5555） | 原生 5555 |
| 结果 | `adb shell` → `uid=2000(shell)` | 同 |

> **版本对不上就别照做。** 两台系统差了一整个大版本（Android 8 vs 13），芯片从 m7221 换到 mt9660，预装包也不一样。先 `getprop ro.build.fingerprint` 对号入座。

## 两台差在哪

| 环节 | NEW Z6X | Z6X 第五代高亮版 |
|---|---|---|
| `setprop` 初始值 | `persist.sys.usb.config` = `none` | 同项 = `mtp` |
| 拉起 adbd | `setprop ctl.start adbd` → `running` | 同 |
| `adb connect` 首连 | `unauthorized`，要重启框架 | **`device`，一步到位** |
| 框架重启 | 必须，且会带走 SSH 和 adbd | 不需要 |
| 重启后自恢复 | 约 28 秒 | **约 12 秒** |

![两条路径：按 ro.adb.secure 分叉](assets/two-paths.svg)

## 最短路径

### 通用步骤

**① 装 SimpleSSHD**（F-Droid `org.galexander.sshd`），打开后监听 `2222`

**② 两段式登录**：先挂起 SSH 连接，屏幕会打印一次性密码（每次连接生成），抄下来喂进去

![两段式登录时序：先连、后抄、再喂](assets/two-stage-login.svg)

**③ 执行三条**

```sh
setprop persist.sys.usb.config adb
setprop sys.usb.config adb
setprop ctl.start adbd
getprop init.svc.adbd        # running
```

**④ 电脑连接**

```bash
adb connect <投影仪IP>:5555
```

### NEW Z6X（`ro.adb.secure=1`）：还要重启一次框架

首连是 `unauthorized`，回投影仪的 SSH 会话里执行：

```sh
setprop ctl.restart zygote
```

框架重启会把 SSH 和 adbd 一起带走。重开 SimpleSSHD → 重新登录 → 再跑一遍：

```sh
setprop persist.sys.usb.config adb
setprop sys.usb.config adb
setprop ctl.start adbd
```

然后轮询，实测约 **99 秒** 变 `device`：

```bash
adb devices -l
adb -s <投影仪IP>:5555 shell id   # uid=2000(shell)
```

### Z6X 第五代高亮版（`ro.adb.secure=0`）：到此为止

`setprop ctl.start adbd` 之后直接连就是 `device`，**不需要 `ctl.restart zygote`**，也没有"重启把 SSH 和 adbd 一起带走"的麻烦：

```bash
adb devices -l
adb -s <投影仪IP>:5555 shell id   # uid=2000(shell)
```

## 必读坑

1. **一次性密码是"连接时生成"**，先连后抄，一个会话只能用一次
2. **`init.svc.adbd=running` 不代表电脑能用**，唯一判据是 `adb devices` 显示 `device`
3. **`ro.adb.secure=1` 才需要重启框架**；`=0` 的机型别加戏，直接连
4. **`ctl.restart zygote` 会杀掉前台 app 和 adbd**，重启后必须重新拉起两边
5. **app 身份能 `setprop` 是因为 SELinux 是 Permissive**，两台都是；但 `getenforce` 读到才算数，别的机型别照抄
6. **别在投影仪屏幕上敲长命令**，远程 SSH 比本地终端可靠

## 重启后还有效吗

![重启后为什么还能连：持久属性 vs 运行时](assets/reboot-persistence.svg)

有效。`persist.*` 属性与 `adb_keys` 都跨重启保留。NEW Z6X 实测约 28 秒、Z6X 第五代高亮版约 12 秒自动恢复 `device`，都无需重新授权。

常用回滚（按各机初始值还原）：

```bash
# NEW Z6X：初始 USB 配置是 none
adb -s <投影仪IP>:5555 shell setprop service.adb.tcp.port -1
adb -s <投影仪IP>:5555 shell setprop persist.sys.usb.config none
adb -s <投影仪IP>:5555 shell setprop sys.usb.config none

# Z6X 第五代高亮版：初始 USB 配置是 mtp
adb -s <投影仪IP>:5555 shell setprop service.adb.tcp.port -1
adb -s <投影仪IP>:5555 shell setprop persist.sys.usb.config mtp
adb -s <投影仪IP>:5555 shell setprop sys.usb.config mtp
```

## 开完 ADB 可以做什么

✅ = 已在对应机型的本机实测且未发现问题；⬜ = 命令通用，但未在该机型验证。

| 能力 | NEW Z6X | Z6X 第五代高亮版 | 备注 |
|---|---|---|---|
| 获取 shell（`uid=2000(shell)`） | ✅ | ✅ | 全部操作的前提 |
| 关闭系统 OTA | ✅ | ✅ | `com.xgimi.upgrade` |
| 禁用广告服务 | ✅ | ✅ | `com.xgimi.adservice` |
| 批量精简预装 app | ✅（11 个） | ✅（7 个） | 清单见下 |
| 卸载第三方辅助 app | ✅ | ⬜ | SSHelper / App Manager / Termux |
| 重启后 ADB 自恢复 | ✅（~28s） | ✅（~12s） | 无需重新授权 |
| 安装 / 卸载 APK | ⬜ | ⬜ | `adb install` / `adb uninstall` |
| 截图 / 录屏 | ⬜ | ⬜ | `screencap` / `screenrecord` |
| 命令模拟遥控器 | ⬜ | ⬜ | `input keyevent` / `input text` |
| 文件传输 | ⬜ | ⬜ | `adb push` / `adb pull` |
| 抓日志排障 | ⬜ | ⬜ | `logcat -d` / `dumpsys` |
| 替换桌面 / 调整 DPI | ⬜ | ⬜ | 风险中等，需逐个验证 |

### 已禁用预装

**NEW Z6X（11 个）**

```text
com.xgimi.upgrade        OTA 系统升级
com.xgimi.adservice      广告服务
com.xgimi.datareporter   数据上报
com.baidu.oases          百度广告/统计 SDK
com.jd.smart.tv.sdk      京东智能 TV SDK
com.quark.yun.tv         夸克
com.gitvjimi.video       银河奇异果
com.xgimi.doubanfm       豆瓣 FM
com.xgimi.karaokesdk     K 歌 SDK
tv.fun.orangemovie_jimi  橙子视频
com.newtv.cboxtv         未来电视
```

**Z6X 第五代高亮版（7 个）** —— 新固件没有百度/京东/夸克这些三方 SDK，主要是极米自家服务

```text
com.xgimi.adservice      广告服务
com.xgimi.datareporter   数据上报
com.xgimi.bugreportsender bug 上报
com.xgimi.karaokesdk     卡拉 OK SDK
com.xgimi.payview        支付 SDK
com.xgimi.doubanfm       豆瓣 FM
com.xgimi.upgrade        OTA 系统升级
```

回滚统一：`adb shell pm enable <package>`

**没有动的**：桌面（`com.xgimi.home`）、`systemui`、投屏、自动梯形、对焦、音效、关机、常驻服务、输入法、设置，以及 NEW Z6X 上的腾讯会议、芒果 license、搜狗输入法、B 站、腾讯视频。判断标准：**不确定是不是系统依赖的，一律不动**；禁完划一遍首页再重启确认。

## 安全边界

- **两台都只能在可信局域网使用，绝不做公网端口映射。**
- NEW Z6X 会自动放行有效公钥，没有 RSA 确认弹窗。
- Z6X 第五代高亮版更彻底：`ro.adb.secure=0`，局域网内任何能连上 `5555` 的主机都能直接拿到 shell，连公钥都不校验。
- SimpleSSHD 平时不用开着，保留它是留一条"ADB 失效时重新拉 adbd"的备用通道。

---

完整排查过程见博客：<https://szhshp.org/post/xgimi-z6x-projector-adb>

那边记录了本文省略的细节：每种失败方案背后的判断依据、`ctl.restart zygote` 的连带损失、两台各自的预装精简清单、验证阶段的原始输出，以及一份可复用的 checklist。
