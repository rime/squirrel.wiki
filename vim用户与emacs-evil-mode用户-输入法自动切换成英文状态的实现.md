(Kanabiner 在最新的macos seirra 中失效了）
对于Vi用户，迫切希望拥有的一个需求是 切回到Normal状态（命令状态）时输入法自动切换成英文状态<br/>
而我是Emacs+ evil-mode用户,evil-mode 是emacs下模拟Vi操作模式的一个插件，<br/>
在emacs中我有以下代码实现ctrl-g 切回到evil的normal状态<br/>
所以我想要的功能是当我在emacs下按下Ctrl-g时输入法切换成英文态，并且evil切换成normal state(命令模式)<br/>
同时也为Vi 用户提供escape 时切回英文状态的选项
```
(defadvice keyboard-quit (before evil-insert-to-nornal-state activate)
  "C-g back to normal state"
  (when  (evil-insert-state-p)
    (cond
     ((equal (evil-initial-state major-mode) 'normal)
      (evil-normal-state))
     ((equal (evil-initial-state major-mode) 'insert)
      (evil-normal-state))
     ((equal (evil-initial-state major-mode) 'motion)
      (evil-motion-state))
     (t
      (if (equal last-command 'keyboard-quit)
          (evil-normal-state)           ;如果初始化state不是normal ，按两次才允许转到normal state
        (evil-change-to-initial-state)) ;如果初始化state不是normal ，按一次 转到初始状态
      ))))

(global-set-key (kbd "<f18>") 'evil-insert-state) ;mac karabiner用来控制输入法
(define-key isearch-mode-map (kbd "<f18>") 'evil-insert-state) ;详见isearch-pre-command-hook
```

###  需要 配合 [Karabiner](https://github.com/tekezo/Karabiner)   来使用
Karabiner 中[private.xml 相关文档](https://pqrs.org/osx/karabiner/xml.html.en)
只需要在其中加入以下配置
原理是在中文输入法状态按下Ctrl-g 会执行两部操作
##### 按escape 以确保中文输入框是关闭的
##### 切回英文输入法状态
##### 在英文输入法下再一次发送ctrl-g按键事件
以下配置只在 Emacs程序或终端下有效，其他程序不受影响

```
      <item>
      <name>Emacs或终端下按Ctrl-g 切换回英文输入法状态，同时evil-mode切到normal state</name>
      <inputsource_only>CHINESE</inputsource_only>
      <only>EMACS,TERMINAL</only>
      <identifier>remap.chinese_2_english_by_emacs_ctrl_g</identifier>
      <autogen>__KeyToKey__  KeyCode::G, ModifierFlag::CONTROL_L,
      <!-- KeyCode::ESCAPE,          <!-\-避免切换回英文态后，输入框仍然存在-\-> -->
      <!-- KeyCode::VK_CHANGE_INPUTSOURCE_ENGLISH, -->
      KeyCode::SPACE,ModifierFlag::OPTION_L, <!--切换输入法的快捷键,可能你需要改成你的-->
      KeyCode::G, ModifierFlag::CONTROL_L,   <!--进入normal 状态的按键-->
      KeyCode::G, ModifierFlag::CONTROL_L <!--再次确认以进入normal 状态的按键-->
      </autogen>
    </item>

    <item>
      <name>Emacs下按shift 切换回中文输入法状态 ,自动进入 evil-mode insert state</name>
      <inputsource_only>ENGLISH</inputsource_only>
      <only>EMACS</only>
      <identifier>remap.chinese_2_chinese_by_emacs_shift</identifier>
      <autogen>__KeyOverlaidModifier__ KeyCode::SHIFT_L, ModifierFlag::SHIFT_L | ModifierFlag::NONE, KeyCode::SHIFT_L,
      KeyCode::G,ModifierFlag::CONTROL_L, <!--按shift 之前按ctrl-g 取消 emacs中未完成的按键操作-->
      <!-- KeyCode::VK_CHANGE_INPUTSOURCE_ChineseInputMethodSquirrelRime,  -->
      KeyCode::SPACE,ModifierFlag::OPTION_L, <!--切换输入法的快捷键,可能你需要改成你的-->
      KeyCode::F18                           <!--emacs中切回insert状态的键-->
      </autogen>
    </item>


  
  <item>
    <name>Vi或终端下按escape 切换回英文输入法状态 </name>
    <inputsource_only>CHINESE</inputsource_only>
      <only>VI,TERMINAL</only>
    <identifier>remap.chinese_2_english_by_vim_escape</identifier>
    <autogen>__KeyToKey__  KeyCode::ESCAPE,KeyCode::ESCAPE, KeyCode::VK_CHANGE_INPUTSOURCE_ENGLISH,KeyCode::ESCAPE</autogen>
  </item>

```
然后重起Karabiner,并在Kanabiner 配置界面上勾上 (Emacs或终端下按Ctrl-g 切换回英文输入法状态) 选项，启用以上配置即可

另外推荐一个有用的软件，
可以根据当前输入法 在屏幕布上显示不同的颜色，以方便你快速区分当前是哪种输入法
https://pqrs.org/osx/ShowyEdge/index.html.en

我的更多 Karabiner相关配置参见https://github.com/jixiuf/dotfiles/blob/master/mac/Karabiner/private.xml


tips 

在shift 切换中英文的过程中，经常导致squirrel 切到ascii输入英文的状态
故我在default.custom.yaml中加入以下代码以禁用squirrel自身的shift 切换中英文状态
```
patch:
  ascii_composer/switch_key:
    Caps_Lock: commit_code
    Shift_L: noop
    Shift_R: noop
```