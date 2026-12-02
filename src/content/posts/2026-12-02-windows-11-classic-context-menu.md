---
title: "让 Windows 11 默认显示经典右键菜单"
published: 2026-12-02T18:43:20+08:00
description: "Windows 11 把部分右键命令收进了“显示更多选项”。改两处当前用户的注册表设置，就能让资源管理器直接打开完整菜单。文中附适用版本、验证方法和撤销命令。"
tags: [Windows 11, 资源管理器, 注册表]
category: ""
image: ""
draft: false
comment: true
---

在 Windows 11 的资源管理器里右键单击文件，有些常用命令要再点一次“显示更多选项”才能看到。偶尔用一次，选中文件后按 `Shift + F10` 就能打开完整菜单。如果每次右键都要找同一个命令，可以把 Windows 10 风格的完整菜单设为默认。

我在自己的 Windows 11 26H2（内部版本 `26300.9974`）上实测，改完下面两项设置并重启资源管理器后，直接右键单击文件就能看到完整菜单。

## 把完整菜单设为默认

按 `Win + R`，输入 `cmd` 回车，打开命令提示符。两条命令都写入 `HKCU`，只影响当前登录的用户，普通权限就够了。如果以前手动改过下面任一 CLSID 项，先在注册表编辑器里选中该项，右键选择“导出”，留一份 `.reg` 备份。

在命令提示符中逐行执行：

```bat
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /ve /d "" /f
reg add "HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1}\InprocServer32" /ve /d "" /f
```

旧版 Windows 11 的做法是只执行上面的第一条 `reg add` 命令，也就是包含 `86ca1aa0` 的那条。如果之前已经做过这一步，在新版上直接补第二条即可。

## 重启资源管理器后验证

等文件复制或移动完成，按 `Ctrl + Shift + Esc` 打开任务管理器，在“进程”中找到“Windows 资源管理器”，右键选择“重新启动”。

打开一个文件夹，**松开 `Shift`，直接右键单击文件**。原先藏在“显示更多选项”里的命令如果已经出现在第一层，设置就生效了。按住 `Shift` 再右键也能临时打开完整菜单，用它来测试会分不清默认菜单有没有变。

如果普通右键仍然打开简化菜单，先保存手头的工作，注销并重新登录，再试一次。如果还是简化菜单，可以按 `Win + R`，输入 `winver` 回车，对照一下系统版本和我实测的是否相同，包括小数点后的修订号。

## 恢复 Windows 11 默认菜单

下面的命令会删除整个 CLSID 项。**只对这次新建的项执行对应的删除命令**。如果某项原本就有自定义内容，用之前导出的 `.reg` 备份还原该项，保留其他设置。

```bat
reg delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f
reg delete "HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1}" /f
```

再重启一次 Windows 资源管理器。普通右键重新出现“显示更多选项”，就恢复了默认菜单。

注册表命令参考了 Winhelponline 于 2026 年 11 月 14 日更新的 [How to Get Back Classic (Full) Context Menu in Windows 11](https://www.winhelponline.com/blog/get-classic-full-context-menu-windows-11/)。
