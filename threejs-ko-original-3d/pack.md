# three.js 한국어판 자체 제작 3D 자산

three.js 한국어판(공개 사이트 sigco3111.github.io/three.js-ko/)을 만들면서 원본 모델을 대신해 새로 만든 자산입니다.
원본 저장소의 모델·텍스처·그림은 생성 입력으로 쓰지 않았습니다(저장소 files/ko/replacement-art.md, manual/examples/resources/models/ko-demo-mill/README.md 참고).

## 수록

- `animals/` — Flamingo, Horse, Parrot, Stork (GLB 4개). 장난감 형태의 저폴리 동물이며 각자 모프 애니메이션이 들어 있습니다. 원본 예제는 Mirada·ROME의 모델(CC BY-NC-SA 3.0)을 썼고, 이 4종은 그것과 별개로 새로 설계한 것입니다.
- `sculptures/` — CeramicBeacon.glb(청록 등대, 자체 UV·노멀맵), RibbonColumn100k.ply(삼각형 10만 개 리본 기둥). 원본 예제의 네페르티티 흉상·스탠퍼드 Lucy를 대신합니다.
- `windmill/` — windmill.obj + windmill-fixed.mtl + diffuse/normal/spec 텍스처 3장. 원본 OBJ 강좌의 Roger Gerzner 풍차와 별개로 만든 메시·재질입니다.

## 사용

- three.js: GLTFLoader로 animals/sculptures, OBJLoader+MTLLoader로 windmill을 바로 불러올 수 있습니다.
- PLY는 PLYLoader가 필요합니다.
- 라이선스: 자체 제작, 조건 없이 사용 가능(표기 불필요, 상업적 사용·수정·재배포 허용). 독점 권리를 보장하는 것은 아닙니다.
