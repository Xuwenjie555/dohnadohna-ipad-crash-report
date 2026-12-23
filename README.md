# 多娜多娜 iPad 启动失败报告（NekoBox / xsystem4）

本仓库记录《多娜多娜 一起干坏事吧》在 iPad 上通过 NekoBox 启动失败的问题，供 NekoBox 开发者排查。

## 概况

- 记录日期：2026-12-23
- 游戏：多娜多娜 一起干坏事吧（ドーナドーナ いっしょにわるいことをしよう），PC 中文版，AliceSoft System4.X
- 应用：NekoBox for iPadOS（App Store 版）
- 游戏已成功导入 NekoBox 游戏库（封面、资料均已出现）；点击启动后立即弹出 `xsystem4` 错误，游戏未能进入画面
- 崩溃引擎：`xsystem4 cd06e878`（NekoBox 内置的 `NekoAliceSys4`，基于 AliceHub / xsystem4）

## 失败截图

### 1. xsystem4 启动崩溃

![xsystem4 启动崩溃](screenshots/01-xsystem4-crash.png)

### 2. NekoBox 弹出“操作失败”

![NekoBox 操作失败](screenshots/02-nekobox-operation-failed.png)

## 崩溃日志

完整原文：[crash.log](crash.log)（原样保留，未修改）

最关键的报错与警告：

```text
*ERROR*(ThirdParty/NekoAliceSys4/system4/src/asset_manager.c:afa_init:2189): Failed to open AFA file: Error opening archive

[Recent Engine Warnings (2 total)]
  - *WARNING*(ThirdParty/NekoAliceSys4/system4/subprojects/libsys4/src/ain.c:read_functions:939): Junk at start of function name at offset 11652357
  - *WARNING*(ThirdParty/NekoAliceSys4/system4/subprojects/libsys4/src/afa.c:afa_open_conv:563): mmap failed: Cannot allocate memory
```

## 原因分析

1. 导入已经完成；失败发生在 xsystem4 启动、初始化游戏资源归档时。
2. 真正触发失败的是最后一条警告：`mmap failed: Cannot allocate memory`。引擎试图用 `mmap` 映射 `.afa` 资源包时，iOS 没有分配成功（`ENOMEM`，属于内存映射/内存压力问题，不是磁盘满，也不是压缩包格式不合法）。
3. 随后 `afa_open_conv` 返回失败，`afa_init` 把 `ARCHIVE_FILE_ERROR` 显示成了 `Error opening archive`，才出现弹窗里的 “Failed to open AFA file”。
4. `Engine: xsystem4 cd06e878` 的代码在 `afa_open_conv` 中只对 Windows / Switch 清除了 `ARCHIVE_MMAP`，iOS 仍然启用 `mmap`。这是触发 `ENOMEM` 的关键路径。
5. 对照 AliceHub 最新发布 `e427376` 的同名文件，已把条件扩展为在 iOS 上也清除 `ARCHIVE_MMAP`，改用普通文件读取：
   - 旧版（崩溃现场对应的提交）：https://github.com/TomorrowX6/AliceHub/blob/cd06e878/xsystem4/subprojects/libsys4/src/afa.c#L527-L577
   - 新版（`e427376`）：https://github.com/TomorrowX6/AliceHub/blob/e427376/xsystem4/subprojects/libsys4/src/afa.c#L645-L650
6. `Junk at start of function name` 只是 AIN 解析警告，不是本次致命错误；致命错误是 `mmap failed`。
7. 结论：这是 NekoBox 当前打包的旧版 xsystem4 / libsys4 在 iOS 上的内存映射兼容问题；需要 NekoBox 开发者更新内置引擎或合入上游的 iOS 修复，而不是重新传输或重新解压游戏文件。

## 游戏资源来源地址

以下地址是玩家下载该 PC 中文整合包时使用的页面，仅作为问题复现来源记录；本仓库不包含游戏本体。

- 资源页面：https://game.sakugal.one/game/67?tab=download
- 直链下载目录（记录）：https://game.sakugal.one/action/direct-download?file=ALICESOFT/%E5%A4%9A%E5%A8%9C%E5%A4%9A%E5%A8%9C/

## 文件

- `README.md`：本说明
- `crash.log`：NekoBox 内引擎保存的崩溃日志
- `screenshots/01-xsystem4-crash.png`：xsystem4 崩溃提示
- `screenshots/02-nekobox-operation-failed.png`：NekoBox “操作失败”提示
