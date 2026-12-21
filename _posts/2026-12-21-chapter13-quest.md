---
title: 13강-실습
date: 2026-12-21
categories: [강의, 13강]
tags: [QoS]
---

### 도메인 ID 변경하기
- 변경: export ROS_DOMAIN_ID=20
- 확인: echo $ROS_DOMAIN_ID
- 기본값 자체 변경: export ROS_DOMAIN_ID="${ROS_DOMAIN_ID:-20}"

## 3. 기초 패키지 — 토픽은 맞는데 왜 안 올까요?

터미널 A에서 발행자를 켭니다.

```bash
source ~/ch13_ws/tools/env.sh
ros2 run ch13_basic sensor_pub
```

터미널 B에서 Reliable 구독자를 약 5초 실행한 뒤 Ctrl+C로 종료하고, 이어서 Best-Effort 구독자를 실행합니다.

```bash
source ~/ch13_ws/tools/env.sh
ros2 run ch13_basic sensor_sub reliable
ros2 run ch13_basic sensor_sub best_effort
```
구독자 인자는 명령어 직접 주네

| 구독자 인자 | 기대하는 값 |
|---|---|
| reliable | RX 없음, DONE received=0. 환경에 따라 INCOMPATIBLE_QOS 줄이 보일 수 있음 |
| best_effort | RX가 TX 순번을 따라 증가, DONE received가 1 이상 |

진단은 `ros2 topic info /ch13/scan_summary --verbose`로 양쪽 Reliability를 확인합니다.

## 4. 중급 패키지 — 늦게 온 구독자는 이전 상태를 받을까요?

터미널 A에서 상태 발행자를 켜고 TX 한 줄을 확인합니다. 발행자를 끄지 마세요.

```bash
source ~/ch13_ws/tools/env.sh
ros2 run ch13_state state_pub
```

터미널 B에## 4. 중급 패키지 — 늦게 온 구독자는 이전 상태를 받을까요?

터미널 A에서 상태 발행자를 켜고 TX 한 줄을 확인합니다. 발행자를 끄지 마세요.

```bash
source ~서 구독자를 늦게 띄워 대조합니다. 각 실행은 약 5초 뒤 Ctrl+C로 종료합니다.

```bash
source ~/ch13_ws/tools/env.sh
ros2 run ch13_state state_sub volatile
ros2 run ch13_state state_sub transient_local
```

| 구독자 인자 | 기대하는 값 |
|---|---|
| volatile | RX 없음, DONE received=0 |
| transient_local | RX 1 map_state version=1 rooms=3, DONE received=1 |

- **응용 A** — `src/ch13_state/ch13_state/rules.py`의 `STATE_DURABILITY`를 `'volatile'`로 바꾸면 Transient Local 구독자도 받지 못해야 합니다. 확인 뒤 되돌리세요.
- **응용 B** — `STATE_DEPTH`를 2로 바꾸고 `state_pub.py`의 `publish_once`에 두 번째 발행 `String(data='map_state version=2 rooms=3')`를 추가하면, 늦게 띄운 구독자가 두 건을 받아야 합니다. 확인 뒤 되돌리세요.

## 5. 심화 패키지 — 침묵이 고장인지 어떻게 알까요?

```bash
source ~/ch13_ws/tools/env.sh
ros2 run ch13_watchdog qos_design
```

`/scan`, `/cmd_vel`, `/map`, `/battery_state`, `/image` 다섯 행과 `DESIGN OK topics=5`가 출력되어야 합니다.

터미널 A에서 구독자를, B에서 3초 뒤 발행을 멈추는 heartbeat를 켭니다.

```bash
source ~/ch13_ws/tools/env.sh
ros2 run ch13_watchdog watchdog_sub
```

```bash
source ~/ch13_ws/tools/env.sh
ros2 run ch13_watchdog heartbeat_pub --stop-after 3
```

B에 STOPPED가 나온 뒤 약 0.5초부터 A에 DEADLINE_MISSED가 출력되어야 합니다. 약 5초 더 기다린 뒤 양쪽을 Ctrl+C로 종료하고 DONE 줄의 received와 missed를 기록하세요.

- **응용 A** — `src/ch13_watchdog/ch13_watchdog/rules.py`의 `DEADLINE_S`를 1.0으로 바꾸면 감지 시점이 늦어져야 합니다. 확인 뒤 되돌리세요.
- **응용 B** — 같은 파일의 `RECOMMENDED`에 `/odom` 항목을 근거와 함께 추가하면 `DESIGN OK topics=6`이 나와야 합니다. 확인 뒤 지우세요.

## 6. 원본 검사, 수정과 재빌드

수정 전후 모두 워크스페이스 루트에서 실행합니다.

```bash
cd ~/ch13_ws
bash tools/check.sh
bash tools/build.sh all
```

새 터미널에서 `source ~/ch13_ws/tools/env.sh`를 읽은 뒤 해당 경로를 다시 실행합니다. QoS 설정은 엔드포인트를 만들 때 정해지므로, 값을 바꾼 뒤에는 양쪽 노드를 모두 재시작해야 합니다. 바꾼 파일과 상수, 전후 값을 기록하고, 응용이 끝나면 원래대로 되돌려 원본 상태인지 확인하세요.
-> 근데 재빌드 안해도 노드 재시작만 해도 반영 되던데