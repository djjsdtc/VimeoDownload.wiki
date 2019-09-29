# 常见问题

Q：GUI 版本保存设置时提示“Cannot save your settings. Please make sure you have the permission to change the file ...”。

A：请确保您对配置文件 `VimeoDownloadGUI.exe.config` 具有写访问权限。出现该问题的常见可能情况有：

* `VimeoDownloadGUI.exe.config` 文件被设置为了只读；
* 您使用的是其他用户个人文件夹中的执行程序，且在安全设置中 `VimeoDownloadGUI.exe.config` 对您的账户未开放写权限；
* 您的程序路径位于 `Program Files`、`Program Files (x86)` 或 `Windows` 下，Windows 要求对这些文件夹内的文件进行读写的程序需要以管理员权限运行。