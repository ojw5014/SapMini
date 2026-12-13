# SapMini

키 34 cm, 모터 16개의 미니 휴머노이드 **sap_mini** 의 시뮬레이션 모델입니다.
[MakeURDF](https://github.com/ojw5014/MakeURDF) 로 설계 도면(STL · 관절 표)에서 만들고, 실제로 잰 무게와 서보 값으로 맞췄습니다.
**URDF · MJCF · USD** 로 들어 있어 **PyBullet · MuJoCo · Isaac Sim** 에서 바로 엽니다.

A 34 cm, 16-servo mini humanoid built in MakeURDF and matched to the real robot. URDF / MJCF / USD.

> **초안입니다.** 지금은 모델만 들어 있습니다. 보행 학습 코드와 학습 데이터, 구매 하드웨어 링크는 이어서 올립니다.

## 무엇이 들어 있나

| 형식 | 파일 | 쓰는 곳 | 내용 |
|------|------|---------|------|
| MJCF | `mjcf/scene.xml`, `mjcf/robot.xml` | MuJoCo | 보행 학습에 쓴 기준 모델. 질량 0.972 kg (실측 0.950 kg + 설계 v17 변경분) · 서보 값 · 발바닥 스프링과 패드 |
| USD  | `usd/sap_mini.usd` | Isaac Sim | MJCF 와 같은 물리 + 보이는 메시 |
| USD  | `usd/sap_mini_physics.usda` | Isaac Sim | 물리만 든 텍스트 판 (비교용) |
| URDF | `urdf/sap_mini.urdf` | PyBullet · ROS | MakeURDF 가 낸 모델에 v17 변경분만 반영 (질량 0.976 kg, 서보 보정 전) |

MJCF 와 USD 는 관절 · 질량 · 관성 · 서보 감쇠 · 마찰이 같은 값입니다.
URDF 는 MakeURDF 출력이라 서보 보정과 발바닥 스프링이 없습니다.

## 로봇

- 키 342.0 mm (모자 포함), 질량 0.972 kg
- 서보: ROBOTIS DYNAMIXEL XC330-M288 × 16
- 카메라: Raspberry Pi Camera Module 3 (머리 앞 U자 홈으로 렌즈가 나옴)
- 제어: Radxa ZERO 3W 에서 학습한 정책(ONNX)을 50 Hz 로 돌림. 서보 통신은 OpenJigWare

| 관절 | 오른쪽 | 왼쪽 |
|------|--------|------|
| 어깨 pitch | T1 | T2 |
| 어깨 roll | T3 | T4 |
| 팔꿈치 | T5 | T6 |
| 고관절 yaw | T7 | T8 |
| 고관절 roll | T9 | T10 |
| 고관절 pitch | T11 | T12 |
| 무릎 | T13 | T14 |
| 발목 pitch | T15 | T16 |

MJCF · USD 에는 발바닥 스프링인 수동 관절 `T15_flex` · `T16_flex` 가 더 있습니다.

## 빨리 열어 보기

MuJoCo

```
python -m mujoco.viewer --mjcf=mjcf/scene.xml
```

PyBullet

```python
import pybullet as p
p.connect(p.GUI)
p.loadURDF("urdf/sap_mini.urdf", useFixedBase=True)
```

Isaac Sim 은 `usd/sap_mini.usd` 를 엽니다.

## 폴더

```
mjcf/      MuJoCo 모델 (scene.xml = 로봇 + 바닥, robot.xml = 로봇)
usd/       Isaac Sim 모델 (메시가 파일 안에 들어 있음)
urdf/      URDF
meshes/    STL 80개 (mm 단위, MJCF · URDF 가 함께 씀)
           s1v10_* = 설계 v10 그대로, s1v17_* = v17 에서 바뀌거나 새로 생긴 부품
```

## 바뀐 내용

### 2026-12-13 설계 v17 반영

- 머리: Raspberry Pi Camera Module 3 를 넣는 새 머리와 모자. 목은 머리와 한 부품이 됐습니다.
- 고관절: ㄱ자 브래킷(고관절 roll 링크, T9 · T10) 보강, yaw 링크(T7 · T8) 수정.
- 허벅지: 형상 수정, 허벅지 덮개와 피치 캡은 없앴습니다.
- 등 전원부: 오른쪽 5V/12V 보드를 30 W PD USB 강압 보드(60 × 30)로 바꾸고 고정 클립을 1 mm 늘렸습니다. 왼쪽 LM2596 보드는 그대로입니다. 설계 파일에서 빠져 있던 등 캐리어를 메시로 추가했습니다. 실물에 달려 있던 부품이라 질량은 실측 0.950 kg 에 이미 들어 있어 더하지 않았습니다.
- 질량 · 관성: 실측 0.950 kg 모델에서 바뀐 부품만 같은 규칙(출력물 = PLA 꽉 찬 질량 × 0.661, 전장품은 부품별 값)으로 빼고 더했습니다. 몸통 465.2 g(+25.7), 고관절 roll 링크 7.7 g(+1.8), 허벅지 71.7 g(−3.5), 고관절 yaw 링크 33.8 g(−0.2). 팔 · 정강이 · 발은 그대로입니다. PD 보드 19 g 은 추정입니다.
- 충돌 상자: 머리 상자만 새 머리 크기로 바꿨습니다.
- 기존 보행 정책은 v10 모델(0.950 kg)로 학습했으므로 바뀐 질량으로 다시 확인이 필요합니다.

## 앞으로 올릴 것

- 보행 학습 코드와 학습 데이터(정책)
- 구매 하드웨어 목록과 링크

## 관련 영상

- MakeURDF 사용법 (버튼으로 로봇 만들기): <https://www.youtube.com/watch?v=Ifegtz5kfM0>

## 라이선스 / 문의

OpenJigWare — <https://github.com/ojw5014>
