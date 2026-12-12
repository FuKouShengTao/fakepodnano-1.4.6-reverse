# FAKE_POD_NANO CS43131 固件逆向笔记（基于 1.4.6 OTA，2026-12-12）

## 原作者、授权与范围（开源标注用）

- **原项目**：FAKE POD NANO 无损音乐播放器，嘉立创开源硬件平台 <https://oshwhub.com/planevina/fakepodnano-lossless-audioplayer>
- **原作者**：哔哩哔哩 UP 主「萨纳兰的黄昏」（个人站 pressf5.run，Night7 Workshop / n7.lab@outlook.com）
- **授权**：本逆向研究及笔记开源**已获原作者授权**；固件二进制与全部内置资源的版权归原作者所有
- **逆向范围**：**仅 ESP32-S3（CS43131）版本固件 1.4.6**；PRO S31 等其他硬件版本不在本仓库范围
- 本仓库性质：固件**逆向研究**笔记与工具，非官方固件、非固件分发仓库

## 固件身份
- 作者: Night7 Workshop（QQ群 739444215），硬件标识 N7_ESP32S3_CS43131
- 工程: PROJECT_N7_IDF，ESP-IDF v5.5.5-dirty，构建 2026-10-18，app_elf_sha256=28feff65...
- 旧版 1.0.0 是 Arduino 框架（IDF v5.1.4），1.2.0 起合并播放器+UAC 固件
- 源码未公开（oshwhub 只开硬件+资料；github devkit-fake_pod_nano_pro 是 PRO S31 文档仓库）
- 源码路径泄露: /./main/mydriver/ota/my_ota.cpp

## 芯片与外设
- ESP32-S3，16MB flash，PSRAM；CS43131 DAC（音量按 dB）；CO5300 QSPI AMOLED 460x460
- CST820 触摸；QMI8658 IMU（手势切歌）；PDM 麦克风；AXP2101 PMU；PCF85063 RTC；TF 4bit SDMMC

## 16MB flash 分区表
- nvs@0x9000/20K, otadata@0xE000/8K, app0@0x10000/3M, app1@0x310000/3M
- spiffs@0x610000/0x9E0000（ASST assets：gear/CLOCK_FLIP_144/CLOCK_NIXIE_128/DISK_MASK/RED_DISK/cyrene_360_walk.cpr/codex_flip_0~4.cpr/codex_steins_gate*.cpr）
- coredump@0xFF0000/64K；flash 资产优先，失败回退 TF 卡 /night7（可自制替换）

## APP 全列表（含彩蛋标题）
BOOT/TIMER/BLUEAUDIO(A2DP收发)/SPECTRUM/AIDA64/MJPEG/PIC/WEATHER/READER/USB_HUB/MUSIC/G_METER/SETTING/USB MSC/OTA/UAC/DOTS/FAMI-NSF/CODE GOTCHI(codexhost+codexui)/MIDI VISUALAZATION
- NTP: time.windows.com / pool.ntp.org；检查更新走 HTTP（服务器 URL 未明文）
- 解码: MP3/FLAC/AAC/ALAC/OPUS/VORBIS+AMR；MJPEG 15fps / AVI(MJPEG+AAC/MP3) 460x460 30fps

## BLE 通道（逆向重点）
- UUID: 408D4914-62A0-FDF2-726F-666636A90443 / D914E6B6-509C-4803-9FB5-9454782478A6 / C02E69C2-E503-43F8-A74D-B95C1F5AF088
- 传输: 分包+mark(Pac %u Bad mark)+ack(need %u/%u)+丢包统计+MD5+API KEY 鉴权
- 可传 .jpg/.mjpeg 到 TF 卡；BLE OTA 固件
- 遥控: Sync time / Prev/Next item / Change mode / Set fav mode / repeat mode(single|list|random|auto) / 屏显消息(#00FF7F 绿 #FFD700 金 #FF4500 红)

## TF 卡协议
- wifi.txt 两行(SSID/PWD)；/playlist/*.npl(≤255x255)；/music 一层目录；/mjpeg /pic /txt /nsf /fonts(XX_16.bin)
- /night7: boot.mjpeg、uacbg、nocover.jpg、alarm.mp3、clockbg、.cpr 动画、CLOCK_*.bin 表盘
- TXT 进度: %s/%s.sav

## USB 模式（正反插）
- 一面: 串口+HID；翻面: UAC(N7_UAC_ESP32S31_CS43131)/MSC/UVC(可禁)
- Boot mode: NORMAL / BLE OTA / USB AUDIO / AP mode（WiFi 扫描+AP+Flight mode）

## 工具链与磁盘
- xtensa-esp32s3-elf-{objdump,nm,addr2line}（Xtensa binutils，随 ESP-IDF 工具链分发）
- esptool.py（乐鑫官方烧录/镜像工具）
- 全量字符串提取: strings/ota146_strings.txt (292KB)

## 加东西路线
A. 不动固件: 自制 TF 卡资源（boot.mjpeg/.cpr/表盘/字体/歌单/MJPEG/wifi.txt）规格见 pressf5.run/?p=214 与 devkit tfcard/替换注意.txt
B. BLE 工具: nRF Connect 摸协议 → 写 PC/手机端推图/遥控/传资源
C. 二进制 patch: objdump 定位改常量/字符串（音量dB/NTP/theme/设备名），重签烧录
D. 掏内置资源: esptool read_flash 0x610000 0x9E0000 解 ASST 包

## 2026-12-12 深挖补充（仅基于官方 1.4.6 OTA 包本体）

### 镜像结构（esptool v4.5.1 会误报 ESP8266，手写解析即可）
- 标准 S3 镜像：entry=0x403759ec，6 段 + sha256 尾。
  seg0 DROM 0x3c100020 795K（app_desc + rodata）/ seg1 DRAM 0x3fca5400 21K /
  seg2 IRAM 0x40374000 17K / seg3 IROM 0x42000020 1010K / seg4 IRAM 0x40378260 116K / seg5 RTC 0x50000000 32B
- app_desc：project=PROJECT_N7_IDF，version 字段是 git 短哈希 "8244c3fa-dirty"（1.4.6 只是发行命名），编译 Oct 18 2026 12:14:31，IDF v5.5.5-dirty，elf sha256=28feff65…（与 OTA 日志一致）
- 分析产物：firmware/seg*.bin（按段切分）、strings/drom_strings_addr.txt（全 DROM 带地址字符串 5228 条）、strings/app_rodata_strings.txt（app 自有区 1606 条）

### 检查更新服务器 URL 之谜（已解）
固件内**无任何硬编码服务器域名**（全 6 段无 http://、无 .com 域名）。结论：
- 「检查更新」目标 = 设置页 Host IP:port（与 MJPEG 推流同一设置项，Invalid IPv4 address or port (1-65535)）
- OTA 通道三条：① 手机 BLE 直传固件（Transfer start size+MD5 → Verify MD5 → psram_ota 先写 PSRAM 再刷）② TF 卡放 firmware.bin 本地升级（Wrong file extension 校验）③ Check slave update 主从机更新
- 所以「服务器 URL 未明文」的正解是：没有服务器，URL 是用户自填的

### BLE 文件传输协议（手机→设备，可直接照写客户端）
- 流程：Transfer start (size:%u, MD5:%s) → 分包传输（Pac :%u Bad mark 校验，PAC_SAVE_ERROR）→ 设备回 ack（Reply ack, need %u/%u）→ Verify MD5 → 保存到 TF / 走 OTA
- 遥控命令（日志实证）：Sync time / Prev item / Next item / Change mode to %x / Set fav mode: %x / File transfer terminate
- repeat 模式六种：mjpeg/pic 各有 single|list|random|single auto|list auto|random auto
- 传输限制：扩展名白名单（Wrong file extension）、大小上限（File oversize）、可选加密（Encrypt file failed）、esp_parser 组件负责解析（The version of es_parser is %s）

### 其他新情报
- NTP 实际四条：time.windows.com / pool.ntp.org / ntp.aliyun.com / cn.pool.ntp.org
- AP 热点名 'My-Ap'；屏显消息色 #00FF7F/#FFD700/#FF4500/#00CC65/#ff0000；About 页 Design: n7.lab@outlook.com（#00AEEC B 站蓝）
- APP 彩蛋标题（APP → 标语）：BOOT→Clock Wears Prada / BLUEAUDIO→Kind of Blue / SPECTRUM→Some Like It Hot / AIDA64→Cinema Paradiso, Ultrawide / MJPEG→Memento / PIC→Weathering With You / READER→The NeverEnding Story / USB_HUB→"Plug in, boot up. Moo~" / MUSIC→"Your pocket jukebox" / G_METER→The Unbearable Weight of … / SETTING→As You Wish / USB MSC→Howl's Moving Storage / OTA→OTA'd today / UAC→The Host's Speech / DOTS→Overwatch / FAMI-NSF→In the Mood for 8-bit / CODE GOTCHI→Genius, Ratione… / MIDI→Music You Can See
- ASST manifest 细节：magic 校验（bad magic）、hdr_size 校验、manifest crc、entries=%u next_free=0x%x part_size=0x%x、每 entry 独立 crc（crc mismatch for %s）；flash 失败回退 TF /night7
- 完整资源清单：gear3/gear12/gear36.bin、alarm.mp3、DISK_MASK_240/256.bin、RED_DISK_200.bin、CLOCK_FLIP_144.bin、CLOCK_NIXIE_128.bin、cyrene_360_walk.cpr、codex_flip_0~4.cpr、codex_steins_gate.cpr、codex_steins_gate_badge.cpr
- 字体：/fonts/%s_%u.bin 与 %s_EXT_%u.bin（扩展字体），内置 SYHT_BOLD_16/24/36，支持韩文（Korea char support）
- USB 设备名：HID="Surface Dia"+序列号 1234567、UAC="N7 ESP32-UAC"(speaker/microphone)、UVC="N7 ESP32-UVC"、MSC="N7 Dis"、序列号格式 %.12s-U%08lX-<MAC>
- SERVICE MODE：FreeSRAM/FreePSRAM(H)/CachedPSRAM/Voltage mV/H%02XF%d.%d.%d（硬件版本格式）；工程模式=屏幕测试
- 解码：FLAC 封面（fLaC/FLAC_META）、PIC 支持 GIF87a/89a；音频限 16Bit 44.1/48kHz；NSF 支持 VRC6 扩展（2 pulse+saw）+ loop/silence 自动检测 + fade
- 主题：Traveller/Orony/Cyrene + Flip/Nixie 表盘，Flip effect: None/Fade/Slide；IMU 有 Gimbal 云台校准（Pitch/Yaw axis, Save zero）
- 中文 UI 存在（UTF-8 中文串：更新缓存分配失败/无法打开文件等），设置页语言切换 English/中文
- NVS 键名线索：devname、ACTKE(?)；APP 短名：sin/asr/a2d/codexhost/theme/codexui

## 2026-12-13 反汇编攻坚记录

- 结论：xtensa objdump/gdb 无 .xt.prop（ISA 配置）一律空输出；借同架构真编译产物（芙桃 firmware.elf 只读复制作外壳）+ --update-section 替换 .flash.text + 删光原 prop + 伪造全段 INSNS prop（flags=0x02）可达成 90.7% 有效指令反汇编
- 产物：disasm/seg3_IROM.asm（43.9 万行 / 20MB / 14.0 万有效指令）；literal 错位区 ≈1.4 万行（ee.vmulas.* 垃圾 FP 助记符可辨）
- IRAM（seg2 0x40374000 / seg4 0x40378260）未反汇编：借壳 section 布局不匹配（芙桃 .iram0.text VMA 0x40374404 ≠ 0x40378260），待 Ghidra 路线
- 教训：pwsh 5 的 `>` 重定向输出 UTF-16；objcopy --remove-section 通配 `'.xt.prop.*'` 不匹配精确名 `.xt.prop`（有 708KB 聚合 prop 残留）
