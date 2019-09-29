# 命令行参数详解

## 命令行参数一览

```
  -d, --download                        Download the Vimeo video.
                                        If this option is defined, '--list-formats' will be ignored.

  --no-merge                            Keep temporary video and audio segments, do not merge into one media file.
                                        If this option is defined, '--output' and '--merger' will be ignored.

  --merger=mergerName                   (Default: ffmpeg) Define the video merger name. Supported values are 'ffmpeg'
                                        and 'mkvmerge'.
                                        If not defined or given a wrong value, ffmpeg will be used as the merger.

  -l, --list-formats                    List all video and audio formats available for download.

  -o outputFile, --output=outputFile    (Default: output.mp4) Define the output file name.

  --override                            Override the output and temporary file if exists.
                                        If this option is defined, '--no-override' will be ignored.

  --no-override                         Do not override the output and temporary file if exists.
                                        If neither '--override' nor '--no-override' is defined and the output file
                                        exists, the program will ask if user would override the file or not.

  --video=videoId                       Define the video format id. The format id can be found from format list.
                                        If not defined or given a wrong value, the highest quality format will be
                                        downloaded.

  --audio=audioId                       Define the audio format id. The format id can be found from format list.
                                        If not defined or given a wrong value, the highest quality format will be
                                        downloaded.

  -t threadNum, --threads=threadNum     (Default: 4) Define the download thread's number.

  --proxy=proxy                         (Default: system) Define the proxy to be used for download. You can use 'none',
                                        'system' or url formatted proxy definition.
                                        Currently supported proxy types are 'http' and 'socks'(SOCKS v5).
                                        If not defined or use 'system', the environment variable or system setting will
                                        be applied.
                                        If 'none' is defined, the system proxy will be bypassed.

  --timeout                             (Default: 60) Define the HTTP request timeout in seconds.

  --retry                               (Default: 3) Define the maximum retry time when segment download fails.

  --help                                Display this help screen.

  --version                             Display version information.
```

## 执行操作相关

### --help 和 --version

显示帮助信息与版本号。

### --download

简写为 -d，指示 VimeoDownload 应执行下载命令。

### --list-formats

简写为 -l，指示 VimeoDownload 应执行显示视频信息命令。如指定该选项则所有与下载有关的选项将全部被忽略。

如果既没有指定 -d 又没有指定 -l，则程序报错。

## 视频合并相关

### --output

简写为 -o，指定输出文件的文件名。接受相对路径和绝对路径。如果不指定则默认值为（当前路径下的）output.mp4。

### --no-merge

指示下载完毕后不要合并所下载的音视频文件到一个文件中。如果您的机器上既没有 ffmpeg 又没有 mkvmerge，请指定此选项。

此选项指定后将会忽略 -o 和 --merger 中的设置，所下载的音频分段和视频分段将始终保存在当前路径下以视频 ID 命名的文件夹中，其中视频分段的扩展名为 .m4v，音频分段的扩展名为 .m4a。

### --merger

指示用于音视频合并的外部程序的名称。目前只支持 `ffmpeg` 和 `mkvmerge` 两个值，默认为 `ffmpeg`，如果指定其他值则执行时用默认值替代。请确保系统中存在所指定的合并程序，且程序执行路径位于系统的 `PATH` 环境变量中。

验证方法：在任意目录下直接执行 `ffmpeg` 或 `mkvmerge`，如出现版本号则表示配置正确。

## 媒体格式相关

### --video

指定视频的格式 ID。视频格式 ID 可通过 -l 获得。请参见[快速入门](https://github.com/djjsdtc/VimeoDownload/wiki/Getting-started)中的示例。

### --audio

指定音频的格式 ID。音频格式 ID 可通过 -l 获得。请参见[快速入门](https://github.com/djjsdtc/VimeoDownload/wiki/Getting-started)中的示例。

## 文件覆盖相关

### --override

如果目标文件已存在则覆盖。该选项可用于自动化脚本中。

注意：“目标文件”包含的范围为**最终输出文件**和**中途生成的音视频片段文件**，因此即便指定 --no-merge，该选项也仍然适用。

### --no-override

如果目标文件已存在则不覆盖。该选项可用于自动化脚本中。“目标文件”包含的范围与 --override 一致。

如果既没有指定 --override 也没有指定 --no-override，则程序为交互模式，如果目标文件已存在则会要求用户手动确认是否覆盖。

## 网络配置相关

### --proxy

指定程序运行时所用的代理服务器。

如果不使用代理服务器，请指定 `none`。此时即便系统设置中存在代理设置，VimeoDownload 也将忽略。

如果保持与系统设置一致，请指定 `system`。此选项为默认值。

如果要指定代理服务器，请使用 URL 格式指定。目前支持 HTTP 和 SOCKS5 两种代理，举例如下：  
指定 HTTP 代理：`--proxy "http://127.0.0.1:1081"`  
指定 SOCKS5 代理：`--proxy "socks://127.0.0.1:1080"`

注意：使用 `system` 时，如果环境变量中存在代理服务器设置（名为 `http_proxy` 的环境变量），则其将优先于系统全局设置生效。请参见[快速入门](https://github.com/djjsdtc/VimeoDownload/wiki/Getting-started)中的示例。

### --threads

简写为 -t，指定下载时使用的线程数。默认值为4。

线程数指的是同时下载各个分段的数量。线程数越大，下载速度可能（不一定）越快，但过大的线程数设置可能会导致您的 IP 被服务器临时封禁。另外，原则上不应该使用超过计算机逻辑处理器（逻辑线程）数量的线程数。Windows 用户可在任务管理器的性能页查看自己 CPU 的逻辑处理器数量。

### --timeout

指定接收数据的超时时间，单位为秒。默认值为 60。在较差的网络环境中可以尝试增大该数值。

### --retry

指定下载失败时重试的次数。默认值为3。在超过指定次数的重试仍然失败时程序将报错退出。在较差的网络环境中可以尝试增大该数值。