# Agent Note: Win32 对话框截断零低字节的 UTF-16 路径

Status: implemented

[English](2026-08-15-win32-dialog-utf16-zero-low-byte-truncation.md) | 中文

## 问题

原生 Windows 文件夹对话框把选中的路径经 `IShellItem::GetDisplayName` 以「NUL 结尾的 UTF-16LE 字符串 + 裸地址」的形式返回。`dsh-host-directory-picker-native` 的 `readUtf16` 以「偶地址上的第一个零字节」作为终止符扫描，但偶地址上的零字节同时也是所有 U+xx00 区 BMP 字符（开 U+5F00、一 U+4E00、最 U+6700、言 U+8A00）的低字节——于是名字里含这类字符的目录在对话框这一环就被截断。截断后的路径通常不是任何目录，`workspace.create` 的 realpath 校验以 ENOENT 失败，GUI 弹出「cannot create a workspace at …」错误对话框；当截断恰好落在某个存在的祖先上（如 `C:\开…` 截成 `C:\`）时，对话框会静默收养错误的目录。

## 决策

`readUtf16` 只在完整的 NUL 码元（00 00）处停止——这才是 UTF-16LE 真正的终止符。回归测试用 `C:\开放目录\新建文件夹` 驱动绑定的假 COM 世界：其中的开（U+5F00）在旧扫描下会被截成 `C:\`。

## 考虑过的替代方案

**让 koffi 把 out 参数按 `str16` 解码。** 该值是指向字符串内容的裸地址，而不是指向字符串的指针；koffi 的解码会把地址本身当指针解引用而崩溃——这正是本模块当初选择直接读内存的原因。

**在零高字节处终止。** 高字节为零在 ASCII 及所有 U+100 以下码元里完全正常；只有完整的零码元才无歧义。

## 后果

含任意 U+xx00 BMP 字符（开/一/最/言等常见汉字）的目录名现在能完整到达主机，选中路径始终指向操作者选择的目录。非 Windows 后端与纯 ASCII 路径不受影响；假 COM 回归测试在所有平台上钉住该扫描行为。
