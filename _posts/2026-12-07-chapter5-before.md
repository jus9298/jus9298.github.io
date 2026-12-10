---
title: 5강
date: 2026-12-07
categories: [강의, 5강]
tags: [모터제어]
---

### 장치 객체
- 패키지: 관련 모듈을 묶은 코드
- 객체:

### 속성과 메서드
- 속성
~~~python 
pi.gpio.setup(18, "out")
pi.gpio.setup(23, "out")
pi.gpio.setup(24, "out")
~~~
~~~python
pi.gpio.write(23, 1)
pi.gpio.write(24, 0)
print(pi.gpio.read(23))
~~~
1 
*(환경변수 0,1로 바꾸면 역방향으로 돈다. 값:0)*
~~~python
pwm = pi.pwm(18, freq=1000)
pwm.duty = 20
print(motor.rpm)
~~~
0.0 *(환경변수 변경시: 8.304)*
~~~python
pi.wait(2.0)
print(f"RPM: {motor.rpm:.2f}")
print(f"Ticks: {motor.encoder.ticks}")
~~~
RPM: 8.30
Ticks: 2182
*(환경변수 변경시: RPM: -8.30 Ticks: 1218)*

### 라즈베리파이와 GPIO
- 핀
- GPIO

### PWM 주기와 주파수
- PWM: 
- 주파수: 1초동안 몇번 반복
- 주기: 1번에 몇초 ?
- Duty cycle

### Motor driver
- DC 모터
- motor driver
- 방향 핀

### Encoder
- encoder:
- 몇 ticks을 돌아라

### RPM
- 누적 ticks

# 컴퓨터와 소프트웨어

# 전기와 전자회로

# pwm과 신호제어

# 모터와 물리적인 움직임

# Encoder와 피드백 제어