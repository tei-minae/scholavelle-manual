Scholavelle 使用说明书
================================================

支持全15款模型、共26种配色，可通过轮盘菜单一键切换风衣、背心裙（连衣背带裙）、吊带裙三种穿搭风格。
除饰品开关与8项版型微调外，还附带适合摄影的降雪、前景虚化雪、风力（联动骨骼摆动）与白色哈气机关。

■ 导入服装
  1. 在 VCC 的 VRChat 模型 Unity 工程中，先安装 Modular Avatar 与 lilToon。
  2. 分别解压对应模型的 ZIP 文件，打开 part01 中的 .unitypackage 并导入全部内容。如需 14–26 号配色，请等待导入和编译完成后再导入 part02。
  3. 查看下方「各模型设置」，提前调整素体的高跟形态键或隐藏指定部件（如 Wendy 的 Clothes_chest、Milltina 的 (Wear bra)Breasts_Cow = 0 等）。
  4. 将 Assets/M.T.P_/Scholavelle_（模型名）/Prefabs/01_Obsidian.prefab 放在模型根节点下。若要使用其他配色，可从 Prefabs/ColorVariants/ 中选择对应的 Prefab 替换它。一次只放置一种配色。
  5. 【可选·独立 Prefab】如需使用摄影用降雪、风力与白色哈气机关，需在服装 Prefab 之外，额外将 Assets/M.T.P_/Scholavelle_（模型名）/Prefabs/Scholavelle_PhotoSnow.prefab 并列放置到模型根节点下方（不要放进服装 Prefab 内部）。
  6. 在 GestureManager 或 VRChat 中打开 スコラベル / Scholavelle 专用菜单即可操作。

  [层级示例]
  模型根节点（例: Shinano_kisekae）
  ├─ Armature
  ├─ 01_Obsidian           ← 服装 Prefab（必需，仅放1色）
  └─ Scholavelle_PhotoSnow ← 摄影机关 Prefab（需要时额外添加）
GestureManager 仅用于在 Unity 内测试，并非使用本服装的必需插件。厚底乐福鞋的地面高度校准（MA Floor Adjuster）与光照统一（Anchor Override）已在所有服装 Prefab 中预设完成。

■ 全26种配色一览
Scholavelle 共有 26 种配色。请在各模型的 Prefabs 文件夹内查看 01_Obsidian.prefab，如果有 ColorVariants 子文件夹，还可在其中选择其他配色。凪的示例使用 01 黑曜石。
  01: Obsidian (黑曜石)  |  白色
  02: Iris (鸢尾紫)  |  白色
  03: Charcoal (炭灰)  |  黑色（炭黑）
  04: Wisteria (紫藤)  |  黑色（炭黑）
  05: Rose (玫瑰粉)  |  白色
  06: Rouge (绯红)  |  黑色（漆黑）
  07: Jade (翡翠绿)  |  白色
  08: Frost (霜白)  |  白色
  09: Sage (鼠尾草绿)  |  白色
  10: Lilac (丁香紫)  |  白色
  11: Sapphire (蓝宝石)  |  黑色（深黑）
  12: Emerald (祖母绿)  |  黑色（漆黑）
  13: Amber (琥珀)  |  黑色（漆黑）
  14: Bordeaux (波尔多红)  |  白色
  15: Ink (墨蓝)  |  白色
  16: Olive (橄榄绿)  |  白色
  17: Garnet (石榴红)  |  黑色（深黑）
  18: Peacock (孔雀蓝)  |  黑色（深黑）
  19: Amethyst (紫水晶)  |  黑色（炭黑）
  20: Lapis (青金石)  |  黑色（深黑）
  21: Sky (天空蓝)  |  白色
  22: Forest (森林绿)  |  白色
  23: Apricot (杏色)  |  白色
  24: Terracotta (陶土棕)  |  黑色（漆黑）
  25: Cranberry (蔓越莓红)  |  黑色（漆黑）
  26: Saffron (藏红花黄)  |  黑色（漆黑）
袜子已按各配色的整体风格分配了白色及3种黑色阶（Deep / Charcoal / Jet）。您也可以在 SCR_Socks 上自由替换为 Assets/M.T.P_/Scholavelle_（模型名）/Materials/ 中的其他袜子材质。

■ 各模型设置与 MA Blendshape Sync 对应
  [Shinano（信浓） (Shinano)] Floor: -10.2 mm | Sync: Breasts_big, Breasts_flat
    请将素体的 Toe_heels 设为 100。胸部形态（Breasts_big / Breasts_flat）已通过 MA Blendshape Sync 自动联动。
  [Eku（艾库） (Eku)] Floor: -15.6 mm | Sync: Breast_big, Breast_big_inside, Breast_inside, Breast_small, Foot_heels
    请将素体的 Foot_heels 设为 100（将与袜子自动同步）。为防止穿模，建议隐藏素体的 Spats。
    艾库的换装预制体（如 Eku_Dressup）中，素体的 Foot_heels 默认值为 0。如果袜子穿出鞋头，请按以下步骤调整素体设置。
    1. 在 Unity 的 Hierarchy 中展开艾库模型，选择根节点下的 Body_base。
    2. 在 Inspector 的 Skinned Mesh Renderer 中展开 BlendShapes。
    3. 将 Foot_heels 设为 100，Foot_highheels 保持为 0。
    MA Blendshape Sync 会将素体上的数值自动同步到袜子（SCR_Socks）。如果只调整袜子上的数值，它会恢复为素体上的设定值。
    设置步骤与对比图
    https://tei-minae.github.io/scholavelle-manual/zh/#eku-foot-heels
  [Miriam（米莉亚姆） (Miriam)] Floor: +9.6 mm | Sync: Breast, Foot_heel
    请将素体的 Foot_heel 设为 100。贝雷帽已默认应用适配发型的 Miriam_hair 形态键。
  [Urara（丽） (Urara)] Floor: -15.4 mm | Sync: Breast_Big, Breast_Small, Toe_Heels
    请将素体的 Toe_Heels 设为 80。贝雷帽已默认应用适配发型的 urara_hair 形态键。
  [Ramune（波子汽水） (Ramune)] Floor: -18.4 mm | Sync: Breast_Basis_Inside, Breast_Big, Breast_Big_Inside, Breast_Little, Breast_Middle, Heel_Middle
    请将素体的 Heel_Middle 设为 100。素体默认的 Breast_Basis_Inside（初始值 100）及各类胸部形态键已通过 MA Blendshape Sync 自动联动。
  [Wendy（温蒂） (Wendy)] Floor: +13.6 mm | Sync: Breasts_big, Breasts_closer, Breasts_flat, Breasts_small, Toe_heels
    请将素体的 Toe_heels 设为 100，并隐藏素体自带的 Clothes_chest。包含 Breasts_closer（初始值 100）在内的胸部形态键会自动联动。
  [Chocolat（肖可拉） (Chocolat)] Floor: -21.4 mm | Sync: Breasts_big, Breasts_push_up, Breasts_small, Foot_HighHeel
    请将素体的 Foot_HighHeel 设为 100。默认胸部设置（Breasts_small = 75）及各类胸部形态键会自动联动。
  [NanaseNoir（七濑诺瓦尔） (NanaseNoir)] Floor: -31.9 mm | Sync: 14_Breast_big, 15_Breast_small
    请将 main_body 的 Highheels 设为 55。贝雷帽已默认应用适配发型的 NanaseNoir_hair 形态键。
  [Milltina（米尔蒂娜） (Milltina)] Floor: -17.2 mm | Sync: (No bra)Breasts_Small, (Wear bra)Breasts_Cow, (Wear bra)Breasts_Normal, Foot_heel
    请将素体的 Foot_heel 设为 70，并务必将 (Wear bra)Breasts_Cow 设为 0（保持默认 100 会导致穿模）。贝雷帽已默认应用 Milltina_hair 形态键。
  [SiuSiu (SiuSiu)] Floor: +18.7 mm | Sync: breasts_big, breasts_bra, breasts_bra2, breasts_small, slim_back
    请隐藏素体自带的服装部件（Costume_Cloth* 等）。若在部分姿势下出现穿模，可调整素体上的 shrink_hip_lower2–4 / shrink_leg_upper1。
  [Lapwing]  MA Floor Adjuster -5.0 mm  |  MA Blendshape Sync 无
    在 Unity 的 Hierarchy 中展开 LapwingBody，依次选择各网格并打开 Inspector → Skinned Mesh Renderer → BlendShapes。
    1. 将 Body2 的 footHighHeel 设为 18，toeShrink 设为 100。保持素体自带的袜子 Sox 隐藏。
    2. 将 Underwear 的 topHide 设为 100。使用默认马尾发型时，也请将 HairPony 的 ribbon_hide 设为 100。
    3. 从 Scholavelle_Lapwing/Prefabs 中选择一种配色，将该服装 Prefab 直接放在 LapwingBody 下。
    请将 SCR_Socks 的 footHighHeel 和 Short 都保持在 100。袜子不会与素体的鞋跟设置自动同步。
    SCR_Beret 的 Lapwing_hair 默认为 100，为马尾留出空间。 素体的 upperChestFlat 与服装的 Chest_Fit 也不会自动同步。

    皮肤穿模时可参考的 Body2 设置
    试穿示例中，将以下各项均设为 100，以隐藏服装下方的皮肤。shoulderRound 保持默认值 69.3。
    - 肩部和手臂  |  shoulderHide1, shoulderHide2, upperArmHide1, upperArmHide2, upperArmHide3, elbowHide, lowerArmHide
    - 胸部和躯干  |  upperChestHide1, upperChestHide2, upperChestSideHide, lowerChestHide, spineHide
    - 胯部  |  upperHipHide, upperHipHide2, upperHipHide3

    Lapwing 肩包
    切换穿搭时，SCR_SatchelBag 的 Down 会自动变化，肩带和包身一起下移。全部 26 种配色使用相同设置。
    穿搭  |  Down（自动）  |  相对 Down 0% 的下移量
    风衣  |  0%  |  0 mm
    背心裙  |  34%  |  7.6 mm
    吊带裙  |  50%  |  11.2 mm
    如果肩带悬空，请将 衣装調整 / Adjust → バッグ上げ / Bag Up 调回 0，恢复当前穿搭的默认高度。
    将 Scholavelle_PhotoSnow 与服装 Prefab 放在同一层级，然后开启 撮影雪 → 風を吹かせる (Wind)。HairPony 的马尾摆动较大，刘海仅轻微摆动。
    https://tei-minae.github.io/scholavelle-manual/zh/#lapwing

  [凪（Nagi）]  MA Floor Adjuster -58.3 mm  |  MA Blendshape Sync  front_chest_big, front_chest_small
    在 Unity 的 Project 窗口中，将 Assets/Nagi/prefab/Nagi_costom.prefab 拖入 Hierarchy。如果场景中已经有这个换装用模型，直接使用即可。
    换装用 Prefab 默认隐藏 ribbon、shoes 和 sweater。如果仍能看到原装衣物，请关闭这三个对象。

    1. 设置素体和头发
    在 Hierarchy 中展开 Nagi_costom，选中 nagi_body，在 Inspector 中打开 Skinned Mesh Renderer → BlendShapes。前发和后发也要在各自的网格上分别设置。
    nagi_body → toe_highheel = 80
    hair_front / hair_back → for_hat = 100
    SCR_Socks → toe_highheel = 100, Short = 0
    素体与袜子的鞋跟设置值不同。nagi_body 的 toe_highheel2 和 toe_bend 保持为 0。SCR_Socks 的 toe_highheel 不与素体同步，请保持默认值 100，Short 保持为 0。
    将 nagi_body 上的以下 8 项全部设为 100。肩部形态键中的 sholder 是素体使用的拼写。
    躯干与胸部  |  hide_spine, hide_chest
    肩部  |  hide_sholder_L, hide_sholder_R
    上臂  |  hide_upper_arm_L, hide_upper_arm_R
    前臂  |  hide_lower_arm_L, hide_lower_arm_R

    2. 放置服装和摄影特效
    Assets/M.T.P_/Scholavelle_Nagi/Prefabs/
    将 01_Obsidian.prefab 直接拖到 Nagi_costom 根节点下。一次只放置一种配色的服装。
    如需降雪、风和白色哈气效果，请将 Scholavelle_PhotoSnow.prefab 也放在同一个根节点下，与服装并列。
    厚底乐福鞋的 MA Floor Adjuster 已设为 −58.3 mm。请避免与其他地面高度校准功能叠加使用。
    在 nagi_body 上使用 front_chest_big 或 front_chest_small 调整胸部大小。MA Blendshape Sync 会将设置同步到风衣、衬衫、领结、围巾、背心裙上身、裙摆和背带共 7 个部位。
    在 Items → Beret Back 中将帽子往后移时，SCR_BeretRibbon 的 Beret_back 也会联动。如果默认头发穿出帽子，请确认前发与后发的 for_hat 均已设为 100。

    3. 切换穿搭
    在 Gesture Manager 或 VRChat 中打开 Scholavelle → Style。切换穿搭时，包的肩带和围巾会自动调整。
    以下数值供核对，无需手动设置。SCR_Blouse 上对应穿搭的形态键会自动设为 100，另外两个适配键会设为 0。
    风衣 · 衬衫 Pinafore_fit = 100 · 肩包 PinaforeFit = 0 · 围巾 WithoutCoat_Fit = 0
    背心裙 · 衬衫 JumperSkirt_Fit = 100 · 肩包 PinaforeFit = 70 · 围巾 WithoutCoat_Fit = 100
    吊带裙 · 衬衫 Blouse_and_skirt_fit = 100 · 肩包 PinaforeFit = 71 · 围巾 WithoutCoat_Fit = 100
    https://tei-minae.github.io/scholavelle-manual/zh/#nagi

  [辉夜 / Kaguya]  MA Floor Adjuster 0.0 mm  |  MA Blendshape Sync  Breast_small_____胸_小, Breast_big(limit), Breast_Big_____胸_大(mizuki), Breast_yose_____胸_寄せ, Waist_thin_____腰_細く, Foot_heel_OFF_____足_ヒールオフ, Foot_Hiheel_____足_ハイヒール
    ※ 请勿使用完整版 kaguya.prefab（已占用 250 / 256 bits 参数内存），追加本服装会导致上传失败。
    ・kaguya limit.prefab（推荐）：保留基础功能（剩余 133 bits）
    ・kaguya none.prefab：精简轻量版（剩余 248 bits）
    上传前请隐藏 kaguya_cloth（或设为 EditorOnly／删除）；如需隐藏尾巴 tail_mofu9 同理。
    请从 Assets/M.T.P_/Scholavelle_Kaguya/Prefabs/ 选择 1 个颜色 Prefab（以及可选的 Scholavelle_PhotoSnow.prefab）放到素体直属层级下。
    https://tei-minae.github.io/scholavelle-manual/zh/#kaguya

  [Fyuett]  MA Floor Adjuster -22.1 mm  |  MA Blendshape Sync  Beret_back
    贝雷帽带动蝴蝶结 (SCR_Beret → SCR_BeretRibbon)
    将 Fyuett_Kisekae.prefab 放入 Hierarchy。穿乐福鞋时，选中素体的 Body_01，在 Skinned Mesh Renderer → BlendShapes 中将 heel_01 设为 70。
    在 Assets/M.T.P_/Scholavelle_Fyuett/Prefabs/ 下选择 01_Obsidian.prefab 或 ColorVariants/ 内的一种配色，将一个服装预制体直接放在模型根节点下。
    袜子 SCR_Socks 的 heel_01 保持默认值 100。素体和袜子的数值不会自动同步。
    在 Items → Beret Back 中调节。0% 时 Fyuett_hair 为 100，50% 时两项都为 0，100% 时 Beret_back 为 100。蝴蝶结挂饰会随帽子移动。请勿同时调高这两个形态键。
    安装 Fyuett 的 v2_part01，将 Prefabs/Scholavelle_PhotoSnow.prefab 放在模型根节点下，与服装同级。开启 Photo Snow → Wind，通过 Wind Dir 调节方向和强度。关闭 Wind 后，头发恢复原本的摆动。
    如果在同一项目中还要安装其他模型的旧版服装包，请最后导入 Fyuett 的 v2_part01，以免覆盖共用的风力设置。
    https://tei-minae.github.io/scholavelle-manual/zh/#fyuett

  [MAYO 乐福鞋和袜子设置]
    将一个服装预制体直接放在 MAYO_Kaihen.prefab 下。即使已安装其他模型的服装，也请先导入 MAYO 的 part01。
    穿乐福鞋时，只给素体设置高跟脚型。添加服装或切换鞋子的显示状态时，形态键的数值不会自动改变。
    在 Unity 的 Hierarchy 中，依次选中角色根节点下的 Body_2 和服装 Prefab 内的 SCR_Socks。在 Inspector 中展开 Skinned Mesh Renderer → BlendShapes，按下表设置数值。勾选或取消勾选服装内的 SCR_PlatformLoafers 即可显示或隐藏鞋子。

    【穿鞋时】
    乐福鞋  SCR_PlatformLoafers  显示
    素体  Body_2 / Heeled_Feet_Extreme = 70
    袜子  SCR_Socks / Loafers_Fit = 100
    袜子  SCR_Socks / Heeled_Feet_Extreme = 0

    【脱鞋并恢复平足时】
    乐福鞋  SCR_PlatformLoafers  隐藏
    素体  Body_2 / Heeled_Feet_Extreme = 0
    袜子  SCR_Socks / Loafers_Fit = 0
    袜子  SCR_Socks / Heeled_Feet_Extreme = 0

    请勿对袜子重复应用高跟脚型
    Loafers_Fit 已经包含为适配乐福鞋而下压脚尖的变形。如果再把袜子的 Heeled_Feet_Extreme 设为 70，袜子就会穿出鞋底。袜子上的该值应始终保持为 0，请勿通过 MA Blendshape Sync 将它与素体同步。
    如果脚背穿出鞋面，请确认素体 Body_2 的 Heeled_Feet_Extreme 已设为 70。
    素体和袜子的 Heeled_Feet_Normal 均设为 0。乐福鞋本身没有高跟鞋形态键。调整袜长（Short）时也使用相同的设置。
    如果之前穿的是原装长袜，请隐藏 MAYO_Stocking，并将 Body_2 的 Stocking 和所有以 Shrink_ 开头的形态键重置为 0。
    https://tei-minae.github.io/scholavelle-manual/zh/#mayo

■ 使用专用轮盘菜单
  [着こなし / Style] コート / Coat (SCROutfitStyle = 0 / 开关): 切换为身穿风衣的默认造型。
  [着こなし / Style] ジャンスカ / Jumper (SCROutfitStyle = 1 / 开关): 脱下风衣切换为背心裙造型，背包位置也会自动适配。
  [着こなし / Style] 吊りスカート / Suspender (SCROutfitStyle = 2 / 开关): 隐藏背心裙上身，切换为吊带裙造型。
  [小物・オンオフ / Items] マフラー / Scarf (SCRScarfOn / 开关): 开关围巾显示（默认开启）。
  [小物・オンオフ / Items] ベレー帽・頭飾り / Beret (SCRHeadAccessoriesOn / 开关): 开关贝雷帽、蝴蝶结与挂饰显示（默认开启）。
  [小物・オンオフ / Items] ベレー帽耳出し / Beret Back (SCRBeretEarOut / 滑块): 平滑向后微调贝雷帽位置，方便露出兽耳或适配发型。
  [小物・オンオフ / Items] バッグ / Bag (SCRBagOn / 开关): 开关斜挎剑桥包显示（默认开启）。
  [衣装調整 / Adjust] コート袖細め / Coat Sleeve (SCR_Coat_SleeveSlim / 滑块): 收窄风衣衣袖宽度。
  [衣装調整 / Adjust] コート腰細め / Coat Waist (SCR_Coat_WaistSlim / 滑块): 收紧风衣腰线轮廓。
  [衣装調整 / Adjust] コート襟狭め / Coat Collar (SCR_Coat_CollarNarrow / 滑块): 收窄风衣领口（不戴围巾时尤佳）。
  [衣装調整 / Adjust] マフラー下 / Scarf Down (SCR_Scarf_FrontDown / 滑块): 降低围巾前侧高度，方便露出下巴与嘴部。
  [衣装調整 / Adjust] マフラー幅 / Scarf Slim (SCR_Scarf_WidthNarrow / 滑块): 收窄围巾横向宽度。
  [衣装調整 / Adjust] ブラウス袖 / Blouse Slim (SCR_Blouse_SleeveSlim / 滑块): 收窄衬衫衣袖宽度。
  [衣装調整 / Adjust] バッグ内側 / Bag In (SCR_Bag_IN / 滑块): 将包体与肩带向身体内侧微调。
  [衣装調整 / Adjust] バッグ角度 / Bag Angle (SCR_Bag_Angle / 滑块): 微调斜挎包的倾斜角度。
  [撮影雪（摄影降雪）] 雪を降らせる / Snowfall (SKR_PhotoSnow_On / 开关): 在角色周围飘落细雪粒子（需放置 Scholavelle_PhotoSnow）。
  [撮影雪（摄影降雪）] 前ぼけを追加 / Bokeh (SKR_PhotoSnow_Bokeh / 开关): 在镜头前方叠加虚化雪花粒子，增强人像氛围感。
  [撮影雪（摄影降雪）] 風を吹かせる（风力） (SCR_PhotoWind_On / 开关): 开启风力效果，联动吹动雪花及服装/头发物理骨骼。
  [撮影雪（摄影降雪）] 風向き・強さ（风向与风力） (SCR_PhotoWind_X / Z / 双轴控制): 通过双轴面板自由调节风的方向（左右/前后）与强弱。
  [撮影雪（摄影降雪）] 白い吐息 / Breath (SCR_Breath_On / 开关): 在口鼻处产生冬日白色哈气粒子效果。
穿搭风格、饰品开关与版型微调参数均会在 VRChat 中保存（Saved）。降雪、风力与白气为摄影特效，切换世界时会自动重置（Saved=OFF）。

■ 摄影降雪·风力·白色哈气机关
※ 需在服装 Prefab 之外单独手动添加「Scholavelle_PhotoSnow」Prefab。
  1. 先将所选配色的服装 Prefab（例: 01_Obsidian）拖放到模型根节点下方。
  2. 接着将 Assets/M.T.P_/Scholavelle_（模型名）/Prefabs/Scholavelle_PhotoSnow.prefab 与服装 Prefab 并列拖放到同一模型根节点下方（勿放进服装内部）。
  3. Modular Avatar 与附带的 NDMF 插件（ScholavellePhotoWind）会自动构建菜单与动画，添加 スコラベル / Scholavelle → 撮影雪。
  - 细雪与前景虚化雪（Snowfall / Bokeh）: 开启 雪を降らせる / Snowfall 即可飘落细腻粉雪；再开启 前ぼけを追加 / Bokeh 可叠加富有镜头感的前景虚化雪花。
  - 联动风力机关（Wind / Wind Dir）: 开启 風を吹かせる 并操作 風向き・強さ（双轴控制），不仅会改变雪花飘落方向，还会同步吹动裙摆、围巾、贝雷帽蝴蝶结/挂饰、领结及头发 PhysBone。
  - 从 Fyuett 的 v2_part01 开始，默认双马尾可随拍摄用风摆动。
  - 白色哈气（Breath）: 开启 白い吐息 / Breath 后，口鼻附近（SCR_WhiteBreath）会周期性飘出柔和的白色冬日哈气。
  - 轻量化提示: 如不需要摄影特效或希望减小上传体积，可不放置（或设为 EditorOnly）Scholavelle_PhotoSnow Prefab，服装本体可独立正常运行。

■ 地面校准·物理（PhysBone）·光照设置
  - MA Floor Adjuster（地面高度自动校准）: 已根据厚底乐福鞋高度为全15款模型的服装 Prefab 预设 MA_FloorAdjuster，防止双脚陷入地面或悬空。如与其他鞋履/地面校准机关同时使用，可禁用服装内的 MA_FloorAdjuster。
  - Anchor Override（光照统一）: 全15款模型的服装根节点均已配置 MA Mesh Settings，与素体共享光照锚点，确保在不同世界的 Light Probe 环境下肤色与服装明暗自然协调。
  - PhysBone（物理摆动设置）: 裙摆（12列碰撞体与角度限制）、围巾、贝雷帽蝴蝶结、挂饰、领结与斜挎包共配置 22 组 PhysBone，兼顾自然飘逸与跑动/下蹲防穿模。

■ 替换贴图（无织纹背心裙）
附带不含织纹/格纹肌理的「无织纹背心裙（全26色）」替换用 BaseColor 贴图，可按喜好切换为纯色质感。
  1. 复制当前配色的材质（如 SCR_XX_PinaforeAndSuspenders）作为备份。
  2. 在 Inspector 的 lilToon 设置中，将 Main Color 贴图替换为 ジャンスカ_織り柄なし_全26色 文件夹中对应配色的 PNG。
  3. 确认 SCR_PinaforeBodice、SCR_PinaforeSkirt 与 SCR_Suspenders 已应用该材质即可。

■ Performance（性能参数）
  - Triangles / Tris（三角面数）: △ 128,681（全12个服装网格合计）
  - Skinned Mesh Renderers: 12（+ 白色哈气 ParticleSystemRenderer 1）
  - Material Slots（材质槽）: 14（SCR_BeretRibbon 使用 3 个材质槽）
  - Unique Materials（独立材质）: 10（服装本体 10 + 白色哈气 1 = 共 11）
  - Texture Memory（显存估算）: 约 58.9 MB（57张贴图，最大 2048px，已优化尺寸）
  - 服装本体上传增量 Download Size: 约 30.7 MB
  - PhysBone Components: 22

■ 使用条款与联系方式
本商品的使用条款详见随附的使用条款 PDF（日语、英语、韩语、简体中文，基于 VN3 许可协议 Ver. 1.10），使用前请务必阅读 PDF 全文（以日文原文为准）。

权利人：＠tei.minae ／ 联系方式：fumfum00z2@gmail.com
Scholavelle 使用说明书 · 权利人 ＠tei.minae · 更新日期 2026年12月27日
