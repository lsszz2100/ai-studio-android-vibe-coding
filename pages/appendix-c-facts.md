이 책을 쓴 시점(2026년 12월 2일)의 기준값을 2026년 12월 25일 확인으로 고쳤습니다. 구글은 이 숫자를 자주 바꾸므로, 실제 작업 전에 링크에서 확인하는 편이 좋습니다.

## 2026년 12월 25일 확인해 바뀐 것

- 12월 10일 Gemini Omni 1.1 Flash가 종료되어 기존 요청이 Gemini Omni 1.2 Flash로 자동 연결됩니다.
- 12월 15일 Gemini 4 Argon이 종료되었습니다. 기존 요청은 Gemini 4 Carbon으로 자동 연결되고 Carbon 요금으로 과금됩니다. 새 프로젝트는 호출할 수 없고 AI 스튜디오 선택 목록에서도 빠졌습니다.
- 12월 15일 Lyria 4가 정식 출시되었습니다. 유료 등급만, 요청당 0.10달러입니다.
- 12월 16일 Gemini Live 1이 정식 출시되었습니다. 무료·유료 등급 모두에서 쓸 수 있습니다.
- 12월 18일 Gemini Helium이 정식 출시되었습니다. Gemini 4 Hydrogen을 잇는 기본 모델로, 이름에서 버전 숫자를 뺐습니다. 무료·유료 등급 모두에서 쓸 수 있고, 사고 수준이 minimal·low·medium·high(기본)·xhigh 다섯 단계입니다.
- 12월 8일 Nano Banana 3가 정식 출시되었습니다. 유료 등급만, 8K 출력과 알파 투명도·레이어 분해를 지원합니다. Nano Banana 2.1은 계속 제공됩니다.

## AI 스튜디오와 Gemini

| 항목 | 값 | 출처 |
| --- | --- | --- |
| 안드로이드 앱 생성 | Kotlin + Jetpack Compose | [빌드 모드 안내](https://aistudio.google.com/docs/aistudio-build-mode) |
| 웹 앱 생성 | React + Node.js 서버 | 위와 같음 |
| 안드로이드 미리보기 | 브라우저 안의 안드로이드 에뮬레이터, HD 모드 | 위와 같음 |
| 설치 경로 | 개인 라이브러리(무료, 지역 제한), 내부 테스트(최대 100명) | [안드로이드 앱 만들기](https://aistudio.google.com/learn/build-android-apps) |
| Firebase 자동 설정 | Google 로그인, Firestore, AI Logic, App Check | 위와 같음 |
| 무료 등급 | 하루 단위 초기화, 모델별로 한도 분리 | [요청 한도](https://aistudio.google.com/docs/rate-limits) |
| 모델 기본값 | Gemini Helium | [최신 모델](https://aistudio.google.com/docs/latest-model) |

## Gemini 모델과 가격

| 모델 | 모델 ID | 입력(100만 토큰) | 출력(100만 토큰) | 무료 등급 |
| --- | --- | --- | --- | --- |
| Gemini 4 Carbon | gemini-4-carbon | 4.00달러 | 20.00달러 | 없음 |
| Gemini 4 Neon | gemini-4-neon | 3.00달러 | 15.00달러 | 없음 |
| Gemini Helium | gemini-helium | 1.50달러 | 7.50달러 | 있음 |
| Gemini 3.8 Flash | gemini-3.8-flash | 이전 세대 | 이전 세대 | 있음 |
| Gemini 3.5 Flash-Lite | gemini-3.5-flash-lite | 0.30달러 | 2.50달러 | 있음 |

2026년 12월 1일부터 Gemini 2.5 Pro와 2.5 Flash는 은퇴했고, 기존 요청은 각각 3.8 Flash와 3.5 Flash-Lite로 자동 연결됩니다. 12월 15일에는 Gemini 4 Argon이 종료되어 Gemini 4 Carbon으로 자동 연결되고, 12월 18일에는 Gemini Helium이 Gemini 4 Hydrogen을 이었습니다. 오래된 코드나 자료의 모델 이름을 그대로 쓰면 이 자동 연결을 만나게 됩니다.

### 사고 수준(thinking level)

| 모델 | 사고 수준 |
| --- | --- |
| Gemini 4 Carbon | low, medium(기본), high |
| Gemini 4 Neon | low, medium, high(기본), xhigh |
| Gemini Helium | minimal, low, medium, high(기본), xhigh |
| Gemini 3.5 Flash-Lite | minimal(기본), low, medium, high |

Gemini Helium은 텍스트·이미지·오디오·동영상·PDF를 모두 받고, 100만 토큰 통합 컨텍스트를 씁니다. 요청당 기본 출력은 64K이고, 사고 토큰도 출력에 포함됩니다. Carbon과 Neon은 무료 등급이 없고, AI 스튜디오에서는 AI Pro·Ultra 유료 플랜이나 AI Ultra에서만 고를 수 있습니다.

## Firebase 무료 한도

| 항목 | 무료 한도 |
| --- | --- |
| Firestore 저장 | 1GiB |
| Firestore 읽기 | 하루 5만 건 |
| Firestore 쓰기 | 하루 2만 건 |
| Firestore 삭제 | 하루 2만 건 |
| 네트워크 전송 | 월 10GiB |
| AI Logic | 서비스 자체는 무료, Gemini 사용량은 별도 |

무료 한도는 프로젝트 단위이고, 무료 데이터베이스는 프로젝트당 하나입니다.

## 플레이 콘솔

| 항목 | 값 |
| --- | --- |
| 등록비 | 25달러, 1회 |
| 개인 계정 비공개 테스트 | 12명, 14일 연속 옵트인 |
| 프로덕션 신청 심사 | 보통 7일 이내 |
| 내부 테스트 인원 | 최대 100명 |
| 새 앱 대상 API | 안드로이드 16(API 36), 2026년 8월 31일부터 |
| 기존 앱 유지 조건 | 안드로이드 15(API 35) 이상 |
| 앱 번들 기본 모듈 | 500MB |
| 전체 모듈·설치형 에셋팩 합계 | 4GB |
| 대용량 안내 기준 | 200MB 초과 시 모바일 데이터 사용자에게 안내 |

## 계정 유형

| 구분 | 개인 | 조직 | 제한 배포 |
| --- | --- | --- | --- |
| 등록비 | 25달러 | 25달러 | 무료 |
| D-U-N-S | 불필요 | 필요 | 불필요 |
| 비공개 테스트 | 필요 | 불필요 | 해당 없음 |
| 배포 범위 | 전체 | 전체 | 소수 기기 |

## 안드로이드 개발자 인증

| 항목 | 값 |
| --- | --- |
| 시행 지역(2026년 9월 30일) | 브라질, 인도네시아, 싱가포르, 태국 |
| 대상 | 인증된 안드로이드 기기에서 참여 스토어를 통한 설치 |
| ADB 설치 | 영향 없음 |
| 전 세계 확대 | 2027년 예정 |
| 플레이 배포 시 | 자동 등록 |

## 함께 보면 좋은 문서

- AI 스튜디오 빌드 모드: [aistudio.google.com/docs/aistudio-build-mode](https://aistudio.google.com/docs/aistudio-build-mode)
- 안드로이드 앱 만들기 안내: [aistudio.google.com/learn/build-android-apps](https://aistudio.google.com/learn/build-android-apps)
- Gemini 모델 목록: [ai.google.dev/gemini-api/docs/models](https://ai.google.dev/gemini-api/docs/models)
- 요금: [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- Firebase 요금제: [firebase.google.com/pricing](https://firebase.google.com/pricing)
- 개인 계정 테스트 요건: [지원 문서](https://support.google.com/googleplay/android-developer/answer/14151465)
- 대상 API 요건: [지원 문서](https://support.google.com/googleplay/android-developer/answer/11926878)
- 개발자 계정 정보: [지원 문서](https://support.google.com/googleplay/android-developer/answer/13628312)
- 안드로이드 개발자 인증: [안내](https://developer.android.com/developer-verification/guides)

## 확인 날짜

2026년 12월 2일 기준으로 처음 확인하고 2026년 12월 25일에 다시 확인했습니다. 숫자와 화면은 이후 바뀔 수 있습니다.
