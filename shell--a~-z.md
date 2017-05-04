* -a FILE 文件存在则为真
* -f FILE 文件存在且是一个普通文件则为真
* -r FILE 文件存在且是可读的则为真
* -s FILE 文件存在且大小不为0的则为真
* -w FILE 文件存在且是可写的则为真
* -x FILE 文件存在且是可执行的则为真
* ===================================
* -z STRING “STRING”的长度为零则为真
* [STRING1 == STRING2] 如果2个字符串相同则为真
* [STRING1 != STRING2]
* [STRING1 < STRING2]
* [STRING1 > STRING2]