# SapMini

키 34 cm, 모터 16개의 미니 휴머노이드 **sap_mini** 의 시뮬레이션 모델입니다.
[MakeURDF](https://github.com/ojw5014/MakeURDF) 로 설계 도면(STL · 관절 표)에서 만들고, 실제로 잰 무게와 서보 값으로 맞췄습니다.
**URDF · MJCF · USD** 로 들어 있어 **PyBullet · MuJoCo · Isaac Sim** 에서 바로 엽니다.

A 34 cm, 16-servo mini humanoid built in MakeURDF and matched to the real robot. URDF / MJCF / USD.

> **초안입니다.** 지금은 모델만 들어 있습니다. 보행 학습 코드와 학습 데이터, 구매 하드웨어 링크는 이어서 올립니다.

## 무엇이 들어 있나

| 형식 | 파일 | 쓰는 곳 | 내용 |
|------|------|---------|------|
| MJCF | `mjcf/scene.xml`, `mjcf/robot.xml` | MuJoCo | 보행 학습에 쓴 기준 모델. 실측 질량 0.950 kg · 서보 값 · 발바닥 스프링과 패드 |
| USD  | `usd/sap_mini.usd` | Isaac Sim | MJCF 와 같은 물리 + 보이는 메시 |
| USD  | `usd/sap_mini_physics.usda` | Isaac Sim | 물리만 든 텍스트 판 (비교용) |
| URDF | `urdf/sap_mini.urdf` | PyBullet · ROS | MakeURDF 가 낸 모델 그대로 (질량 0.954 kg, 서보 보정 전) |

MJCF 와 USD 는 관절 · 질량 · 관성 · 서보 감쇠 · 마찰이 같은 값입니다.
URDF 는 MakeURDF 출력이라 서보 보정과 발바닥 스프링이 없습니다.

## 로봇

- 키 339.7 mm, 질량 0.950 kg
- 서보: ROBOTIS DYNAMIXEL XC330-M288 × 16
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
meshes/    STL 84개 (mm 단위, MJCF · URDF 가 함께 씀)
```

## 앞으로 올릴 것

- 보행 학습 코드와 학습 데이터(정책)
- 구매 하드웨어 목록과 링크

## 관련 영상

- MakeURDF 사용법 (버튼으로 로봇 만들기): <https://www.youtube.com/watch?v=Ifegtz5kfM0>

## 라이선스 / 문의

OpenJigWare — <https://github.com/ojw5014>
