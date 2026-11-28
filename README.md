# 极米 NEW Z6X（第四代 / XH30L）开启网络 ADB

> **2026-11-29 实测可用 · 截止本文发布为最新方案**
> 适配固件 `v12.15.214`（2026 年 11 月最新 OTA）· 不刷机 · 不 root · 不删应用

## 适用机型

| 项目 | 值 |
|---|---|
| 型号 | **NEW Z6X 第四代** |
| 硬件代号 | **XH30L** |
| 工厂型号 / board | N111 / ironman |
| 系统版本 | **v12.15.214**（2026-11 升级，本文实测版本） |
| Android | 8.0.0 / API 26 |
| SELinux | Permissive（固件原生状态，未修改） |
| 结果 | `adb shell` → `uid=2000(shell)` |

系统指纹：

```text
Xgimi/ironman/ironman:8.0.0/OPR5.170623.014/v12.15.214:user/dev-keys
```

> 版本对不上就别照做。旧工具都锁在 `v12.15.180`，而 214 是 2026 年 11 月推送的最新固件 —— 本文针对的就是它。

## 为什么需要这篇

- 系统里没有开发者选项，工厂菜单也没有 ADB 开关
- 现成的「Z6X ADB 助手」APK 把固件指纹写死为 `v12.15.180`，214 直接拒绝写入
- 投影仪自带输入法会把长命令改字，本地终端不可靠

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

```bash
adb connect <投影仪IP>:5555
# unauthorized →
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

## 安全边界

该固件会自动放行有效公钥，没有 RSA 确认弹窗。**只能在可信局域网使用，绝不做公网端口映射。**

---

完整踩坑过程（三种失败方案、框架重启的连带损失、预装精简清单）见博客同文 `posts/tech/xgimi-new-z6x-adb.md`。
