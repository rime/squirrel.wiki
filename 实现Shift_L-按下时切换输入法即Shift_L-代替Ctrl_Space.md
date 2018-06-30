
### 想要实现的功能 按下shift 来切换中英文状态
理想的情况是 mac 只保留一个Squirrel 输入法，用Squirrel 中的功能（shift切换中英文状态）<br/>
现实的情况是 mac 不允许删除默认的 英文输入法，且默认某些Application输入法状态是系统默认的英文<br/>
所以有时实现切换中英文会变得很繁琐 （系统英文态<---> Squirrel英文态<---->Squirrel中文态)

解决方案 不使用 Squirrel英文态，但是依然想用Shift_L 来切换中英文状态<br/>
（系统英文态<---->Squirrel中文态)

###  需要 配合 https://github.com/tekezo/Karabiner-Elements

~/.config/karabiner/karabiner.json 示例

里面写了4个规则,
英文状态切换left_shift 激活rime
中文状态下left_shift 激活系统英文
英文状态下emacs里 按left_shift ,激活rime ,同时执行shell来切换成insert-state下 “open -g hammerspoon://emacs_evil_insert_state”
中文状态下emacs里按下ctrl-g 则触发ctrl-g按键的时候 激活英文输入法，（我在emacs下ctrl-g会回到evil-normal-state)


```
{
   "global" : {
      "show_in_menu_bar" : true,
      "check_for_updates_on_startup" : true,
      "show_profile_name_in_menu_bar" : false
   },
   "profiles" : [
      {
         "selected" : true,
         "devices" : [],
         "simple_modifications" : [],
         "virtual_hid_keyboard" : {
            "caps_lock_delay_milliseconds" : 0,
            "keyboard_type" : "ansi",
            "country_code" : 0
         },
         "complex_modifications" : {
            "parameters" : {
               "basic.to_delayed_action_delay_milliseconds" : 500,
               "basic.to_if_held_down_threshold_milliseconds" : 500,
               "basic.simultaneous_threshold_milliseconds" : 50,
               "basic.to_if_alone_timeout_milliseconds" : 1000
            },
            "rules" : [
               {
                  "manipulators" : [
                     {
                        "from" : {
                           "modifiers" : {
                              "optional" : [
                                 "any"
                              ]
                           },
                           "key_code" : "left_shift"
                        },
                        "to_if_alone" : [
                           {
                              "key_code" : "escape"
                           },
                           {
                              "select_input_source" : {
                                 "language" : "en",
                                 "input_source_id" : "^com\\.apple\\.keylayout\\.US$"
                              }
                           }
                        ],
                        "type" : "basic",
                        "conditions" : [
                           {
                              "type" : "input_source_if",
                              "input_sources" : [
                                 {
                                    "language" : "zh-Hans"
                                 }
                              ]
                           }
                        ],
                        "to" : [
                           {
                              "key_code" : "left_shift"
                           }
                        ],
                        "description" : "按 left_shift 切换系统英文和 RIME 输入法"
                     },
                     {
                        "from" : {
                           "modifiers" : {
                              "optional" : [
                                 "any"
                              ]
                           },
                           "key_code" : "left_shift"
                        },
                        "to_if_alone" : [
                           {
                              "select_input_source" : {
                                 "language" : "zh-Hans",
                                 "input_source_id" : "^im\\.rime\\.inputmethod\\.Squirrel\\.Rime$"
                              }
                           }
                        ],
                        "type" : "basic",
                        "conditions" : [
                           {
                              "type" : "input_source_if",
                              "input_sources" : [
                                 {
                                    "language" : "en"
                                 }
                              ]
                           },
                           {
                              "bundle_identifiers" : [
                                 "^org\\.gnu\\.Emacs$",
                                 "^org\\.gnu\\.AquamacsEmacs$",
                                 "^org\\.gnu\\.Aquamacs$"
                              ],
                              "type" : "frontmost_application_unless"
                           }
                        ],
                        "description" : "按 left_shift 切换RIME 输入法",
                        "to" : [
                           {
                              "key_code" : "left_shift"
                           }
                        ]
                     },
                     {
                        "from" : {
                           "key_code" : "left_shift",
                           "modifiers" : {
                              "optional" : [
                                 "any"
                              ]
                           }
                        },
                        "type" : "basic",
                        "to_if_alone" : [
                           {
                              "select_input_source" : {
                                 "input_source_id" : "^im\\.rime\\.inputmethod\\.Squirrel\\.Rime$",
                                 "language" : "zh-Hans"
                              }
                           },
                           {
                              "shell_command" : "open -g hammerspoon://emacs_evil_insert_state"
                           }
                        ],
                        "conditions" : [
                           {
                              "type" : "input_source_if",
                              "input_sources" : [
                                 {
                                    "language" : "en"
                                 }
                              ]
                           },
                           {
                              "type" : "frontmost_application_if",
                              "bundle_identifiers" : [
                                 "^org\\.gnu\\.Emacs$",
                                 "^org\\.gnu\\.AquamacsEmacs$",
                                 "^org\\.gnu\\.Aquamacs$"
                              ]
                           }
                        ],
                        "description" : "emacs按 left_shift 切换RIME 输入法",
                        "to" : [
                           {
                              "key_code" : "left_shift"
                           }
                        ]
                     },
                     {
                        "type" : "basic",
                        "conditions" : [
                           {
                              "input_sources" : [
                                 {
                                    "language" : "zh-Hans"
                                 }
                              ],
                              "type" : "input_source_if"
                           },
                           {
                              "bundle_identifiers" : [
                                 "^org\\.gnu\\.Emacs$",
                                 "^org\\.gnu\\.AquamacsEmacs$",
                                 "^org\\.gnu\\.Aquamacs$"
                              ],
                              "type" : "frontmost_application_if"
                           }
                        ],
                        "to" : [
                           {
                              "key_code" : "g",
                              "modifiers" : [
                                 "left_control"
                              ]
                           },
                           {
                              "select_input_source" : {
                                 "input_source_id" : "^com\\.apple\\.keylayout\\.US$",
                                 "language" : "en"
                              }
                           }
                        ],
                        "description" : "emacs按 ctrl-g 切换english 输入法",
                        "from" : {
                           "key_code" : "g",
                           "modifiers" : {
                              "mandatory" : [
                                 "control"
                              ],
                              "optional" : [
                                 "caps_lock"
                              ]
                           }
                        }
                     }
                  ],
                  "description" : "按 left_shift 切换系统英文和 RIME 输入法"
               }
            ]
         },
         "name" : "Default profile"
      }
   ]
}

```
然后重起Karabiner,并在Kanabiner 配置界面上勾上 (Shift_L to Shift_L) 选项，启用以上配置即可