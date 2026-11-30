<!-- banner 走 jsDelivr（commit 固定，避免缓存旧图；换图后同步改 hash） -->
<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/borechr-star/borechr-star@b508425/assets/banner.svg" alt="不解风吹 / borechr-star" width="100%" />
</div>

<p align="center"><sub><i>黑盒只是还没被读过的代码。</i></sub></p>

---

## 简介

我把编译后的程序还原成可读的逻辑，让行为有出处、推断有依据。

工作集中在 Windows 平台，从 PE 结构、调用约定读到用户态与内核态的边界。习惯先用静态分析把结构读清楚，再用动态调试验证行为，两者互为参照。

## 方向

**静态分析** — 反汇编与控制流还原，识别编译器与保护特征，用交叉引用定位关键路径。

**动态调试** — 断点、内存与调用栈追踪，在运行时验证静态阶段的每一条推断。

**脱壳与反混淆** — 识别加壳与混淆手法，转储后修复导入表，还原被抹掉的逻辑。

**协议与文件格式** — 从抓包到字段语义，给出可复现的请求结构与样本。

## 工具

`IDA Pro` · `x64dbg` · `WinDbg` · `Ghidra` · `Frida` · `PE-bear` · `Wireshark` · `Python` · `C`

## 原则

- 结论要能被别人重新跑出来，包括失败的那一次。
- 每条指令都有出处。说不清为什么跳到这里，就等于没读明白。
- 只在授权范围内动手。能拆开，不等于应该拆。

---

<p align="center"><sub>把复杂留给自己，把结论交出去。</sub></p>
