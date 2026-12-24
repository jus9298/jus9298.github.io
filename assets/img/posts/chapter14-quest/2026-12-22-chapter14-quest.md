---
title: 14강-실습
date: 2026-12-22
categories:
  - 강의
  - 14강
tags:
---
~~~python
def on_timer(self):
	if self.mode == 'moving':
		x = MOVING_SPEED_MPS * (time.monotonic() - self.started)
		pose = (x, 0.0, 0.0)

	else:
		pose = self.fixed_pose
		
	self.br.sendTransform(make_transform(self, 'odom', 'base_link', pose[0], pose[1], 0.0, pose[2])) #네가지 인자. x, y, z, yaw
~~~

~~~python
class PointLookup(Node): #리스너 만들기
	def __init__(self):
		super().__init__('point_lookup')
		self.buffer = Buffer() #내부에 버퍼 만들기
		self.listener = TransformListener(self.buffer, self) #중요
		#콜백함수 이 코드 내에서 발행
~~~

\tf, \static_tf 토픽명 어디? 자동으로

~~~python
def main():
	parser = argparse.ArgumentParser()
	parser.add_argument('--target', default='map')
	parser.add_argument('--source', default='lidar_link')
	parser.add_argument('--px', type=float, default=2.3)
	parser.add_argument('--py', type=float, default=0.0)
	parser.add_argument('--timeout', type=float, default=5.0)
	args = parser.parse_args(remove_ros_args()[1:])
	rclpy.init()
	node = PointLookup() #여기서
	try:
		# 발견(discovery)이 끝나 변환이 버퍼에 들어올 시간을 준다.
		deadline = time.monotonic() + args.timeout
		transform = None
		last_error = None
		while time.monotonic() < deadline:
			rclpy.spin_once(node, timeout_sec=0.1) #콜백
			try:
				transform = node.buffer.lookup_transform(
					args.target, args.source, rclpy.time.Time(),
					timeout=Duration(seconds=0.5))
				break
			except TransformException as exc:
				last_error = exc
		if transform is None:
			print(f'LOOKUP_FAILED target={args.target} source={args.source} '
				f'error={type(last_error).__name__}: {last_error}', flush=True)
			return
		x, y = transform_point(transform, args.px, args.py) #(2.3, 0)인자
		print(f'RESULT target={args.target} source={args.source} '
			f'x={x:.2f} y={y:.2f}', flush=True)
finally:
	node.destroy_node()
	rclpy.try_shutdown()
~~~

~~~python
def apply_transform(transform, point):
	# transform=(x, y, yaw)인 자식 프레임의 점을 부모 프레임으로 옮긴다.
	tx, ty, yaw = transform
	px, py = point
	cos_yaw, sin_yaw = math.cos(yaw), math.sin(yaw)
	return (tx + cos_yaw * px - sin_yaw * py,
		ty + sin_yaw * px + cos_yaw * py)
~~~

### 전체 코드
## point_lookup.py
- ROS2의 TF2를 이용해 한 좌표 프레임(source)에 있는 2D 점을 다른 좌표 프레임(target)으로 변환

~~~python
#한 프레임의 점을 다른 프레임으로 옮긴다: lookup + 점 변환.

#우리는 프레임 이름 두 개만 주면 된다. 중간 변환을 찾아 연쇄하는
#계산은 TF2가 트리 구조를 이용해 처리한다. 실패하면 예외를 그대로
#죽지 않고 LOOKUP_FAILED로 출력해, 학생이 원인을 진단하게 한다. 

import argparse
import time

import rclpy
from rclpy.duration import Duration
from rclpy.node import Node # ROS2 노드 생성
from rclpy.utilities import remove_ros_args
from tf2_ros import Buffer, TransformException, TransformListener
#중요한것
#TransformListener: TF 정보를 구독해서 수신한다
#Buffer: 수신한 TF 변환 정보 저장 및 조회
#lookup_transform(): 저장된 정보에서 원하는 프레임 사이의 변환을 조회한다


from .rules import apply_transform #직접 구현한 좌표 변환 함수


def transform_point(transform, px, py):
#TF2에서 가져온 변환 정보(transform)와 점의 좌표 (px, py)를 받아서 새로운 좌표를 계산하는 함수
    # TransformStamped의 병진·회전으로 2D 점을 옮긴다.

    #쿼터니언에서 yaw만 꺼내 rules.apply_transform과 같은 수식을 쓴다.
    #손계산(rules)과 TF2 결과가 같은지 대조하는 것이 이 실습의 검증이다.
    
    q = transform.transform.rotation #회전정보 가져오기
    #쿼터니언 사용. 원래 q.x, q.y, q.z, q.w
    #이 실습은 2D 좌표 변환이기 때문에 Z축을 중심으로 회전하는 각도인 `yaw`만 사용
    yaw = 2.0 * __import__('math').atan2(q.z, q.w) #쿼터니언에서 yaw를 추출하는 공식.
    #3차원 회전 표현인 쿼터니언을 2차원 회전각으로 변환
    t = transform.transform.translation #병진정보 가져오기
    return apply_transform((t.x, t.y, yaw), (px, py) #실제 죄표 변환.
    #왜 다시 보내냐면 직접 계산한결과와 TF2에서 제공하는 변환정보를 이용한결과가 일치하는지 검증하려고
    #호출 및 결과값 출력은 main함수 마지막에 있음.
    #(t.x, t.y, yaw): 좌표 프레임 사이의 변환정보
    #(px, py): 변환하려는 점의 원래 좌표
    
#여기서 중요한 점은 TF2가 직접 점을 변환하는 것이 아니라, TF2에서 변환 정보를 가져온 뒤 `apply_transform()`이 실제 점의 좌표를 계산한다는 것


class PointLookup(Node): #ROS2 노드를 정의하는 부분
    def __init__(self):
        super().__init__('point_lookup') #노드 생성
        self.buffer = Buffer() #TF 변환 정보를 저장하는 버퍼 생성
        self.listener = TransformListener(self.buffer, self) #중요
        # TF 정보를 발행하는 노드의 데이터를 구독.
        # 수신한 정보는 self.buffer에 저장


def main():
	#프로그램을 실행할 때 사용자가 값을 전달할 수 있도록 설정
	#14강 정적변환 발행 부분에 실제 인자 넣는거 볼 수 있음
    parser = argparse.ArgumentParser()
    parser.add_argument('--target', default='map')
    parser.add_argument('--source', default='lidar_link')
    parser.add_argument('--px', type=float, default=2.3)
    parser.add_argument('--py', type=float, default=0.0)
    parser.add_argument('--timeout', type=float, default=5.0)
    
    args = parser.parse_args(remove_ros_args()[1:]) #명령줄 인자 분석해서 Namespace객체를 반환하고 그 객체를 args 변수에 저장
    rclpy.init()
    node = PointLookup() #위에서 정의한 PointLookup 노드 생성
    try:
        # 발견(discovery)이 끝나 변환이 버퍼에 들어올 시간을 준다.
        deadline = time.monotonic() + args.timeout
        transform = None #조회한 변환 정보
        last_error = None
        while time.monotonic() < deadline: #반복문으로 변환 정보 기다리기
            rclpy.spin_once(node, timeout_sec=0.1) #노드에 전달된 콜백을 한번 처리
            #앞에서 `TransformListener`가 TF 정보를 구독하도록 설정했지
			#그런데 TF 정보를 수신하려면 ROS2가 관련 콜백을 실행해야 해.
			#따라서 `spin_once()`를 호출해서 수신된 TF 메시지를 처리하고 Buffer에 저장할 수 있도록 하는 거야.
			#`timeout_sec=0.1`은 최대 0.1초 동안 콜백 처리를 기다린다는 의미야.
            try: # TF2의 핵심 기능!!
                transform = node.buffer.lookup_transform(
                    args.target, args.source, rclpy.time.Time(),
                    timeout=Duration(seconds=0.5))
                break
                #args.target: 좌표를 변환할 목표 프레임
                #args.source: 원래 점이 속한 프레임
                #rclpy.time.Time(): 최신 변환 정보 요청
                #timeout: 변환 정보 조회를 기다리는 시간
                #+
                #중간에 다른 프레임이 있더라도 TF2가 트리를 이용해 자동으로 계산해 줘.
                #성공하면 `TransformStamped` 객체를 반환해.
                
            except TransformException as exc:
                last_error = exc
        if transform is None:
            print(f'LOOKUP_FAILED target={args.target} source={args.source} '
                  f'error={type(last_error).__name__}: {last_error}', flush=True)
            return
        #변환 성공시
        x, y = transform_point(transform, args.px, args.py)
        #앞에서 가져온 TF 변환 정보와 원래 점의 좌표를 전달해서 실제 좌표를 계산해.
        print(f'RESULT target={args.target} source={args.source} '
              f'x={x:.2f} y={y:.2f}', flush=True)
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
~~~

point_lookup.py 코드 핵심 모음
~~~python
from rclpy.node import Node # ROS2 노드 생성
from tf2_ros import Buffer, TransformException, TransformListener
from .rules import apply_transform #직접 구현한 좌표 변환 함수
def transform_point(transform, px, py):
#TF2에서 가져온 변환 정보(transform)와 점의 좌표 (px, py)를 받아서 새로운 좌표를 계산하는 함수
	return apply_transform((t.x, t.y, yaw), (px, py) #실제 죄표 변환
class PointLookup(Node): #ROS2 노드를 정의하는 부분
    def __init__(self):
        super().__init__('point_lookup') #노드 생성
        self.buffer = Buffer() #TF 변환 정보를 저장하는 버퍼 객체 생성
        self.listener = TransformListener(self.buffer, self) #중요
        # TF 정보를 수신하는 TransformListener 객체
        # TF 정보를 발행하는 노드의 데이터를 구독.
        # 수신한 정보는 self.buffer에 저장
def main():
	node = PointLookup() #위에서 정의한 PointLookup 노드 생성
	transform = None #조회한 변환 정보
	rclpy.spin_once(node, timeout_sec=0.1) #노드에 전달된 콜백을 한번 처리
            #앞에서 `TransformListener`가 TF 정보를 구독하도록 설정했지
			#그런데 TF 정보를 수신하려면 ROS2가 관련 콜백을 실행해야 해.
			#따라서 `spin_once()`를 호출해서 수신된 TF 메시지를 처리하고 Buffer에 저장할 수 있도록 하는 거야.
	transform = node.buffer.lookup_transform(
                    args.target, args.source, rclpy.time.Time(),
                    timeout=Duration(seconds=0.5))
		        #args.target: 좌표를 변환할 목표 프레임
                #args.source: 원래 점이 속한 프레임
                #rclpy.time.Time(): 최신 변환 정보 요청
                #timeout: 변환 정보 조회를 기다리는 시간
                #+
                #중간에 다른 프레임이 있더라도 TF2가 트리를 이용해 자동으로 계산해 줘.
                #원래는 tf2_geometry_msgs 패키지의 do_transform_point로 실제 점 변환까지 해줌.
                #`tf2_geometry_msgs`의 `do_transform_point()`를 사용하면 직접 `transform_point()`와 `apply_transform()`을 구현하지 않아도 돼.
                #성공하면 `TransformStamped` 객체를 반환해.
    x, y = transform_point(transform, args.px, args.py)
        #앞에서 가져온 TF 변환 정보와 원래 점의 좌표를 전달해서 실제 좌표를 계산해.
        print(f'RESULT target={args.target} source={args.source} '
              f'x={x:.2f} y={y:.2f}', flush=True)
~~~

- `lookup_transform()` : 프레임 사이의 변환 정보를 가져오는 함수
- `transform_point()` : 가져온 변환 정보를 이용해 실제 점의 좌표를 계산하는 함수
---
- 정리
- 그럼 이 py코드는 ==PointLookup 클래스==로 생성한 node라는 객체의 노드객체, 버퍼객체, 리스너객체로 변환정보를 수신하는데, 먼저 리스너가 TF토픽을 구독하고 변환정보를 수신해 버퍼에 저장하면 , 그 Buffer 객체의 멤버함수인 ==lookup_transform==을 호출해서 수신한 변환정보(TransformStamped객체)를 반환하면 ==transform_point()==에 객체 전달하고 거기서 회전,병진정보 추출해서 다시 ==apply_transform==에 전달하고 실제 좌표를 계산하는거.

### ==그럼 target이랑 source는 미리 정의된 프레임리스트 안에서 골라서 인자로 줘야돼?==
맞아. 다만 정확히는 **미리 정의된 프레임 리스트에서 선택하는 방식은 아니고, TF 트리에 실제로 존재하는 프레임의 이름을 문자열로 전달하는 방식**이야.

#### **1. target과 source는 어디서 정의될까?**

프레임 이름은 TF Broadcaster가 변환 정보를 발행할 때 지정해.

예를 들어 Broadcaster에서 다음과 같이 설정할 수 있어.

~~~python
transform.header.frame_id = 'base_link'
transform.child_frame_id = 'lidar_link'
~~~

이렇게 하면 다음과 같은 프레임 관계가 만들어져.

- 부모 프레임: `base_link`
- 자식 프레임: `lidar_link`

다른 Broadcaster가 `map`과 `base_link`의 관계도 발행한다면 TF 트리가 연결되는 거야.

#### **2. lookup_transform()에 전달**
~~~python
transform = node.buffer.lookup_transform(
    'map',         # target
    'lidar_link',  # source
    rclpy.time.Time()
)
~~~
여기서 두 인자는 문자열이야.
- `target`: 변환 결과를 표현할 프레임
- `source`: 원래 좌표가 속한 프레임

예를 들어 `lidar_link` 기준 점을 `map` 기준으로 변환하려는 거지.

#### **3. 실제 존재하는 프레임인지 확인하는 방법**

ROS2 터미널에서 다음 명령어를 사용할 수 있어.
~~~bash
ros2 run tf2_ros tf2_echo map lidar_link
~~~
두 프레임 사이의 변환 정보를 확인할 수 있어.

또는 TF 트리 전체를 확인하려면:
~~~bash
ros2 run tf2_tools view_frames
~~~
TF 트리의 프레임 관계를 확인할 수 있어.
![[스크린샷 2026-12-22 오후 5.04.09.png|497]]

#### **4. 존재하지 않는 프레임을 전달하면?**
`TransformException`이 발생

**핵심 정리**
프레임 이름은 사전에 Python 리스트에 등록해야 하는 것이 아니야.
1. Broadcaster가 프레임 이름을 지정해서 TF 정보를 발행한다.
2. Listener가 TF 정보를 수신한다.
3. Buffer가 프레임 사이의 관계를 저장한다.
4. `lookup_transform(target, source, time)`에 원하는 프레임 이름을 문자열로 전달한다.
5. TF2가 해당 프레임 사이의 변환을 찾아준다.
    
즉, **프레임 이름은 Broadcaster에서 만들어지고, lookup****_****transform에서는 그 이름을 참조해서 사용하는 것**이야.

+
0.1초 전에 찍힌 카메라 영상에서 검출된 장애물을 map 좌표로 변환할 때, lookup_transform에 현재 시각이 아니라 영상이 촬영된 시점(image.header.stamp)을 넘겨야 하는 이유로 가장 적절한 것은?
- 촬영 시점과 현재 시점 사이 로봇이 이동했을 수 있어, 현재 변환을 쓰면 위치에 오차가 생기기 때문이다.
## rules.py
~~~python
# 2D 좌표 변환 판정 로직. ROS 없이도 시험할 수 있다.

TF2가 내부에서 하는 일의 2D 축소판이다. 변환은 (x, y, yaw)로 표현하고,
부모 프레임 기준 자식 프레임의 위치·자세를 뜻한다. 점을 옮길 때는
회전을 먼저 적용하고 병진을 더한다. 순서를 바꾸면 결과가 달라지며,
그 차이가 이 챕터의 핵심 오개념 중 하나다.

import math

# 계약 고정값 (P03 데모 계약)
LIDAR_OFFSET = (0.3, 0.0)    # base_link -> lidar_link 병진 (m)
#LiDAR가 로봇 중심에서 위 위치에 장착되어 있다
CAMERA_OFFSET = (0.2, 0.0)   # base_link -> camera_link 병진 (m)
#카메라가 로봇 중심에서 위 위치에 장착
OBSTACLE_POINT = (2.3, 0.0)  # lidar 기준 전방 2.3m
#LiDAR기준 장애물의 위치

def apply_transform(transform, point):
    # transform=(x, y, yaw)인 자식 프레임의 점을 부모 프레임으로 옮긴다.
    tx, ty, yaw = transform
    #tx, ty: 부모프레임 기준 자식프레임의 원점 위치
    #실제 자식 좌표계의 원점은 부모 좌표계 기준으로 `(tx, ty)`에 위치
    #px, py: 자식좌표계에서 표현한 점의 위치
    px, py = point
    cos_yaw, sin_yaw = math.cos(yaw), math.sin(yaw)
    return (tx + cos_yaw * px - sin_yaw * py,
            ty + sin_yaw * px + cos_yaw * py)


def compose(outer, inner): #프레임트리 여러 변환 관계일때 좌표 변환 결합
	#원래는 lookup_transform에서 자동으로 해줌
    #outer(조부모->부모)와 inner(부모->자식)를 연쇄해 조부모->자식으로 만든다.
    #우리가 원하는 건 조부모 프레임 기준 위치
    ox, oy, oyaw = outer
    ix, iy, iyaw = inner
    x, y = apply_transform(outer, (ix, iy))
    return (x, y, oyaw + iyaw) #회전각 더해줌


def expected_obstacle_in_map(base_x, base_y, base_yaw_deg): #장애물의 map 좌표 계산
	# TF2에서 얻은 좌표와 직접 계산한 좌표 비교해보기
    # map=odom 항등 가정에서 장애물 점의 map 좌표를 손계산으로 구한다.

    # TF2 lookup 결과와 대조하는 기준값이다. 두 값이 다르면 프레임 이름,
    # 변환 방향, 시점 중 하나가 잘못된 것이다.
    base = (base_x, base_y, math.radians(base_yaw_deg))
    lidar = compose(base, (LIDAR_OFFSET[0], LIDAR_OFFSET[1], 0.0))
	    #`base`: map → base_link
	    # 두 번째 인자: base_link → lidar_link
	    # 결과: map → lidar_link
	    # 즉, LiDAR의 map 기준 위치와 방향을 계산
    return apply_transform(lidar, OBSTACLE_POINT)


def within_tolerance(actual, expected, tolerance_m=0.02): #실제값과 기대값 비교
    #실제 좌표가 기대 좌표의 허용 오차 안에 있는지 판정한다.
    return (abs(actual[0] - expected[0]) <= tolerance_m
            and abs(actual[1] - expected[1]) <= tolerance_m)
~~~
![[스크린샷 2026-12-22 오후 5.40.52.png]]

### ==transform 인자가 transformstemp 객체잖아. TF2가 자동으로 만들어준. 이게 부모프레임 기준 자식프레임의 위치를 TF2가 자동으로 그 차?를 계산해서 저장하는거야?==
- TF2가 부모 프레임과 자식 프레임의 상대적인 위치와 회전을 계산해서 저장하는 경우도 있지만, 일반적으로는 Broadcaster가 계산해서 발행한 변환 정보를 TF2가 수신하고 저장하는 구조야.
-  그리고 `lookup_transform()`을 호출하면 TF2가 필요한 변환들을 조합해서 최종 `TransformStamped`를 반환하는 거야.
- Broadcaster가 부모 프레임 기준 자식 프레임의 상대적인 위치와 방향을 지정해서 발행하는 거야.
- ---
- 이 정보를 TF2가 어떻게 처리?
![[스크린샷 2026-12-22 오후 6.01.15.png]]
여기서 Buffer에 저장되는 정보는 단순히 `(0.3, 0.0)`만 있는 게 아니야.

`TransformStamped`에는 다음과 같은 정보가 들어 있어.

| 필드                      | 의미              |
| ----------------------- | --------------- |
| `header.frame_id`       | 부모 프레임 이름       |
| `header.stamp`          | 변환 정보의 시간       |
| `child_frame_id`        | 자식 프레임 이름       |
| `transform.translation` | 부모 기준 자식의 상대 위치 |
| `transform.rotation`    | 부모 기준 자식의 상대 회전 |

---
**그럼 lookup_transform()은 무슨 일을 할까?**
- 버퍼에 저장된 두 변환정보 찾아서 결합
- 다시 TransformStamped 객체로 반환
- 즉, 반환되는 `transform`은 단순히 기존에 저장된 하나의 변환 정보를 꺼낸 것일 수도 있고, 여러 변환 정보를 연쇄해서 만든 결과일 수도 있어.
---
**핵심적으로 세 가지를 구분하면 돼.**

1. **Broadcaster:** 부모·자식 프레임 사이의 상대적인 위치와 회전을 계산하거나 지정해서 발행한다.
2. **TF2 Buffer:** 발행된 변환 정보를 저장하고, `lookup_transform()`으로 요청하면 필요한 변환을 찾아 연쇄한다.
3. **TransformStamped:** 최종적으로 찾아낸 두 프레임 사이의 상대적인 위치·회전·시간 정보를 담는 객체다.

한 가지 더 기억해 둬. TF2가 모든 부모·자식 프레임의 상대 위치를 스스로 측정하는 것은 아니야. 로봇의 관절 상태, 센서 장착 위치, 로봇 위치 추정 결과 등을 바탕으로 Broadcaster가 제공해야 해.

## tree_broadcaster.py
~~~python
#이 코드는 앞에서 배운 `point_lookup.py`와 `rules.py`를 연결해 주는 중요한 코드야.
#`tree_broadcaster.py`의 역할은 TF2에 좌표 프레임 사이의 변환 정보를 만들어서 발행하는 것
#TF 트리를 방송한다: map -> odom -> base_link -> lidar/camera.

#정적 변환(고정 장착)은 한 번만 발행해 /tf_static에 남기고,
#동적 변환(로봇 움직임)은 매 주기 새로 발행한다. 이 구분이
#"센서는 몸에 붙어 함께 움직인다"는 사실을 코드로 표현하는 방법이다.
#합성 데이터만 사용하며 실제 로봇과 연결되지 않는다.

import argparse
import math
import time

import rclpy
from geometry_msgs.msg import TransformStamped #프레임 사이의 변환 정보를 담는 메시지
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from rclpy.utilities import remove_ros_args
from tf2_ros import StaticTransformBroadcaster, TransformBroadcaster
#StaticTransformBroadcaster: 정적 변환정보 발행
#TransformBroadcaster: 동적 변환정보 발행

from .rules import CAMERA_OFFSET, LIDAR_OFFSET #센서 장착 위치 고정값 가져옴

MOVING_SPEED_MPS = 0.5  # 이동 모드에서 base_link가 +x로 가는 속도
# 초당 0.5m씩 이동하도록 설정

#Broadcaster가 부모·자식 프레임 사이의 상대 위치와 회전을 발행
def make_transform(node, parent, child, x, y, z, yaw_rad): #중요!!
	#x: 부모기준 자식의 x위치
	#부모 프레임과 자식 프레임 사이의 변환 정보를 담은 `TransformStamped`객체를 생성하는 함수
	#위 발행 정보를 만드는 함수
    #TransformStamped 하나를 채운다. 세 가지가 핵심이다:
    #부모/자식 프레임 이름, 타임스탬프, 변환값(병진+쿼터니언).
    t = TransformStamped()
    t.header.stamp = node.get_clock().now().to_msg() #시간 가져와
    t.header.frame_id = parent #부모기준 자식의 위치와 방향
    t.child_frame_id = child
    t.transform.translation.x = float(x) #병진정보 설정.
    t.transform.translation.y = float(y)
    t.transform.translation.z = float(z)
    # 회전은 쿼터니언으로 넣는다. 2D 회전(yaw)이면 z, w 두 성분으로 끝난다.
    t.transform.rotation.z = math.sin(yaw_rad / 2.0) #회전정보 설정
    t.transform.rotation.w = math.cos(yaw_rad / 2.0)
    return t


class TreeBroadcaster(Node): #ROS2 노드 생성
	#make_transform()으로 위치 정보를 가져와 TransformStamped 객체에 저장
    def __init__(self, mode, x, y, yaw_deg):
		#mode: fixed 또는 moving 모드
		#x,y: 로봇의 초기 x,y위치
		#yaw_deg: 로봇의 초기 회전각
        super().__init__('tree_broadcaster')
        self.mode = mode 
        self.fixed_pose = (x, y, math.radians(yaw_deg)) #고정모드에서 사용할 로봇의 위치와 방향을 저장
        self.started = time.monotonic() #시작 시간 저장. moving 모드에서 경과시간을 계산하는데 사용

		# 중요!!!
        # 정적 변환: 한 번만 발행하면 /tf_static에 남아 늦게 뜬 노드도 받는다.
        # 이 객체는 변하지 않는 프레임 사이의 변환 정보를 발행하는 역할을 해.
		# 예를 들어 로봇에 장착된 LiDAR는 로봇이 움직여도 로봇 몸체에 붙어 있기 때문에 `base_link`와 `lidar_link` 사이의 상대적인 위치는 변하지 않아.
        self.static_br = StaticTransformBroadcaster(self)
        self.static_br.sendTransform([ #생성한 변환 정보를 실제로 발행
            make_transform(self, 'map', 'odom', 0.0, 0.0, 0.0, 0.0),
            # 항등변환이라고 가정했음.
            #'odom', 'base_link'는 모드 확인하고 나서. 달라짐
            make_transform(self, 'base_link', 'lidar_link',
                           LIDAR_OFFSET[0], LIDAR_OFFSET[1], 0.2, 0.0),
                           # rules.py에서 가져온 LIDAR_OFFSET사용.
                           # 따라서 실제 변환값은 (x,y,z,yaw=0.3,0.0,0.2,0.0)
            make_transform(self, 'base_link', 'camera_link',
                           CAMERA_OFFSET[0], CAMERA_OFFSET[1], 0.3, 0.0),
        ])
        # 정적변환은 한번만 발행 엥 아니 이것도 0.1초 발행하는디 아 이거랑 모드랑 다르구나

        # 동적 변환: 로봇이 움직이므로 매 주기 새로 발행한다.
        self.br = TransformBroadcaster(self)
        self.create_timer(0.1, self.on_timer) #중요!!
        #ROS2 Timer를 생성하는 코드. 콜백함수. 현재 로봇 위치 계속 발행
        #아래 콜백함수
        #정적변환이어도 이 라인 거치긴 하는거같은데??정적변환인게아니고 동적변환인데 fixed인거.

    def on_timer(self):
        if self.mode == 'moving':
            x = MOVING_SPEED_MPS * (time.monotonic() - self.started)
            pose = (x, 0.0, 0.0) #x축 방향으로만 움직이고 회전은 하지않는다고 가정함.
            #거리=속도*시간
        else:
            pose = self.fixed_pose
            
        self.br.sendTransform(
            make_transform(self, 'odom', 'base_link', pose[0], pose[1], 0.0, pose[2]))


def main():
	#실행할 때 전달할 인자를 정의
    parser = argparse.ArgumentParser()
    
    parser.add_argument('--mode', choices=['fixed', 'moving'], default='fixed')
    parser.add_argument('--x', type=float, default=1.0)
    parser.add_argument('--y', type=float, default=2.0)
    parser.add_argument('--yaw-deg', type=float, default=90.0)
    
    #인자 파싱 및 노드 생성
    args = parser.parse_args(remove_ros_args()[1:])
    rclpy.init()
    node = TreeBroadcaster(args.mode, args.x, args.y, args.yaw_deg)
    
    print(f'Ready tree mode={args.mode} x={args.x} y={args.y} '
          f'yaw_deg={args.yaw_deg}', flush=True)
    try:
        while rclpy.ok():
            rclpy.spin_once(node, timeout_sec=0.1) #위 타이머 함수 등 콜백함수 호출
    except (KeyboardInterrupt, ExternalShutdownException):
        pass
    finally:
        print('DONE tree_broadcaster', flush=True)
        node.destroy_node()
        rclpy.try_shutdown()
~~~
![[스크린샷 2026-12-22 오후 6.12.22.png]]

---
lookup_transform()실행하면 TF2가 자동으로 compose해서 최종 변환 반환

---
터미널 두개 켜서 한군데는 로봇 위치 입력하고
~~~bash
#TF 변환 정보 발행
ros2 run 패키지명 tree_broadcaster \
    --mode fixed \
    --x 1.0 \
    --y 2.0 \
    --yaw-deg 90
~~~
한군데는 변환할 점 입력
~~~bash
#좌표 변환 결과 조회
ros2 run 패키지명 point_lookup \
    --target map \
    --source lidar_link \
    --px 2.3 \
    --py 0.0
~~~

---
## **실제 계산해 보면**

예시)
- 자식 좌표계 원점: 부모 기준 `(1, 2)`
- 자식 좌표계의 회전: `90도`
- 자식 좌표계에서 점의 위치: `(2, 0)`

기본 설정값을 사용한다고 가정하자.

|항목|값|기준 좌표계|
|---|---|---|
|로봇 위치|(1.0, 2.0)|map 기준|
|로봇 방향|90도|map 기준|
|LiDAR 장착 위치|(0.3, 0.0)|로봇(`base_link`) 기준|
|장애물 위치|(2.3, 0.0)|LiDAR(`lidar_link`) 기준|

| 변환                     | 위치         | 의미              |
| ---------------------- | ---------- | --------------- |
| map → base_link        | (1.0, 2.0) | map 기준 로봇 원점    |
| base_link → lidar_link | (0.3, 0.0) | 로봇 기준 LiDAR 원점  |
| lidar_link → obstacle  | (2.3, 0.0) | LiDAR 기준 장애물 위치 |
먼저 LiDAR의 map 기준 위치를 계산하면:
- base_link(자식좌표계)원점: (1.0, 2.0)
- 변환할 점=LiDAR장착 위치: (0.3, 0.0)
- 회전각=90

$$x=1.0+0.3\cos90^\circ-0.0\sin90^\circ=1.0$$

$$y=2.0+0.3\sin90^\circ+0.0\cos90^\circ=2.3$$

그다음 장애물 좌표를 변환하면:
- map기준으로변환된 lidar_link 원점: (1.0, 2.3)
- 변환할 점=장애물 위치: (2.3, 0.0)
- 회전각=90+0

$$x=1.0+2.3\cos90^\circ-0.0\sin90^\circ=1.0$$

$$y=2.3+2.3\sin90^\circ+0.0\cos90^\circ=4.6$$

최종 결과

$$\boxed{(x,y)=(1.0,\ 4.6)}$$

- ---
전체 흐름
![[스크린샷 2026-12-22 오후 7.48.36.png]]

---
"""
TODO-1: 새 센서 프레임(예: imu_link) 정적 변환을 추가하라.
        부모를 무엇으로 골랐는지, 정적/동적 판정 근거를 주석으로 남겨라.
"""
self.static_br = StaticTransformBroadcaster(self)
        self.static_br.sendTransform([
        make_transform(self, 'map', 'odom', 0.0, 0.0, 0.0, 0.0),
        make_transform(self, 'base_link', 'lidar_link',
                        LIDAR_OFFSET[0], LIDAR_OFFSET[1], 0.2, 0.0),
        make_transform(self, 'base_link', 'camera_link',
                        CAMERA_OFFSET[0], CAMERA_OFFSET[1], 0.3, 0.0),

        # 추가
        make_transform(self, 'base_link', 'imu_link',
                        IMU_OFFSET[0], IMU_OFFSET[1], 0.4, 0.0),
                             
        # IMU는 로봇 몸체에 고정되어 있으므로 base_link를 부모로 삼고, 정적 변환으로 처리한다.
        # IMU_OFFSET = (0.4, 0.0) 임의로 지정. 

        ])
"""
TODO-2: 주어진 pose에서 점 변환 결과를 먼저 예측해 기록하고,
        point_lookup 실행값과 대조하라. (예측은 AI에게 묻기 전에 적는다)
"""

로봇(Base_link) pose(x=1, y=2, yaw=90°)
IMU pose(x=0.4, y=0.0, yaw=0°)
Obstacle point in IMU_link frame: (2.3, 0.0)

1.
map - Base_link (map 기준 Base_link 좌표): (1.0, 2.0)
Base_link - IMU_link (변환할 점: IMU_link 원점): (0.4, 0.0)
회전각 90°
x = 1.0 + cos(90°) * 0.4 - sin(90°) * 0.0 = 1.0 + 0 - 0.4 = 1.0
y = 2.0 + sin(90°) * 0.4 + cos(90°) * 0.0 = 2.0 + 0.4 + 0 = 2.4
map 기준 IMU_link 원점은 (1.0, 2.4)이다.

2. 
map - IMU_link (map 기준 IMU_link 좌표): (1.0, 2.4)
IMU_link - Obstacle point (변환할 점: Obstacle point): (2.3, 0.0)
회전각 90°+0° (IMU_link 기준)
x = 1.0 + cos(90°) * 2.3 - sin(90°) * 0.0 = 1.0 + 0 - 0.0 = 1.0
y = 2.4 + sin(90°) * 2.3 + cos(90°) * 0.0 = 2.4 + 2.3 + 0.0 = 4.7
map 기준 Obstacle point 좌표는 (1.0, 4.7)이다.

예측: (1.0, 4.7)

3. 0°가 아니고 180°로 바뀌면 예측이 달라진다.
90°+180° = 270°
x = 1.0 + cos(270°) * 2.3 - sin(270°) * 0.0 = 1.0 + 0 - 0 = 1.0
y = 2.4 + sin(270°) * 2.3 + cos(270°) * 0.0 = 2.4 - 2.3 + 0 = 0.1
예측: (1.0, 0.1)

"""
tf2_echo는 프레임 원점의 변환만 출력
ros2 run tf2_ros tf2_echo map imu_link
At time 1797988036.780413374
- Translation: [1.000, 2.400, 0.400]
- Rotation: in Quaternion (xyzw) [0.000, 0.000, 0.707, 0.707]
- Rotation: in RPY (radian) [0.000, -0.000, 1.571]
- Rotation: in RPY (degree) [0.000, -0.000, 90.000]
- Matrix:
  0.000 -1.000  0.000  1.000
  1.000  0.000  0.000  2.400
  0.000  0.000  1.000  0.400
  0.000  0.000  0.000  1.000


  실제 점 출력해보기
  w307@w307-Legion-Pro-5-16IAX10:~/ch14_ws$ cd ~/ch14_ws
source tools/env.sh

ros2 run ch14_basic point_lookup \
  --target map \
  --source imu_link \
  --px 2.3 \
  --py 0.0
RESULT target=map source=imu_link x=1.00 y=4.70

"""

"""
bash tools/check.sh        # ROS 없이 규칙 테스트
bash tools/build.sh        # colcon 빌드
source tools/env.sh
ros2 run ch14_basic tree_broadcaster --mode fixed --x 1 --y 2 --yaw-deg 90
# 다른 터미널에서
source tools/env.sh
ros2 run ch14_basic point_lookup --target map --source lidar_link --px 2.3 --py 0
ros2 run tf2_ros tf2_echo map lidar_link

pose(x=1, y=2, yaw=90°)에서 lidar 기준 전방 2.3m 점의 map 기준
  좌표 예측 (x, y)와 계산 과정. 회전을 먼저 적용하는지, 병진을
  먼저 더하는지 순서를 밝히세요.
- yaw가 0°와 180°로 바뀌면 예측이 어떻게 달라지는가.
- 새 센서 프레임(예: imu_link)을 추가한다면 부모는 무엇인가,
  정적인가 동적인가, 그 근거는 무엇인가.
- 로봇이 움직이는 동안 찍은 영상의 장애물은 어느 시점 변환으로
  옮겨야 하는가. 현재 시점 변환을 쓰면 오차의 방향은 어느 쪽인가.
"""

"""
TODO-3: lookup 실패 상황을 하나 만들고, 진단 순서를 적어라.
        프레임 이름, 방송 노드, 시점 중 무엇을 먼저 확인했는가?
"""
실패 상황 : 하나의 자식 프레임(lidar_link)에 부모 프레임을 두 개 연결하는 상황
lidar_link의 부모가 base_link와 map 두 개.

실습 변경
StaticTransformBroadcaster에
make_transform(self, 'map', 'lidar_link',
                LIDAR_OFFSET[0], LIDAR_OFFSET[1], 0.3, 0.0),
추가

가능한 결과
1. map → lidar_link가 사용됨 -> 조회 성공, 장애물 좌표 약 (7.3, 0.0)
2. base_link → lidar_link가 사용됨 -> map까지 연결된 경로를 통해 조회 성공, 장애물 좌표 약 (1.0, 4.6)
3. 변환이 저장되지 않았거나 경로가 끊김 -> 조회 실패, LOOKUP_FAILED 출력

진단 순서
1. TF 트리 확인: lidar_link의 부모가 무엇으로 표시되는지 확인
ros2 run tf2_tools view_frames
cd ~/ch14_ws
xdg-open frames_2026-12-23_11.01.47.pdf

w307@w307-Legion-Pro-5-16IAX10:~/ch14_ws$ ros2 run tf2_ros tf2_echo map lidar_link
[INFO] [1797991382.666867088] [tf2_echo]: Waiting for transform map ->  lidar_link: Invalid frame ID "map" passed to canTransform argument target_frame - frame does not exist
At time 1797991383.622762494
- Translation: [1.000, 2.300, 0.200]
- Rotation: in Quaternion (xyzw) [0.000, 0.000, 0.707, 0.707]
- Rotation: in RPY (radian) [0.000, -0.000, 1.571]
- Rotation: in RPY (degree) [0.000, -0.000, 90.000]
- Matrix:
  0.000 -1.000  0.000  1.000
  1.000  0.000  0.000  2.300
  0.000  0.000  1.000  0.200
  0.000  0.000  0.000  1.000

w307@w307-Legion-Pro-5-16IAX10:~/ch14_ws$ source tools/env.sh

ros2 run ch14_basic point_lookup \
  --target map \
  --source lidar_link \
  --px 2.3 \
  --py 0.0
RESULT target=map source=lidar_link x=1.00 y=4.60

2. Broadcaster 노드 확인: lidar_link를 child로 지정한 변환이 몇 개 있는지 확인
ros2 topic echo /tf
ros2 topic echo /tf_static

트리 그림도 노드확인도 다 기존이랑 동일하게 나옴. 결과도 동일

참고
동일한 Broadcaster가 같은 자식 프레임에 두 변환을 발행하면 
Buffer가 한 변환을 다른 변환으로 덮어쓰는 형태로 처리할 수도 있음 
따라서 조회가 반드시 실패하는 것은 아님


def main():
    print('TODO: student_exercise.py의 TODO-1~3을 구현하라.')


if __name__ == '__main__':
    main()

