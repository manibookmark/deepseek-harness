# Agent Note: Win32 dialog truncates UTF-16 paths at zero low bytes

Status: implemented

English | [中文](2026-08-15-win32-dialog-utf16-zero-low-byte-truncation.zh.md)

## Problem

The native Windows folder dialog returns the picked path from `IShellItem::GetDisplayName` as a NUL-terminated UTF-16LE string at a raw address. `readUtf16` in `dsh-host-directory-picker-native` scanned for the terminator by stopping at the first zero byte on an even offset, but a zero byte on an even offset is also the low byte of every BMP character in the U+xx00 range — 开 (U+5F00), 一 (U+4E00), 最 (U+6700), 言 (U+8A00) — so a picked directory whose name contains one came back truncated at that character. The truncated path usually names no directory, so `workspace.create`'s realpath check failed with ENOENT and the GUI raised its folder-error dialog ("cannot create a workspace at …"); when the truncation landed on an existing ancestor (C:\ for `C:\开…`), the dialog silently adopted the wrong directory instead.

## Decision

`readUtf16` stops only at a full NUL code unit (00 00), the actual UTF-16LE terminator. A regression test drives the bindings' fake COM world with `C:\开放目录\新建文件夹`, whose 开 (U+5F00) truncated to `C:\` under the old scan.

## Alternatives considered

**Let koffi decode the out-param as `str16`.** The value is the raw address of the string, not a pointer to one; koffi's decode would dereference the address as a pointer and crash — the reason the module views memory directly in the first place.

**Terminate on a zero high byte.** A zero high byte is normal inside ASCII and every code unit below U+100; only the full zero code unit is unambiguous.

## Consequences

Directory names containing any U+xx00 BMP character (common CJK like 开/一/最/言) now reach the host intact, and the picked path always names the directory the operator chose. Non-Windows backends and ASCII paths are unaffected; the fake-COM regression test pins the scan on every platform.
