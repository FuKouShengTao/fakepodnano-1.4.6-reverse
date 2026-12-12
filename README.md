# FAKE_POD_NANO 1.4.6 官方固件逆向整理（2026-12-12）

> **原作者**：哔哩哔哩 UP 主「萨纳兰的黄昏」（Night7 Workshop，个人站 pressf5.run）
> **原项目**：<https://oshwhub.com/planevina/fakepodnano-lossless-audioplayer>
> **授权声明**：本逆向研究已获原作者授权；原项目开源协议为 **CC BY-NC-SA 3.0**，本仓库内容以相同协议提供；固件二进制与全部内置资源版权归原作者所有。
> **范围**：仅 ESP32-S3（CS43131）版本固件 1.4.6；本仓库为逆向研究笔记，非官方固件。
> ⚠️ **使用义务**：使用者应自行确保其对目标固件的获取与使用符合当地法律及原项目条款（CC BY-NC-SA 3.0）；本仓库内容仅供学习与研究，作者不对任何滥用或商业性使用承担责任。

分析对象：**官方 OTA 包** `FAKE_POD_NANO_CS43131_1.4.6_OTA_0x10000.bin`（官方发行版 1.4.6，约 2.0MB；本仓库不含固件本体，仅收录逆向产物，固件请自行从官方渠道获取）。全部结论基于该包本体，未混入任何二改固件。

## 目录结构

| 文件 | 说明 |
|---|---|
| REVERSE_NOTES.md | 逆向笔记：初挖情报 + 2026-12-12 深挖补充，先读这个 |
| firmware/seg0_0x3c100020.bin | **DROM 段 795K**：app_desc + 全部 rodata/字符串（情报主力） |
| firmware/seg1_0x3fca5400.bin | DRAM .data 段 21K |
| firmware/seg2_0x40374000.bin | IRAM 段 17K |
| firmware/seg3_0x42000020.bin | **IROM 代码段 1010K**（主体代码，objdump -b binary -m xtensa 反汇编对象） |
| firmware/seg4_0x40378260.bin | IRAM 段 116K |
| firmware/seg5_0x50000000.bin | RTC 段 32B |
| disasm/seg3_IROM.asm | **IROM 代码段全量反汇编**（43.9 万行，90.7% 有效指令），先读这个。仅供研究参考，不构成对原固件代码的再分发许可 |
| strings/ota146_strings.txt | 原始全量 strings 提取（292KB，无地址） |
| strings/drom_strings_addr.txt | DROM 全段带虚拟地址字符串 5228 条 |
| strings/app_rodata_strings.txt | app 业务字符串区 0x3c100000-0x3c10d000 共 1606 条（**日常查这个**） |

## 固件身份

- 工程 PROJECT_N7_IDF（git 短哈希 8244c3fa-dirty；1.4.6 是发行命名）
- IDF v5.5.5-dirty，编译 2026-10-18 12:14:31，entry 0x403759ec
- app_elf_sha256 = 28feff651f7ba88493ce4c70afb9ba50f5c5122d7ccd8a4face70bdf0cfbb831
- ⚠ esptool v4.5.1 的 image_info 会误报 ESP8266，属工具 bug，镜像本身是标准 S3

## 关键结论速览

1. **无硬编码服务器**：「检查更新」走设置页 Host IP:port；OTA=手机 BLE 直传 / TF 卡 firmware.bin / 主从更新
2. **BLE 传输协议已摸清**（笔记 §2026-12-12）：size+MD5 → Pac/mark 分包 → need %u/%u ack → Verify MD5，可直接写客户端
3. **字符串带地址**：patch 时用 strings/ 里对应虚拟地址，对 firmware/ 段内偏移 = 虚拟地址 - 段基址

## 反汇编方法（已验证）

xtensa 反汇编器需要 ELF 里编译期写入的 ISA 配置（.xt.prop 段），纯 binary 喂 objdump/gdb 都是空输出。可行流程：

1. `objcopy -I binary -O elf32-xtensa-le --rename-section .data=.text,alloc,load,readonly,code --change-section-vma .text=0x42000020 --change-section-lma .text=0x42000020 seg3.bin seg3.o`（转 object）
2. `ld -e 0x42000020 -T wrap.ld seg3.o -o seg3.elf`（wrap.ld: `SECTIONS { . = 0x42000020; .text : { *(.text) } }`）
3. 伪造全段指令 prop（12 字节/条：{vaddr,size,flags}，flags=0x2804 起始标记 / 0x02 指令 / 0x08 字面量）→ `objcopy --add-section .xt.prop=insn.prop --set-section-flags .xt.prop=readonly,alloc`
4. `objdump -d -j .flash.text seg3.elf > out.asm`

局限：l32r 字面量池被强解成指令（可按 `ee.vmulas.*` 等明显非法 FP 助记符辨认，约占 3%）；IRAM 两段未做（借壳布局不匹配）。进阶路线：Ghidra + ytanneau/ghidra-xtensa 扩展可做数据流级反编译。

## 使用者义务与免责声明

使用者应自行确保其对目标固件的获取与使用符合当地法律及原项目条款（CC BY-NC-SA 3.0）；本仓库内容仅供学习与研究，作者不对任何滥用或商业性使用承担责任，亦不对因使用本仓库内容造成的任何损失负责。
