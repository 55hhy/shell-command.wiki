<p>;分号(Command separator):连续指令功能<code>cd ~/backup; mkdir startup; cd ~/startup/.</code></p>
<p>;;连续分号(Terminator):专用在case的选项</p>
<p><code>case "$fop" inhelp) echo "Usage: Command -help -version filename";; version) echo "version 0.1";;esac</code></p>
<p>`command`倒引号(backticks)</p>
<p><code>fdv=`date +%F`; echo\"Today $fdv"</code></p>
<p>这组符号与先前的 [] 符号，基本上作用相同，但她允许在其中直接使用 || 与&& 逻辑等符号。 </p>