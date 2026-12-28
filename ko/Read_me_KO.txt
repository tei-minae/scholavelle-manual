스콜라벨 (Scholavelle) 사용설명서
================================================

트렌치코트·점퍼스커트·멜빵스커트 3가지 스타일을 라디얼 메뉴로 즉시 전환할 수 있는 전 15개 아바타 대응·전 26색 의상 세트입니다.
소품 ON/OFF 및 8종 실루엣 미세 조정 기능과 함께, 촬영용 눈 내림·전경 보케·바람(흔들림 본 연동)·하얀 입김 기믹을 동봉하고 있습니다.

■ 의상 도입하기
  1. VCC의 VRChat 아바타용 Unity 프로젝트에 Modular Avatar와 lilToon을 먼저 설치합니다.
  2. 해당 아바타의 ZIP 파일을 각각 풀고 part01의 .unitypackage를 열어 모든 항목을 임포트하세요. 14~26번 색상을 사용하려면 임포트와 컴파일이 끝난 후 part02를 추가하세요.
  3. 아래 「아바타별 설정」을 확인하여 소체의 힐 셰이프키 및 비표시 파츠(웬디의 Clothes_chest, 밀티나의 (Wear bra)Breasts_Cow = 0 등)를 사전에 설정합니다.
  4. Assets/M.T.P_/Scholavelle_(아바타명)/Prefabs/01_Obsidian.prefab을 아바타 바로 아래에 배치합니다. 다른 색상을 사용하려면 대신 Prefabs/ColorVariants/에서 원하는 프리팹을 하나만 선택하세요.
  5. [선택·별도 Prefab] 촬영용 눈·바람·하얀 입김 기믹을 사용할 경우, 의상 Prefab과 별도로 Assets/M.T.P_/Scholavelle_(아바타명)/Prefabs/Scholavelle_PhotoSnow.prefab 도 아바타 바로 아래(의상 Prefab 내부가 아닌 나란히)에 추가 배치합니다.
  6. GestureManager 또는 VRChat에서 スコラベル / Scholavelle 전용 메뉴를 엽니다.

  [배치 예시]
  아바타 본체 (예: Shinano_kisekae)
  ├─ Armature
  ├─ 01_Obsidian           ← 의상 Prefab (필수·1색만)
  └─ Scholavelle_PhotoSnow ← 촬영 기믹 Prefab (사용할 경우에만 추가)
GestureManager는 Unity 내부 동작 확인용 도구이며 필수 구성요소는 아닙니다. 통굽 로퍼용 바닥 높이 보정(MA Floor Adjuster)과 광원 통일(Anchor Override)은 모든 의상 Prefab에 기본 설정되어 있습니다.

■ 전 26색 컬러 바리에이션
스콜라벨의 색상은 총 26가지입니다. 아바타별로 Prefabs의 01_Obsidian.prefab을 확인하고, ColorVariants 폴더가 있으면 그 안에서 다른 색상도 선택할 수 있습니다. 나기 착용 예시에서는 01 옵시디언을 사용합니다.
  01: Obsidian (옵시디언)  |  화이트 (흰색)
  02: Iris (아이리스)  |  화이트 (흰색)
  03: Charcoal (차콜)  |  블랙 (차콜)
  04: Wisteria (위스테리아)  |  블랙 (차콜)
  05: Rose (로즈)  |  화이트 (흰색)
  06: Rouge (루즈)  |  블랙 (제트)
  07: Jade (제이드)  |  화이트 (흰색)
  08: Frost (프로스트)  |  화이트 (흰색)
  09: Sage (세이지)  |  화이트 (흰색)
  10: Lilac (라일락)  |  화이트 (흰색)
  11: Sapphire (사파이어)  |  블랙 (딥)
  12: Emerald (에메랄드)  |  블랙 (제트)
  13: Amber (앰버)  |  블랙 (제트)
  14: Bordeaux (보르도)  |  화이트 (흰색)
  15: Ink (잉크)  |  화이트 (흰색)
  16: Olive (올리브)  |  화이트 (흰색)
  17: Garnet (가넷)  |  블랙 (딥)
  18: Peacock (피콕)  |  블랙 (딥)
  19: Amethyst (아메시스트)  |  블랙 (차콜)
  20: Lapis (라피스)  |  블랙 (딥)
  21: Sky (스카이)  |  화이트 (흰색)
  22: Forest (포레스트)  |  화이트 (흰색)
  23: Apricot (애프리콧)  |  화이트 (흰색)
  24: Terracotta (테라코타)  |  블랙 (제트)
  25: Cranberry (크랜베리)  |  블랙 (제트)
  26: Saffron (사프란)  |  블랙 (제트)
양말은 각 배색에 맞춰 화이트 및 블랙 3단계(Deep / Charcoal / Jet)가 적용되어 있습니다. 취향에 따라 SCR_Socks의 머티리얼을 Assets/M.T.P_/Scholavelle_(아바타명)/Materials/ 내 다른 양말 머티리얼로 교체할 수 있습니다.

■ 아바타별 설정 및 MA Blendshape Sync 대응
  [시나노 (Shinano)] Floor: -10.2 mm | Sync: Breasts_big, Breasts_flat
    소체의 Toe_heels를 100으로 설정해 주세요. 가슴 크기(Breasts_big / Breasts_flat)는 MA Blendshape Sync로 자동 연동됩니다.
  [에쿠 (Eku)] Floor: -15.6 mm | Sync: Breast_big, Breast_big_inside, Breast_inside, Breast_small, Foot_heels
    소체의 Foot_heels를 100으로 설정해 주세요(양말과 자동 동기화). 관통 방지를 위해 소체의 Spats는 비표시를 권장합니다.
    에쿠의 의상 교체용 프리팹(Eku_Dressup 등)은 소체의 Foot_heels 기본값이 0입니다. 양말이 로퍼 앞코를 뚫고 나오면 다음 순서로 소체 설정을 변경해 주세요.
    1. Unity의 Hierarchy에서 에쿠 아바타를 펼치고 바로 아래에 있는 Body_base를 선택합니다.
    2. Inspector의 Skinned Mesh Renderer에서 BlendShapes를 펼칩니다.
    3. Foot_heels를 100으로 설정합니다. Foot_highheels는 0으로 유지해 주세요.
    MA Blendshape Sync가 소체의 값을 양말(SCR_Socks)에 자동으로 반영합니다. 양말 쪽 값만 변경하면 소체에 설정된 값으로 돌아갑니다.
    설정 방법 및 비교 이미지
    https://tei-minae.github.io/scholavelle-manual/ko/#eku-foot-heels
  [미리암 (Miriam)] Floor: +9.6 mm | Sync: Breast, Foot_heel
    소체의 Foot_heel을 100으로 설정해 주세요. 베레모에는 헤어에 맞춘 Miriam_hair가 기본 적용되어 있습니다.
  [우라라 (Urara)] Floor: -15.4 mm | Sync: Breast_Big, Breast_Small, Toe_Heels
    소체의 Toe_Heels를 80으로 설정해 주세요. 베레모에는 헤어에 맞춘 urara_hair가 기본 적용되어 있습니다.
  [라무네 (Ramune)] Floor: -18.4 mm | Sync: Breast_Basis_Inside, Breast_Big, Breast_Big_Inside, Breast_Little, Breast_Middle, Heel_Middle
    소체의 Heel_Middle을 100으로 설정해 주세요. 소체 기본 Breast_Basis_Inside(초기값 100) 및 각종 가슴 셰이프키는 MA Blendshape Sync로 자동 연동됩니다.
  [웬디 (Wendy)] Floor: +13.6 mm | Sync: Breasts_big, Breasts_closer, Breasts_flat, Breasts_small, Toe_heels
    소체의 Toe_heels를 100으로 설정하고, 소체 기본 Clothes_chest를 비표시로 해 주세요. Breasts_closer(초기값 100)를 포함한 가슴 셰이프키는 자동 연동됩니다.
  [쇼콜라 (Chocolat)] Floor: -21.4 mm | Sync: Breasts_big, Breasts_push_up, Breasts_small, Foot_HighHeel
    소체의 Foot_HighHeel을 100으로 설정해 주세요. 기본 가슴 설정(Breasts_small = 75) 및 각종 가슴 셰이프키는 자동 연동됩니다.
  [나나세 누아르 (NanaseNoir)] Floor: -31.9 mm | Sync: 14_Breast_big, 15_Breast_small
    소체의 Highheels를 55로 설정해 주세요. 베레모에는 헤어에 맞춘 NanaseNoir_hair가 기본 적용되어 있습니다.
  [밀티나 (Milltina)] Floor: -17.2 mm | Sync: (No bra)Breasts_Small, (Wear bra)Breasts_Cow, (Wear bra)Breasts_Normal, Foot_heel
    소체의 Foot_heel을 70으로 설정하고, (Wear bra)Breasts_Cow를 반드시 0으로 변경해 주세요(초기값 100 상태에서는 의상이 관통합니다). 베레모에는 Milltina_hair가 기본 적용되어 있습니다.
  [siusiu (SiuSiu)] Floor: +18.7 mm | Sync: breasts_big, breasts_bra, breasts_bra2, breasts_small, slim_back
    소체의 기본 의상 파츠(Costume_Cloth* 등)를 비표시로 해 주세요. 포즈에 따라 속옷이나 소체가 겹치는 경우 소체의 shrink_hip_lower2~4 / shrink_leg_upper1을 조정해 주세요.
  [Lapwing]  MA Floor Adjuster -5.0 mm  |  MA Blendshape Sync 없음
    Unity Hierarchy에서 LapwingBody를 펼친 뒤 각 메시의 Inspector → Skinned Mesh Renderer → BlendShapes를 엽니다.
    1. Body2에서 footHighHeel을 18, toeShrink를 100으로 설정합니다. 소체의 기본 양말 Sox는 숨긴 상태로 둡니다.
    2. Underwear에서 topHide를 100으로 설정합니다. 기본 포니테일을 사용할 때는 HairPony의 ribbon_hide도 100으로 설정합니다.
    3. Scholavelle_Lapwing/Prefabs에서 원하는 색상의 의상 프리팹을 하나 골라 LapwingBody 바로 아래에 배치합니다.
    SCR_Socks의 footHighHeel과 Short는 모두 100으로 유지합니다. 소체의 힐 설정과 자동으로 연동되지 않습니다.
    SCR_Beret의 Lapwing_hair는 포니테일이 통과하도록 100으로 설정되어 있습니다. 소체의 upperChestFlat과 의상의 Chest_Fit도 자동으로 연동되지 않습니다.

    피부가 의상을 뚫고 보일 때의 Body2 설정 예시
    착용 예시에서는 아래 항목을 모두 100으로 설정해 의상 안쪽의 피부를 숨겼습니다. shoulderRound는 기본값 69.3을 유지합니다.
    - 어깨·팔  |  shoulderHide1, shoulderHide2, upperArmHide1, upperArmHide2, upperArmHide3, elbowHide, lowerArmHide
    - 가슴·몸통  |  upperChestHide1, upperChestHide2, upperChestSideHide, lowerChestHide, spineHide
    - 골반  |  upperHipHide, upperHipHide2, upperHipHide3

    Lapwing 숄더백
    스타일을 전환하면 SCR_SatchelBag의 Down 값이 자동으로 바뀌어 어깨끈과 가방이 함께 내려갑니다. 26가지 색상에 모두 적용됩니다.
    스타일  |  Down (자동)  |  Down 0% 기준 하강 거리
    트렌치코트  |  0%  |  0 mm
    점퍼스커트  |  34%  |  7.6 mm
    멜빵스커트  |  50%  |  11.2 mm
    어깨끈이 떠 보이면 衣装調整 / Adjust → バッグ上げ / Bag Up을 0으로 돌려 주세요. 선택한 스타일의 기본 높이로 돌아갑니다.
    의상 프리팹과 같은 계층에 Scholavelle_PhotoSnow를 추가하고 撮影雪 → 風を吹かせる (Wind)를 켜세요. HairPony의 포니테일은 크게, 앞머리는 살짝 흔들립니다.
    https://tei-minae.github.io/scholavelle-manual/ko/#lapwing

  [나기 / Nagi]  MA Floor Adjuster -58.3 mm  |  MA Blendshape Sync  front_chest_big, front_chest_small
    Unity의 Project 창에서 Assets/Nagi/prefab/Nagi_costom.prefab을 Hierarchy로 드래그합니다. 이미 이 프리팹을 씬에 배치했다면 그대로 사용하세요.
    의상 교체용 프리팹에서는 ribbon, shoes, sweater가 기본적으로 꺼져 있습니다. 기존 의상이 겹쳐 보이면 이 세 오브젝트를 꺼 주세요.

    1. 소체와 헤어 설정하기
    Hierarchy에서 Nagi_costom을 펼치고 nagi_body를 선택합니다. Inspector에서 Skinned Mesh Renderer → BlendShapes를 엽니다. 앞머리와 뒷머리도 각 메시에서 따로 설정하세요.
    nagi_body → toe_highheel = 80
    hair_front / hair_back → for_hat = 100
    SCR_Socks → toe_highheel = 100, Short = 0
    소체와 양말의 힐 설정값은 서로 다릅니다. nagi_body의 toe_highheel2와 toe_bend는 0으로 둡니다. SCR_Socks의 toe_highheel은 소체와 동기화되지 않으므로 기본값 100을 유지하세요. Short는 0입니다.
    nagi_body에서 다음 8개 항목을 모두 100으로 설정합니다. 어깨 키의 철자는 소체에 표시된 대로 sholder입니다.
    몸통·가슴  |  hide_spine, hide_chest
    어깨  |  hide_sholder_L, hide_sholder_R
    위팔  |  hide_upper_arm_L, hide_upper_arm_R
    아래팔  |  hide_lower_arm_L, hide_lower_arm_R

    2. 의상과 촬영 효과 배치하기
    Assets/M.T.P_/Scholavelle_Nagi/Prefabs/
    Nagi_costom 바로 아래에 01_Obsidian.prefab을 배치합니다. 의상은 한 가지 색상만 사용하세요.
    눈·바람·하얀 입김을 사용하려면 Scholavelle_PhotoSnow.prefab도 같은 아바타 바로 아래에 의상과 나란히 배치하세요.
    통굽 로퍼용 MA Floor Adjuster는 −58.3 mm로 설정되어 있습니다. 다른 바닥 높이 보정과 중복되지 않게 해 주세요.
    nagi_body의 front_chest_big 또는 front_chest_small로 가슴 크기를 조절합니다. MA Blendshape Sync를 통해 코트, 블라우스, 목 리본, 머플러, 점퍼스커트 상의, 스커트, 멜빵 등 7개 부위에 반영됩니다.
    Items → Beret Back으로 베레모를 뒤로 옮기면 SCR_BeretRibbon의 Beret_back도 연동됩니다. 기본 헤어가 모자를 뚫고 나오면 앞머리와 뒷머리의 for_hat이 모두 100인지 확인하세요.

    3. 스타일 전환하기
    Gesture Manager 또는 VRChat에서 Scholavelle → Style을 엽니다. 선택한 스타일에 맞춰 가방의 어깨끈과 머플러가 자동으로 조절됩니다.
    아래 값은 확인용입니다. SCR_Blouse에서 해당 스타일의 핏 조절 키만 100이 되고 나머지 두 키는 0이 됩니다. 직접 설정할 필요가 없습니다.
    트렌치코트 · 블라우스 Pinafore_fit = 100 · 가방 PinaforeFit = 0 · 머플러 WithoutCoat_Fit = 0
    점퍼스커트 · 블라우스 JumperSkirt_Fit = 100 · 가방 PinaforeFit = 70 · 머플러 WithoutCoat_Fit = 100
    멜빵스커트 · 블라우스 Blouse_and_skirt_fit = 100 · 가방 PinaforeFit = 71 · 머플러 WithoutCoat_Fit = 100
    https://tei-minae.github.io/scholavelle-manual/ko/#nagi

  [카구야 / Kaguya]  MA Floor Adjuster 0.0 mm  |  MA Blendshape Sync  Breast_small_____胸_小, Breast_big(limit), Breast_Big_____胸_大(mizuki), Breast_yose_____胸_寄せ, Waist_thin_____腰_細く, Foot_heel_OFF_____足_ヒールオフ, Foot_Hiheel_____足_ハイヒール
    ※ 풀기능 버전 kaguya.prefab은 파라미터를 250 / 256 bits 사용하므로 본 의상을 추가하면 업로드 오류가 발생합니다.
    ・kaguya limit.prefab(권장): 기본 기믹 유지 (여유 133 bits)
    ・kaguya none.prefab: 경량 최소 구성 (여유 248 bits)
    업로드 전에 kaguya_cloth를 비활성화하거나 EditorOnly로 설정(또는 삭제)해 주세요. 꼬리(tail_mofu9)도 동일합니다.
    Assets/M.T.P_/Scholavelle_Kaguya/Prefabs/에서 의상 1색(및 선택 사항 Scholavelle_PhotoSnow.prefab)을 아바타 바로 아래에 배치하세요.
    https://tei-minae.github.io/scholavelle-manual/ko/#kaguya

  [Fyuett]  MA Floor Adjuster -22.1 mm  |  MA Blendshape Sync  Beret_back
    베레모에서 리본으로 연동 (SCR_Beret → SCR_BeretRibbon)
    Hierarchy에 Fyuett_Kisekae.prefab을 배치하세요. 로퍼를 신기려면 소체의 Body_01을 선택하고 Skinned Mesh Renderer → BlendShapes에서 heel_01을 70으로 설정하세요.
    Assets/M.T.P_/Scholavelle_Fyuett/Prefabs/ 안의 01_Obsidian.prefab 또는 ColorVariants/에서 한 가지 색상을 선택해 아바타 바로 아래에 배치하세요.
    양말 SCR_Socks의 heel_01은 기본값 100을 유지하세요. 소체와 양말의 값은 자동으로 연동되지 않습니다.
    Items → Beret Back을 사용하세요. 0%에서는 Fyuett_hair가 100이고, 50%에서는 두 키가 모두 0이 됩니다. 100%에서는 Beret_back이 100이 됩니다. 리본 참도 함께 움직입니다. 두 키를 동시에 올리지 마세요.
    Fyuett용 v2_part01을 설치하고 Prefabs/Scholavelle_PhotoSnow.prefab을 아바타 바로 아래에 의상과 나란히 배치하세요. Photo Snow → Wind를 켜고 Wind Dir에서 방향과 강도를 조절하세요. Wind를 끄면 원래의 머리카락 움직임으로 돌아갑니다.
    같은 프로젝트에 다른 아바타용 이전 패키지도 설치한다면 공통 바람 설정이 덮어써지지 않도록 Fyuett용 v2_part01을 마지막에 임포트하세요.
    https://tei-minae.github.io/scholavelle-manual/ko/#fyuett

  [마요(MAYO) 로퍼와 양말 설정]
    MAYO_Kaihen.prefab 바로 아래에 의상 프리팹을 하나만 배치하세요. 다른 아바타용 의상을 이미 설치했더라도 MAYO용 part01부터 설치하세요.
    로퍼를 신을 때는 바디에만 힐 각도를 설정하세요. 의상을 추가하거나 신발을 표시 또는 숨겨도 셰이프키 값은 자동으로 바뀌지 않습니다.
    Unity Hierarchy에서 아바타 바로 아래의 Body_2와 의상 Prefab 안의 SCR_Socks를 차례로 선택하세요. Inspector의 Skinned Mesh Renderer → BlendShapes에서 아래 값을 설정하세요. 신발은 의상 안의 SCR_PlatformLoafers 체크박스로 표시하거나 숨길 수 있습니다.

    【로퍼 착용】
    로퍼  SCR_PlatformLoafers  표시
    바디  Body_2 / Heeled_Feet_Extreme = 70
    양말  SCR_Socks / Loafers_Fit = 100
    양말  SCR_Socks / Heeled_Feet_Extreme = 0

    【로퍼를 벗고 발을 편 상태】
    로퍼  SCR_PlatformLoafers  숨김
    바디  Body_2 / Heeled_Feet_Extreme = 0
    양말  SCR_Socks / Loafers_Fit = 0
    양말  SCR_Socks / Heeled_Feet_Extreme = 0

    양말에 힐 각도를 두 번 적용하지 마세요
    Loafers_Fit에는 로퍼에 맞춰 발끝을 내리는 변형이 이미 포함되어 있습니다. 양말의 Heeled_Feet_Extreme까지 70으로 설정하면 양말이 신발 밑창을 뚫고 나옵니다. 양말에서는 이 값을 항상 0으로 유지하고 MA Blendshape Sync로 바디와 동기화하지 마세요.
    발등이 신발 위로 튀어나오면 Body_2의 Heeled_Feet_Extreme이 70인지 확인하세요.
    바디와 양말의 Heeled_Feet_Normal은 모두 0으로 설정하세요. 로퍼 자체에는 힐용 블렌드셰이프가 없습니다. 양말 길이(Short)를 바꿔도 설정은 같습니다.
    기본 스타킹에서 갈아신을 때는 MAYO_Stocking을 숨기고 Body_2의 Stocking과 Shrink_로 시작하는 모든 키를 0으로 되돌리세요.
    https://tei-minae.github.io/scholavelle-manual/ko/#mayo

■ 전용 라디얼 메뉴 사용하기
  [着こなし / Style] コート / Coat (SCROutfitStyle = 0 / 토글): 트렌치코트를 착용한 기본 스타일로 전환합니다(초기 상태).
  [着こなし / Style] ジャンスカ / Jumper (SCROutfitStyle = 1 / 토글): 코트를 벗고 점퍼스커트 스타일로 전환합니다. 가방 위치도 자동 최적화됩니다.
  [着こなし / Style] 吊りスカート / Suspender (SCROutfitStyle = 2 / 토글): 점퍼스커트 상의를 제거하고 멜빵스커트 스타일로 전환합니다.
  [小物・オンオフ / Items] マフラー / Scarf (SCRScarfOn / 토글): 머플러 표시를 ON / OFF 합니다(초기값 ON).
  [小物・オンオフ / Items] ベレー帽・頭飾り / Beret (SCRHeadAccessoriesOn / 토글): 베레모·리본·참 표시를 ON / OFF 합니다(초기값 ON).
  [小物・オンオフ / Items] ベレー帽耳出し / Beret Back (SCRBeretEarOut / 라디얼): 동물 귀나 헤어스타일에 맞춰 베레모 위치를 뒤쪽으로 부드럽게 이동합니다.
  [小物・オンオフ / Items] バッグ / Bag (SCRBagOn / 토글): 사첼백 표시를 ON / OFF 합니다(초기값 ON).
  [衣装調整 / Adjust] コート袖細め / Coat Sleeve (SCR_Coat_SleeveSlim / 라디얼): 트렌치코트 소매 폭을 슬림하게 조정합니다.
  [衣装調整 / Adjust] コート腰細め / Coat Waist (SCR_Coat_WaistSlim / 라디얼): 트렌치코트 허리 라인을 슬림하게 정돈합니다.
  [衣装調整 / Adjust] コート襟狭め / Coat Collar (SCR_Coat_CollarNarrow / 라디얼): 머플러 미착용 시 등에 코트 칼라 폭을 좁게 정돈합니다.
  [衣装調整 / Adjust] マフラー下 / Scarf Down (SCR_Scarf_FrontDown / 라디얼): 머플러 앞쪽 높이를 낮춰 입·턱 주변이 잘 보이게 조정합니다.
  [衣装調整 / Adjust] マフラー幅 / Scarf Slim (SCR_Scarf_WidthNarrow / 라디얼): 머플러 가로 폭을 슬림하게 조정합니다.
  [衣装調整 / Adjust] ブラウス袖 / Blouse Slim (SCR_Blouse_SleeveSlim / 라디얼): 블라우스 소매 폭을 슬림하게 조정합니다.
  [衣装調整 / Adjust] バッグ内側 / Bag In (SCR_Bag_IN / 라디얼): 가방 본체와 스트랩을 몸 안쪽으로 가깝게 조정합니다.
  [衣装調整 / Adjust] バッグ角度 / Bag Angle (SCR_Bag_Angle / 라디얼): 가방의 기울기 각도를 미세 조정합니다.
  [撮影雪] 雪を降らせる / Snowfall (SKR_PhotoSnow_On / 토글): 주변에 가루눈 파티클을 내리게 합니다(Scholavelle_PhotoSnow 배치 시).
  [撮影雪] 前ぼけを追加 / Bokeh (SKR_PhotoSnow_Bokeh / 토글): 카메라 앞쪽에 보케 느낌의 눈 파티클을 추가합니다.
  [撮影雪] 風を吹かせる (SCR_PhotoWind_On / 토글): 눈송이와 의상·헤어의 흔들림 본을 바람에 날리게 합니다.
  [撮影雪] 風向き・強さ (SCR_PhotoWind_X / Z / 2축 퍼펫): 2축 퍼펫으로 바람 방향(좌우·앞뒤)과 세기를 자유롭게 조작합니다.
  [撮影雪] 白い吐息 / Breath (SCR_Breath_On / 토글): 입가에서 겨울의 하얀 입김 파티클을 발생시킵니다.
스타일·소품 ON/OFF·의상 조정 파라미터는 VRChat에 저장(Saved)됩니다. 촬영 눈·바람·입김은 촬영용 이펙트이므로 월드 이동 시 자동 초기화(Saved=OFF)됩니다.

■ 촬영 눈·바람·하얀 입김 기믹
※ 의상 Prefab과 별도로「Scholavelle_PhotoSnow」Prefab의 수동 추가가 필요합니다.
  1. 먼저 의상 Prefab(예: 01_Obsidian)을 아바타 바로 아래에 배치합니다.
  2. 이어서 Assets/M.T.P_/Scholavelle_(아바타명)/Prefabs/Scholavelle_PhotoSnow.prefab 을 의상 Prefab 내부가 아닌 같은 아바타 바로 아래에 나란히 배치합니다.
  3. Modular Avatar와 동봉 NDMF 플러그인(ScholavellePhotoWind)이 자동으로 통합하여 スコラベル / Scholavelle → 撮影雪 메뉴를 사용할 수 있게 됩니다.
  - 가루눈·전경 보케(Snowfall / Bokeh): 雪を降らせる / Snowfall로 섬세한 가루눈을 내리고, 前ぼけを追加 / Bokeh를 켜면 인물 촬영에 어울리는 전경 보케 눈을 겹칠 수 있습니다.
  - 바람 기믹(Wind / Wind Dir): 風を吹かせる를 ON하고 風向き・強さ(2축 퍼펫)를 조작하면 눈의 궤적뿐 아니라 스커트 자락·머플러·베레모 리본/참·가슴 리본·헤어 PhysBone까지 바람 방향에 맞춰 함께 흩날립니다.
  - Fyuett의 기본 트윈테일은 Fyuett용 v2_part01부터 촬영용 바람에 반응합니다.
  - 하얀 입김(Breath): 白い吐息 / Breath를 ON하면 입가 부근(SCR_WhiteBreath)에서 부드러운 하얀 입김 파티클이 주기적으로 피어오릅니다.
  - 경량화 및 미사용 시 안내: 촬영 기믹이 필요 없거나 업로드 용량·성능을 절약하고 싶을 때는 Scholavelle_PhotoSnow Prefab을 배치하지 않고(또는 EditorOnly 처리) 업로드해 주세요. 의상 본체만으로도 정상 작동합니다.

■ 바닥 보정·물리(PhysBone)·광원 설정
  - MA Floor Adjuster (바닥 높이 자동 보정): 통굽 로퍼 높이에 맞춰 전 15개 아바타 의상 Prefab에 MA_FloorAdjuster가 기본 배치되어 있습니다. 발이 바닥에 파묻히거나 뜨는 현상을 방지합니다. 다른 신발·기믹의 바닥 보정과 충돌할 경우 의상 측 MA_FloorAdjuster를 비활성화해 주세요.
  - Anchor Override (광원 통일): 전 15개 아바타 의상 루트에 MA Mesh Settings를 설정해 각 아바타 소체의 앵커로 통일했습니다. 라이트 프로브 환경에서도 얼굴·몸과 의상의 밝기가 자연스럽게 어우러집니다.
  - PhysBone (흔들림 설정): 스커트 자락(12열 콜라이더 및 각도 제한 적용)·머플러·베레모 리본·참·가슴 리본·사첼백에 총 22개의 PhysBone을 구성했습니다. 달리기·앉기 시 관통을 억제하면서 자연스럽게 흔들립니다.

■ 텍스처 교체 (점퍼스커트 무늬 없음)
배포 데이터에는 기본 직조 패턴(체크/트위드 느낌)을 없앤 「점퍼스커트 무늬 없음(전 26색)」 교체용 BaseColor 텍스처가 동봉되어 있습니다.
  1. 사용 중인 색상의 머티리얼(SCR_XX_PinaforeAndSuspenders 등)을 복제해 백업합니다.
  2. Inspector의 lilToon 설정에서 메인 컬러(Main Color) 텍스처에 ジャンスカ_織り柄なし_全26色 폴더의 해당 색상 PNG를 할당합니다.
  3. SCR_PinaforeBodice·SCR_PinaforeSkirt·SCR_Suspenders에 적용되었는지 확인합니다.

■ Performance
  - Triangles / Tris: △ 128,681 (전 12개 의상 메시 합계)
  - Skinned Mesh Renderers: 12 (+ 하얀 입김 ParticleSystemRenderer 1)
  - Material Slots: 14 (SCR_BeretRibbon 3슬롯 사용)
  - Unique Materials: 10 (의상 본체 10 + 하얀 입김 1 = 총 11)
  - Texture Memory (VRAM 추산): 약 58.9 MB (57개 텍스처, 최대 2048px 최적화)
  - 의상 단독 업로드 시 Download Size: 약 30.7 MB
  - PhysBone Components: 22

■ 이용약관 및 문의처
본 상품의 이용약관은 동봉된 이용약관 PDF(일본어·영어·한국어·간체 중국어, VN3 라이선스 Ver.1.10 준거)에 규정되어 있습니다. 이용 전 반드시 동봉된 약관 PDF 전문을 확인해 주세요.

권리자: ＠tei.minae / 문의처: fumfum00z2@gmail.com
스콜라벨 (Scholavelle) 사용설명서 · 권리자 ＠tei.minae · 업데이트 2026년 12월 27일
