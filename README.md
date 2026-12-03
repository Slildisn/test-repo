# test-repo

个人实验仓库，目前放了两个「在 Android 上跑 QEMU」方向的尝试。

| 目录 | 是什么 | 状态 |
|---|---|---|
| [`vmhost/`](vmhost/) | Android VM 宿主 App（Kotlin，无 AndroidX）：导入 ROM、ForegroundService 拉起 QEMU、内嵌 RFB 3.8 客户端显示画面、QMP 注入按键 | **能跑起来**：真机上 QEMU 进程稳定运行，`-display vnc=127.0.0.1:0` 已监听，VNC 握手与 `FramebufferUpdate` 都能收到；**已知问题**：收到的帧解码后全黑（待修） |
| [`qemulite/`](qemulite/) | 更早的极简「QEMU 文本机」：选镜像 → 启动 → 串口输出打到屏幕 | 半成品：直接 `exec` Limbo 的 `libqemu-system-aarch64.so` 会 SIGSEGV（139），需要 JNI `dlopen` 后调 `qemu_init`；结论已写进该目录 README |

## vmhost 的实测环境

- 设备：vivo PD2019 / Y51s，Android 10，内核 4.14.113-perf
- QEMU：Pockr 内的 bionic 版 `libqemu.so`（QEMU 10.2.1），放进 `jniLibs/arm64-v8a/` 后从 `nativeLibraryDir` 拉起
- 启动参数要点：`-M virt -cpu cortex-a57 -kernel vmlinuz -initrd initramfs -display vnc=127.0.0.1:0 -qmp tcp:127.0.0.1:4444`，另需 `-L` 指向带 `keymaps/` 的目录，否则 VNC 初始化会报 `could not find keymap file`
- 宿主机端口 5555 被 adbd 占用，`hostfwd` 改用了 15555

## 构建（没有 Gradle 时）

`vmhost/tools/build-without-gradle.sh` 用 aapt2 + kotlinc + d8 + zipalign + apksigner 直接出 APK，本仓库的安装包就是这么打的。

## 其它

根目录的 `cg`、`g`、`jc`、`uvig` 是早期实验留下的临时文件，与上面两个项目无关。
