---
title: 9강-실습
date: 2026-12-15
categories: [강의, 9강]
tags: [ROS2]
---


# 실습
## 문제1-1. 실행
**edcrtgbvf에서 오류메세지**
- A/B/C 모두 Discovery 범위 변경
- source /opt/ros/jazzy/setup.bash
- export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
- 적용 여부 확인
- echo $ROS_AUTOMATIC_DISCOVERY_RANGE
- 세 터미널 모두 LOCALHOST 출력
- C에서 데몬 재시작
- ros2 daemon stop
- ros2 daemon start
- 다시 실행
- A: ros2 run turtlesim turtlesim_node
- B: ros2 run turtlesim turtle_teleop_key
- C: ros2 action info /turtle1/rotate_absolute
- 결과
- Action clients: 1
  -  /teleop_turtle

- Action servers: 1
  -  /turtlesim

- 이번 문제의 원인과 해결
- 핵심은 ROS 2 Discovery 설정이 터미널마다 달랐다는 것이야.
1. 기존에는 SUBNET 설정으로 같은 네트워크의 다른 ROS 노드까지 검색했어.
2. 일부 터미널에만 LOCALHOST를 적용했기 때문에 설정이 일치하지 않았어.
3. A/B/C 모두 LOCALHOST로 통일했어.
4. 중복 Action Client와 Server가 각각 1개로 정리됐어.
- 마지막 확인
- 이제 B 터미널에서 E/D/C/R/T/G/B/V 키를 눌러봐.
- 오류 없이 회전한다면 B-LAB01의 Node와 Topic 관찰뿐 아니라 Action 통신까지 정상화된 거야.
- ROS 2에서 노드 이름이 같다는 것과 실제로 같은 노드라는 것은 다르며, DDS Discovery 범위에 따라 다른 PC의 노드까지 통신 그래프에 나타날 수 있다.

**방향키와 E/D/C/R/T/G/B/V 키는 모두 거북이를 움직이거나 회전시키지만, ROS 2에서 명령을 전달하는 통신 방식이 달라.**
1. 방향키는 Topic 통신
- 방향키를 누르면 teleop_turtle이 속도 명령을 Topic으로 발행(Publish)해.
- 키보드 방향키
    -  ↓
- teleop_turtle
    -  ↓ Publish
- /turtle1/cmd_vel
    -  ↓ Subscribe
- turtlesim
    -  ↓
- 거북이 이동
- 이때 전달하는 메시지 타입은 geometry_msgs/msg/Twist야.

- 예를 들어 앞으로 이동하라는 명령은 다음과 같아.
- linear:
  x: 2.0
  y: 0.0
  z: 0.0
-직선 이동 속도
- an료 결과|
예를 들어 현재 각도와 관계없이 특정 절대 각도에 도달하도록 요청할 수 있어.
![비교](/assets/img/posts/chapter9/topic_action.png)

|구분	|Topic| gular:
  x: 0.0
  y: 0.0
  z: 0.0
-회전 속도

2. E/D/C/R/T/G/B/V 키는 Action 통신
이 키들은 거북이에게 특정 각도까지 회전하라는 목표를 전달해.
- 키보드 E 키
    - ↓
- teleop_turtle (Action Client)
    - ↓ Goal 전송
- /turtle1/rotate_absolute
    - ↓
- turtlesim (Action Server)
    - ↓
- 목표 각도까지 회전
    - ↓
- Result 반환
- 여기서는 단순히 회전 속도를 전달하는 게 아니라 목표 각도를 달성하는 작업을 요청하는 거야.
- Action 통신에는 크게 세 가지 개념이 있어.

|구성|	의미|
|---|---|
|Goal|	목표 각도 요청|
|Feedback|	회전 진행 상황|
|Result	|작업 완료 결과|
예를 들어 현재 각도와 관계없이 특정 절대 각도에 도달하도록 요청할 수 있어.
![비교](/assets/img/posts/chapter9/topic_action.png)

|구분	|Topic| Action|
|---|---|---|
|목적|	데이터 전달	|장시간 작업 요청|
|방향	|발행 → 구독|	요청 ↔ 응답|
|완료 확인	|기본적으로 없음	|있음|
|예시|	속도 명령|	특정 각도 회전|
료 결과|
예를 들어 현재 각도와 관계없이 특정 절대 각도에 도달하도록 요청할 수 있어.
![비교](/assets/img/posts/chapter9/topic_action.png)

|구분	|Topic| 
4. 이번 오류가 발생했던 이유
이제 앞서 발생한 오류도 이해할 수 있어.
- unknown goal response, ignoring...
- 방향키는 Topic을 사용하므로 정상적으로 움직였지만, E/D/C 등의 키는 Action Client와 Server 사이의 통신을 사용했어.
- 당시 Action Client와 Server가 각각 2개씩 발견됐고, Discovery 범위를 통일한 뒤 각각 1개로 정상화됐지.
- 다만 중복 발견이 오류의 직접 원인이었다는 것까지 완전히 증명된 것은 아니지만, 설정을 통일한 뒤 정상 작동한 것은 중요한 단서야.

한 문장으로 기억하면 돼.
- Topic = 데이터를 계속 주고받는 통신
- Service = 요청하고 응답받는 통신
- Action = 목표를 요청하고 진행 상황과 결과를 받는 통신
---
## 원래 명령어
**A — 시뮬레이터**

```bash
ros2 pkg executables turtlesim
ros2 run turtlesim turtlesim_node
```

예상: TurtleSim 창에 거북이 한 마리와 시작 로그가 표시됩니다. 실행 상태를 유지합니다.

**B — 키보드 조종기**

```bash
ros2 run turtlesim turtle_teleop_key
```

B 창에 포커스를 두고 방향키를 누르면 거북이가 이동/회전합니다. A는 화면과 로봇 상태를 관리하고 B는 명령 메시지를 발행합니다.

**C — 관찰 전용**

```bash
ros2 node list
ros2 topic list -t
ros2 service list
ros2 action list
ros2 node info /turtlesim
```
예상 일부
```text
B: teleop ── /turtle1/cmd_vel (Twist) ──> A: turtlesim
C: echo  <── /turtle1/pose (Pose)    ─── A: turtlesim
```

## 문제1-2. 노드 이름과 Topic 이름은 독립적으로 remap할 수 있다

```bash
ros2 run turtlesim turtlesim_node \
  --ros-args -r __node:=my_turtle
```

C에서 확인합니다.

```bash
ros2 node list
ros2 node info /my_turtle
ros2 topic list -t
```

예상: `/my_turtle`이 발견되지만 `/turtle1/cmd_vel`은 이름이 그대로입니다.

## 문제1-3. 메시지, QoS, 수신 주기 읽기
- 하나 읽기. 방향키 이동하면 값 바뀜
~~~bash
w307@w307-Legion-Pro-5-16IAX10:~$ ros2 topic echo /turtle1/pose --once
x: 5.544444561004639
y: 5.544444561004639
theta: 0.0
linear_velocity: 0.0
angular_velocity: 0.0
---
~~~
- 연속 관찰 --once제외
---
~~~bash
w307@w307-Legion-Pro-5-16IAX10:~$ ros2 topic info /turtle1/pose
Type: turtlesim/msg/Pose
Publisher count: 1
Subscription count: 0
w307@w307-Legion-Pro-5-16IAX10:~$ ros2 topic info /turtle1/cmd_vel -v
Type: geometry_msgs/msg/Twist

Publisher count: 1

Node name: teleop_turtle
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: PUBLISHER
GID: 01.0f.ed.c4.cf.b2.65.52.00.00.00.00.00.00.14.03
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite

Subscription count: 1

Node name: turtlesim
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: SUBSCRIPTION
GID: 01.0f.ed.c4.b0.b2.5a.e7.00.00.00.00.00.00.1d.04
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite

w307@w307-Legion-Pro-5-16IAX10:~$ ros2 interface show geometry_msgs/msg/Twist
# 타입 정의
# This expresses velocity in free space broken into its linear and angular parts.

Vector3  linear
	float64 x
	float64 y
	float64 z
Vector3  angular
	float64 x
	float64 y
	float64 z
~~~

## 문제1-4. 직접 발행 및 정지
B의 teleop을 먼저 종료합니다. A만 실행된 것을 확인하고 C에서 실행합니다.

```bash
ros2 topic pub --rate 1 /turtle1/cmd_vel \
  geometry_msgs/msg/Twist \
  "{linear: {x: 1.0}, angular: {z: 0.8}}"
```

몇 초 관찰 후 C에서 Ctrl+C를 누릅니다. 이어 0 속도를 한 번 전송합니다.

```bash
ros2 topic pub --once /turtle1/cmd_vel \
  geometry_msgs/msg/Twist \
  "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

예상: 이동과 회전이 함께 나타나고 0 명령 후 정지합니다. `--rate 1`은 1Hz 발행 목표이지 제어 타이머나 실제 물리 정지 시간을 뜻하지 않습니다. 명령 발행과 로봇의 실제 정지 완료는 다른 사건입니다.

- C에서 `rqt_graph`를 실행해 연결을 그림으로 확인하고 종료합니다. `ros2 topic hz /turtle1/pose`는 수신 주기 측정이며 Ctrl+C로 종료합니다.
~~~bash
w307@w307-Legion-Pro-5-16IAX10:~$ ros2 topic hz /turtle1/pose
average rate: 62.431
	min: 0.015s max: 0.018s std dev: 0.00055s window: 64
average rate: 62.493
	min: 0.011s max: 0.021s std dev: 0.00077s window: 127
average rate: 62.503
~~~

## 문제2-1. 서비스 타입 읽고 요청하기
~~~bash
ros2 service list -t
ros2 service type /clear
ros2 interface show turtlesim/srv/Spawn
~~~
결과
~~~text
float32 x
float32 y
float32 theta
string name # Optional.  A unique name will be created and returned if this is empty
---
string name
~~~
- \---위는 요청, 아래는 응답
- Empty는 입력/출력 필드가 없지만 요청과 응답은 존재합니다.

```bash
ros2 service call /spawn turtlesim/srv/Spawn \
  "{x: 1.0, y: 1.0, theta: 0.0, name: turtle2}"
ros2 topic list -t
```

예상: 응답에 `name='turtle2'`가 포함되고 두 번째 거북이가 나타납니다.


```bash
ros2 service call /clear std_srvs/srv/Empty '{}'
```
`/clear`는 화면 궤적만 지우는 간단한 Service입니다

**의미:** Service는 특정 요청의 결과를 돌려받는 방식입니다. 매번 물리 연결을 끊는다는 뜻은 아닙니다. 연속 위치 정보는 Topic, 새 거북이 생성처럼 개별 요청은 Service에 적합합니다.

**언제 어떤 통신 방식 사용해야되는지??**

## 문제2-2. 두번째 거북이만 제어
```bash
ros2 run turtlesim turtle_teleop_key \
  --ros-args -r turtle1/cmd_vel:=turtle2/cmd_vel
```

방향키만 사용합니다. C에서 `ros2 topic info /turtle2/cmd_vel -v`를 확인합니다. 예상: turtle2만 방향키 명령을 받아 움직입니다. 회전 Action 이름은 이 remap으로 변경되지 않습니다. 이 실험은 시뮬레이터 두 개가 아니라 한 창에 두 거북이를 둔 구조입니다.

## 문제2-3. 노드 설정값 읽기, 변경
~~~bash
ros2 param list /turtlesim
ros2 param describe /turtlesim background_g
ros2 param get /turtlesim background_g
ros2 param set /turtlesim background_g 150
ros2 param get /turtlesim background_g

  background_b
  background_g
  background_r
  holonomic
  qos_overrides./parameter_events.publisher.depth
  qos_overrides./parameter_events.publisher.durability
  qos_overrides./parameter_events.publisher.history
  qos_overrides./parameter_events.publisher.reliability
  start_type_description_service
  use_sim_time
Parameter name: background_g
  Type: integer
  Description: Green channel of the background color
  Constraints:
    Min value: 0
    Max value: 255
    Step: 1
Integer value is: 86
Set parameter successful
Integer value is: 150
~~~


예상: `background_g`는 정수형이며 변경이 허용되면 `Set parameter successful`, 이후 `Integer value is: 150`이 표시됩니다. 화면의 녹색 채널이 변합니다. 처음 값이 이미 150이면 눈에 띄는 변화가 없을 수 있습니다. 실제 초기값과 변경값을 기록합니다.

**의미:** Parameter는 노드가 소유하는 설정값입니다. ROS는 설정 조회·변경을 Service로 구현할 수 있지만 Parameter와 일반 Service 요청 필드는 서로 다른 개념입니다. -?뭔소리지

## 문제2-4. 설정 저장 및 재적용
```bash
mkdir -p ~/ch09_basic_params
cd ~/ch09_basic_params
ros2 param dump /turtlesim > turtlesim_dump.yaml
cat turtlesim_dump.yaml
```

YAML에는 `/turtlesim:` 아래 `ros__parameters:`와 설정값이 나타납니다. 전체 dump에는 읽기 전용 항목도 있을 수 있으므로 적용 파일은 변경 가능한 값만 포함합니다. 아래는 PPT B37의 별도 YAML 생성 방법입니다.

```bash
cat > turtlesim.yaml <<'EOF_YAML'
/turtlesim:
  ros__parameters:
    background_g: 150
EOF_YAML
ros2 param set /turtlesim background_g 80
ros2 param load /turtlesim ./turtlesim.yaml
ros2 param get /turtlesim background_g
```

예상: 80으로 바뀐 값이 다시 150으로 복원됩니다. `load`는 실행 중인 노드에 적용합니다.
---

## 문제 3-1. 회전 Action 관찰
- Action: 목표·진행·결과
- 문제: 서빙 로봇처럼 작업이 오래 걸릴 때 진행 상태와 취소를 어떻게 다룰까?
```bash
ros2 action list -t
ros2 action info /turtle1/rotate_absolute
ros2 interface show turtlesim/action/RotateAbsolute
ros2 action send_goal /turtle1/rotate_absolute \
  turtlesim/action/RotateAbsolute \
  "{theta: 1.57}" --feedback
```

예상: 목표 수락, 진행 중 `remaining` 관련 Feedback, Result와 최종 상태가 표시됩니다. 약 1.57 rad(약 90도) 방향으로 회전합니다. 이미 해당 방향이면 매우 빨리 끝나 Feedback을 적게 볼 수 있습니다. 성공 시 상태가 SUCCEEDED이며 실제 로그 형식·횟수는 달라질 수 있습니다. C에서 `ros2 topic echo /turtle1/pose --once`로 theta를 확인합니다.

```text
Client ── Goal 요청 ──> Action Server
Client <── 수락/거절 ── Server
Client <── Feedback ── Server (실행 중)
Client <── Result ──── Server (종료)
Client ── Cancel 요청 > Server (별도 가능)
```

Goal 수락은 작업 성공이 아닙니다. Feedback은 중간 상태이며 Result는 최종 결과입니다. Cancel은 요청이며 서버 수락 및 종료 상태까지 확인해야 합니다. Service와 달리 장기 작업의 진행과 취소 계약을 표현할 수 있습니다.

**목표 수락하는 라인이 어떤거?**

~~~bash
w307@w307-Legion-Pro-5-16IAX10:~/ch09_basic_params$ ros2 topic echo /turtle1/pose --once
x: 5.544444561004639
y: 5.544444561004639
theta: 1.5520000457763672
linear_velocity: 0.0
angular_velocity: 0.0
---
~~~

**선택 심화:** 기본 teleop을 B에서 다시 실행하여 회전 목표 키(C 등)를 누른 직후 F로 취소합니다. 완료 전에 요청해야 하며, A 로그에 취소가 나타나는지 확인합니다. 이미 완료된 목표는 취소 실험으로 기록하지 않습니다. 이 활동은 공식 Jazzy Action 튜토리얼 [3]을 참고한 보조 실험입니다.
- [INFO] [1797321373.123222988] [turtlesim]: Rotation goal completed successfully
- [INFO] [1797321376.499065180] [turtlesim]: Rotation goal canceled
- [INFO] [1797321378.115813232] [turtlesim]: Rotation goal canceled

## 문제 4-1. 새 Workspace 생성
모든 앞선 데모를 종료합니다. 새 빌드 터미널 C에서 공통 환경 블록을 실행하되 다른 workspace의 overlay가 로드되지 않은 새 셸을 사용합니다. `printenv AMENT_PREFIX_PATH`에서 기존 다른 workspace 경로가 섞여 있지 않은지 확인합니다. 오염된 셸에서 빌드하지 않습니다. 기존 소스를 보호하기 위해 `~/ch09_basic_ws`가 이미 존재하면 새 이름(예: `~/ch09_basic_ws_02`)을 정하고 이후 **모든** 터미널에서 BASIC_WS를 같은 값으로 설정합니다.

```bash
export BASIC_WS="$HOME/ch09_basic_ws" #이게 새 ws정하는거?
mkdir -p "$BASIC_WS/src"
cd "$BASIC_WS/src"
pwd
command -v colcon
```

예상: `/home/사용자/ch09_basic_ws/src`, colcon 실행 경로. colcon이 없으면 사전에 `sudo apt install python3-colcon-common-extensions`를 수행합니다. 기존 동일 이름 패키지에 새 패키지를 겹쳐 생성하지 않습니다.

## 문제 4-2. 두 패키지 생성
```bash
cd "$BASIC_WS/src"
ros2 pkg create --build-type ament_cmake \
  --license Apache-2.0 --node-name my_node my_package_cpp
ros2 pkg create --build-type ament_python \
  --license Apache-2.0 --node-name my_node my_package_py
find my_package_cpp -maxdepth 2 -type f
find my_package_py -maxdepth 2 -type f
```

| C++ (ament_cmake) | Python (ament_python) |
|---|---|
| package.xml | package.xml |
| CMakeLists.txt | setup.py, setup.cfg |
| src/my_node.cpp | my_package_py/my_node.py |
| include/ | resource/, __init__.py |

`package.xml`은 이름·의존성·빌드 유형 등의 메타데이터입니다. CMakeLists.txt는 C++ 빌드 규칙, setup.py는 Python 패키지 설치와 실행 진입점입니다. Python 패키지에 CMakeLists.txt가 없는 것은 정상입니다. `--node-name`이 만든 hello 예제는 반드시 spin하는 ROS 노드인 것은 아닙니다.

## 문제 4-3. 빌드하고 실행
전체 빌드
~~~bash
cd "$BASIC_WS"
colcon build
ls
#결과
Starting >>> my_package_cpp
Starting >>> my_package_py
Finished <<< my_package_cpp [0.58s]                                    
Finished <<< my_package_py [0.71s]          

Summary: 2 packages finished [0.79s]
#build  install  log  src #생김
~~~
선택한것만 빌드하기
~~~bash
colcon build --packages-select my_package_cpp
colcon build --packages-select my_package_py
#결과
Starting >>> my_package_cpp
Finished <<< my_package_cpp [0.07s]

Summary: 1 package finished [0.14s]
Starting >>> my_package_py
Finished <<< my_package_py [0.65s]          

Summary: 1 package finished [0.73s]
~~~
`--packages-select`는 지정 패키지만 빌드하므로 필요한 의존성이 이미 설치/빌드돼 있어야 합니다. 빌드는 새 underlay 전용 셸에서 수행하고 실행 셸에서는 overlay를 활성화합니다.

**새 ws 파일 확인하기?**
- 새 A에서 공통 환경 블록과 같은 BASIC_WS 값을 적용한 다음:

```bash
export BASIC_WS="$HOME/ch09_basic_ws"
source "$BASIC_WS/install/local_setup.bash" #source 경로 달라짐.?
ros2 pkg executables my_package_cpp #패키지 실행 파일 확인. 실행 가능한 프로그램 목록 조회
ros2 run my_package_cpp my_node #노드실행
ros2 run my_package_py my_node #노드실행
```

- 예상: 두 샘플 실행 이름을 찾고 hello/Hi와 유사한 메시지 출력 후 종료합니다(생성된 템플릿에 따라 문구가 달라질 수 있음). 프롬프트가 돌아오는 것이 실패는 아닙니다. underlay(기본설치경로)는 `/opt/ros/jazzy`, overlay(작업공간)는 현재 workspace의 설치 결과입니다.
---
pkg라인 예상 결과:
my_package_cpp my_node

- 즉, my_package_cpp 패키지에 my_node라는 실행 파일이 있다는 뜻이야.
---
**왜 source경로 달라지나?**
1. ROS 2에는 두 종류의 환경 설정 경로가 있어
① ROS 2 기본 설치 환경 (Underlay)
/opt/ros/jazzy/

ROS 2 Jazzy 자체와 기본 제공 패키지가 설치된 위치

② 내가 만든 작업공간 (Overlay)
~/ch09_basic_ws/

내가 작성한 ROS 2 패키지를 빌드하고 실행하는 작업공간
~/ch09_basic_ws/install/

빌드한 패키지를 실행할 수 있도록 설치된 결과물이 저장되는 위치

쉽게 말하면:
- /opt/ros/jazzy: ROS 2라는 개발 환경 자체
- ~/ch09_basic_ws: 그 환경을 이용해서 내가 개발하는 프로젝트 공간
2. 첫 번째 source 명령어
source /opt/ros/jazzy/setup.bash
jazzy를 터미널에 적용


이 명령은 ROS 2 Jazzy의 기본 환경을 현재 터미널에 불러오는 거야.

예를 들어 다음과 같은 명령을 사용할 수 있게 해줘.
ros2 node list
ros2 topic list
ros2 run turtlesim turtlesim_node


즉, ROS 2의 기본 명령어와 패키지를 찾을 수 있도록 환경을 설정하는 거야.
3. 두 번째 source 명령어
export BASIC_WS="$HOME/ch09_basic_ws"
source "$BASIC_WS/install/local_setup.bash"


두 명령어를 나눠서 살펴보자.

① 작업공간 경로를 변수에 저장
export BASIC_WS="$HOME/ch09_basic_ws"


- $HOME: 현재 사용자의 홈 디렉터리
- ch09_basic_ws: 이번 실습에서 만든 작업공간
- BASIC_WS: 경로를 저장하는 환경변수 이름

예를 들어 사용자 홈 디렉터리가 /home/w307이라면 다음과 같아.
BASIC_WS=/home/w307/ch09_basic_ws


export를 사용했기 때문에 이 환경변수는 현재 터미널에서 실행하는 하위 프로세스에도 전달돼.

② 작업공간의 환경 설정 불러오기
source "$BASIC_WS/install/local_setup.bash"


실제로는 다음 명령과 같아.
source /home/w307/ch09_basic_ws/install/local_setup.bash


여기서 중요한 것은 install 디렉터리야.

ROS 2 패키지를 빌드하면 install 디렉터리에 실행에 필요한 파일과 패키지 환경 정보가 생성돼.

local_setup.bash는 그 작업공간에 빌드된 패키지를 현재 터미널의 ROS 환경에 추가해 주는 역할을 해.

예를 들어 내가 만든 my_package_cpp, my_package_py를 ROS 2가 찾을 수 있도록 해주는 거야.
4. 왜 setup.bash와 local_setup.bash가 다를까?
여기가 가장 중요한 부분이야.

ROS 2 작업공간에는 두 가지 설정 스크립트가 있어.
파일	역할
setup.bash	해당 작업공간과 연결된 Underlay 환경까지 함께 설정
local_setup.bash	해당 작업공간 자체의 환경만 추가
일반적으로 다음 순서로 사용해.

\# 1. ROS 2 기본 환경
source /opt/ros/jazzy/setup.bash

\# 2. 내가 만든 작업공간 환경
source ~/ch09_basic_ws/install/local_setup.bash


이렇게 하면 두 환경이 연결돼.
![환경](/assets/img/posts/chapter9/env.png)
단, 작업공간을 빌드할 때 연결된 Underlay가 올바르게 설정되어 있어야 해.

#### 기억할 것
- source: 특정 ROS 환경을 현재 터미널에 적용하는 명령
- colcon build: 작업공간의 패키지를 빌드하는 명령
- ros2 run: 빌드된 패키지의 실행 파일을 실행하는 명령

그리고 source 경로가 달라진 이유는 ROS 2 기본 설치 환경을 불러오는 단계에서 내가 만든 작업공간의 환경을 추가하는 단계로 넘어갔기 때문이야.

한 가지 더! 새 터미널을 열면 환경 설정은 기본적으로 다시 해줘야 해. A/B/C 세 터미널에서 각각 설정해야 하는 이유도 이것 때문이야.

# Python Publisher, Subscriber 구현
## 문제 5-1. 패키지와 파일 생성
-  문제: 다른 기능이 메시지를 받도록 우리 코드에서 직접 발행하고 싶다.
- C 빌드 셸에서 BASIC_WS 및 Jazzy underlay를 확인합니다. 먼저 패키지를 생성합니다.

```bash
cd "$BASIC_WS/src"
ros2 pkg create --build-type ament_python \
  --license Apache-2.0 py_pubsub \
  --dependencies rclpy std_msgs
cd py_pubsub/py_pubsub
touch publisher_member_function.py subscriber_member_function.py
ls
```

`rclpy`는 Python ROS 2 라이브러리, `std_msgs`는 String 같은 메시지 타입을 제공합니다. 패키지 안쪽 `py_pubsub/py_pubsub`가 실제 Python 모듈 디렉터리입니다. `nano publisher_member_function.py`를 실행하여 다음 전체 코드를 붙여넣고 저장합니다. 이후 Subscriber도 같은 방법으로 작성합니다. PPT B49~B53의 분할 코드를 실행 가능한 한 파일씩 결합했습니다.

## 문제5-2. Publisher 전체 코드
파일: `src/py_pubsub/py_pubsub/publisher_member_function.py`

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__("minimal_publisher")
        self.pub = self.create_publisher(String, "topic", 10)
        self.i = 0
        self.timer = self.create_timer(0.5, self.timer_callback)

    def timer_callback(self):
        msg = String()
        msg.data = f"Hello World: {self.i}"
        self.pub.publish(msg)
        self.get_logger().info(msg.data)
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    node = MinimalPublisher()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

| 코드 | 동작 및 의미 |
|---|---|
| `Node` 상속, `super().__init__` | ROS 기능을 가진 노드 생성 및 이름 지정 |
| `create_publisher(String, "topic", 10)` | 타입, Topic 이름, QoS history depth 설정 |
| `create_timer(0.5, self.timer_callback)` | 0.5초 목표 주기의 타이머와 함수 연결 |
| `String()` / `msg.data` | 메시지 객체와 문자열 필드 구성 |
| `publish(msg)` | 메시지 발행, 구독자의 실행 완료를 기다리지 않음 |
| `self.i += 1` | 다음 메시지의 카운터 증가 |
| `rclpy.spin(node)` | 준비된 Callback을 계속 실행하는 경로 시작 |
| `finally` | 종료 시 노드와 context 정리 |

예측: 타이머가 등록돼 있어도 실행기가 구동되지 않는다면 timer_callback이 실행될까요? depth 10은 기록 보관 깊이 설정이며 모든 메시지의 전달을 보장하지 않습니다.

## 문제5-3. Subscriber 전체 코드
파일: `src/py_pubsub/py_pubsub/subscriber_member_function.py`

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__("minimal_subscriber")
        self.sub = self.create_subscription(
            String, "topic", self.listener_callback, 10)

    def listener_callback(self, msg):
        self.get_logger().info(f"I heard: {msg.data}")

def main(args=None):
    rclpy.init(args=args)
    node = MinimalSubscriber()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

`create_subscription`은 이름·타입·콜백·QoS를 등록합니다. `listener_callback(self, msg)`의 msg에는 수신한 String이 전달됩니다. `self.sub`는 subscription 객체의 참조를 보관합니다. `spin`은 등록된 콜백의 실행 처리를 담당합니다. 구독자 파일을 실행한다고 자동으로 다른 파일에서 메시지가 발행되는 것은 아닙니다. Publisher와 Subscriber는 각각 별도 실행합니다.

```text
Publisher Node                         Subscriber Node
Timer 준비 -> Executor -> callback     Executor -> listener_callback
                         publish ── /topic ──> 수신 준비
                        String.data                  로그 출력
```

개념적 데이터 흐름입니다. 전역 FIFO, 한 작업의 즉시 실행, 0.5초 정확한 주기를 보장하는 그림이 아닙니다.

## 문제5-4. 패키지 등록, 빌드
C에서 실제 패키지 루트로 이동합니다.

```bash
cd "$BASIC_WS/src/py_pubsub"
cat package.xml
cat setup.cfg
nano setup.py
```

package.xml에 `rclpy`, `std_msgs` 의존성과 `ament_python` 빌드 타입이 있는지 확인합니다. --dependencies로 이미 생성된 항목은 중복 추가하지 않습니다. setup.py의 기존 `entry_points` 항목만 다음과 같이 바꿉니다. 파일 전체를 덮어쓰지 않습니다. Python 코드이며 Bash 명령이 아닙니다.

```python
entry_points={
    "console_scripts": [
        "talker = py_pubsub.publisher_member_function:main",
        "listener = py_pubsub.subscriber_member_function:main",
    ],
},
```

`talker`는 `ros2 run`의 실행 이름이고, `모듈:함수`는 실제 Python import 경로와 진입점입니다. setup.cfg의 실행 스크립트 설치 설정은 유지합니다. main 함수는 console_scripts를 통해 실행되므로 여기서는 직접 `python3 파일명.py`로 실행하지 않습니다.

```bash
cd "$BASIC_WS"
python3 -m py_compile src/py_pubsub/py_pubsub/*.py
colcon build --packages-select py_pubsub
```

예상: py_compile 성공 시 출력이 없을 수 있고, `Summary: 1 package finished`. 구문 검사는 ROS 통신 성공을 의미하지 않습니다. 오류 시 들여쓰기와 setup.py 쉼표, 모듈 경로부터 확인합니다.

## 문제 5-5. 실행, 관찰, 변경
A/B/C 모두 공통 환경과 동일 BASIC_WS 값을 설정하고 `source "$BASIC_WS/install/local_setup.bash"`를 실행합니다. C에서 먼저 실행 이름을 확인합니다.

```bash
ros2 pkg executables py_pubsub
```

**A:**

```bash
ros2 run py_pubsub talker
```

**B:**

```bash
ros2 run py_pubsub listener
```

예상 출력(예시): A `Hello World: 0`, `Hello World: 1` … B `I heard: Hello World: 2` … 구독자가 늦게 시작하면 0부터 수신하지 않을 수 있습니다. 
~~~text
[INFO] [1797326880.746028622] [minimal_publisher]: Hello World: 47
[INFO] [1797326881.246121396] [minimal_publisher]: Hello World: 48
[INFO] [1797326875.746442788] [minimal_subscriber]: I heard: Hello World: 37
[INFO] [1797326876.246292041] [minimal_subscriber]: I heard: Hello World: 38
[INFO] [1797326876.746657986] [minimal_subscriber]: I heard: Hello World: 39
~~~

**C:**

```bash
ros2 node list
ros2 topic info /topic -v
ros2 topic echo /topic --once
ros2 topic hz /topic
```

몇 개 샘플 후 hz를 Ctrl+C로 종료합니다. 목표 발행 주기는 0.5초이므로 이상적인 주파수는 2Hz입니다. 실제 수신측 측정은 스케줄링, 통신, 관찰 도구에 따라 달라집니다. A/B를 종료합니다.

**변경 실험:** 원본 코드를 보존하려면 publisher 파일을 다른 이름으로 복사해 둡니다(모듈 안이 아닌 workspace 밖 권장). `nano`로 publisher의 create_timer 첫 인자를 0.5 → 1.0으로 변경합니다. 새 underlay 전용 빌드 셸 C에서 `colcon build --packages-select py_pubsub`를 실행하고 A/B/C의 overlay를 다시 source한 후 같은 실행과 hz 측정을 반복합니다. 기대: 약 1Hz로 감소. 수치가 정확히 1/2Hz일 필요는 없습니다. 결과 기록 후 0.5로 복원하고 다시 빌드할 수 있습니다.

**선택 심화:** 별도 D 터미널에서 같은 환경을 적용하고 `ros2 run py_pubsub listener --ros-args -r __node:=listener_extra`를 실행해 한 발행자·두 구독자를 확인합니다. 발행자 종료 후 두 구독자가 살아 있는지도 확인합니다. 실행한 모든 프로그램을 종료합니다.

---

# B-LAB06 | Python Service·Client 및 Future
**35분 · B57–B65** | 문제: 센서 스트림과 달리 특정 요청의 응답이 필요할 때 어떻게 구현하는가?

## 06-1. 패키지 생성 (5분)

다른 실습 프로세스는 종료합니다. C의 새 underlay 전용 셸에서 공통 환경과 BASIC_WS를 설정합니다.

```bash
cd "$BASIC_WS/src"
ros2 pkg create --build-type ament_python \
  --license Apache-2.0 py_srvcli \
  --dependencies rclpy example_interfaces
cd py_srvcli/py_srvcli
touch service_member_function.py client_member_function.py
ros2 interface show example_interfaces/srv/AddTwoInts
```

예상 구조는 `int64 a`, `int64 b`, `---`, `int64 sum`입니다. a와 b는 Request, sum은 Response입니다. 아래 두 파일은 PPT B59–B62의 코드를 완전한 파일 단위로 결합한 것입니다. `nano`로 해당 파일을 편집합니다.

## 06-2. Service 서버 작성 (8분)

파일: `src/py_srvcli/py_srvcli/service_member_function.py`

```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class Server(Node):
    def __init__(self):
        super().__init__("add_server")
        self.srv = self.create_service(
            AddTwoInts, "add_two_ints", self.add)

    def add(self, request, response):
        response.sum = request.a + request.b
        return response

def main(args=None):
    rclpy.init(args=args)
    node = Server()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

`create_service`는 이름·타입·처리 함수를 등록합니다. `add()`는 요청의 두 값을 읽어 응답 객체에 합계를 저장한 뒤 반환합니다. 서버의 main은 spin하므로 새로운 요청이 도착할 때마다 처리할 수 있습니다. 응답 하나를 보내고 서버 자체가 종료되는 구조는 아닙니다. 이 예제의 서버는 요청마다 별도 로그를 출력하지 않습니다.

## 06-3. Client 작성 (8분)

파일: `src/py_srvcli/py_srvcli/client_member_function.py`

```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

def main(args=None):
    rclpy.init(args=args)
    node = Node("add_client")
    try:
        cli = node.create_client(AddTwoInts, "add_two_ints")
        if not cli.wait_for_service(timeout_sec=5.0):
            raise RuntimeError("service unavailable")
        req = AddTwoInts.Request(a=2, b=3)
        future = cli.call_async(req)
        rclpy.spin_until_future_complete(
     ### 이해 확인 질문 (정답을 그대로 제공하지 않음)

1. Node와 Package, Process의 차이를 예로 설명해 보세요.
2. Turtlesim에서 명령 Topic과 위치 Topic의 발행 방향은 각각 무엇인가요?
3. Topic이 발견되지만 Callback이 실행되지 않을 수 있는 이유는 무엇인가요?
4. 새 거북이 생성, 연속 위치 정보, 배경색 설정, 장기 회전 목표에 각각 어떤 인터페이스를 선택하나요?
5. `colcon build` 후 왜 새 터미널에서 overlay를 source해야 하나요?
6. Timer 주기 0.5초와 실제 수신 주파수는 언제 다를 수 있나요?
7. `call_async()`가 Future를 반환한다는 것과 응답 처리가 완료되었다는 것의 차이는 무엇인가요?
8. 실습 실패 시 확인한 증거와 다음 진단 행동은 무엇인가요?
       node, future, timeout_sec=5.0)
        if not future.done():
            raise TimeoutError("response timeout")
        node.get_logger().info(str(future.result().sum))
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

| 코드 | 의미 |
|---|---|
| `create_client` | 서버와 같은 서비스 이름 및 타입 사용 |
| `wait_for_service(5.0)` | 서버 발견을 제한시간 동안 기다림 |
| `Request(a=2, b=3)` | 요청 데이터 구성 |
| `call_async(req)` | 비동기 요청 발송, Future 반환 |
| `spin_until_future_complete` | main에서 응답 처리를 위해 executor 구동 |
| `future.done()` | 완료 상태 확인(성공 자체는 result/예외로 판단) |
| `future.result().sum` | 정상 응답의 합계 읽기 |

Future는 나중에 완료될 결과를 나타냅니다. 비동기 호출을 사용하더라도 이 예제의 main은 제한시간 동안 응답을 기다립니다. 현재 실행 중인 콜백 안에서 중첩 spin을 하는 구조가 아닙니다. 응답 예외는 실패로 기록하며, 타임아웃은 서버 쪽 작업의 자동 취소를 의미하지 않습니다. Ch09 D09에서는 콜백 내부 대기의 문제를 별도로 실험합니다.

## 06-4. 등록·빌드 및 실행 (9분)

C에서 패키지 의존성을 확인하고 setup.py의 기존 entry_points만 바꿉니다.

```bash
cd "$BASIC_WS/src/py_srvcli"
cat package.xml
nano setup.py
```

```python
entry_points={
    "console_scripts": [
        "service = py_srvcli.service_member_function:main",
        "client = py_srvcli.client_member_function:main",
    ],
},
```

```bash
cd "$BASIC_WS"
python3 -m py_compile src/py_srvcli/py_srvcli/*.py
colcon build --packages-select py_srvcli
```

A/B/C에서 공통 환경, 동일 BASIC_WS 및 `source "$BASIC_WS/install/local_setup.bash"`를 적용합니다. C에서 `ros2 pkg executables py_srvcli`로 두 진입점을 확인합니다.

**A — 서버 시작:**

```bash
ros2 run py_srvcli service
```

**B — 클라이언트:**

```bash
ros2 run py_srvcli client
```

예상: B에서 `[INFO] ... [add_client]: 5`와 유사한 로그를 출력하고 종료합니다. A는 요청 대기를 지속합니다. A에 로그가 없더라도 정상일 수 있습니다. C에서 독립 CLI 요청으로 같은 서비스를 검증합니다(워크북 추가 확인).

```bash
ros2 service type /add_two_ints
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts \
  "{a: 7, b: 8}"
```

예상: `example_interfaces/srv/AddTwoInts`, `sum=15`에 해당하는 응답. 서비스는 여러 요청을 처리할 수 있습니다.

```text
B: Client ── Request(a=2,b=3) ──> A: Server
B: Future <── Response(sum=5) ─── A: add() callback
B: main의 spin으로 응답 처리 -> result 읽기 -> 종료
```

## 06-5. 장애 실험 및 마무리 (5분)

A를 Ctrl+C로 종료합니다. C에서 `ros2 service list`를 확인하여 `/add_two_ints` 서버가 사라질 때까지 발견 갱신을 기다립니다. B에서 다시 `ros2 run py_srvcli client`를 실행합니다. 예상: 약 5초의 서버 발견 제한시간 이후 `RuntimeError: service unavailable`, 0이 아닌 종료 상태(실제 시간은 환경에 따라 다름). 바로 `echo $?`로 확인합니다. 다시 A에서 서버를 실행하고 B에서 클라이언트를 실행해 5 응답 복구를 확인한 뒤 A를 종료합니다. 응답 타임아웃을 재현하려고 서버 코드에 임의 지연을 넣지는 않습니다.

**선택 심화:** client의 요청을 a=10, b=20으로 수정하고 새 underlay 셸에서 패키지를 재빌드합니다. 동일 overlay를 source한 뒤 A/B를 실행하여 30 응답을 검증합니다. 기존 결과와 구분합니다.

**제출:** 두 Python 파일, setup.py 수정 부분, 정상 5/CLI 15 응답, 서버 부재 오류 및 복구 결과. **완료 조건:** 정상 요청과 응답을 확인하고 모든 프로세스를 종료합니다. `ps -eo pid,comm,args`로 자신의 실습 프로세스 잔류 여부를 점검합니다.

---

# 7. 실습 오류 해결 및 Ch09 연결

| 오류·현상 | 먼저 확인할 것 | 해결 방향 |
|---|---|---|
| ros2: command not found | `echo "$ROS_DISTRO"` | Jazzy setup source, 설치 확인 |
| AMENT_TRACE_SETUP_FILES unbound | Bash nounset | `set +u` 후 source |
| TurtleSim 창 없음 | `echo "$DISPLAY"` | WSLg 및 GUI 세션 확인 |
| Topic 목록 비어 있음 | 실행 중인 노드, Domain | 동일 로컬 발견 환경, 노드 실행 확인 |
| 목록은 있으나 수신 없음 | 타입·QoS·발행 상태 | `info -v`, `echo`, 실행 로그 확인 |
| package not found | `ros2 pkg list`, overlay | 빌드 성공 후 install/local_setup.bash |
| executable not found | `ros2 pkg executables` | setup.py entry point, setup.cfg, 재빌드 |
| ModuleNotFoundError | 의존성, 모듈 경로 | package.xml, 파일명, Jazzy Python 확인 |
| SyntaxError / IndentationError | 오류 줄 번호 | 공백 4칸, py_compile로 재검사 |
| service unavailable | 서비스 목록/서버 상태 | A 서버 시작, 같은 이름/타입/Domain |
| response timeout | 서버 및 클라이언트 로그 | 제한시간과 실행 경계 점검, 성공으로 기록 금지 |

## 실습 이후 Ch09에서 해결할 문제 (B64–B65)

| 기초 실습에서 확인한 것 | Ch09 본 실습에서 확인할 것 |
|---|---|
| Topic 발견과 수신 | D04: 구독 등록과 Executor 등록은 왜 다른가? |
| Timer 0.5초와 수신 hz | D06/D07: 긴 Callback이 제어 간격에 미치는 영향 |
| 두 구독자·동시 실행 | D08: 공유 상태의 갱신 손실과 Mutex |
| Future 외부 대기 | D09: 콜백 내부 대기가 응답 처리를 막는 경우 |
| Goal·Feedback·Result | 후속 Action 학습 및 상태 관리와 연결 |

### 이해 확인 질문 (정답을 그대로 제공하지 않음)

1. Node와 Package, Process의 차이를 예로 설명해 보세요.
2. Turtlesim에서 명령 Topic과 위치 Topic의 발행 방향은 각각 무엇인가요?
3. Topic이 발견되지만 Callback이 실행되지 않을 수 있는 이유는 무엇인가요?
4. 새 거북이 생성, 연속 위치 정보, 배경색 설정, 장기 회전 목표에 각각 어떤 인터페이스를 선택하나요?
5. `colcon build` 후 왜 새 터미널에서 overlay를 source해야 하나요?
6. Timer 주기 0.5초와 실제 수신 주파수는 언제 다를 수 있나요?
7. `call_async()`가 Future를 반환한다는 것과 응답 처리가 완료되었다는 것의 차이는 무엇인가요?
8. 실습 실패 시 확인한 증거와 다음 진단 행동은 무엇인가요?

공식 참고 자료 (Jazzy 기준):

- [1] [ROS 2 Jazzy Ubuntu 설치](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- [2] [Jazzy Tutorials (CLI, Workspace, Package, Pub/Sub, Service/Client)](https://docs.ros.org/en/jazzy/Tutorials.html)
- [3] [Understanding actions](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html)
- [4] [Understanding services](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html)
- [5] [Creating a package](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)
- [6] [Executors](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Executors.html)
- [7] [Gazebo Harmonic ROS 설치](https://gazebosim.org/docs/harmonic/ros_installation/)