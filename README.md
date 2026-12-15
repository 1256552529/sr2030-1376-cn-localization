# Supreme Ruler 2030汉化整合版

《Supreme Ruler 2030》（至高统治者 2030）**Build 1376** 简体中文汉化整合版项目资料库。

## 文档

- [项目经验总结（1376）](SR2030_汉化项目经验总结1376.md) — 从根因诊断到作业纪律的完整复盘（11 节）
- [exe 逆向研究报告](analysis/SR2030_exe逆向研究报告_20261215.md) — PE 结构、6 处补丁、detour 反汇编、Ghidra 函数级语义（14 章）

## 关键结论

- 版本锁死 Build 1376，exe SHA256 `eb68b8b1678096a10081a0fe269055b0d48965538a1e0b1374da1bc170305e65`
- 大地图 `?` 问号根治：3 处 CodePage 补丁 + 2 处缓冲扩容 + `.text` cave detour
- 被 hook 函数 `FUN_1400668b0` = UTF-8→UTF-16 转换器

## 完整汉化包

见 [Releases](../../releases) 附件：`SR2030_1376_完整汉化包_v8.1说明更新_20261215.zip`
（约 178 MB、3081 文件、SHA256 `c59497802644e8b0f9f40d65172a94ffa1e85712fddeeef2922a1251efa1c1c6`）
