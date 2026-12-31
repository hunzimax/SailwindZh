# Sailwind 简体中文汉化 使用说明

作者：Hunzimax 和 DeepSeek V4.1 Flash 1214  
文档版本：1.0.0  
适用补丁版本：1.0.0  
适配游戏版本：1.0.7

## 一、简介

SailwindZh 是一款针对游戏《Sailwind》的非官方汉化补丁，其内容涵盖游戏界面、物品、船只与船帆、地名、任务与对话，以及 6 张地图和航海、导航、食物手册。

本补丁永久免费发布，禁止任何形式的付费售卖或商业倒卖。如果你为它付过费，说明你遇到了二次倒卖。

主要特点：

- 安装包为单一 `SailwindZh` 文件夹，安装、回退和问题报告都在文件夹内完成。
- 不需要额外安装 BepInEx；已有 BepInEx 或其它模组时会沿用现有环境。
- 只翻译游戏本体内容，不翻译其它模组新增的文字。
- 不修改游戏本体程序文件，也不修改存档。

## 二、安装方法

0. 点击屏幕右侧的 Release 按钮，找到最新版本的补丁并下载。
1. 完全退出 Sailwind。
2. 将压缩包里的 `SailwindZh` 文件夹解压到 `Sailwind.exe` 所在目录，使目录结构变成下面这样：

   ```text
   Sailwind.exe 所在目录/
   ├─ Sailwind.exe
   ├─ Sailwind_Data/
   └─ SailwindZh/
      ├─ install.bat    ← 安装汉化
      ├─ rollback.bat   ← 回退汉化
      └─ report.bat     ← 生成问题报告
   ```

3. 打开 `SailwindZh` 文件夹，双击 `install.bat`。
4. 等待窗口提示“安装完成”，然后从 Steam 正常启动游戏即可。

安装说明：

- 请保持 `SailwindZh` 文件夹完整，不要只把里面的文件单独拖进游戏根目录。
- 被替换的原版文件会备份到游戏目录下的 `SailwindZh_backup` 文件夹，回退时会用到，请勿手动删除。
- 如果当前游戏版本不是 1.0.7，安装脚本会先提醒并询问是否继续；选择继续后汉化仍可运行，但可能出现漏翻或显示异常。

## 三、游戏内说明

安装完成后无需额外设置，启动游戏即自动生效。

- 游戏界面、物品、船名、帆、地名、任务与对话等文本会显示为中文。
- 6 张地图以及航海手册、导航手册、食物手册已替换为中文版本。
- 中文字体、数字和英文样式已做适配，尽量保持与原版一致的排版。

## 四、回退与卸载

如需暂时停用汉化或排查问题：

1. 完全退出游戏。
2. 打开 `SailwindZh` 文件夹，双击 `rollback.bat`。
3. 等待窗口提示“回退完成”。

回退会恢复安装前被替换的文件，并移除汉化插件与配置，同时保留存档、其它模组和 BepInEx 公共底座。回退完成后，`SailwindZh` 文件夹可再次用于安装；不再需要时可手动删除该文件夹，游戏目录下的 `SailwindZh_backup` 备份文件夹会在回退成功时自动清理。

请使用本补丁自带的 `rollback.bat` 回退，不要使用其它来源的卸载脚本。

## 五、问题反馈

遇到漏翻、文字错位、字体异常、闪退或与其它模组冲突时，请按下面步骤反馈：

1. 确认使用的是最新补丁版本，并记录当前游戏版本。
2. 完全退出游戏后，打开 `SailwindZh` 文件夹，双击 `report.bat`。
3. 程序会在桌面生成一个 `SailwindZh_report_日期时间.txt` 报告文件。
4. 前往本补丁的 GitHub 仓库，在 Issues 页面新建一条反馈，把报告 txt 的全部内容复制粘贴进去。

反馈时请尽量说明：

- 问题出现在哪个界面或哪个位置；
- 当时正在进行什么操作；
- 实际看到的现象，以及期望看到的内容；
- 是否同时安装了其它模组；
- 如果方便，请附上截图。

报告 txt 已经做了长度压缩，可以直接粘贴到 GitHub 评论区；报告中不包含存档文件，可以放心公开。请不要修改报告内容。

## 六、兼容性与注意事项

- 本补丁适配 Sailwind 1.0.7。游戏后续更新后通常仍可继续运行，但可能出现新的未翻译文本或显示异常；安装时和报告中都会提示版本适配情况。
- 可以与常见 BepInEx 模组共存；已有 BepInEx 时，本补丁不会覆盖或删除其它模组的文件与配置。
- 如果安装中途失败，安装程序会尝试自动还原；若仍无法恢复，请重新运行 `rollback.bat` 或到 GitHub 反馈。

【顺风相送】

```text
                                                                            ,`
                                                                       <0#8&&&WW*Z
                                                                  .zM@BW#a*#MWo0O1<-
                                                              'La*MWW#QIz@B8%*r
                                                       z#$$*I jo*q0[   nmk8d|
                                                       nW&8*r         m%%@Lx**88*U?
                                         UQpt          /ho#a'       #W%%%$$$$@B%B%hho1
                                          fkomdL  )dZ: 1pw0U      Y**#WWMZ+   rM%&b0Qx
                                           UdbZ,  xqJ  1mZZr    X%o8M,        Jdbhhah"
                                           UOmp?  tXx  I({f{   ;W%bk          OdkdOM,
                                           ]Qmp{   Lu  ~LLC(   |$$$0  ](jt   +a#kbpa
                                           1qqm}  _Cn  ;J0Ji   p$$$$$$$@dz{  z&ddakQ
                                           :JYL-  :rL.  ZQx    *$$$$kv       )0Y0OQ(
                                            jv]   ;-J,  ZwC!   L*#&W(   ,l   <QWQZU,
                                           lUUm_  tLmI  ddv-   Xp*$$#bo$%qi  (Maa#f
                                           ~pkq}  \b*] 'vXct   Y%@$8OOu      +Waokr
                                           _qkhr  Q8#1  zpn<   [%B%W`        -*#oa0
                                           1cakv  qaor  ~kpQ.  |8@%k` ,0Bob#|vohqOC
                                           zWd0\   {rY  0**a   J&$8k$kW%B8aL0*kdQj|
                                           Y&bmx        OW*p.    p@oWnkdJ    <baqZU
                                          +daaL-       z$#qm?      xMQ        _CvO1
                                          naa*X<        dhbOU    ,Q(      I-(_
                                           Y*k/          qoaw   ^*WQ! ^[  [uZdMkbz}
                                                          ;zpI  Xao$%x       zdpdpppJ
                                                                ]*&8Uu     '[}Jkpq#Wu
                                                                      Icdk#X;   ~]1
                                                                  ?UMmkqqbdbpL
                                                            .<rjf{i<^''{M8WoowQ
                                                         JQzXwp         Q#*dQ0p.
                                                     /bo*MWUl   :!     iahdpmv
                                                 ~k##qQh8(  }qWdhom+   j8dpQ^
                                          tu:            ~Lka#oJ'      xbLv
                                           tpL?      jao&$$M%1  'ZU   'mY{:
                                           !Yow\      :X$B&MkInW&o#&0 <hOU
                                            >O0Q,         ra*Ww)>0WWh^jbLr
                                             |Qx     ,  aW@%?   mah]  (p0<
                                           ]0Uz!   ik8&MC w(  UMZu     YL;          :
                                           ,jZr,    B8W   Z{C&$$ki     zJ\          ;L
                                            /xf     CW%%v(W$Bd)        Un\          "p<
                                            ];1      'd@$$&0   *aoaZ   fhbl          aj
                                           "-L1        pa*8\  #%$$@%m  ]ZpJ          ka~
                                          1Q0Z!         (B@%%8%%%%$$k! lOkp>         jan
                                         )@p|<      XoM&8%B%@wt:(m00Y>  /a*k(        ~aaC
                                         QWwr      {d8&&&&Z>     fZJ;    _qhpn       _ppdBX
                                         O0q}      IZ0fi                  lkoqf      t#8b*$8p
                                          []                                |b&aqkc  o$&b&%%8kl
                                                                              0#%$M&8$$%%B@@8Q}
                                                                                 )dM%$$$@BMaf
                                                                                        ^
                                              " UCt                         <<
                                            '&BB@#oO                   }Zbadh*B$Bq"
                                              W%%##z;              (QZhhOqYY$$$BB88M|
                                              |WW**u            Xo#qC)      \Wkb*YO&#O
                                              _MB8&B*u\^       mWmx         Q##ahOaB*
                                             !h@@B%8kd#Ma: }bho(            dpMqLkWW
                                          ;OM&B@BMm<>t_    QaWk}     ,      CZYXm&$+
                                      'npoMWWW&&MM#        LO*#  {X*$@$8|  {WQQUp8k
                                     LW%WbZQLQWW8%Y       ~Ud*o$8#M$$O`    1m00bw#_
                                     |kWkoZYQaoodn        (Ub%*#Z[         ndbQ/kJ
                                       /l  cOQJvz         jZdM     dB$$$w  qdvrZa_
                                          (O*#MW&Mqm88?   o*Wo'1wMB$$@w1   ZamvZk[
                                        lq*Maa%$$@OXX}   ;%%888&WW%%J      ObUYpw,
                                       aB%@*, %8M        <oWW*ptzO>        wkZOmq
                                      +jBMu   $W0        ;bWWW*;t  .,      kdzJQk
                                       ?`;    #WL        +WoW%kQkM#**qa$Wx:#kZbmL
                                              *pz         Y#%$W*M8@@$$$$Wr`ZquJkY
                                              %od         UM$$$kmv(\    #kZ*8ob$#`
                                             ^O#k:         lrmQ:       "q#$$$$$$M
                                              aMo[           `           ?p#%$$$%>
                                              up#[                           -)Q;
                                                [i


                                                                          t|}<
                                                           joM&%%Z    vpo#W#8B%M:
                                                            c8@8op0u   ,: /UCpJ
                                            xZ*akkh%b.     ;a$$OLwY
                                             \MWBW#&d_    \W&Wdr.;      zOqv
                                               :<`       b8&kJn]     xmqwdaa?
                                                         vUc:    \@a*M8#r'
                                                :l^       '_  vo8%%%BBa  l[;
                                           |QwpLYmpdX;           `^w$$%MW$$MWk
                                       uOboapbn[1d*O0-            \M$$$MduLv1
                                       ]0ZZv    jbZz_         t0hM8%BWX     '
                                                mam;       /M@opqaWWMomq^   Jl
                                                0*a       !kb#YYQM8B$8W8/   t%*p/
                                               -d*#L           xBB0B%B%*1   {Ww#Mz
                                          QZm*8@&&#,         ,h*Ot xM@%0  >Q#***WQ
                                          Uk##oooW@UpQ>     IWJ(   n#owa*##&88WaX
                                         'dW8bmYYo%waah*#Z|~X*{^    Qda%MLWMYl
                                                      rdo###@hdpk|
                                                          -ua&WW#akbmZqdbdbaM*qZUUYv1}!,
                                                              ,Xbdp0#W88%W#*@@8W#bpZ0w0xzX:
                                                                  ]u0mMW#WdXUUn}]`
```
