<div align="center">

# FAKE POD NANO 1.4.6 — 固件逆向研究

**Night7 Workshop FAKE POD NANO（ESP32-S3 / CS43131）固件的授权逆向分析**

[![Target](https://img.shields.io/badge/Target-FAKE%20POD%20NANO%201.4.6-blue?style=flat-square)](https://oshwhub.com/planevina/fakepodnano-lossless-audioplayer)
[![Platform](https://img.shields.io/badge/SoC-ESP32--S3-green?style=flat-square&logo=espressif)](https://www.espressif.com)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%203.0-lightgrey?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Reverse-已获原作者授权-brightgreen?style=flat-square)](#授权与使用义务)
[![DSH](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)

</div>

对官方 **1.4.6 OTA 包**（仅 ESP32-S3 CS43131 版）的系统性逆向：镜像结构、字符串情报、
BLE 传输协议、OTA 通道与资源系统。**不含固件本体**，仅收录逆向产物。

> **原作者**：哔哩哔哩 UP 主「萨纳兰的黄昏」（Night7 Workshop，pressf5.run）
> **原项目**：<https://oshwhub.com/planevina/fakepodnano-lossless-audioplayer>（开源协议 CC BY-NC-SA 3.0，本仓库同协议）
> ⚠️ **使用义务**：使用者应自行确保其对目标固件的获取与使用符合当地法律及原项目条款；作者不对任何滥用或商业性使用承担责任。

### 仓库内容

| 文件 | 说明 |
|---|---|
| `REVERSE_NOTES.md` | 逆向笔记：镜像结构 / BLE 协议 / OTA 通道 / 资源系统 / 彩蛋全表 |
| `disasm/seg3_IROM.asm` | IROM 代码段全量反汇编（43.9 万行，94-96% 有效指令）。仅供研究参考，不构成对原固件代码的再分发许可 |
| `disasm/seg3_IROM.xref.asm` | **增强版反汇编**：l32r 行尾内联 DROM 字符串注释、call8 标注目标函数名、2680 个函数头带特征摘要（**先读这个**） |
| `disasm/pseudo_decompiled.c` | **伪 C 反编译**（2680 函数，8.2MB）：寄存器传播 + 字符串内联 + goto 控制流的类 C 骨架 |
| `disasm/function_map.txt` | 函数索引表：504 个函数按字符串特征命名（ota_/ble_/llm_/wifi_…），附特征字符串 |
| `strings/app_rodata_strings.txt` | app 业务字符串区 1606 条（**日常查这个**） |
| `strings/drom_strings_addr.txt` | DROM 全段带虚拟地址字符串 5228 条 |
| `strings/ota146_strings.txt` | 原始全量 strings（292KB） |
| `firmware/seg0~seg5_*.bin` | 按段切分的镜像（DROM/DRAM/IRAM×2/IROM/RTC） |

### 关键发现

- **无硬编码服务器** — 全 6 段无任何域名；「检查更新」走设置页 Host IP:port
- **OTA 三通道** — 手机 BLE 直传（size+MD5→Pac/mark→ack→Verify MD5）/ TF 卡 firmware.bin / 主从更新
- **BLE 协议可照写客户端** — 分包 `Pac %u Bad mark` + ack `need %u/%u` + esp_parser
- **19 个 APP 彩蛋全表** — Howl's Moving Storage、In the Mood for 8-bit、Overwatch…
- **ASST 资源系统** — manifest magic/hdr_size/crc 结构，掏资源钥匙已备好

### 反汇编方法

xtensa 反汇编器需要 ELF 内编译期 ISA 配置（.xt.prop），纯 binary 喂 objdump 是空输出。
可行流程（94-96% 有效指令）：`objcopy` 转 object → `ld` 包 ELF → 伪造全段 INSNS prop（flags=0x02）→ `objdump -d -j .flash.text`。
详见 `REVERSE_NOTES.md`「反汇编攻坚记录」。进阶路线：Ghidra + ytanneau/ghidra-xtensa。

### 授权与使用义务

- 固件二进制与全部内置资源版权归原作者所有；本仓库的逆向分析与公开**已获原作者授权**
- 本仓库不含固件本体；固件请自行从官方渠道获取
- 衍生内容须以 CC BY-NC-SA 3.0 相同方式共享，禁止商业使用
