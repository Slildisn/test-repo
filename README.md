<img src="https://slildisn.github.io/assets/84467c43af.webp" align="right" width="132" alt="看板娘">

<div align="center">

<img src="docs/banner.svg" alt="霓虹残响 NEON ECHO" width="100%">

# 🎴 霓虹残响 · NEON ECHO

**一个单文件网页卡牌游戏，外加两个在 Android 上跑 QEMU 的实验**

![HTML5](https://img.shields.io/badge/HTML5-single--file-ff3ec8?style=for-the-badge&logo=html5&logoColor=white)
![deps](https://img.shields.io/badge/dependencies-0-55e7ff?style=for-the-badge)
![license](https://img.shields.io/badge/license-MIT-8f6bff?style=for-the-badge)
![android](https://img.shields.io/badge/Android-10-3ddc84?style=for-the-badge&logo=android&logoColor=white)

</div>

---

## 目录

| 路径 | 是什么 | 状态 |
|---|---|---|
| [`index.html`](index.html) | **霓虹残响 NEON ECHO** — 单文件网页卡牌对战，零依赖、零构建 | ✅ 可玩：三段连战 + 段间选卡 |
| [`vmhost/`](vmhost/) | Android VM 宿主 App（Kotlin，无 AndroidX）：导入 ROM、ForegroundService 拉起 QEMU、内嵌 RFB 3.8 客户端、QMP 注入按键 | 🟡 能跑起来，但画面全黑（待修） |
| [`qemulite/`](qemulite/) | 更早的极简「QEMU 文本机」：选镜像 → 启动 → 串口输出打到屏幕 | 🟠 半成品，结论已归档 |

---

## 🎴 霓虹残响 · NEON ECHO

> 斗兽场里没有观众，只有回声。

把 `index.html` 下载下来，双击用浏览器打开就能玩。竖屏优先，手机、桌面都能跑，支持触控和键盘。

### 怎么玩

- **三段连战**，敌人一段比一段狠，打完最后一段才算通关
- 回合开始法力回满、抽 2 张牌，点手牌施放；**护盾跨回合保留**，没花完的法力不累积
- 牌组 **只增不减**：每打赢一段，回 7 点生命，并从随机 3 张里挑 1 张塞进牌组
- 手牌上限 5 张，牌库抽干净后弃牌堆会重新洗回去
- 键盘：`1`–`5` 出牌，`空格` / `回车` 结束回合

### 卡牌

| 卡牌 | 费用 | 效果 |
|---|:---:|---|
| ✹ 火球术 `FIREBALL` | 1 | 造成 5 点伤害 |
| ϟ 重击 `HEAVY STRIKE` | 2 | 造成 10 点伤害 |
| ⬢ 铁壁 `BULWARK` | 1 | 获得 5 点护盾 |
| ◈ 护壁 `AEGIS` | 2 | 获得 9 点护盾 |
| ↯ 穿刺 `PIERCE` | 1 | 造成 4 点伤害，**无视护盾** |
| ≫ 疾行 `OVERCLOCK` | 0 | 抽 2 张牌 |

开局牌组 10 张（火球术 / 铁壁 / 重击混合，保底 4 张攻击牌），后三种卡只从战后奖励里出。

### 敌人

| 段 | 敌人 | HP | 每回合伤害 | 攻击名 |
|:---:|---|:---:|:---:|---|
| 1 | 虚空猎手 `VOID STALKER` | 40 | 5 | 湮灭脉冲 |
| 2 | 熔核哨兵 `CORE SENTINEL` | 54 | 6 | 过载切割 |
| 3 | 残响核心 `NEON ECHO CORE` | 70 | 7 | 终末共振 |

玩家 30 点生命，法力逐段提升为 **3 / 4 / 5**。

### 小抄

> 打法是一道取舍题：盾能白嫖一轮，但牌组就那么大，防御牌堆在手里会把攻击牌挤出去。**该挨的打就挨，别为了满血拖死自己。**

---

## 📱 Android 上的 QEMU

### vmhost

Android VM 宿主 App（Kotlin，无 AndroidX）：导入 ROM → ForegroundService 拉起 QEMU → 内嵌 RFB 3.8 客户端显示画面 → QMP 注入按键。

**已验证**：真机上 QEMU 进程稳定运行，`-display vnc=127.0.0.1:0` 已监听，VNC 握手与 `FramebufferUpdate` 都能收到。

**已知问题**：收到的帧解码后全黑，待修。

### qemulite

更早的极简「QEMU 文本机」：选镜像 → 启动 → 串口输出打到屏幕。直接 `exec` Limbo 的 `libqemu-system-aarch64.so` 会 SIGSEGV（139），需要 JNI `dlopen` 后调 `qemu_init`。详细结论见 [`qemulite/README.md`](qemulite/README.md)。

### 实测环境

- 设备：vivo PD2019 / Y51s，Android 10，内核 4.14.113-perf
- QEMU：Pockr 内的 bionic 版 `libqemu.so`（QEMU 10.2.1），放进 `jniLibs/arm64-v8a/` 后从 `nativeLibraryDir` 拉起
- 启动参数要点：`-M virt -cpu cortex-a57 -kernel vmlinuz -initrd initramfs -display vnc=127.0.0.1:0 -qmp tcp:127.0.0.1:4444`，另需 `-L` 指向带 `keymaps/` 的目录，否则 VNC 初始化会报 `could not find keymap file`
- 宿主机端口 5555 被 adbd 占用，`hostfwd` 改用了 15555

### 构建（没有 Gradle 时）

[`vmhost/tools/build-without-gradle.sh`](vmhost/tools/build-without-gradle.sh) 用 aapt2 + kotlinc + d8 + zipalign + apksigner 直接出 APK，本仓库的安装包就是这么打的。

---

## 其它

根目录的 `cg`、`g`、`jc`、`uvig` 是早期实验留下的临时文件，与上面三个项目无关。

## 许可

[MIT](LICENSE) © 2026 Slildisn

---

<div align="center">

**[仓库](https://github.com/Slildisn/test-repo)** · Designed & Directed by Slildisn

</div>
