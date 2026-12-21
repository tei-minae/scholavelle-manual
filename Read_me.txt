スコラベル (Scholavelle) 取扱説明書
================================================

トレンチコート・ジャンパースカート・吊りスカートの3スタイルをラジアルメニューで瞬時に切り替えられる、全10アバター対応・全26色の衣装セットです。
小物オンオフ・8種のシルエット微調整に加え、撮影向けの降雪・前ぼけ・風（揺れボーン連動）・白い吐息ギミックも同梱しています。

■ 衣装を導入する
  1. VCCのVRChatアバター用Unity Projectに、Modular Avatar と lilToon を先に導入します。
  2. 使用するアバターに対応した unitypackage をインポートします。
  3. 下の「アバター別の設定」を確認し、素体側のヒール用シェイプキーや非表示パーツ（ウェンディの Clothes_chest、ミルティナの (Wear bra)Breasts_Cow = 0 等）を事前に設定します。
  4. 標準カラーの Assets/Scholavelle_（アバター名）/Prefabs/01_Obsidian.prefab、または他25色が入った Prefabs/ColorVariants/（02〜26）から好みの色のPrefabを 1つだけ 選び、アバター直下へ配置します。色違いを同時に複数配置しないでください。
  5. 【任意・別Prefab】撮影用の雪・風・白い吐息ギミックを使う場合は、衣装Prefabとは別に Assets/Scholavelle_（アバター名）/Prefabs/Scholavelle_PhotoSnow.prefab もアバター直下（衣装Prefabの中ではなく並べて）へ配置します。
  6. GestureManagerまたはVRChatで、スコラベル / Scholavelle の専用メニューを開きます。

  [配置例]
  アバター本体（例: Shinano_kisekae）
  ├─ Armature
  ├─ 01_Obsidian           ← 衣装Prefab（必須・1色のみ）
  └─ Scholavelle_PhotoSnow ← 撮影ギミックPrefab（使いたい場合のみ追加）
GestureManagerはUnity内での動作確認用です。衣装を使用するための必須ツールではありません。厚底ローファーの床合わせ（MA Floor Adjuster）とライティング統一（Anchor Override）は各衣装Prefabにあらかじめ設定されています。

■ 全26色のカラーバリエーション
全10アバター版それぞれに、以下の 全26色 のPrefabを同梱しています。Prefabs/01_Obsidian.prefab を基準とし、02〜26 は Prefabs/ColorVariants/ 内にマテリアル差分のみの Prefab Variant として収録しています。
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
靴下は各カラーの世界観に合わせてホワイトおよびブラック3階調（Deep / Charcoal / Jet）を割り当てています。お好みで SCR_Socks のマテリアルを他の靴下マテリアル（Assets/Scholavelle_（アバター名）/Materials/ 内）へ差し替えることもできます。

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
  Assets/Scholavelle_（アバター名）/Options/SCR_HandBag.prefab
  しなのの場合　Assets/Scholavelle_Shinano/Options/SCR_HandBag.prefab
  1. UnityのHierarchyで、アバター本体の腕のボーンをたどり、持たせたい側の手のボーン（左手または右手の Hand）を探します。ボーン名はアバターによって異なります。
  2. Projectから SCR_HandBag.prefab をその手のボーンにドラッグし、直下の子にします。
  3. 持ち手の中央が原点です。Transformの Position と Rotation を調整し、持ち手を指の内側に合わせます。手を握るポーズで指の食い込みや隙間を確認してください。
  【肩掛けバッグを隠すには】スコラベルの 小物・オンオフ / Items → バッグ / Bag をOFFにします。手持ち版は手のボーンに追従する独立した Mesh Renderer です。バッグの表示切替・高さ・内側・角度のメニューは肩掛け版にのみ作用します。

■ 撮影雪・風・白い吐息ギミック
※衣装Prefabとは別に「Scholavelle_PhotoSnow」Prefabの手動追加が必要です。
  1. 先に衣装Prefab（例: 01_Obsidian）をアバター直下へ配置します。
  2. 続けて、Assets/Scholavelle_（アバター名）/Prefabs/Scholavelle_PhotoSnow.prefab を衣装Prefabの中ではなく、同じアバター直下へ並べて配置します。
  3. これだけで Modular Avatar と同梱NDMFプラグイン（ScholavellePhotoWind）が自動組み込みを行い、スコラベル / Scholavelle → 撮影雪 が使えるようになります。
  - 粉雪・前ぼけ雪（Snowfall / Bokeh）: 雪を降らせる / Snowfall で繊細な粉雪を降らせ、さらに 前ぼけを追加 / Bokeh をONにするとポートレート撮影映えする手前ボケ雪を重ねられます。
  - 風ギミック（Wind / Wind Dir）: 風を吹かせる をONにし、風向き・強さ で左右・前後の向きと強さを調整します。スカートの裾、マフラー、ベレー帽のリボンやチャーム、胸リボン、デフォルトの髪がなびきます。雪を降らせているときは雪の軌道も変わります。
  - 白い吐息（Breath）: 白い吐息 / Breath をONにすると、約5秒ごとに口元（SCR_WhiteBreath）から白い息が広がり、少し上昇しながら消えます。風をONにすると、口元から離れるにつれて風下へ流れます。
  - 雪を降らせずに風と吐息を使うには、雪を降らせる / Snowfall をOFFのまま、風と白い吐息を両方ONにしてください。
  - 【髪型を変更する場合のご注意】髪のなびきは、対応する全10アバターのデフォルトヘアに合わせて調整しています。別売りのヘアや、ボーン名・階層を変更した髪は動作保証の対象外です。髪がなびかない場合も、衣装・雪・白い吐息の風演出は引き続き使えます。
  - 軽量化・オフライン時の注意: 撮影ギミックが不要な場合やアップロード容量・パフォーマンスを抑えたい場合は、Scholavelle_PhotoSnow Prefab を配置せず（またはEditorOnlyにして）アップロードしてください。衣装本体のみで問題なく動作します。

■ 床合わせ・揺れもの・ライティング設定
  - MA Floor Adjuster（床位置の自動補正）: 厚底ローファーに合わせて、全10アバターの衣装Prefab内に MA_FloorAdjuster を事前配置済みです。足を地面にぴったり接地させ、床への沈み込みや浮きを防ぎます。他の靴や別ギミックの床補正と併用する場合は、衣装側の MA_FloorAdjuster を無効化してください。
  - Anchor Override（光の当たり方統一）: 全10アバターの衣装ルートに MA Mesh Settings を設定し、各アバター素体のアンカーへ揃えています。ワールドのライトプローブ環境でも顔・体と衣装の明るさが自然に馴染みます。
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
スコラベル (Scholavelle) 取扱説明書 · 権利者 ＠tei.minae · 更新日 2026年12月15日
