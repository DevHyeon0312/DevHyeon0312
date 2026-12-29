# 양영현 · Senior Mobile Developer

Android 네이티브와 Flutter로 7년 이상 모바일 서비스를 개발하고 운영했습니다.
콜드 스타트 시 푸시 처리, 외부 결제 후 복귀, BLE 기기 재연결처럼 앱과 운영체제의 동작을 함께 살펴야 하는 문제를 주로 다뤄 왔습니다.

## 주요 프로젝트

**[위닛](https://wenit.ai) · 개발팀장**

- 앱 개발자 2명과 웹 개발자 1명으로 구성된 팀을 이끌며 약 2개월 만에 AI 이미지·영상 생성 서비스를 개편해 출시했습니다.
- 모델마다 다른 입력 조건과 오류 처리를 공통 인터페이스로 분리하고, Flutter 앱의 상태 관리 기준을 Riverpod으로 통일했습니다.
- 전담 서버 개발자가 없는 환경에서 생성 작업 큐와 결제 원장을 구축했습니다. 같은 거래를 재시도해도 크레딧이 중복 지급되지 않도록 거래 ID로 지급 이력을 확인했습니다.

**째깍악어 · Android 및 Flutter 개발**

- 2인 팀으로 선생님 앱의 Android·iOS 코드를 3.5개월 만에 Flutter로 통합했습니다. 전환 후 iOS 크래시 프리율은 70% 미만에서 99% 이상으로 개선됐습니다.
- 부모님 앱에서는 외부 결제 후 WebView가 흰 화면에서 멈추는 현상을 재현하고 [Android 14·One UI 6.0 임시 대응 방법](https://github.com/portone-io/portone_flutter/issues/129)을 공유했습니다.

## 주로 사용하는 기술

- **Mobile** · Flutter, Dart, Kotlin, Java, Riverpod, MethodChannel
- **Backend** · Python, FastAPI, PostgreSQL, GCP
- **Delivery** · GitHub Actions, fastlane, Firebase Crashlytics

[기술 블로그](https://devhyeon0312.tistory.com/) · [Flutter MVVM 예제](https://github.com/DevHyeon0312/my_accrypt)
