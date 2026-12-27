# Open Characters 경량 캐릭터 17벌 (CC0, 리깅·모션 포함)

ammosu/open-characters(https://github.com/ammosu/open-characters)의 경량판 캐릭터입니다. 10명의 인물이 17벌의 옷을 입고 있고, 벌마다 LOD 3단계와 같은 모션 16종이 들어 있습니다. Godot·three.js에 바로 넣을 수 있는 GLB입니다.

## 수록 (zip 17개, 벌당 하나)

`engineer-tee`, `engineer-oxford`, `engineer-mhoodie`, `student-crew`, `student-hoodie`, `student-vest`, `student-knit`, `student-pleat`, `student-dress`, `granny`, `boss`, `runner`, `rider`, `uncle`, `pupil`, `clerk`, `lanky`

zip 안에는 `<이름>_lod0.glb`(92k~186k 삼각형, 14~21MB), `_lod1.glb`(24k~39k, 4~5MB), `_lod2.glb`(10k~12k, 2MB), `CREDITS.txt`가 들어 있습니다. lod2는 가까이서 입이 깨지므로 먼 거리용입니다.

## 모션·리깅

- 공통 모션 16종: Idle, Walk, Run, Sit, SitTalk, Wave, Bow, Talk, Cheer, Nod, Shake, Point, Clap, Give, SitDown, StandUp.
- 모두 제자리 모션이고, Walk는 초당 0.75m, Run은 약 2.3m로 이동시키면 발이 미끄러지지 않습니다. SitDown은 시작점에서 약 0.39m 뒤로 앉습니다.
- 55개 주요 본을 공유하고, 치마·앞치마는 보조 본이 붙습니다.

## 라이선스

- 모델·텍스처·그림: CC0 1.0 (상업적 사용·수정·재배포 자유, 표기 불필요)
- 예외 1: `Walk` 모션은 The 100STYLE Dataset(Ian Mason, CC BY 4.0)을 한 사이클로 잘라 각 캐릭터에 맞춘 것이라 **출처 표기가 필요**합니다.
- 예외 2: `Wave` 모션은 Handcraft(Kevin Ngo, MIT)에서 온 것이라 **MIT 고지를 유지**해야 합니다.
- 얼굴 텍스처는 AI 생성 이미지(Google Gemini)이고, 캐릭터는 모두 가상 인물입니다. Google 약관상 이 이미지로 ML 모델을 학습시키면 안 됩니다.
- 전문은 `CREDITS.txt`에 들어 있습니다.

## 원본

- 저장소: https://github.com/ammosu/open-characters
- 릴리스: https://github.com/ammosu/open-characters/releases/tag/light-v1.0
- 고정밀판(engineer, student)은 GLB 하나가 30~48MB이고 Blender 원본은 1GB를 넘어 이 팩에 넣지 않았습니다. 필요하면 원본 릴리스에서 받으세요.
