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


---
### cpp 코드

#### sensor_pub.cpp
~~~cpp
// Python 원본 대응: ch13_ws/src/ch13_basic/ch13_basic/sensor_pub.py  
// 합성 스캔 요약을 Best-Effort로 주기 발행한다.  
//  
// 센서 스트림은 최신값이 중요하므로 유실된 옛 값을 재전송하지 않는다.  
#include <chrono>  
#include <iostream>  
#include <memory>  
#include <string>  
  
#include "ch13_basic/common.hpp"  
#include "ch13_basic/rules.hpp"  
#include "rclcpp/rclcpp.hpp"  
#include "std_msgs/msg/string.hpp"  
  
// [문법] 이름 없는 namespace는 "이 파일 안에서만 쓰는" 표시다.  
// Python 모듈의 _접두사 관례와 비슷한 역할이다.  
namespace {  
  
// rules.hpp의 문자열 설정을 rclcpp QoS로 바꾼다. Python sensor_qos() 대응.  
// Python QoSProfile(reliability=..., durability=..., history=KEEP_LAST,  
// depth=...) 키워드 인자 대신, C++은 KeepLast(depth)로 만들고 정책  
// 메서드를 이어 붙인다. Reliability가 Best-Effort인 것이 이 실습의 핵심:  
// Reliable 구독자는 이 발행자와 연결 자체가 맺어지지 않는다.  
rclcpp::QoS sensor_qos()  
{  
rclcpp::QoS qos(rclcpp::KeepLast(ch13_basic::kSensorDepth));  
qos.reliability(ch13_basic::reliability_policy(ch13_basic::kSensorReliability));  
qos.durability(ch13_basic::durability_policy(ch13_basic::kSensorDurability));  
return qos;  
}  
  
// [문법] class 상속: Python class SensorPublisher(Node): 에 해당한다.  
// public 상속이라고 명시해야 부모의 public 멤버를 그대로 쓸 수 있다.  
class SensorPublisher : public rclcpp::Node  //상속받을거면 : 부모~
{  // public 접근한정자
public:  
// 생성자. Node("sensor_pub", "/ch13")는 Python  
// super().__init__('sensor_pub', namespace='/ch13')에 해당한다.  
// 상대 토픽 이름 'scan_summary'가 네임스페이스와 합쳐져  
// /ch13/scan_summary가 된다.  
// 멤버 이름 뒤 밑줄(seq_)은 Python self.seq와 구분하는 관례 표기다.  
SensorPublisher()  
: Node("sensor_pub", "/ch13"), seq_(0)  
{  
// [문법] create_publisher<메시지타입>의 <...>는 템플릿 인자다.  
// Python create_publisher(String, ...)처럼 타입을 인자로 넘기는 대신  
// 컴파일 시점에 타입을 박아 넣는다.  
publisher_ = create_publisher<std_msgs::msg::String>(  //템플릿
"scan_summary", sensor_qos());  
// [문법] 람다 [this]() { ... }는 Python 콜백(self.on_timer)처럼  
// 나중에 호출될 익명 함수다. [this]는 캡처 목록으로, 람다 안에서  
// 멤버에 접근할 수 있게 this 포인터를 붙잡아 둔다.  
// std::chrono::duration<double>(0.5)는 "0.5초"라는 시간 길이다.  
// Python create_timer(PUBLISH_PERIOD_S, ...)의 초 단위 float 대응.  
timer_ = create_wall_timer(  
std::chrono::duration<double>(ch13_basic::kPublishPeriodS), //period
[this]() { on_timer(); });  
}  
  
private:  
void on_timer()  
{  
++seq_;  
std_msgs::msg::String msg;  
msg.data = ch13_basic::scan_summary(seq_);  
// [문법] 포인터 접근은 . 대신 -> 를 쓴다. publisher_는 스마트  
// 포인터(SharedPtr)라서 ->publish(...)로 메서드를 부른다.  
publisher_->publish(msg);  
// 발행 횟수를 따로 찍어야 구독자 수신 횟수와 비교할 수 있다.  
std::cout << "TX " << msg.data << std::endl;  
}  
  
// [문법] 멤버 변수 선언부. Python은 __init__에서 self.x로 만들지만,  
// C++은 클래스 안에 타입과 함께 미리 선언해야 한다.  
// SharedPtr은 공유 소유 스마트 포인터다. Python 가비지 컬렉터와 달리  
// C++은 소유자를 타입으로 명시한다.  
int seq_;  
rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;  
rclcpp::TimerBase::SharedPtr timer_;  
};  
  
} // namespace  
  
// [문법] main 함수가 프로그램 진입점이다. Python의 if __name__ == '__main__'  
// 블록에 해당하며, 반환값 int가 종료 코드다.  
int main(int argc, char ** argv)  
{  
rclcpp::init(argc, argv); // Python rclpy.init()  
// [문법] std::make_shared는 공유 소유 객체를 만든다. rclcpp 노드는  
// 실행기(executor)와 함께 소유권을 나눠야 해서 shared_ptr가 표준이다.  
auto node = std::make_shared<SensorPublisher>(); //템플릿. <>안에 타입들어감.
// make_shared 메서드가 포인터 생성
//sharedptr 객체?? 힙 영역에 있는....
std::cout << "Ready /ch13/scan_summary reliability="  
<< ch13_basic::kSensorReliability  
<< " durability=" << ch13_basic::kSensorDurability  
<< " depth=" << ch13_basic::kSensorDepth << std::endl;  
// Python rclpy.spin(node) 대응. Ctrl+C를 누르면 spin이 반환된다.  
rclcpp::spin(node);  
rclcpp::shutdown(); // Python rclpy.try_shutdown() 대응  
return 0;  
}
~~~
- :: 소속연산자
- std 라이브러리