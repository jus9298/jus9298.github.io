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