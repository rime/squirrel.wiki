#  需要 配合 [Karabiner](https://github.com/tekezo/Karabiner)   来使用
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
然后重新起Karabiner,并在Kanabiner 配置界面上勾上 (Shift_L to Shift_L) 选项，起用以上配置即可