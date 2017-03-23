[Edit]: Karabiner  在最新版的macos sierra上没法用了， 下面的功能对最新的macos sierra不再有效

### 想要实现的功能 按下shift 来切换中英文状态
理想的情况是 mac 只保留一个Squirrel 输入法，用Squirrel 中的功能（shift切换中英文状态）<br/>
现实的情况是 mac 不允许删除默认的 英文输入法，且默认某些Application输入法状态是系统默认的英文<br/>
所以有时实现切换中英文会变得很繁琐 （系统英文态<---> Squirrel英文态<---->Squirrel中文态)

解决方案 不使用 Squirrel英文态，但是依然想用Shift_L 来切换中英文状态<br/>
（系统英文态<---->Squirrel中文态)

###  需要 配合 [Karabiner](https://github.com/tekezo/Karabiner)   来使用
Karabiner 中[private.xml 相关文档](https://pqrs.org/osx/karabiner/xml.html.en)
只需要在其中加入以下配置

```
  <item>
    <name>Shift_L to Shift_L</name>
    <appendix> + When you type Shift_L only,change to previous system input method</appendix>
    <appendix>Shift_L == (Ctrl-Space)</appendix>
    <identifier>private.change_input_source_to_squirrel.Rime</identifier>
    <autogen>__KeyOverlaidModifier__ KeyCode::SHIFT_L, ModifierFlag::SHIFT_L | ModifierFlag::NONE, KeyCode::SHIFT_L, KeyCode::SPACE,ModifierFlag::CONTROL_L</autogen>
  </item>

```
然后重起Karabiner,并在Kanabiner 配置界面上勾上 (Shift_L to Shift_L) 选项，启用以上配置即可