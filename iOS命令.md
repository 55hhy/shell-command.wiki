## Mac 安装
### 1. 安装HomeBrew 
<p><code>ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"</code></p>
<p>参考：http://brew.sh/</p>

### 2. 终端执行如下命令 
<p>2.1 brew install libimobiledevice</p>
<p>2.2 brew install Caskroom/cask/osxfuse</p>
<p>2.3 brew install ifuse</p>
<p>2.4 brew install ideviceinstaller</p>

<p>openSUSE13.2 安装</p>
<p>http://download.opensuse.org/repositories/home:/FunkyM:/iOS/openSUSE_13.1/ios-device-support.ymp</p>
<p>http://download.opensuse.org/repositories/home:/FunkyM:/iOS/openSUSE_13.2/ios-device-support.ymp</p>

<p>openSUSE命令执行有问题的话，先重启系统，执行</p>
<p>idevicepair unpair</p>
<p>idevicepair pair</p>

<p>1.打印app列表</p>
<p>ideviceinstaller -l</p>

<p>2.选择要导出的appid，如com.youku.YouKu</p>

<p>3. 打包并导出app到指定文件夹</p>
<p>ideviceinstaller -a com.tencent.xin -o copy=~</p>
<p>导出成功会看到</p>
<p>Archive - Complete</p>
<p>Copying 'ApplicationArchives/com.youku.YouKu.zip' --> '/Users/Travel/Desktop/idevice/com.youku.YouKu.ipa'... DONE.</p>

<p>4.删除设备上的APP</p>
<p>ideviceinstaller -U com.youku.YouKu</p>

<p>5.安装App</p>
<p>ideviceinstaller -i /home/aaron/com.youku.YouKu.ipa</p>

<p>6. 访问沙盒 ifuse -u f93f5ade2ab2838d051e9e3479bd4ef5666c3a78 --container com.travel.chu.icsdk ~/Desktop/sandbox</p>


<p>1. 功能例子</p>
<p>1.1 获取 UDID</p>
<p>idevice_id -l</p>
<p>1.2 截屏并保存到当前目录</p>
<p>ideviceimagemounter ./DeveloperDiskImage.dmg ./DeveloperDiskImage.dmg.signature // 打开文件访问</p>
<p>idevicescreenshot -u f93f5ade2ab2838d051e9e3479bd4ef5666c3a78</p>
<p>1.3 重启设备</p>
<p>idevicediagnostics restart</p>
<p>1.4 安装APP</p>
<p>ideviceinstaller -i /Users/aaron/书香苏州_20150104.ipa</p>
<p>1.5 卸载APP</p>
<p>ideviceinstaller -U ideviceinstaller -U com.szsmk.bookofsuzhou </p>
<p>此处注意在Ubuntu上基于libimobiledevice4，需使用(小写u)ideviceinstaller -u com.test.app</p>
<p>1.6 获取APP列表及APP信息</p>
<p>ideviceinstaller -l</p>
<p>1.7 获取设备信息</p>
<p>ideviceinfo</p>

<p>31824949d15de007d24633be0e33a61228a764c0 iPhone 6</p>
<p>9e58d623c1ecda61a1bf8b239924cb004fa825da iPhone 4s</p>
<p>f93f5ade2ab2838d051e9e3479bd4ef5666c3a78 iPad 2</p>

<p>获取日志</p>
<p>idevicesyslog > log.txt &</p>

<p> 遇到的坑：使用命令时提示：</p>

<p>ideviceinstaller fails with “Could not connect to lockdownd. Exiting.”</p>

<p>解决方法：卸载重装</p>

<p>brew uninstall ideviceinstaller</p>
<p>brew uninstall libimobiledevice</p>
<p>brew install --HEAD libimobiledevice</p>
<p>brew link --overwrite libimobiledevice</p>
<p>brew install ideviceinstaller</p>
<p>brew link --overwrite ideviceinstaller</p>