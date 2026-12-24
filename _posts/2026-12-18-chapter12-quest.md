---
title: 12강-실습
date: 2026-12-18
categories: [강의, 12강]
tags: [커스텀 인터페이스]
---

## ch12_ws/src/my_interface/msg/Obstacle.msg
~~~python
# 위치와 크기를 한 물체로 묶어 서로 다른 배열의 인덱스가 어긋나는 문제를 막는다.
geometry_msgs/Point position
float32 radius  # m
float32 confidence  # 0..1
~~~

## ch12_ws/src/my_interface/msg/ObstacleArray.msg
~~~python
# 한 장면의 모든 좌표는 같은 시각과 좌표계를 공유한다.
std_msgs/Header header
Obstacle[] obstacles
int32 count  # 실습에서는 배열 길이와 대조해 누락을 찾는다.
~~~

## ch12_ws/src/ch12_basic/ch12_basic/scene_pub.py
~~~python
"""구독자를 발견한 뒤 같은 장면을 새 시각으로 세 번 보낸다."""
import argparse
import time

import rclpy
from rclpy.node import Node
from rclpy.utilities import remove_ros_args
from my_interfaces.msg import Obstacle, ObstacleArray
from .rules import problem, select


class ScenePublisher(Node):
    def __init__(self, case):
        super().__init__('scene_pub', namespace='/ch12')
        self.publisher = self.create_publisher(ObstacleArray, 'scene', 10)
        self.case = case
        self.sent = 0

    def build_message(self):
        # 매번 빈 메시지로 시작해야 이전 장면의 물체가 누적되지 않는다.
        msg = ObstacleArray()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'ch12_synthetic_base'
        items = select(self.case)
        for item in items:
            # 반복문 밖에서 객체 하나를 재사용하면 마지막 좌표가 반복될 수 있다.
            obstacle = Obstacle()
            obstacle.position.x = item.x
            obstacle.position.y = item.y
            obstacle.position.z = 0.0
            obstacle.radius = item.radius
            obstacle.confidence = item.confidence
            msg.obstacles.append(obstacle)

        # 필터링 후 실제로 담긴 원소 수를 기록한다.
        msg.count = len(msg.obstacles)
        if self.case == 'BAD_COUNT':
            msg.count -= 1  # 고의로 잘못된 예를 만든다. 이 데이터는 발행하지 않는다.
        error = problem(msg.count, items)
        if error:
            raise ValueError(error)
        return msg

    def run(self):
        # 첫 메시지를 놓칠 가능성을 줄인다. 발견 자체는 수신 증거가 아니다.
        if self.case != 'BAD_COUNT':
            deadline = time.monotonic() + 12
            while self.publisher.get_subscription_count() == 0:
                if time.monotonic() >= deadline:
                    print('NO_SUBSCRIBER', flush=True)
                    return 3
                rclpy.spin_once(self, timeout_sec=0.1)

        for _ in range(3):
            try:
                msg = self.build_message()
            except ValueError as error:
                print(f'REJECT {error} sent={self.sent}', flush=True)
                return 2
            self.publisher.publish(msg)
            self.sent += 1
            print(f'TX {self.sent} count={msg.count} stamp={msg.header.stamp}', flush=True)
            time.sleep(1)  # 독립 실행 흐름에서만 간격을 둔다.
        return 0


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('case', choices=['MULTI', 'EMPTY', 'BAD_COUNT'])
    args = parser.parse_args(remove_ros_args()[1:])
    rclpy.init()
    node = ScenePublisher(args.case)
    try:
        return node.run()
    except KeyboardInterrupt:
        return 130
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
~~~
- 예외처리들
- msg하나 만드는데
  

## ch12_ws/src/ch12_basic/ch12_basic/scene_sub.py
~~~python
"""한 장면의 물체 수와 누적 수신 건수를 구분한다."""
from math import isfinite

import rclpy
from rclpy.node import Node
from my_interfaces.msg import ObstacleArray
from .rules import Detection, problem


class SceneSubscriber(Node):
    def __init__(self):
        super().__init__('scene_sub', namespace='/ch12')
        self.received = 0
        self.subscription = self.create_subscription(
            ObstacleArray, 'scene', self.on_scene, 10)

    def on_scene(self, msg):
        # 외부 발행자가 같은 검사 규칙을 지켰다고 가정하지 않는다.
        items = [Detection(o.position.x, o.position.y, o.radius, o.confidence)
                 for o in msg.obstacles]
        error = problem(msg.count, items)
        if any(not isfinite(o.position.z) for o in msg.obstacles):
            error = 'NONFINITE_Z'
        if error:
            print(f'INVALID {error}', flush=True)
            return
        self.received += 1
        print(f'RX {self.received} count={msg.count} length={len(items)} '
              f'stamp={msg.header.stamp}', flush=True)
        for index, item in enumerate(items):
            print(f'  [{index}] x={item.x:.2f} confidence={item.confidence:.2f}', flush=True)


def main():
    rclpy.init()
    node = SceneSubscriber()
    print('Ready /ch12/scene', flush=True)
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
~~~

---

~~~bash
cd ~/Download/CH12_Jazzy_Lab_WS/ch12_ws

source /opt/ros/jazzy/setup.bash

colcon build

#결과
# Starting >>> my_interfaces
# Finished <<< my_interfaces [8.70s]                     
# Starting >>> ch12_basic
# Starting >>> ch12_control
# Starting >>> ch12_warehouse
# Finished <<< ch12_basic [1.19s]                                                
# Finished <<< ch12_control [1.19s]
# Finished <<< ch12_warehouse [1.20s]

# Summary: 4 packages finished [10.0s]

source install/local_setup.bash

ros2 pkg prefix my_interfaces

ros2 interface show my_interfaces/msg/RangeSample

#변경사항 비교해보기

#package.xml비교
w307@w307-Legion-Pro-5-16IAX10:~/Downloads/CH12_Jazzy_Lab_WS_1/ch12_ws$ diff -u ~/Downloads/CH12_Jazzy_Lab_WS/ch12_ws/src/my_interfaces/package.xml src/my_interfaces/package.xml
# --- /home/w307/Downloads/CH12_Jazzy_Lab_WS/ch12_ws/src/my_interfaces/package.xml2026-12-17 06:32:58.000000000 +0900
# +++ src/my_interfaces/package.xml	2026-12-18 16:58:52.478324293 +0900
# @@ -9,6 +9,7 @@
#    <buildtool_depend>rosidl_default_generators</buildtool_depend>
#    <depend>geometry_msgs</depend>
#    <depend>std_msgs</depend>
# +  <depend>sensor_msgs</depend>
#    <depend>action_msgs</depend>
#    <depend>service_msgs</depend>
#    <exec_depend>rosidl_default_runtime</exec_depend>

#CMakeLists.txt비교
w307@w307-Legion-Pro-5-16IAX10:~/Downloads/CH12_Jazzy_Lab_WS_1/ch12_ws$ diff -u ~/Downloads/CH12_Jazzy_Lab_WS/ch12_ws/src/my_interfaces/CMakeLists.txt src/my_interfaces/CMakeLists.txt
# --- /home/w307/Downloads/CH12_Jazzy_Lab_WS/ch12_ws/src/my_interfaces/CMakeLists.txt	2026-12-17 06:32:58.000000000 +0900
# +++ src/my_interfaces/CMakeLists.txt	2026-12-18 17:00:55.339508208 +0900
# @@ -4,6 +4,7 @@
#  find_package(rosidl_default_generators REQUIRED)
#  find_package(geometry_msgs REQUIRED)
#  find_package(std_msgs REQUIRED)
# +find_package(sensor_msgs REQUIRED)
#  find_package(service_msgs REQUIRED)
#  find_package(action_msgs REQUIRED)
 
# @@ -17,7 +18,7 @@
#    "msg/BoxArray.msg"
#    "srv/FindBox.srv"
#    "action/CarryBox.action"
# -  DEPENDENCIES geometry_msgs std_msgs
# -)
# +  "msg/RangeSample.msg"
# +  DEPENDENCIES geometry_msgs std_msgs sensor_msgs)
#  ament_export_dependencies(rosidl_default_runtime)
#  ament_package()

source ~/Downloads/CH12_Jazzy_Lab_WS/ch12_ws/tools/env.sh
#또는 source tools/env.sh

env | grep -E 'CH12|LEVEL|ROS' #또는 echo $환경변수명
~~~

# 실습
## 2. 기초 패키지 — 물체 세 개를 장면 한 건에 담기

**기대 결과** — 물체가 3개든 0개든 장면 한 건을 정상적으로 받으면 콜백은 한 번입니다. 잘못된 count는 전송 전에 거절합니다.

### 2.1 먼저 원본 결과를 확인합니다

터미널 A에서 구독자를 켜고 Ready를 기다립니다.

```bash
ros2 run ch12_basic scene_sub
```

터미널 B에서 첫 실행이 끝날 때마다 A의 출력을 보고 다음 줄을 실행합니다.

```bash
ros2 run ch12_basic scene_pub MULTI
ros2 run ch12_basic scene_pub EMPTY
ros2 run ch12_basic scene_pub BAD_COUNT
echo "exit=$?"
```

| 입력      | B에서 기대하는 값                | A에서 확인할 값                                          |
| --------- | -------------------------------- | -------------------------------------------------------- |
| MULTI     | TX 1~3, count=3                  | 모두 받으면 RX 1~3, 각 length=3, 신뢰도 0.90, 0.60, 0.30 |
| EMPTY     | TX 1~3, count=0                  | 같은 A를 유지하고 전부 받으면 RX 4~6, 각 length=0        |
| BAD_COUNT | REJECT COUNT sent=0, 종료 코드 2 | 새 RX가 생기지 않음                                      |

### 결과
터미널 A
~~~bash
w307@w307-Legion-Pro-5-16IAX10:~/Downloads/CH12_Jazzy_Lab_WS/ch12_ws$ ros2 run ch12_basic scene_sub
Ready /ch12/scene
RX 1 count=3 length=3 stamp=builtin_interfaces.msg.Time(sec=1797582422, nanosec=611878431)
  [0] x=1.00 confidence=0.90
  [1] x=2.00 confidence=0.60
  [2] x=0.75 confidence=0.30
RX 2 count=3 length=3 stamp=builtin_interfaces.msg.Time(sec=1797582423, nanosec=614087453)
  [0] x=1.00 confidence=0.90
  [1] x=2.00 confidence=0.60
  [2] x=0.75 confidence=0.30
RX 3 count=3 length=3 stamp=builtin_interfaces.msg.Time(sec=1797582424, nanosec=614584147)
  [0] x=1.00 confidence=0.90
  [1] x=2.00 confidence=0.60
  [2] x=0.75 confidence=0.30
RX 4 count=0 length=0 stamp=builtin_interfaces.msg.Time(sec=1797582458, nanosec=246441780)
RX 5 count=0 length=0 stamp=builtin_interfaces.msg.Time(sec=1797582459, nanosec=246675416)
RX 6 count=0 length=0 stamp=builtin_interfaces.msg.Time(sec=1797582460, nanosec=247005363)
~~~

터미널 B
~~~bash
w307@w307-Legion-Pro-5-16IAX10:~$ source ~/Downloads/CH12_Jazzy_Lab_WS/ch12_ws/tools/env.sh
ROS=jazzy DOMAIN=12 WS=/home/w307/Downloads/CH12_Jazzy_Lab_WS/ch12_ws
/home/w307/Downloads/CH12_Jazzy_Lab_WS/ch12_ws/install/my_interfaces
$ ros2 run ch12_basic scene_pub MULTI
TX 1 count=3 stamp=builtin_interfaces.msg.Time(sec=1797582422, nanosec=611878431)
TX 2 count=3 stamp=builtin_interfaces.msg.Time(sec=1797582423, nanosec=614087453)
TX 3 count=3 stamp=builtin_interfaces.msg.Time(sec=1797582424, nanosec=614584147)
$ ^[[200~ros2 run ch12_basic scene_pub EMPTY~^C^C
$ ros2 run ch12_basic scene_pub EMPTY
TX 1 count=0 stamp=builtin_interfaces.msg.Time(sec=1797582458, nanosec=246441780)
TX 2 count=0 stamp=builtin_interfaces.msg.Time(sec=1797582459, nanosec=246675416)
TX 3 count=0 stamp=builtin_interfaces.msg.Time(sec=1797582460, nanosec=247005363)
$ ros2 run ch12_basic scene_pub BAD_COUNT
REJECT COUNT sent=0
[ros2run]: Process exited with failure 2
$ echo "exit=$?"
exit=2
~~~

구독자(터미널A) 종료 후 실행시
~~~bash
$ ros2 run ch12_basic scene_pub MULTI
NO_SUBSCRIBER
[ros2run]: Process exited with failure 3
~~~


