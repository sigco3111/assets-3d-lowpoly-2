# PlayCanvas 엔진 한국어판 예제 3D 모델 (CC BY 4.0)

PlayCanvas 엔진 한국어판(공개 사이트 sigco3111.github.io/playcanvas-engine-ko/)의 예제가 쓰는 모델 중 재배포 조건이 확인된 27종입니다. 원본은 playcanvas/engine 저장소 examples/assets/models 이고, 모델마다 크레딧 파일(.txt)이 함께 들어 있습니다.

## 수록 모델과 저작자

| 파일 | 저작자 | 원본 | 라이선스 |
|---|---|---|---|
| SheenChair.glb, IridescentDishWithOlives.glb, StainedGlassLamp.glb | Wayfair LLC | Khronos glTF-Sample-Assets | CC BY 4.0 |
| DiffuseTransmissionTest.glb | Eric Chadwick / Darmstadt Graphics Group | Khronos glTF-Sample-Assets | CC BY 4.0 |
| SpecularTest.glb, NormalTangentTest.glb, morph-stress-test.glb | Ed Mackey (SpecularTest: Analytical Graphics) | Khronos glTF-Sample-Models | CC BY 4.0 |
| car-concept.glb | Eric Chadwick / DGG (원안 Unity Fan, CC0) | Khronos glTF-Sample-Assets | CC BY 4.0 |
| MosquitoInAmber.glb | Sketchfab | sketchfab.com (Real-time Refraction Demo) | CC BY 4.0 |
| cat.glb | Ankledot | Sketchfab (Egyptian Cat Statue) | CC BY 4.0 |
| catapult.glb | AlexJJ | Sketchfab | CC BY 4.0 |
| chess-board.glb | Idmental | Sketchfab | CC BY 4.0 |
| carbon-sphere.glb | Random13 | Sketchfab (CARBON 60 SPHERE) | CC BY 4.0 |
| love.glb | daysena | Sketchfab (Love neon sign 02) | CC BY 4.0 |
| bench_wooden_01.glb | Sketchfab 업로더 | Sketchfab (bench wooden 01) | CC BY 4.0 |
| dry-sand-terrain.glb | josevega | Sketchfab (FREE Dry Sand Terrain) | CC BY 4.0 |
| house.glb | Sketchfab 업로더 | Sketchfab (House scene) | CC BY 4.0 |
| pbr-house.glb | Sketchfab 업로더 | Sketchfab (House 03 PBR) | CC BY 4.0 |
| laboratory.glb | Sketchfab 업로더 | Sketchfab (Laboratory) | CC BY 4.0 |
| portal.glb | Sketchfab 업로더 | Sketchfab (Portal frame) | CC BY 4.0 |
| robot-arm.glb | Sketchfab 업로더 | Sketchfab (Black Honey Robotic Arm) | CC BY 4.0 |
| terrain.glb | Sketchfab 업로더 | Sketchfab (Terrain low poly) | CC BY 4.0 |
| low-poly-tree.glb | Sketchfab 업로더 | Sketchfab (Low-poly Tree with Twisting Branches) | CC BY 4.0 |
| jet-fighter.glb | bohmerang | Sketchfab (Mitsubishi F-2) | CC BY 4.0 |
| tropical-island.glb | Elin (ElinHohler) | Sketchfab (Tropical Island) | CC BY 4.0 |
| vr-gallery.glb | Sketchfab 업로더 | Sketchfab (VR Gallery) | CC BY 4.0 |
| lumberjack.glb + lumberjack.vat | Daz (Darren Hogan) | Sketchfab (Low Poly Lumberjack) | CC BY 4.0 |

정확한 원본 URL과 변경 내역은 각 모델 옆의 `.txt` 파일에 그대로 들어 있습니다. 표기 의무가 있으니 게임에 쓸 때 저작자·출처·라이선스를 남겨 주세요.

## 사용

- GLB는 three.js GLTFLoader, PlayCanvas container asset, Godot glTF 가져오기에서 바로 열립니다.
- `lumberjack.vat`은 PlayCanvas VAT(정점 애니메이션 텍스처) 형식이고, 같은 이름의 GLB에서 변환한 것입니다. 다른 엔진에서는 GLB를 쓰세요.
- `house.glb`는 원본에서 텍스처를 빼고 라이트맵용 uv1을 넣은 판본입니다.

## 제외한 것

- `apartment.glb` — CC BY-NC 4.0(비상업)이라 제외했습니다.
- `stanford-dragon*.glb` — 스탠퍼드 3D 스캔 저장소 약관(연구용, 상업 제품 불가, 변형 금지)이라 제외했습니다.
- `fps-map.glb` — 원작 게임(de_dust2) IP가 걸린 팬 모델이라 제외했습니다.
- 크레딧 파일이 없는 모델(PlayCanvas 자체 제작으로 보이나 라이선스 표기가 없음) — 보류했습니다.
