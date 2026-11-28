# 极米 NEW Z6X 开启网络 ADB 实战：从没有开发者选项到 adb shell

> 一台没有开发者选项、固件指纹被工具写死、输入法还会吃字的投影仪，最后靠一个 SSH 服务和三行 setprop 拿到了 uid=2000(shell)。这篇记录完整链路、三种失败方案、两个隐藏坑，以及一条可复用的 checklist。


> 亲爱的读者, 不要浪费你宝贵的摸鱼的时间, 让你的 Agent 来读这篇文章然后引导你操作. 

## 背景

手头这台极米 NEW Z6X 想装点第三方应用、顺便把烦人的强制 OTA 关掉，但系统里既没有开发者选项，也没有网络调试开关。常规教程到这一步就结束了，剩下的都是"照着刷机"。

刷机不是不能做，只是没必要——目标只是要一个 shell，而不是换系统。这篇记录的是不刷机、不 root 拿到网络 ADB 的完整过程。

## 设备画像

| 项目 | 值 |
|---|---|
| 商品型号 | 极米 NEW Z6X |
| 硬件代号 | m7221（工厂型号 N111） |
| Android | 8.0.0 / API 26 |
| 固件 | v12.15.214 |
| 系统指纹 | `Xgimi/ironman/ironman:8.0.0/OPR5.170623.014/v12.15.214:user/dev-keys` |
| SELinux | Permissive（出厂状态，未修改） |
| `ro.adb.secure` | 1 |
| 网络 | 同一局域网，投影仪 `192.168.1.50`（示例 IP，非真实地址） |

其中两行是关键前提：**SELinux 是 Permissive**，普通应用身份的 `setprop` 才会被系统接受；**`ro.adb.secure=1`**，决定了后面必须重启一次 Android 框架来完成密钥授权。

## 为什么"标准做法"全线失效

### 没有开发者选项

在"关于"里连点版本号 7 次这条路，在这台机器上是死的。工厂菜单只有两页，也没有可用的 ADB 开关；"远程调试"入口实际是依赖厂商服务器的 SSH 诊断通道，不是本地 ADB。

### 现成工具把固件指纹写死了

社区里有一个思路正确的工具：在投影仪上装个 APK，把 `persist.sys.usb.config` 改成 `adb`、重启、再拉起 `adbd`。问题是它只验证过一个固件版本，源码里硬编码：

```java
private static final String VERIFIED_FINGERPRINT =
  "Xgimi/ironman/ironman:8.0.0/OPR5.170623.014/v12.15.180:user/dev-keys";
```

`requireDevice()` 同时校验 board、incremental 和完整 fingerprint，所以 `v12.15.214` 直接被拒：

```text
仅允许本次已核实的 ironman / v12.15.180 / 完整 fingerprint 固件
```

这个设计本身没毛病——写系统属性的行为没有在 214 上验证过，拒绝比冒险好。后来找到了另一份针对 214 的教程和脚本，校验逻辑一致，只是版本号对上了。方向确认：**要改的就是那三个属性**。

## 三次翻车

### 1. App Manager 的终端读不了 `/sdcard`

按教程装了 App Manager 4.1.1，准备用它的"实验室 → 终端"执行脚本，结果：

```text
sh: /sdcard/b.sh: Permission denied
```

排查下来是权限问题：

```text
$ id
uid=10026(u0_a26) gid=10026(u0_a26) groups=10026(u0_a26),3003(inet),9997(everybody),...
$ ls -l /sdcard/b.sh
-rw-rw---- 1 root sdcard_rw 5742 ...
```

进程没有 `1015(sdcard_rw)` 组，`/sdcard` 整体不可读；脚本属主是 root，改权限也改不动。想给 App Manager 授予存储权限，GMUI 4.x 把权限入口藏得很深，翻遍设置没找到。

### 2. `am start` 打不开设置页

想用命令行把应用详情页叫出来：

```sh
am start -a android.settings.APPLICATION_DETAILS_SETTINGS \
  -d "package:io.github.muntashirakon.AppManager"
```

两种失败：

```text
SecurityException: Permission Denial: starting Intent ... not exported from uid 10026
Permission Denial: startActivity asks to run as user -2 but is calling from user 0;
                   this requires android.permission.INTERACT_ACROSS_USERS_FULL
```

App 身份既越不过 Settings 的导出检查，也改不了 `am` 默认的 `user -2`。

### 3. 投影仪输入法会改写长命令

这一条最阴。用遥控器/语音输入往终端里敲长命令，实际落进去的东西是这样的：

```text
ironman:/ $ getrop --usergetrop to hardware getrop ro.build.fingerprint
Exception ... java.lang.IllegalArgumentException: Unknown option: --usergetrop
```

包名会被改成不存在的 `auntashirakon`，参数会被吞、被拼到下一条命令上。短命令勉强能活，长命令必挂。**结论：不要在投影仪屏幕上敲命令，换个远程执行通道。**

### 4. SSHelper 没起 SSH

换了个 SSH 服务端 APK（SSHelper），结果很微妙：剪贴板服务 `8081` 通了，日志服务 `8080` 被别的应用占着，而 **SSH 的 `2222` 始终是关的**。点"启用文件写入授权"直接把 app 干掉。

也就是说服务端跑起来了，但 dropbear 没起来。这条线放弃。

## 成功路径

### 远程执行通道：SimpleSSHD

换成 F-Droid 上的 SimpleSSHD（`org.galexander.sshd` v27），装上打开，`2222` 立刻可连。它没有固定密码，认证模型是：

> 每来一个新连接，服务端才生成一个一次性密码，并打印在投影仪的日志里。

```text
no authorized keys, generating single-use password:
------
A4QE8DNV
------
```

于是操作顺序必须是**两段式**：先在电脑上挂起 SSH 连接（停在 password 提示），再去投影仪屏幕上抄刚打印的 8 位，喂给那个已经挂起、还没超时的会话。先抄密码再连是没用的——密码是连接时生成的，抄早了、抄晚了一个会话都作废。

登录后的身份是应用 UID，不是 root：

```text
ironman:/data/data/org.galexander.sshd/files $ id
uid=10048(u0_a48) ... context=u:r:untrusted_app:s0:c512,c768
```

### 先确认前提，再动手

```sh
getenforce                      # Permissive
getprop ro.hardware             # m7221
getprop ro.build.fingerprint    # ...v12.15.214:user/dev-keys
```

三项全中才继续。任何一项对不上，说明换机型了，后面所有结论都不适用。

### 拉起 adbd

```sh
getprop persist.sys.usb.config     # none
getprop sys.usb.config             # none
getprop service.adb.tcp.port       # 5555

setprop persist.sys.usb.config adb
setprop sys.usb.config adb
setprop ctl.start adbd
getprop init.svc.adbd              # running
```

到这一步 adbd 确实在跑，但电脑连接仍然失败：

```text
$ adb connect 192.168.1.50:5555
failed to authenticate to 192.168.1.50:5555
192.168.1.50:5555    unauthorized
```

原因就是开头那个 `ro.adb.secure=1`：adbd 在监听，但**密钥授权由 Android 框架负责**，而框架还没重新加载这台电脑的公钥。

### 重启一次框架

```sh
setprop ctl.restart zygote
```

到这里教程就结束了，但实际执行后发现两个连带损失，教程里没写：

1. SSH 连接被踢（预期内）
2. **SimpleSSHD 进程被杀，`2222` 关闭；adbd 也没自己回来，`5555` 一起没了**

所以框架重启只是"授权由框架重新处理"的必要条件，不是终点。重启后要再来一遍：

1. 重新打开 SimpleSSHD，`2222` 恢复
2. 两段式再登录一次（新的一次性密码）
3. 重新执行 `setprop sys.usb.config adb` 和 `setprop ctl.start adbd`

### 等它变 device

授权由框架完成，需要时间。用轮询代替瞎猜：

```bash
for i in $(seq 1 40); do
  adb connect 192.168.1.50:5555 >/dev/null 2>&1
  st=$(adb devices | awk '/192\.168\.2\.234:5555/{print $2}')
  case "$st" in
    device) echo "READY after $((i*3))s"; break ;;
    unauthorized) echo "still unauthorized"; break ;;
  esac
  sleep 3
done
```

这次在第 99 秒变成 `device`。

## 验证

```text
$ adb devices -l
192.168.1.50:5555  device product:Product_zm01 model:XGIMI_TV device:ironman transport_id:2

$ adb -s 192.168.1.50:5555 shell id
uid=2000(shell) gid=2000(shell) groups=2000(shell),1004(input),1007(log),
1011(adb),1015(sdcard_rw),1028(sdcard_r),3001(net_bt_admin),3002(net_bt),
3003(inet),3006(net_bw_stats),3009(readproc) context=u:r:shell:s0

$ adb -s 192.168.1.50:5555 shell getprop ro.build.fingerprint
Xgimi/ironman/ironman:8.0.0/OPR5.170623.014/v12.15.214:user/dev-keys

$ adb -s 192.168.1.50:5555 shell "uptime; ls /sdcard | head -5"
 23:58:45 up  2:00,  0 users,  load average: 5.14, 6.39, 6.22
Android BootApk DCIM Download Mgtv
```

`uid=2000(shell)` + `context=u:r:shell:s0` 才是真 shell。应用身份（`u0_aXX`）能执行一部分命令，但不能代表 ADB 已经通了——这两件事经常被混为一谈。

## 六个关键结论

1. **一次性密码是"每连接生成一次"**，不是常显。必须"先连、后抄、再喂"，且一个会话只够用一次。
2. **`init.svc.adbd=running` 不等于电脑能用**。唯一判据是 `adb devices` 里出现 `device`；`unauthorized` 说明还没通过授权。
3. **`ro.adb.secure=1` 时，框架重启是授权流程的一部分**，不是可选项。
4. **`ctl.restart zygote` 会连带杀掉前台应用和 adbd**，重启后必须重新拉起两边。这点教程通常省略，但它是复现失败最常见的原因。
5. **app 身份能 `setprop`，是因为这台机器 SELinux 是 Permissive**。这是固件特性，不是通用能力，不要套到别的机型上。
6. **不要在投影仪屏幕上敲长命令**，输入法会改字。远程执行通道（SSH）比任何本地终端都可靠。

## 安全边界

- 该固件的授权实现会自动接受有效公钥，没有普通 Android 的 RSA 确认弹窗。**只能在可信局域网使用，绝不做公网端口映射。**
- SimpleSSHD 平时不用开着；装机保留，是为了留一条"ADB 哪天失效时重新拉 adbd"的备用通道，需要时再启动。
- 不用时回滚：

```bash
adb -s 192.168.1.50:5555 shell setprop service.adb.tcp.port -1
adb -s 192.168.1.50:5555 shell setprop persist.sys.usb.config none
adb -s 192.168.1.50:5555 shell setprop sys.usb.config none
```

## 可复用 checklist

```text
1. 确认前提：SELinux Permissive / ro.hardware / 完整 fingerprint
2. 建立远程执行通道（本地终端不可靠时用 SSH server app）
3. 记录原始值：persist.sys.usb.config / sys.usb.config / service.adb.tcp.port
4. setprop persist.sys.usb.config adb
5. setprop sys.usb.config adb
6. setprop ctl.start adbd；确认 init.svc.adbd=running
7. adb connect；若 unauthorized，setprop ctl.restart zygote
8. 重启后重开 SSH 服务，重新 setprop sys.usb.config adb + ctl.start adbd
9. 轮询 adb devices 直到 device
10. adb shell id 必须是 uid=2000(shell)
```

## 重启验证与后续清理

拿到 shell 之后顺手做了两件事，一件是验证"重启后还能不能连"，一件是精简预装。

### 重启后 ADB 是否自恢复

先查设备上真正决定这件事的三个属性：

```text
persist.sys.usb.config      = adb       ← 持久
persist.adb.tcp.port        = 5555      ← 持久
persist.service.adb.enable  = 1         ← 持久
/data/misc/adb/adb_keys                  ← 电脑公钥落在 data 分区
```

然后直接 `adb reboot`，从重启瞬间开始每 4 秒轮询一次：

```text
READY after ~28s
192.168.1.50:5555  device ...

init.svc.adbd        running
persist.sys.usb.config  adb
persist.adb.tcp.port    5555
sys.boot_completed       1
```

**结论：28 秒自动恢复，不需要重新授权，也不需要再走一遍 SSH。** 之前的配置是持久的，重启只影响运行时的 `sys.usb.config`，而开机时持久值会把它重新写回来。IP 没变的话，下次开机等桌面出来直接 `adb connect` 即可。

### 精简预装

禁用（不是卸载，随时可回）：

```bash
adb shell pm disable-user --user 0 <package>
```

本次禁掉的 11 个：

| 包名 | 用途 |
|---|---|
| `com.xgimi.upgrade` | OTA 系统升级 |
| `com.xgimi.adservice` | 广告服务 |
| `com.xgimi.datareporter` | 数据上报 |
| `com.baidu.oases` | 百度广告/统计 SDK |
| `com.jd.smart.tv.sdk` | 京东智能 TV SDK |
| `com.quark.yun.tv` | 夸克 |
| `com.gitvjimi.video` | 银河奇异果 |
| `com.xgimi.doubanfm` | 豆瓣 FM |
| `com.xgimi.karaokesdk` | K 歌 SDK |
| `tv.fun.orangemovie_jimi` | 橙子视频 |
| `com.newtv.cboxtv` | 未来电视 |

回滚统一是：

```bash
adb shell pm enable <package>
```

**没有动的**：腾讯会议、芒果的 license 组件、搜狗输入法、B 站、腾讯视频、相册、互传、应用市场，以及全部极米 / MStar 核心组件。判断标准很简单：**不确定是不是系统依赖的，一律不动**；禁完划一遍首页，看有没有空白格或报错。

## 最后

整个过程没有刷机、没有 root、没有删应用，改的只有三个属性加一次 zygote 重启。真正花时间的不是命令，而是**判断"哪一步失败"**：`running` 和 `device` 不是一回事，SSH 能连和 SSH 服务在跑也不是一回事。工具把指纹写死看着麻烦，实际上拦掉了很多"改都改了顺手试一下"的风险——这一点值得学。

至于那台机器的自动更新，拿到 shell 之后就是一行 `pm disable-user` 的事了。工具是门槛，判断力才是重点。
