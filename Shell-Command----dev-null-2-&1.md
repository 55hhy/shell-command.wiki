###文件描述符
当执行shell命令时，会默认打开3个文件，每个文件有对应的文件描述符来方便我们使用：
| 类型 | 文件描述符 | 默认情况 | 对应文件句柄位置 |
| 标准输入(Standard Input) | 0 | 从键盘获得输入 | /proc/slef/fd/0 |
| 标准输出(Standard Output) | 1 | 输出到屏幕（即控制台） | /proc/slef/fd/1 |
| 错误输出(Error Output) | 2 | 输出到屏幕（即控制台） | /proc/slef/fd/2 |


