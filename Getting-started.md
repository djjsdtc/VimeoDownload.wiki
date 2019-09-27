# 快速入门

本节演示用户最经常使用到的用法，如需关于其他功能的参考信息，请参见[命令行参数详解](https://github.com/djjsdtc/VimeoDownload/wiki/Command-line-arguments)。

## 最简单的下载方式

``` dos
dotnet ./VimeoDownload.dll -d "https://skyfire.vimeocdn.com/test1/342688958/sep/video/test2/master.json?base64_init=1"
```

执行该命令后将解析给定地址对应的视频，并将该视频能达到的最高清晰度下载到当前目录，输出文件为 `output.mp4`。
如果当前目录下已存在名为 `output.mp4` 的文件，则程序会提示：

``` dos
File output.mp4 already exists. Override? (y/n):
```

此时输入 `y`（不区分大小写，下同）程序将覆盖 `output.mp4` 文件，而输入 `n` 则直接退出，不会下载并覆盖该文件。

## 指定输出文件名

``` dos
dotnet ./VimeoDownload.dll -d "https://skyfire.vimeocdn.com/test1/342688958/sep/video/test2/master.json?base64_init=1" -o "d:\test123.mp4"
```

执行该命令后将解析给定地址对应的视频，并将该视频能达到的最高清晰度下载到 `d:\test123.mp4` 文件中。如果目标文件已存在，则会询问是否覆盖。

## 使用代理服务器

``` dos
dotnet ./VimeoDownload.dll -d "https://skyfire.vimeocdn.com/test1/342688958/sep/video/test2/master.json?base64_init=1" --proxy "http://127.0.0.1:1081"
```

执行该命令后视频解析和下载时将使用地址为 `127.0.0.1`，端口为 `1081` 的 HTTP 代理服务器进行下载。

也可以不在执行参数中指定代理服务器，而在系统设置（如 Windows 中的 Internet Explorer 选项）或环境变量中设置代理服务器。例如，您也可以在执行本程序前执行以下命令来设置代理服务器：

``` dos
set http_proxy=http://127.0.0.1:1081
```

注：该命令为 Windows 下设置环境变量的命令，其他操作系统会有所区别，如在 Linux Bash 中为：

``` bash
export http_proxy=http://127.0.0.1:1081
```

## 指定视频清晰度

在指定视频清晰度前，首先要获取各清晰度对应的 ID：

``` dos
dotnet ./VimeoDownload.dll -l "https://skyfire.vimeocdn.com/test1/342688958/sep/video/test2/master.json?base64_init=1"
```

执行该命令后系统会输出该视频所有可用的音质、画质及其对应的 ID，如下所示：

``` dos
Downloading metadata...
Video length: 00:01:08.9670000
Available video formats:
clip id        codec   resolution     framerate
1370247036     avc1    3840x2160      30fps
1370247037     avc1    2560x1440      30fps
1370247034     avc1    1920x1080      30fps
1370247039     avc1    1280x720       30fps
1370247040     avc1    960x540        30fps
1370247038     avc1    640x360        30fps
1370247042     avc1    426x240        30fps

Available audio formats:
clip id        codec   bitrate
1370247040     mp4a    102kbps
1370247042     mp4a    51kbps
```

接下来可以在下载时使用 `--video` 参数指定视频清晰度，或用 `--audio` 参数指定音频清晰度。例如，要下载 1080p 30fps 的视频（音频保持最高音质不变），则使用如下命令：

``` dos
dotnet ./VimeoDownload.dll -d "https://skyfire.vimeocdn.com/test1/342688958/sep/video/test2/master.json?base64_init=1" --video 1370247034
```