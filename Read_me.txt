スコラベル (Scholavelle) 取扱説明書
================================================

トレンチコート・ジャンパースカート・吊りスカートの3スタイルをラジアルメニューで瞬時に切り替えられる、全15アバター対応・全26色の衣装セットです。
小物オンオフ・8種のシルエット微調整に加え、撮影向けの降雪・前ぼけ・風（揺れボーン連動）・白い吐息ギミックも同梱しています。

■ 衣装を導入する
  1. VCCのVRChatアバター用Unity Projectに、Modular Avatar と lilToon を先に導入します。
  2. 対象アバターのZIPを展開し、part01 の .unitypackage を全項目インポートします。14〜26番の配色を使う場合は、読み込みとコンパイルが終わってから part02 を追加します。
  3. 下の「アバター別の設定」を確認し、素体側のヒール用シェイプキーや非表示パーツ（ウェンディの Clothes_chest、ミルティナの (Wear bra)Breasts_Cow = 0 等）を事前に設定します。
  4. Assets/M.T.P_/Scholavelle_（アバター名）/Prefabs/01_Obsidian.prefab をアバター直下に置きます。別の色を使う場合は、代わりに Prefabs/ColorVariants/ から希望の色を 1つだけ 選びます。
  5. 【任意・別Prefab】撮影用の雪・風・白い吐息ギミックを使う場合は、衣装Prefabとは別に Assets/M.T.P_/Scholavelle_（アバター名）/Prefabs/Scholavelle_PhotoSnow.prefab もアバター直下（衣装Prefabの中ではなく並べて）へ配置します。
  6. GestureManagerまたはVRChatで、スコラベル / Scholavelle の専用メニューを開きます。

  [配置例]
  アバター本体（例: Shinano_kisekae）
  ├─ Armature
  ├─ 01_Obsidian           ← 衣装Prefab（必須・1色のみ）
  └─ Scholavelle_PhotoSnow ← 撮影ギミックPrefab（使いたい場合のみ追加）
GestureManagerはUnity内での動作確認用です。衣装を使用するための必須ツールではありません。厚底ローファーの床合わせ（MA Floor Adjuster）とライティング統一（Anchor Override）は各衣装Prefabにあらかじめ設定されています。

■ 全26色のカラーバリエーション
配色は全26色です。各アバター版で使用できる色は、Prefabs 内の 01_Obsidian.prefab と、ColorVariants がある場合はその中のPrefabで確認できます。凪の手順では 01 オブシディアン を使用します。
  01: オブシディアン  |  ホワイト（白）
  02: アイリス  |  ホワイト（白）
  03: チャコール  |  ブラック（チャコール）
  04: ウィステリア  |  ブラック（チャコール）
  05: ローズ  |  ホワイト（白）
  06: ルージュ  |  ブラック（ジェット）
  07: ジェイド  |  ホワイト（白）
  08: フロスト  |  ホワイト（白）
  09: セージ  |  ホワイト（白）
  10: リラ  |  ホワイト（白）
  11: サファイア  |  ブラック（ディープ）
  12: エメラルド  |  ブラック（ジェット）
  13: アンバー  |  ブラック（ジェット）
  14: ボルドー  |  ホワイト（白）
  15: インク  |  ホワイト（白）
  16: オリーブ  |  ホワイト（白）
  17: ガーネット  |  ブラック（ディープ）
  18: ピーコック  |  ブラック（ディープ）
  19: アメシスト  |  ブラック（チャコール）
  20: ラピス  |  ブラック（ディープ）
  21: スカイ  |  ホワイト（白）
  22: フォレスト  |  ホワイト（白）
  23: アプリコット  |  ホワイト（白）
  24: テラコッタ  |  ブラック（ジェット）
  25: クランベリー  |  ブラック（ジェット）
  26: サフラン  |  ブラック（ジェット）
靴下は各カラーの世界観に合わせてホワイトおよびブラック3階調（Deep / Charcoal / Jet）を割り当てています。お好みで SCR_Socks のマテリアルを他の靴下マテリアル（Assets/M.T.P_/Scholavelle_（アバター名）/Materials/ 内）へ差し替えることもできます。

■ アバター別の設定と MA Blendshape Sync 対応
  [しなの (Shinano)] Floor: -10.2 mm | Sync: Breasts_big, Breasts_flat
    素体側の Toe_heels を 100 に設定してください。胸サイズ（Breasts_big / Breasts_flat）は MA Blendshape Sync で自動連動します。
  [エク (Eku)] Floor: -15.6 mm | Sync: Breast_big, Breast_big_inside, Breast_inside, Breast_small, Foot_heels
    素体側の Foot_heels を 100 に設定してください（靴下へ自動同期されます）。素体の Spats は貫通防止のため非表示を推奨します。
    エクの着せ替え用Prefab（Eku_Dressup など）では、素体の Foot_heels の初期値が0です。靴下がつま先からはみ出す場合は、次の手順で素体の設定を変更してください。
    1. UnityのHierarchyでエク本体を展開し、直下の Body_base を選択します。
    2. Inspectorで Skinned Mesh Renderer の BlendShapes を開きます。
    3. Foot_heels を 100 に設定します。Foot_highheels は0のままにしてください。
    MA Blendshape Sync が素体の値を靴下（SCR_Socks）に自動で反映します。靴下側だけを変更すると、素体側の値に戻ります。
    設定手順と比較画像
    https://tei-minae.github.io/scholavelle-manual/#eku-foot-heels
  [ミリアム (Miriam)] Floor: +9.6 mm | Sync: Breast, Foot_heel
    素体側の Foot_heel を 100 に設定してください。ベレー帽には髪型に合わせた Miriam_hair が初期適用されています。
  [うらら (Urara)] Floor: -15.4 mm | Sync: Breast_Big, Breast_Small, Toe_Heels
    素体側の Toe_Heels を 80 に設定してください。ベレー帽には髪型に合わせた urara_hair が初期適用されています。
  [ラムネ (Ramune)] Floor: -18.4 mm | Sync: Breast_Basis_Inside, Breast_Big, Breast_Big_Inside, Breast_Little, Breast_Middle, Heel_Middle
    素体側の Heel_Middle を 100 に設定してください。素体標準の Breast_Basis_Inside（初期値100）および各種胸シェイプキーは MA Blendshape Sync で自動連動します。
  [ウェンディ (Wendy)] Floor: +13.6 mm | Sync: Breasts_big, Breasts_closer, Breasts_flat, Breasts_small, Toe_heels
    素体側の Toe_heels を 100 にし、素体標準の Clothes_chest を非表示にしてください。Breasts_closer（初期値100）を含む胸シェイプキーは自動連動します。
  [ショコラ (Chocolat)] Floor: -21.4 mm | Sync: Breasts_big, Breasts_push_up, Breasts_small, Foot_HighHeel
    素体側の Foot_HighHeel を 100 に設定してください。標準の胸設定（Breasts_small = 75）および各種胸シェイプキーは自動連動します。
  [ナナセノワール (NanaseNoir)] Floor: -31.9 mm | Sync: 14_Breast_big, 15_Breast_small
    素体側の Highheels を 55 に設定してください。ベレー帽には髪型に合わせた NanaseNoir_hair が初期適用されています。
  [ミルティナ (Milltina)] Floor: -17.2 mm | Sync: (No bra)Breasts_Small, (Wear bra)Breasts_Cow, (Wear bra)Breasts_Normal, Foot_heel
    素体側の Foot_heel を 70 に設定し、(Wear bra)Breasts_Cow を必ず 0 にしてください（初期値100のままだと衣装から貫通します）。ベレー帽には Milltina_hair が初期適用されています。
  [siusiu (SiuSiu)] Floor: +18.7 mm | Sync: breasts_big, breasts_bra, breasts_bra2, breasts_small, slim_back
    素体標準の衣装パーツ（Costume_Cloth* 等）を非表示にしてください。ポーズ等で下着や素体が干渉する場合は、素体の shrink_hip_lower2〜4 / shrink_leg_upper1 を調整してください。
  [ラプウィング / Lapwing]  MA Floor Adjuster -5.0 mm  |  MA Blendshape Sync なし
    UnityのHierarchyで LapwingBody を展開し、各メッシュの Inspector → Skinned Mesh Renderer → BlendShapes で設定します。
    1. Body2 の footHighHeel を 18、toeShrink を 100 にします。素体の靴下 Sox は非表示のままにします。
    2. Underwear の topHide を 100 にします。標準のポニーテールを使う場合は、HairPony の ribbon_hide も 100 にします。
    3. Scholavelle_Lapwing/Prefabs から衣装Prefabを1色だけ選び、LapwingBody の直下に置きます。
    SCR_Socks は footHighHeel と Short がどちらも 100 です。素体との自動同期はないため、靴下側はこの値を維持してください。
    ベレー帽は、ポニーテールが通るように SCR_Beret の Lapwing_hair を 100 に設定済みです。 素体の upperChestFlat と衣装の Chest_Fit も自動連動しません。

    肌が服を突き抜ける場合の Body2 設定例
    試着例では、以下のキーをすべて 100 にして服の下の肌を隠しています。shoulderRound は標準の 69.3 です。
    - 肩・腕  |  shoulderHide1, shoulderHide2, upperArmHide1, upperArmHide2, upperArmHide3, elbowHide, lowerArmHide
    - 胸・胴  |  upperChestHide1, upperChestHide2, upperChestSideHide, lowerChestHide, spineHide
    - 腰  |  upperHipHide, upperHipHide2, upperHipHide3

    Lapwingの肩掛けバッグ
    「着こなし」を切り替えると、SCR_SatchelBag の Down が肩紐とバッグ本体の高さを自動で調整します。全26色で共通です。
    着こなし  |  Down（自動）  |  Down 0%からの下降量
    コート  |  0%  |  0 mm
    ジャンスカ  |  34%  |  7.6 mm
    吊りスカート  |  50%  |  11.2 mm
    肩紐が浮いて見えるときは、「衣装調整 → バッグ上げ / Bag Up」を 0 に戻してください。そのスタイルの基準位置に戻ります。
    衣装Prefabと同じ階層に Scholavelle_PhotoSnow を追加し、「撮影雪 → 風を吹かせる」をオンにします。標準の HairPony ではポニーテールが大きく、前髪が控えめになびきます。
    https://tei-minae.github.io/scholavelle-manual/#lapwing

  [凪 / Nagi]  MA Floor Adjuster -58.3 mm  |  MA Blendshape Sync  front_chest_big, front_chest_small
    UnityのProjectから Assets/Nagi/prefab/Nagi_costom.prefab をHierarchyにドラッグします。配置済みの場合はそのまま使えます。
    着せ替え用Prefabでは ribbon・shoes・sweater が非表示です。標準衣装が重なっている場合は、この3点をオフにしてください。

    1. 素体と髪を設定する
    Hierarchyで Nagi_costom を展開し、nagi_body を選びます。Inspectorで Skinned Mesh Renderer → BlendShapes を開きます。前髪と後ろ髪も、それぞれのメッシュで設定します。
    nagi_body → toe_highheel = 80
    hair_front / hair_back → for_hat = 100
    SCR_Socks → toe_highheel = 100, Short = 0
    素体と靴下のヒール設定は連動しません。nagi_body の toe_highheel2 と toe_bend は 0 のままにします。衣装の SCR_Socks は初期値の toe_highheel 100、Short 0 のまま使えます。
    nagi_body で次の8項目をすべて 100 にします。肩のキー名は素体の表記どおり sholder です。
    胴・胸  |  hide_spine, hide_chest
    肩  |  hide_sholder_L, hide_sholder_R
    上腕  |  hide_upper_arm_L, hide_upper_arm_R
    前腕  |  hide_lower_arm_L, hide_lower_arm_R

    2. 衣装と撮影ギミックを配置する
    Assets/M.T.P_/Scholavelle_Nagi/Prefabs/
    01_Obsidian.prefab を Nagi_costom の直下に置きます。衣装は1色だけ配置します。
    雪・風・白い吐息を使う場合は、Scholavelle_PhotoSnow.prefab も凪の直下に置きます。衣装と同じ階層に並べてください。
    厚底ローファー用の MA Floor Adjuster は −58.3 mm に設定済みです。ほかの床補正と重複しないようにしてください。
    胸のサイズは nagi_body の front_chest_big または front_chest_small で調整します。MA Blendshape Sync でコート、ブラウス、胸リボン、マフラー、ジャンスカ上身頃、スカート、サスペンダーの7部位に反映されます。
    「小物・オンオフ → ベレー帽耳出し」で帽子を後ろにずらすと、SCR_BeretRibbon の Beret_back も連動します。標準の髪が帽子から出る場合は、前髪・後ろ髪の for_hat が両方とも 100 か確認してください。

    3. 着こなしを切り替える
    Gesture ManagerまたはVRChatで「スコラベル → 着こなし」を開きます。選んだスタイルに合わせて、バッグの肩紐とマフラーの位置が自動で変わります。
    以下は動作確認用の値です。スタイルを選ぶと、SCR_Blouse の該当するキーが100、ほかの2つのフィット用キーが0になります。手動での調整は不要です。
    トレンチコート · ブラウス Pinafore_fit = 100 · バッグ PinaforeFit = 0 · マフラー WithoutCoat_Fit = 0
    ジャンパースカート · ブラウス JumperSkirt_Fit = 100 · バッグ PinaforeFit = 70 · マフラー WithoutCoat_Fit = 100
    吊りスカート · ブラウス Blouse_and_skirt_fit = 100 · バッグ PinaforeFit = 71 · マフラー WithoutCoat_Fit = 100
    https://tei-minae.github.io/scholavelle-manual/#nagi

  [輝夜 / Kaguya]  MA Floor Adjuster 0.0 mm  |  MA Blendshape Sync  Breast_small_____胸_小, Breast_big(limit), Breast_Big_____胸_大(mizuki), Breast_yose_____胸_寄せ, Waist_thin_____腰_細く, Foot_heel_OFF_____足_ヒールオフ, Foot_Hiheel_____足_ハイヒール
    ※ フル機能版 kaguya.prefab はパラメータメモリを 250 / 256 bits 使用しているため、本衣装を追加するとアップロードエラーになります。
    ・kaguya limit.prefab（おすすめ）：基本ギミックを残したまま導入可能（空き 133 bits）
    ・kaguya none.prefab：最小構成の軽量版（空き 248 bits）
    アップロード前に kaguya_cloth のチェックを外すか、Tag を EditorOnly に設定（または削除）してください。しっぽ（tail_mofu9）を外したい場合も同様です。
    Assets/M.T.P_/Scholavelle_Kaguya/Prefabs/ から衣装1色（および必要に応じて Scholavelle_PhotoSnow.prefab）をアバター直下へ配置してください。
    ベレー帽には羽耳対策として SCR_Beret / SCR_BeretRibbon の Kaguya_hair が初期値 100 で適用されています。
    https://tei-minae.github.io/scholavelle-manual/#kaguya

  [フィユエ / Fyuett]  MA Floor Adjuster -22.1 mm  |  MA Blendshape Sync  Beret_back
    ベレー帽からリボンへ (SCR_Beret → SCR_BeretRibbon)
    着せ替え用の Fyuett_Kisekae.prefab をHierarchyに置きます。ローファーを履く場合は、素体の Body_01 を選び、Skinned Mesh Renderer の BlendShapes で heel_01 を 70 にします。
    Assets/M.T.P_/Scholavelle_Fyuett/Prefabs/ から 01_Obsidian.prefab または ColorVariants/ 内の1色を選び、フィユエの直下に置きます。
    靴下の SCR_Socks は heel_01 を初期値の 100 のままにします。素体と靴下の値は自動連動しません。
    「小物・オンオフ → ベレー帽耳出し」で調整します。0%では Fyuett_hair が100、50%で両方が0、100%で Beret_back が100になります。リボンチャームも連動します。2つのキーは同時に上げないでください。
    フィユエ用 v2_part01 を導入し、Prefabs/Scholavelle_PhotoSnow.prefab を衣装と並べてフィユエの直下に置きます。「撮影雪 → 風を吹かせる」をONにして「風向き・強さ」を調整します。OFFにすると通常の髪揺れに戻ります。
    同じUnityプロジェクトに別のアバター用の旧版も入れる場合は、共通の風設定が上書きされないよう、フィユエ用 v2_part01 を最後にインポートしてください。
    https://tei-minae.github.io/scholavelle-manual/#fyuett

  [マヨ（MAYO）のローファーと靴下]
    MAYO_Kaihen.prefab の直下に衣装Prefabを1つ置きます。初めてマヨ版を使う場合は、ほかのアバター版を導入済みでも、マヨ用の part01 から導入してください。
    ローファーを履くとき、ヒールの値を 70 にするのは素体だけです。衣装を追加したり、靴の表示を切り替えたりしても、下の値は自動で変わりません。
    Unity の Hierarchy で、アバター直下の Body_2 と衣装 Prefab 内の SCR_Socks を順に選びます。Inspector の Skinned Mesh Renderer → BlendShapes で、それぞれ表の値を設定してください。靴の表示は衣装内の SCR_PlatformLoafers のチェックで切り替えます。

    【着用時】
    ローファー  SCR_PlatformLoafers  表示
    素体  Body_2 / Heeled_Feet_Extreme = 70
    靴下  SCR_Socks / Loafers_Fit = 100
    靴下  SCR_Socks / Heeled_Feet_Extreme = 0

    【脱いだ後（平足）】
    ローファー  SCR_PlatformLoafers  非表示
    素体  Body_2 / Heeled_Feet_Extreme = 0
    靴下  SCR_Socks / Loafers_Fit = 0
    靴下  SCR_Socks / Heeled_Feet_Extreme = 0

    靴下にヒールを二重に適用しないでください
    Loafers_Fit には、ヒールに合わせて足先を下げる変形が含まれています。靴下の Heeled_Feet_Extreme も 70 にすると、靴下が靴底からはみ出します。靴下側は常に 0 にし、このキーは MA Blendshape Sync の同期対象に加えないでください。
    足の甲が靴から出るときは、素体 Body_2 の Heeled_Feet_Extreme が 70 になっているか確認してください。
    素体と靴下の Heeled_Feet_Normal は、どちらも 0 にします。ローファー本体にはヒール用のシェイプキーはありません。靴下の丈（Short）を変えても設定は同じです。
    純正ストッキングから履き替える場合は、MAYO_Stocking を非表示にします。素体 Body_2 では Stocking を 0 にし、名前が Shrink_ で始まるキーもすべて 0 に戻してください。
    https://tei-minae.github.io/scholavelle-manual/#mayo

■ 専用ラジアルメニューを使う
  [着こなし / Style] コート / Coat (SCROutfitStyle = 0 / トグル): トレンチコートを羽織った基本スタイルに切り替えます（初期状態）。
  [着こなし / Style] ジャンスカ / Jumper (SCROutfitStyle = 1 / トグル): コートを脱ぎ、ジャンパースカート姿に切り替えます。バッグ位置も自動最適化されます。
  [着こなし / Style] 吊りスカート / Suspender (SCROutfitStyle = 2 / トグル): ジャンスカ上身頃を外し、サスペンダー付きの吊りスカートスタイルに切り替えます。
  [小物・オンオフ / Items] マフラー / Scarf (SCRScarfOn / トグル): マフラーの表示を ON / OFF します（初期値 ON）。
  [小物・オンオフ / Items] ベレー帽・頭飾り / Beret (SCRHeadAccessoriesOn / トグル): ベレー帽・リボン・チャームの表示を ON / OFF します（初期値 ON）。
  [小物・オンオフ / Items] ベレー帽耳出し / Beret Back (SCRBeretEarOut / ラジアル): ケモ耳や髪型に合わせてベレー帽の位置を後方へ滑らかにずらします。
  [小物・オンオフ / Items] バッグ / Bag (SCRBagOn / トグル): 肩掛けバッグの表示を ON / OFF します（初期値 ON）。
  [衣装調整 / Adjust] 袖細め / Sleeve Slim (SCR_Coat_SleeveSlim / ラジアル): コートとブラウスの袖を1つのラジアルで同時に細くします。0で元の袖幅、100で最も細くなります。
  [衣装調整 / Adjust] コート腰細め / Coat Waist (SCR_Coat_WaistSlim / ラジアル): トレンチコートのウエストラインを細めに整えます。
  [衣装調整 / Adjust] コート襟狭め / Coat Collar (SCR_Coat_CollarNarrow / ラジアル): マフラー非着用時などに、コートの襟元を狭く整えます。
  [衣装調整 / Adjust] マフラー下 / Scarf Down (SCR_Scarf_FrontDown / ラジアル): マフラー前側の高さを下げ、口元や顎まわりを見やすく調整します。
  [衣装調整 / Adjust] マフラー幅 / Scarf Slim (SCR_Scarf_WidthNarrow / ラジアル): マフラーの横幅を細めに調整します。
  [衣装調整 / Adjust] バッグ上げ / Bag Up (SCR_Bag_UP / ラジアル): 肩掛けバッグの高さを調整します。0で元の位置、100で最も高くなります。
  [衣装調整 / Adjust] バッグ内側 / Bag In (SCR_Bag_IN / ラジアル): バッグ本体と肩帯を体の内側寄りへ調整します。
  [衣装調整 / Adjust] バッグ角度 / Bag Angle (SCR_Bag_Angle / ラジアル): バッグの傾き角度を微調整します。
  [撮影雪] 雪を降らせる / Snowfall (SKR_PhotoSnow_On / トグル): 周囲に粉雪パーティクルを降らせます（Scholavelle_PhotoSnow 配置時）。
  [撮影雪] 前ぼけを追加 / Bokeh (SKR_PhotoSnow_Bokeh / トグル): カメラ手前にボケ感のある雪パーティクルを追加します。
  [撮影雪] 風を吹かせる (SCR_PhotoWind_On / トグル): 衣装とデフォルトの髪をなびかせ、雪や白い吐息の流れる方向を変えます。
  [撮影雪] 風向き・強さ (SCR_PhotoWind_X / Z / 2軸パペット): 2軸パペットで風の方向（左右・前後）と強さを自在に操作します。
  [撮影雪] 白い吐息 / Breath (SCR_Breath_On / トグル): 約5秒ごとに口元から白い息が出ます。風をONにすると風下へ流れます。
着こなし・小物オンオフ・衣装調整のパラメータはVRChat側で保存（Saved）されます。撮影雪・風・白い吐息は撮影用エフェクトのため、ワールド移動時に自動リセット（Saved=OFF）される設定です。

■ 手持ちバッグを追加する（任意）
肩帯のない手持ち用バッグです。衣装Prefabには含まれず、必要な場合だけ追加できます。
お使いのアバター版に Options/SCR_HandBag.prefab が含まれる場合の手順です。
  Assets/M.T.P_/Scholavelle_（アバター名）/Options/SCR_HandBag.prefab
  しなのの場合　Assets/M.T.P_/Scholavelle_Shinano/Options/SCR_HandBag.prefab
  1. UnityのHierarchyで、アバター本体の腕のボーンをたどり、持たせたい側の手のボーン（左手または右手の Hand）を探します。ボーン名はアバターによって異なります。
  2. Projectから SCR_HandBag.prefab をその手のボーンにドラッグし、直下の子にします。
  3. 持ち手の中央が原点です。Transformの Position と Rotation を調整し、持ち手を指の内側に合わせます。手を握るポーズで指の食い込みや隙間を確認してください。
  【肩掛けバッグを隠すには】スコラベルの 小物・オンオフ / Items → バッグ / Bag をOFFにします。手持ち版は手のボーンに追従する独立した Mesh Renderer です。バッグの表示切替・高さ・内側・角度のメニューは肩掛け版にのみ作用します。

■ 撮影雪・風・白い吐息ギミック
※衣装Prefabとは別に「Scholavelle_PhotoSnow」Prefabの手動追加が必要です。
  1. 先に衣装Prefab（例: 01_Obsidian）をアバター直下へ配置します。
  2. 続けて、Assets/M.T.P_/Scholavelle_（アバター名）/Prefabs/Scholavelle_PhotoSnow.prefab を衣装Prefabの中ではなく、同じアバター直下へ並べて配置します。
  3. これだけで Modular Avatar と同梱NDMFプラグイン（ScholavellePhotoWind）が自動組み込みを行い、スコラベル / Scholavelle → 撮影雪 が使えるようになります。
  - 粉雪・前ぼけ雪（Snowfall / Bokeh）: 雪を降らせる / Snowfall で繊細な粉雪を降らせ、さらに 前ぼけを追加 / Bokeh をONにするとポートレート撮影映えする手前ボケ雪を重ねられます。
  - 風ギミック（Wind / Wind Dir）: 風を吹かせる をONにし、風向き・強さ で左右・前後の向きと強さを調整します。スカートの裾、マフラー、ベレー帽のリボンやチャーム、胸リボン、デフォルトの髪がなびきます。雪を降らせているときは雪の軌道も変わります。
  - フィユエの標準ツインテールには、フィユエ用 v2_part01 から撮影風が適用されます。
  - 白い吐息（Breath）: 白い吐息 / Breath をONにすると、約5秒ごとに口元（SCR_WhiteBreath）から白い息が広がり、少し上昇しながら消えます。風をONにすると、口元から離れるにつれて風下へ流れます。
  - 雪を降らせずに風と吐息を使うには、雪を降らせる / Snowfall をOFFのまま、風と白い吐息を両方ONにしてください。
  - 【髪型を変更する場合のご注意】髪のなびきは、対応する全15アバターのデフォルトヘアに合わせて調整しています。別売りのヘアや、ボーン名・階層を変更した髪は動作保証の対象外です。髪がなびかない場合も、衣装・雪・白い吐息の風演出は引き続き使えます。
  - 軽量化・オフライン時の注意: 撮影ギミックが不要な場合やアップロード容量・パフォーマンスを抑えたい場合は、Scholavelle_PhotoSnow Prefab を配置せず（またはEditorOnlyにして）アップロードしてください。衣装本体のみで問題なく動作します。

■ 床合わせ・揺れもの・ライティング設定
  - MA Floor Adjuster（床位置の自動補正）: 厚底ローファーに合わせて、全15アバターの衣装Prefab内に MA_FloorAdjuster を事前配置済みです。足を地面にぴったり接地させ、床への沈み込みや浮きを防ぎます。他の靴や別ギミックの床補正と併用する場合は、衣装側の MA_FloorAdjuster を無効化してください。
  - Anchor Override（光の当たり方統一）: 全15アバターの衣装ルートに MA Mesh Settings を設定し、各アバター素体のアンカーへ揃えています。ワールドのライトプローブ環境でも顔・体と衣装の明るさが自然に馴染みます。
  - PhysBone（揺れもの設計）: スカート裾（12列のコライダー＋角度制限付き）・マフラー・ベレー帽リボン・チャーム・胸リボン・サッチェルバッグに合計 22本 の PhysBone を組み込んでいます。走行・しゃがみ時の貫通を抑えつつ自然な揺れを実現しています。

■ テクスチャ差し替え（ジャンスカ織り柄なし）
配布データには、標準の織り柄（チェック／ツイード調）を抑えた 「ジャンスカ織り柄なし（全26色）」 差し替え用 BaseColor テクスチャを同梱しています。
  1. 使用している色のマテリアル（SCR_XX_PinaforeAndSuspenders 等）を複製してバックアップします。
  2. Inspectorの lilToon 設定から メインカラー（Main Color）のテクスチャ に、ジャンスカ_織り柄なし_全26色 内の対応色PNGを割り当てます。
  3. SCR_PinaforeBodice・SCR_PinaforeSkirt・SCR_Suspenders に適用されていることを確認します。

■ Performance
  - Triangles / Tris: △ 128,681（全12衣装メッシュ合計）
  - Skinned Mesh Renderers: 12（＋白い吐息 ParticleSystemRenderer 1）
  - Material Slots: 14（SCR_BeretRibbon が3スロット使用）
  - Unique Materials: 10（衣装本体10＋白い吐息1＝計11）
  - Texture Memory（VRAM概算）: 約 58.9 MB（57テクスチャ・最大2048px・最適化済み）
  - 衣装単体アップロード時の Download Size: 約 30.7 MB
  - PhysBone Components: 22

■ 利用規約・お問い合わせ
本商品の利用規約は、同梱の利用規約PDF（日本語・英語・韓国語・簡体字中国語、VN3ライセンス Ver.1.10 準拠）にて定めています。ご利用前に必ず同梱の規約PDF本文をご確認ください。

権利者：＠tei.minae ／ お問い合わせ：fumfum00z2@gmail.com
スコラベル (Scholavelle) 取扱説明書 · 権利者 ＠tei.minae · 更新日 2026年12月27日
