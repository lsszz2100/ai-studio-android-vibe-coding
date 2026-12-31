# 말로 만드는 안드로이드 앱: 구글 AI 스튜디오 바이브코딩

**한국어** · [English](README.en.md)

안드로이드 앱을 만들고 싶지만 코드를 배울 시간이 없는 사람을 위한 실습서입니다. 브라우저에서 구글 AI 스튜디오를 열고, 만들고 싶은 앱을 문장으로 적고, 나온 화면을 보고, 어긋난 곳만 다시 문장으로 고칩니다. 이 책을 덮을 때쯤이면 앱 세 개를 직접 만들어 폰에 설치하고, 구글 플레이 심사에 올리는 절차까지 한 번 통과하게 됩니다.

2026년 12월 기준으로 확인한 화면과 요건을 담았습니다. 모델 구도는 2026년 12월 25일 기준(Gemini Helium 등장, Gemini 4 Argon 종료)으로 부록 C에 반영했습니다.

## 이 책에서 얻는 것 세 줄

- 구글 AI 스튜디오에서 문장으로 앱 화면을 만들고, 어긋난 곳만 다시 문장으로 고칩니다.
- 루틴 타이머, 하루 가계부, AI 퀴즈 세 앱을 완성해 내 폰에 설치합니다.
- AAB 서명부터 비공개 테스트 12명·14일, 프로덕션 신청까지 심사 절차를 한 번 통과합니다.

대상 독자: 코드를 배울 시간 없이 첫 안드로이드 앱을 스토어에 올리고 싶은 사람.

전자책(PDF·EPUB) 구매: [위키독스](https://wikidocs.net/buy/ebook/22421) 6,000원 · [예스24](https://www.yes24.com/product/goods/203297514) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286)

영어 오디오북(같은 내용을 듣도록 다시 쓴 16장·1시간 53분 + 요약 PDF 35쪽): [검로드](https://ranker41.gumroad.com/l/build-android-apps-by-talking) · [itch.io](https://aiinnovationstudio.itch.io/build-android-apps-by-talking) — 4.99달러. 낭독은 제 목소리를 복제한 AI 음성입니다.

## 목차 미리보기

- 03 — 구글 AI 스튜디오 사용법 — 무료로 시작하기
- 05 — 첫 화면 만들기와 에뮬레이터 실행
- 09 — 앱 만들기 실습 1 — 루틴 타이머
- 14 — AAB 빌드 — 안드로이드 스튜디오 설치와 서명
- 19 — 앱 업로드와 심사 통과하기

함께 읽는 책

AI_Innovation_Studio가 함께 낸 책입니다. 모두 위키독스에서 본문을 무료로 읽을 수 있고, 전자책으로도 판매합니다.

- [Claude 기초부터 고급까지 100](https://wikidocs.net/book/19729) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153839) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851)
- [GPT & Codex 기초부터 고급까지 100](https://wikidocs.net/book/20375) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153843) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921)
- [처음 시작하는 Gemini Omni](https://wikidocs.net/book/19471) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153770) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913)
- [Claude Architect 자격증 준비 가이드](https://wikidocs.net/book/19518) — 8,000원 · [예스24](https://www.yes24.com/product/goods/203153777) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921)
- [n8n AI 자동화 가이드](https://wikidocs.net/book/19485) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153782) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025)
- [피클 초급자 자동화 프로젝트: 블로그 편](https://wikidocs.net/book/22343) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153790) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033)
- [피클 초급자 자동화 프로젝트: 쇼츠 편](https://wikidocs.net/book/22358) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153793) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050)
- [피클 100배 활용하기: AI 비서 활용법 120](https://aiinnovationstudio.upaper.kr/content/1234993) — 5,000원 · [예스24](https://www.yes24.com/product/goods/207289548) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013993781) · [알라딘](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=411206053) (유페이퍼 출간)

---

이 책에서 답을 얻는 질문

- 구글 AI 스튜디오는 어떻게 시작하나요 (구글 계정만 있으면 무료)
- 코드를 몰라도 안드로이드 앱을 만들 수 있나요
- 만든 앱을 내 폰에 설치하려면 어떻게 하나요
- 구글 플레이에 앱을 올리는 절차와 비용은 얼마인가요 (개발자 계정 25달러 한 번)
- 비공개 테스트 12명 14일 요건은 무엇을 준비해야 하나요

어떤 독자를 위한 책인가

- 앱 아이디어는 있는데 개발자를 구하지 못한 사람
- 코딩 학원이나 강의 없이 첫 앱을 스토어에 올려 보고 싶은 사람
- AI에게 일을 맡기는 요령을 실제 제작 과정으로 익히려는 사람
- 강의나 수업 자료로 쓸 실습 예제와 프롬프트 모음이 필요한 사람

이 책을 읽고 나면 남는 것

- 루틴 타이머 앱 — 25분 집중과 5분 휴식을 반복하는 타이머. 화면, 상태, 로컬 저장, 알림 권한
- 하루 가계부 앱 — 구글 로그인, Firestore 동기화, 오프라인 처리, 계정 삭제
- AI 퀴즈 앱 — Firebase AI Logic으로 Gemini 호출, 응답 형식 고정, 비용 상한
- 설치본 — 내부 테스트 트랙 또는 USB 설치로 폰에서 실행
- 배포 패키지 — 서명된 AAB, 스토어 등록정보, 개인정보처리방침
- 심사 제출 — 앱 콘텐츠 선언, 비공개 테스트 12명 14일, 프로덕션 신청

구성

- 1부 — 01~08 — 구글 AI 생태계, 모델 선택, AI 스튜디오 사용법, 프롬프트 설계, 화면 고치기, 빌드 오류, 코드 구조 읽기
- 2부 — 09~12 — 앱 세 개를 처음부터 끝까지 만드는 실습
- 3부 — 13~15 — 폰에 설치하기, 안드로이드 스튜디오와 AAB, 테스트 트랙
- 4부 — 16~21 — 개발자 계정, 앱 콘텐츠 선언, 스토어 등록정보, 업로드와 심사, 비공개 테스트, 출시 후 운영
- 부록 — A~D — 프롬프트 60선, 문제 해결 표, 2026년 12월 기준값, 용어

원고와 예제 저장소

이 책의 원고와 화면 그림, 프롬프트 모음은 GitHub에 공개해 두었습니다. 프롬프트를 복사하거나 그림을 원본 크기로 볼 때 쓰시면 됩니다.

- https://github.com/lsszz2100/ai-studio-android-vibe-coding

사실 확인

모델 이름과 가격, 플레이 요건, 테스트 조건은 2026년 12월 2일에 공개 문서로 확인했습니다. 이 분야의 숫자는 자주 바뀌므로 실제 작업 전에 부록 C의 링크에서 다시 확인하시기 바랍니다.

문의

- 이메일: leemanrank@gmail.com
- 오픈채팅: https://open.kakao.com/o/s4OEqBai

AI_Innovation_Studio
