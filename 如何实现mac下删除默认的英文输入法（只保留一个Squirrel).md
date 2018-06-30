此方法在最新版的mac上无效 不必再尝试了


输入法相关的配置在 ~/Library/Preferences/com.apple.HIToolbox.plist中

对此文件的修改需要重启才能生效（在手动修改的过程中 尽量避免切换输入法，切换输入法会导致此文件的改变）

在修改此文件前， 请进行备份，因为改错了有可能导致键盘失灵
尝试一下是否能够完全使用鼠标将备份的文件放回到原来的位置后再做修改

key为AppleEnabledInputSources 下是目前可以使用的输入法列表，

将里面这一段内容去掉之后 默认的英文输入法就去掉了。
```
		<dict>
			<key>InputSourceKind</key>
			<string>Keyboard Layout</string>
			<key>KeyboardLayout ID</key>
			<integer>0</integer>
			<key>KeyboardLayout Name</key>
			<string>U.S.</string>
		</dict>

```
另外确保key 为AppleDefaultAsciiInputSource的内容存在
如果不存在请加入下面这段内容
```
	<key>AppleDefaultAsciiInputSource</key>
	<dict>
		<key>InputSourceKind</key>
		<string>Keyboard Layout</string>
		<key>KeyboardLayout ID</key>
		<integer>0</integer>
		<key>KeyboardLayout Name</key>
		<string>U.S.</string>
	</dict>

```

比如在我的机器上（macos sierra) ~/Library/Preferences/com.apple.HIToolbox.plist内容如下
可以正常工作（只保留了Squirrel)输入法。
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>AppleCurrentKeyboardLayoutInputSourceID</key>
	<string>com.apple.keylayout.US</string>
	<key>AppleDefaultAsciiInputSource</key>
	<dict>
		<key>InputSourceKind</key>
		<string>Keyboard Layout</string>
		<key>KeyboardLayout ID</key>
		<integer>0</integer>
		<key>KeyboardLayout Name</key>
		<string>U.S.</string>
	</dict>
	<key>AppleEnabledInputSources</key>
	<array>
		<dict>
			<key>Bundle ID</key>
			<string>com.googlecode.rimeime.inputmethod.Squirrel</string>
			<key>Input Mode</key>
			<string>com.googlecode.rimeime.inputmethod.Squirrel</string>
			<key>InputSourceKind</key>
			<string>Input Mode</string>
		</dict>
		<dict>
			<key>Bundle ID</key>
			<string>com.googlecode.rimeime.inputmethod.Squirrel</string>
			<key>InputSourceKind</key>
			<string>Keyboard Input Method</string>
		</dict>
		<dict>
			<key>Bundle ID</key>
			<string>com.apple.PressAndHold</string>
			<key>InputSourceKind</key>
			<string>Non Keyboard Input Method</string>
		</dict>
	</array>
	<key>AppleInputSourceHistory</key>
	<array>
		<dict>
			<key>Bundle ID</key>
			<string>com.googlecode.rimeime.inputmethod.Squirrel</string>
			<key>Input Mode</key>
			<string>com.googlecode.rimeime.inputmethod.Squirrel</string>
			<key>InputSourceKind</key>
			<string>Input Mode</string>
		</dict>
	</array>
	<key>AppleSelectedInputSources</key>
	<array>
		<dict>
			<key>Bundle ID</key>
			<string>com.apple.PressAndHold</string>
			<key>InputSourceKind</key>
			<string>Non Keyboard Input Method</string>
		</dict>
		<dict>
			<key>Bundle ID</key>
			<string>com.googlecode.rimeime.inputmethod.Squirrel</string>
			<key>Input Mode</key>
			<string>com.googlecode.rimeime.inputmethod.Squirrel</string>
			<key>InputSourceKind</key>
			<string>Input Mode</string>
		</dict>
	</array>
</dict>
</plist>
```
另外我在 squirrel.custom.yaml中加入(这个可能不是必须的，未完全测试）
```
patch:
  us_keyboard_layout: true

```

另外提供一个工具可能用得着
https://github.com/myshov/xkbswitch-macosx
几个参考
http://apple.stackexchange.com/questions/44921/how-to-remove-or-disable-a-default-keyboard-layout

http://apple.stackexchange.com/questions/44913/make-a-custom-keyboard-layout-the-system-default-even-for-the-login-screen?noredirect=1&lq=1

http://apple.stackexchange.com/questions/108622/os-x-10-9-deleting-keyboard-input-sources?noredirect=1&lq=1
