# PlayCanvas 엔진 한국어판 예제 가우시안 스플랫 (CC BY 4.0)

PlayCanvas 엔진 한국어판 예제가 쓰는 3D 가우시안 스플랫 장면 3종입니다. 원본은 playcanvas/engine 저장소 examples/assets/splats 이고, 출처 표기(.txt)가 함께 들어 있습니다.

## 수록

| 항목 | 내용 | 저작자 | 라이선스 |
|---|---|---|---|
| apartment.sog | 실내 아파트 스캔(SA3D_R&D_XP47) | Stephane Agullo (sa3d.fr) | CC BY 4.0 |
| knock-community-hall.sog | 마을 회관 스캔 | scbenoit | CC BY 4.0 |
| playbot/ | PLAYBOT 캐릭터 스플랫(청크 분할 형식) | Stephane Agullo (sa3d.fr) | CC BY 4.0 |

## 사용

- .sog는 압축 스플랫 형식입니다. PlayCanvas의 GSplat 컴포넌트, three.js는 splat 로더(예: @sparkjsdev/spark, gsplat.js)로 엽니다.
- 게임 배경·프롭으로 쓰려면 파일이 큰 편이라(8~28MB) 로딩 시점을 나눠 두는 편이 좋습니다.
- 표기: 저작자와 superspl.at 원본 링크를 남겨 주세요. 각 .txt 파일에 있습니다.

## 제외한 것

- saint-germain-villas.sog — CC BY-NC 4.0(비상업)이라 제외했습니다.
- skull, biker, bicycle, guitar 등 크레딧 표기가 없는 스플랫 — 보류했습니다.
