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

  URL (pos. 0)                          Required. The master.json metafile URL of the video to download.
```