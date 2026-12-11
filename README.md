# FND · 조이스틱 제어 펌웨어

앱에서 받은 숫자를 **FND(7세그먼트)에 표시**하고, **조이스틱 X·Y 값과 버튼 상태를 앱으로 보내는** 아두이노 펌웨어입니다.
휴대폰과 USB OTG로 연결해 [bluetooth-Fnd-joystick-Android](https://github.com/ewan1998/bluetooth-Fnd-joystick-Android) 앱과 Firmata로 통신합니다.

## 주요 기능

- **FND 숫자 표시**: 앱이 보낸 SysEx 명령(0~9)에 맞춰 7세그먼트 표시
- **조이스틱**
  - X·Y 값을 LCD에 표시하고 앱으로 전송
  - 버튼을 누르면 앱으로 "ON" / "OFF" 전송
- **LCD 메시지**: 앱이 보낸 문자열(연결 상태 등)을 LCD에 표시

## 하드웨어 연결

| 부품 | 핀 |
|---|---|
| FND a, b, c, d, e, f, g | D9, D8, D5, D6, D7, D10, D11 |
| FND dp | D4 |
| FND 공통핀 | D2 |
| 조이스틱 X / Y / 버튼 | A1 / A2 / A3 |
| I2C LCD 16x2 | SDA/SCL (주소 0x27) |

통신: USB 시리얼 115200bps (Firmata)

## Firmata 사용자 명령 (SysEx)

| 명령 | 코드 |
|---|---|
| 숫자 1 ~ 9 | `0x10`, `0x20`, … `0x90` |
| 숫자 0 | `0x99` |

## 코드 구조

```
src/
├── joysticotg.cpp      # 현재 사용 중인 메인 코드 (FND + 조이스틱 + LCD)
├── otg.cpp ~ otg6.cpp  # 단계별 연습 코드 (#if 0 으로 비활성화)
├── otgfndjoystic.cpp   # 이전 버전 (비활성화)
└── *Message.txt        # 테스트용 Firmata 명령 모음
```

## 사용 라이브러리

Firmata, LiquidCrystal_I2C
