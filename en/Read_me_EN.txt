Scholavelle User Guide
================================================

A 26-color outfit set supporting 10 avatars, letting you switch seamlessly between Trench Coat, Jumper Skirt, and Suspender Skirt styles via the radial menu.
Includes accessory toggles, 8 silhouette fine-tuning sliders, plus photography gimmicks: Snowfall, Foreground Bokeh, Wind (PhysBone-linked), and White Breath.

■ Installing the Outfit
  1. Install Modular Avatar and lilToon into your VCC VRChat Avatar Unity project first.
  2. Import the unitypackage matching your avatar.
  3. Check Per-Avatar Settings below and configure any required body heel blendshapes or hidden meshes (e.g., Wendy's Clothes_chest, Milltina's (Wear bra)Breasts_Cow = 0).
  4. Choose one color prefab—either the standard Assets/Scholavelle_<Avatar>/Prefabs/01_Obsidian.prefab or one of the 25 variants (02–26) in Prefabs/ColorVariants/—and drop it directly under your avatar root. Do not place multiple color variants at once.
  5. [Optional Separate Prefab] If you want the photography snow, wind, and white breath gimmicks, also drop Assets/Scholavelle_<Avatar>/Prefabs/Scholavelle_PhotoSnow.prefab directly under your avatar root (side-by-side, not nested inside the outfit prefab).
  6. Open the スコラベル / Scholavelle menu in GestureManager or VRChat.

  [Hierarchy Example]
  Avatar Root (e.g. Shinano_kisekae)
  ├─ Armature
  ├─ 01_Obsidian           <- Outfit Prefab (Required, 1 color only)
  └─ Scholavelle_PhotoSnow <- Photo Gimmick Prefab (Optional add-on)
GestureManager is only for testing inside Unity and is not required to use the outfit. Platform loafer floor alignment (MA Floor Adjuster) and unified lighting (Anchor Override) are pre-configured in every outfit prefab.

■ 26 Color Variations
All 10 avatar versions include the following 26 color prefabs. Prefabs/01_Obsidian.prefab (Obsidian) is the base prefab, while 02–26 are lightweight Prefab Variants inside Prefabs/ColorVariants/.
  01: Obsidian  |  White
  02: Iris  |  White
  03: Charcoal  |  Black (Charcoal)
  04: Wisteria  |  Black (Charcoal)
  05: Rose  |  White
  06: Rouge  |  Black (Jet)
  07: Jade  |  White
  08: Frost  |  White
  09: Sage  |  White
  10: Lilac  |  White
  11: Sapphire  |  Black (Deep)
  12: Emerald  |  Black (Jet)
  13: Amber  |  Black (Jet)
  14: Bordeaux  |  White
  15: Ink  |  White
  16: Olive  |  White
  17: Garnet  |  Black (Deep)
  18: Peacock  |  Black (Deep)
  19: Amethyst  |  Black (Charcoal)
  20: Lapis  |  Black (Deep)
  21: Sky  |  White
  22: Forest  |  White
  23: Apricot  |  White
  24: Terracotta  |  Black (Jet)
  25: Cranberry  |  Black (Jet)
  26: Saffron  |  Black (Jet)
Socks are matched to each palette using White or three Black shades (Deep / Charcoal / Jet). You can freely swap the material on SCR_Socks using the materials in Assets/Scholavelle_<Avatar>/Materials/.

■ Per-Avatar Settings & MA Blendshape Sync
  [Shinano (Shinano)] Floor: -10.2 mm | Sync: Breasts_big, Breasts_flat
    Set Toe_heels on the avatar body to 100. Chest shapes (Breasts_big / Breasts_flat) sync automatically via MA Blendshape Sync.
  [Eku (Eku)] Floor: -15.6 mm | Sync: Breast_big, Breast_big_inside, Breast_inside, Breast_small, Foot_heels
    Set Foot_heels on the body to 100 (synced with socks). Hiding the base Spats mesh is recommended to prevent clipping.
    Eku’s dress-up prefabs, including Eku_Dressup, have Foot_heels set to 0 by default. If the socks show through the toes of the loafers, adjust the setting on the avatar’s body.
    1. In Unity’s Hierarchy, expand the Eku avatar and select Body_base directly under it.
    2. In the Inspector, open BlendShapes under Skinned Mesh Renderer.
    3. Set Foot_heels to 100. Leave Foot_highheels at 0.
    MA Blendshape Sync automatically copies the value from the body to the socks (SCR_Socks). If you adjust only the sock slider, it returns to the value on the body.
    See the steps and comparison
    https://tei-minae.github.io/scholavelle-manual/en/#eku-foot-heels
  [Miriam (Miriam)] Floor: +9.6 mm | Sync: Breast, Foot_heel
    Set Foot_heel on the body to 100. The beret has Miriam_hair pre-applied to fit Miriam's hairstyle.
  [Urara (Urara)] Floor: -15.4 mm | Sync: Breast_Big, Breast_Small, Toe_Heels
    Set Toe_Heels on the body to 80. The beret has urara_hair pre-applied to fit Urara's hairstyle.
  [Ramune (Ramune)] Floor: -18.4 mm | Sync: Breast_Basis_Inside, Breast_Big, Breast_Big_Inside, Breast_Little, Breast_Middle, Heel_Middle
    Set Heel_Middle on the body to 100. Default Breast_Basis_Inside (100) and breast size shapes sync automatically via MA Blendshape Sync.
  [Wendy (Wendy)] Floor: +13.6 mm | Sync: Breasts_big, Breasts_closer, Breasts_flat, Breasts_small, Toe_heels
    Set Toe_heels on the body to 100 and hide the default Clothes_chest object. Breast shapes including Breasts_closer (100) sync automatically.
  [Chocolat (Chocolat)] Floor: -21.4 mm | Sync: Breasts_big, Breasts_push_up, Breasts_small, Foot_HighHeel
    Set Foot_HighHeel on the body to 100. Default breast shape (Breasts_small = 75) and other chest shapes sync automatically.
  [NanaseNoir (NanaseNoir)] Floor: -31.9 mm | Sync: 14_Breast_big, 15_Breast_small
    Set Highheels on main_body to 55. The beret has NanaseNoir_hair pre-applied for her hairstyle.
  [Milltina (Milltina)] Floor: -17.2 mm | Sync: (No bra)Breasts_Small, (Wear bra)Breasts_Cow, (Wear bra)Breasts_Normal, Foot_heel
    Set Foot_heel to 70 and be sure to set (Wear bra)Breasts_Cow to 0 (the default value of 100 causes clipping). The beret has Milltina_hair pre-applied.
  [SiuSiu (SiuSiu)] Floor: +18.7 mm | Sync: breasts_big, breasts_bra, breasts_bra2, breasts_small, slim_back
    Hide SiuSiu's default clothing objects (Costume_Cloth*, etc.). If clipping occurs in certain poses, adjust shrink_hip_lower2–4 and shrink_leg_upper1 on Body_Base.

■ Using the Radial Menu
  [着こなし / Style] コート / Coat (SCROutfitStyle = 0 / Toggle): Default full Trench Coat style.
  [着こなし / Style] ジャンスカ / Jumper (SCROutfitStyle = 1 / Toggle): Removes the trench coat for the Jumper Skirt look (bag strap position adjusts automatically).
  [着こなし / Style] 吊りスカート / Suspender (SCROutfitStyle = 2 / Toggle): Removes the jumper bodice for the Suspender Skirt style.
  [小物・オンオフ / Items] マフラー / Scarf (SCRScarfOn / Toggle): Toggles the scarf ON / OFF (Default: ON).
  [小物・オンオフ / Items] ベレー帽・頭飾り / Beret (SCRHeadAccessoriesOn / Toggle): Toggles the beret, ribbon, and charm ON / OFF (Default: ON).
  [小物・オンオフ / Items] ベレー帽耳出し / Beret Back (SCRBeretEarOut / Radial): Smoothly shifts the beret backward to clear animal ears or voluminous hair.
  [小物・オンオフ / Items] バッグ / Bag (SCRBagOn / Toggle): Toggles the satchel bag ON / OFF (Default: ON).
  [衣装調整 / Adjust] コート袖細め / Coat Sleeve (SCR_Coat_SleeveSlim / Radial): Slims down the trench coat sleeves.
  [衣装調整 / Adjust] コート腰細め / Coat Waist (SCR_Coat_WaistSlim / Radial): Tapers the trench coat waist.
  [衣装調整 / Adjust] コート襟狭め / Coat Collar (SCR_Coat_CollarNarrow / Radial): Narrows the coat collar (useful when wearing without the scarf).
  [衣装調整 / Adjust] マフラー下 / Scarf Down (SCR_Scarf_FrontDown / Radial): Lowers the front of the scarf for clearer visibility around the chin/mouth.
  [衣装調整 / Adjust] マフラー幅 / Scarf Slim (SCR_Scarf_WidthNarrow / Radial): Narrows the horizontal width of the scarf.
  [衣装調整 / Adjust] ブラウス袖 / Blouse Slim (SCR_Blouse_SleeveSlim / Radial): Slims down the blouse sleeves.
  [衣装調整 / Adjust] バッグ内側 / Bag In (SCR_Bag_IN / Radial): Pulls the satchel bag and strap closer to the body.
  [衣装調整 / Adjust] バッグ角度 / Bag Angle (SCR_Bag_Angle / Radial): Fine-tunes the tilt angle of the satchel bag.
  [撮影雪 (Photo Snow)] 雪を降らせる / Snowfall (SKR_PhotoSnow_On / Toggle): Emits fine falling powder snow around your avatar (requires Scholavelle_PhotoSnow).
  [撮影雪 (Photo Snow)] 前ぼけを追加 / Bokeh (SKR_PhotoSnow_Bokeh / Toggle): Adds soft foreground bokeh snow particles for portrait photography.
  [撮影雪 (Photo Snow)] 風を吹かせる (Wind) (SCR_PhotoWind_On / Toggle): Enables wind affecting snow particles as well as outfit & hair PhysBones.
  [撮影雪 (Photo Snow)] 風向き・強さ (Wind Dir) (SCR_PhotoWind_X / Z / 2-Axis Puppet): Controls horizontal/forward wind direction and strength.
  [撮影雪 (Photo Snow)] 白い吐息 / Breath (SCR_Breath_On / Toggle): Emits soft winter white breath particles near the mouth.
Style, Items, and Adjust parameters are Saved across worlds. Snow, Wind, and White Breath are photography effects and reset automatically (Saved=OFF).

■ Photography Gimmicks (Snow, Wind & White Breath)
*Requires manually adding the separate Scholavelle_PhotoSnow prefab in addition to the outfit prefab.
  1. First, place your chosen outfit prefab (e.g. 01_Obsidian) directly under your avatar root.
  2. Next, place Assets/Scholavelle_<Avatar>/Prefabs/Scholavelle_PhotoSnow.prefab directly under the same avatar root (do not nest inside the outfit prefab).
  3. Modular Avatar and the bundled NDMF plugin (ScholavellePhotoWind) automatically build the animations and add スコラベル / Scholavelle -> 撮影雪.
  - Snowfall & Foreground Bokeh: Turn on 雪を降らせる / Snowfall for fine falling snow, and add 前ぼけを追加 / Bokeh for cinematic foreground bokeh snow in photos.
  - PhysBone-Linked Wind: Enable 風を吹かせる and steer 風向き・強さ (2-Axis Puppet) to blow not only the snow particles, but also skirt hems, scarf, beret bow/charm, neck ribbon, and hair PhysBones in sync.
  - White Breath: Toggle 白い吐息 / Breath to emit periodic warm white mist near the mouth (SCR_WhiteBreath).
  - Optimization Tip: If you do not need photography effects or want a lighter upload, simply omit (or mark EditorOnly) the Scholavelle_PhotoSnow prefab. The outfit works completely standalone.

■ Floor Alignment, Physics & Lighting
  - MA Floor Adjuster: Each of the 10 avatar prefabs includes a calibrated MA_FloorAdjuster matching the platform loafer sole height so feet sit cleanly on the floor. Disable MA_FloorAdjuster if combining with another floor-adjustment gimmick.
  - Anchor Override (Unified Lighting): MA Mesh Settings is pre-configured on the outfit root to share the avatar body's probe anchor, keeping skin and clothing brightness consistent under world lighting.
  - PhysBone Setup: 22 PhysBones are tuned across the skirt hem (12 chains with colliders and angle limits), scarf, beret ribbon, charm, neck ribbon, and satchel bag to balance natural sway with minimal clipping while running or crouching.

■ Plain (Weave-Free) Jumper Skirt Textures
The package includes optional weave-free (solid) Jumper Skirt BaseColor textures for all 26 colors for a cleaner minimalist look.
  1. Duplicate your color's material (e.g., SCR_XX_PinaforeAndSuspenders) as a backup.
  2. In lilToon Inspector, replace the Main Color texture with the matching PNG from the weave-free texture folder (ジャンスカ_織り柄なし_全26色).
  3. Verify that SCR_PinaforeBodice, SCR_PinaforeSkirt, and SCR_Suspenders reflect the updated material.

■ Performance
  - Triangles / Tris: △ 128,681 (total across 12 outfit meshes)
  - Skinned Mesh Renderers: 12 (+ 1 White Breath ParticleSystemRenderer)
  - Material Slots: 14 (SCR_BeretRibbon uses 3 slots)
  - Unique Materials: 10 (10 outfit + 1 White Breath = 11 total)
  - Texture Memory (Est. VRAM): ~58.9 MB (57 textures, max 2048px, optimized)
  - Outfit Download Size: ~30.7 MB
  - PhysBone Components: 22

■ Terms of Use & Contact
Full terms are provided in the bundled Terms of Use PDFs (Japanese, English, Korean, Simplified Chinese — based on VN3 License Ver. 1.10). Please be sure to read the full PDF before use. The Japanese original governs.

Rights Holder: ＠tei.minae / Contact: fumfum00z2@gmail.com
Scholavelle User Guide · Rights Holder ＠tei.minae · Updated December 15, 2026
