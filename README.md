# 정휘수 | Android · 백엔드 응용 소프트웨어 개발

제2형 당뇨병 자기관리 앱은 교내 동계 SW융합아이디어톤 1위 기획을 바탕으로 SW산학협력 과제로 개발했습니다. 이 앱에서는 대한당뇨병학회 2025 진료지침을 근거로 참고 기준을 조회하는 RAG를 도입하고, AI 리포트에 기록에 없는 숫자가 표시되지 않도록 검증하는 부분을 맡았습니다. 복지정책 앱에서는 공공데이터를 화면에 연결했습니다. Java·Spring Boot로 팀 프로젝트 관리 서비스의 일정·회의록·산출물 API와 실시간 채팅을 구현했습니다.

## 대표 프로젝트

### [제2형 당뇨병 자기관리 앱](https://github.com/hwisu-jung/dangyeon-portfolio)

혈당·복약·생활 기록을 모아 보고, AI 리포트의 판단 근거를 확인할 수 있는 Android 앱입니다.

- **내 역할:** 팀장. 학술대회에서 "AI가 만든 결과를 어떻게 신뢰할 수 있나"라는 질문을 받고, 진료지침 참고 기준 조회(RAG)와 리포트 수치·출처 검증 로직, 근거 상세 화면, 저장 기능을 구현했습니다.
- **성과:** 학술대회 우수논문상 · 교내 SW산학협력팀 10개 중 1위로 삼육대학교 대표 선발, 인재페스티벌 현장 시연
- **논문:** [제2형 당뇨병 진단 초기 성인의 통합 자기관리를 위한 모바일 애플리케이션 ‘당연’ 개발](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12931707) · 한국컴퓨터정보학회 제74차 하계학술대회 논문집 34(2), 2026.07 (공동저자)
- **기술:** Jetpack Compose · Room · Firebase · Gemini API
- **확인:** [시연 화면](https://github.com/hwisu-jung/dangyeon-portfolio#시연-화면) · [내가 맡은 코드](https://github.com/hwisu-jung/dangyeon-portfolio#제-역할과-구현-코드) · [앱·서버 소스](https://github.com/hwisu-jung/dangyeon-portfolio/tree/main/source) · [구조도](https://github.com/hwisu-jung/dangyeon-portfolio#시스템-아키텍처)

### [맞춤형 복지정책 추천 앱](https://github.com/hwisu-jung/welfare-policy-app)

전국 17개 시·도의 복지서비스 중 사용자 조건에 맞는 정책 후보와 추천 이유를 보여주는 Android 앱입니다.

- **내 역할:** 복지로 API를 연동해 정책 데이터를 정리하고, 앱의 홈·지역별 정책 목록에 연결했습니다.
- **성과:** 교내 SW프로젝트 경진대회 최우수상
- **기술:** Retrofit · Firestore · Gemini API
- **확인:** [시연 화면](https://github.com/hwisu-jung/welfare-policy-app#시연-화면) · [홈 화면에 정책 데이터를 연결한 코드 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/0851f541e48aa373f104dd47ba3a6cf2981c66a4) · [구조도](https://github.com/hwisu-jung/welfare-policy-app#시스템-아키텍처)

### [팀 프로젝트 관리 웹 서비스](https://github.com/hwisu-jung/capstone-manager-portfolio)

팀 일정과 회의록, 산출물을 한곳에서 관리하는 웹 서비스입니다.

- **내 역할:** Java·Spring Boot로 일정·회의록·산출물 API와 WebSocket 실시간 채팅, 통합 검색을 구현했습니다.
- **기술:** Java · Spring Boot · Spring Data JPA · MySQL
- **확인:** [내가 맡은 코드](https://github.com/hwisu-jung/capstone-manager-portfolio#제-역할과-변경-기록) · [팀 원본 저장소](https://github.com/mk8048/Sanhak_CapstoneDesign) · [구조도](https://github.com/hwisu-jung/capstone-manager-portfolio#시스템-아키텍처)

## 수상 · 대표 활동

| 프로젝트 | 수상·활동 | 시기 |
| --- | --- | --- |
| [제2형 당뇨병 자기관리 앱](#제2형-당뇨병-자기관리-앱) (초기 기획) | **교내 1위** · 삼육대학교 동계 SW융합아이디어톤 | 2026.03 |
| [제2형 당뇨병 자기관리 앱](#제2형-당뇨병-자기관리-앱) | **우수논문상** · 한국컴퓨터정보학회 제74차 하계학술대회 (공동저자) · [논문](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12931707) | 2026.07 |
| [제2형 당뇨병 자기관리 앱](#제2형-당뇨병-자기관리-앱) | **삼육대학교 대표 참가·현장 시연** · AI·SW 중심대학 인재페스티벌 (교내 SW산학협력팀 10개 중 1위로 선발) | 2026.11 |
| [맞춤형 복지정책 추천 앱](#맞춤형-복지정책-추천-앱) | **최우수상** · 삼육대학교 SW프로젝트 경진대회 | 2025.10 |

## 오픈소스

- **[PyTorch 한국어 번역문](https://github.com/hwisu-jung/hwisu-jung/blob/main/docs/pytorch-ko/README.md):** Intel Neural Compressor 양자화 튜토리얼 번역. [병합 기록 #1033](https://github.com/PyTorchKR/tutorials-kr/pull/1033) · 2025.10

## 자격 · 활동

- 정보처리기사 · SQLD
- GDG on Campus 삼육대학교(2025–2026) · 2025 오픈소스 컨트리뷰션 아카데미
- 코딩테스트: 알고리즘은 Java, SQL은 MySQL
