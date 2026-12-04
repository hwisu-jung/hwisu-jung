# 정휘수 | Android · AI 앱 개발

Kotlin으로 Android 앱을 개발했습니다. 공공 API의 데이터를 앱 화면에 연결하고, 생성형 AI가 제시한 숫자를 사용자 기록과 대조하는 기능을 구현했습니다. 코딩테스트는 Java로 알고리즘을, MySQL로 SQL을 준비하고 있습니다.

## 대표 프로젝트

### [당연 · 제2형 당뇨병 자기관리 앱](projects/dangyeon/README.md)

혈당·복약·생활 기록을 한곳에서 관리하고, AI 리포트의 판단 근거를 함께 확인하는 Android 앱입니다.

- **제가 맡은 일:** 팀장으로 프로젝트를 진행했습니다. AI 리포트에서 기록이나 참고 기준으로 확인할 수 없는 숫자가 사용자에게 표시되지 않도록 검증 로직을 보완했습니다.
- **성과:** 한국컴퓨터정보학회 하계학술대회 우수논문상 · 2026 AI·SW 인재페스티벌 삼육대학교 대표 현장 시연
- **확인:** [프로젝트 상세](projects/dangyeon/README.md) · [학술논문](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12931707)

### [맞춤형 복지정책 추천 앱](projects/welfare-policy/README.md)

전국 17개 시·도의 복지서비스를 모아 사용자가 자신의 조건에 맞는 정책 후보를 찾도록 돕는 Android 앱입니다.

- **제가 맡은 일:** 복지로 API 응답을 파싱하고 Firestore 정책 데이터 모델을 개편했습니다. 홈과 지역별 목록에 데이터를 연결하고, 조회 실패와 검색 결과가 없는 경우를 구분했습니다.
- **성과:** 2025학년도 삼육대학교 SW프로젝트 경진대회 최우수상
- **확인:** [프로젝트 상세 및 기여 커밋](projects/welfare-policy/README.md) · [팀 원본 코드](https://github.com/cjm0423/2025SW/tree/dev)

## 논문 · 오픈소스

- **[건강기록 기반 다중 에이전트 AI 리포트와 자기관리 앱 ‘당연’](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12931707)** · 공동저자. 한국컴퓨터정보학회 2026년 하계학술대회 학술발표논문집 제34권 2호, 461–464쪽.
- **[PyTorch 한국어 튜토리얼 #1033](https://github.com/PyTorchKR/tutorials-kr/pull/1033)** · Intel Neural Compressor 양자화 레시피를 한국어로 번역했습니다. 2025년 10월 병합.

## 기술

| 분야 | 사용 기술 |
| --- | --- |
| Android | Kotlin, Jetpack Compose, Room, WorkManager |
| API·데이터 | Retrofit, OkHttp, Firebase, SQLite |
| AI | Gemini API, RAG, 다중 에이전트, 구조화 출력 검증 |
| 코딩테스트 | Java, MySQL |

## 수상 · 자격 · 활동

- **2026.07** 한국컴퓨터정보학회 제74차 하계학술대회 우수논문상
- **2026.03** 삼육대학교 동계 SW융합아이디어톤 1위
- **2025.10** 삼육대학교 SW프로젝트 경진대회 최우수상
- **자격:** 정보처리기사 · SQLD
- **활동:** GDG on Campus 삼육대학교(2025–2026) · 2025 오픈소스 컨트리뷰션 아카데미
