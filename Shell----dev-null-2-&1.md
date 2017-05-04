## 1. 文件描述符
### 当执行shell命令时，会默认打开3个文件，每个文件有对应的文件描述符来方便我们使用：
<table>
<thead>
<tr>
<th>类型</th>
<th>文件描述符</th>
<th>默认情况</th>
<th>对应文件句柄位置</th>
</tr>
</thead>
<tbody>
<tr>
<th>标准输入(Standard Input)</th>
<th>0</th>
<th>从键盘获得输入</th>
<th>/proc/slef/fd/0</th>
</tr>
</tbody>
<tbody>
<tr>
<th>标准输出(Standard Output)</th>
<th>1</th>
<th>输出到屏幕（即控制台）</th>
<th>/proc/slef/fd/1</th>
</tr>
</tbody>
<tbody>
<tr>
<th>错误输出(Error Output)</th>
<th>2</th>
<th>输出到屏幕（即控制台）</th>
<th>/proc/slef/fd/2</th>
</tr>
</tbody>
</table>

## 2. 输出重定向基本命令
<table>
<thead>
<tr>
<th>命令</th>
<th>介绍</th>
</tr>
</thead>
<tbody>
<tr>
<th>command >filename</th>
<th>把标准输出追加到文件中</th>
</tr>
</tbody>
<tbody>
<tr>
<th>command 1 >filename</th>
<th>同上</th>
</tr>
</tbody>
<tbody>
<tr>
<th>command >>filename</th>
<th>把标准输出追加到文件中</th>
</tr>
</tbody>
<tbody>
<tr>
<th>command 1 >>filename</th>
<th>同上</th>
</tr>
</tbody>
<tbody>
<tr>
<th>command 2>filename</th>
<th>把错误输出重定向到新文件中</th>
</tr>
</tbody>
<tbody>
<tr>
<th>command 2>>filename</th>
<th>把错误输出追加到文件中</th>
</tr>
</tbody>
</table>

## 3. 输入重定向
<table>
<thead>
<tr>
<th>命令</th>
<th>介绍</th>
</tr>
</thead>
<tbody>
<tr>
<th>command <filename</th>
<th>以filename文件作为标准输入</th>
</tr>
</tbody>
<tbody>
<tr>
<th>command 0 <filename</th>
<th>同上</th>
</tr>
</tbody>
<tbody>
<tr>
<th>command <<filename</th>
<th>把标准输入中读入，直到遇到delimiter分隔符</th>
</tr>
</tbody>
</table>

## 4. 高级用法
### 4.1 >dev/null
将标准输出1重定向到/dev/null中。/dev/null代表linux的空设备文件，所有往这个文件里面写入的内容都会丢失，俗称“黑洞”。那么执行了>/dev/null之后，标准输出就会不再存在，没有任何地方能够找到输出的内容。
### 4.2 2>&1
这个命令用到了重定向绑定，采用&可以将两个输出绑定在一起。这条命令的作用是错误输出和标准输出同用一个文件描述符，说人话就是错误输出将会和标准输出到同一个地方。
### 4.3 >/dev/null 2>&1
Linux在执行shell命令之前，就会确定好所有的输入输出位置，并且从左到右依次执行重定向命令，所以>/dev/null 2>&1的作用是让标准输出重定向到/dev/null中（丢弃标准输出），然后错误输出由于重用了标准输出的描述符，所以错误输出也被定向到了/dev/null中，错误输出同样也被丢弃了。执行了这条命令之后，该条shell命令将不会输出任何信息到控制台，也不会有任何信息输出到文件中。
### 4.4 >/dev/null 2>&1 VS 2>&1 >/dev/null
<table>
<thead>
<tr>
<th>命令</th>
<th>标准输出</th>
<th>错误输出</th>
</tr>
</thead>
<tbody>
<tr>
<th>>/dev/null 2>&1</th>
<th>丢弃</th>
<th>丢弃</th>
</tr>
</tbody>
<tbody>
<tr>
<th>2>&1 >/dev/null</th>
<th>丢弃</th>
<th>屏幕</th>
</tr>
</tbody>
</table>

### 4.5 ls a.txt b.txt >out 2>out
这种写法，标准输出和错误输出会抢占out文件的管道，所以可能会导致输出内容出现丢失、覆盖等情况。而且由于out文件被打开了两次，两个文件描述符会抢占性的往文件中输出内容，所以整体IO效率不如>/dev/null 2>&1来得高。
### 4.6 nohup结合
<p>我们经常用nohup command & 命令形式来启动一些后台程序，比如一些java服务：</p>
<p><code>#nohup java -jar xxxx.jar &</code></p>
<p>为了不让一些执行信息输出到控制台（前台），会加上刚才提到的>/dev/null 2>&1命令来丢弃所有的输出：</p>
<p><code>#nohup java -jar xxxx.jar >/dev/null 2>&1 &</code></p>