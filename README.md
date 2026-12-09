# 황민우 (Minwoo Hwang)

가천대학교 인공지능학과 3학년 (2028년 2월 졸업 예정)

모델을 만드는 것만큼 그 모델을 반복해서 학습하고 배포하고 관리하는 일에 관심이 있어서 MLOps 엔지니어를 목표로 공부하고 있습니다. 수업과 팀 프로젝트에서 추천 시스템, 데이터 분석, 로봇팔 서비스를 다뤘고, 학교에서는 AI 프로그래밍 수업 조교로, 학원에서는 코딩 강사로 일하고 있습니다.

- Email: minwoo7565@gmail.com
- GitHub: [minwoo-0112](https://github.com/minwoo-0112)

---

## 프로젝트

### Prebot, 카페 Pick-and-Place 로봇팔 (진행 중)

- 기간: 2026.11 ~ 2026.12 (진로탐색학점제, 5인 팀)
- 내용: 비정형 카페 환경에서 주문별 소모품(컵, 뚜껑, 빨대, 티슈)을 구성하는 VLA, 강화학습, MLOps 기반 로봇팔 서비스
- 맡은 일
  - 모방학습(IL)과 강화학습(RL) 실험을 관리하기 위한 MLOps 구성 (Git, MLflow)
  - ROBOTIS Cyclo로 수집하는 영상과 데이터의 구성 방식 정리
  - Web과 Xavier 사이 네트워크 통신 구성
  - smolVLA 학습 기준 확인
- 주차별 진행: 기초 스터디(IL, RL, VLA, Xavier) → 시뮬레이션 강화학습 실험 → 실제 환경 실험 → 시스템 통합

### Last.fm 아티스트 추천 시스템

- 기간: 2026년 2학기, 머신러닝 수업 팀 프로젝트
- 저장소: [lastfm-artist-recommender](https://github.com/minwoo-0112/lastfm-artist-recommender)
- 내용: Last.fm 데이터(HetRec 2011 Last.fm 2K, Last.fm 360K)로 협업 필터링(CF), 콘텐츠 기반 필터링(CBF), 하이브리드 모델을 만들고 성능을 비교
- 맡은 일: 모델 평가(하이브리드 평가 기법 포함)와 팀원별 결과 통합

### Steam 게임 분석

- 기간: 2026년 2학기, 데이터과학 수업 팀 프로젝트
- 저장소: [steam-game-analysis](https://github.com/minwoo-0112/steam-game-analysis)
- 내용: Kaggle Steam Games Dataset(약 12만 행, 40개 컬럼)을 분석하고 분류 문제로 정리
- 맡은 일
  - EDA 전담
  - CSV 헤더 파싱 오류(컬럼 병합)를 찾아 해결
  - 전처리 결과에서 다중공선성과 클래스 불균형 문제를 확인
  - 분류와 회귀 목표 변수 재설계 제안

### Carlector, 차량용 앱 공모전

- 기간: 2026.10 ~ 2026.11, 현대자동차그룹 차량용 앱 개발 공모전 (3인 팀)
- 저장소: [Carlector](https://github.com/minwoo-0112/Carlector) (원본: [TH031107/Carlector](https://github.com/TH031107/Carlector))
- 내용: 주행 시간과 거리, 주차 상태를 확인해 일일 운행 미션과 차량 관리 미션을 달성하면 티켓을 주는 운전 습관 컬렉션 앱. 차량 앱은 Kotlin과 Android Studio로 만들고 Pleos Connect 환경에서 검증
- 맡은 일: 수집·보상 로직, 시스템 통합, 검증
- 검증: Virtual Console에서 시나리오를 만들어 조건 충족 후 D단 정지 시 미지급, P단 전환 시 지급, 재주차와 앱 재실행 시 중복 미지급을 확인

---

## 경력과 활동

- 가천대학교 AI 프로그래밍 수업 조교 (2026년 1학기 1개 반, 2학기 2개 반)
  - 수업 중 실습을 지원하며 학생들의 파이썬 질문에 답변
  - 주차별 파이썬 과제를 채점하고 제출 현황과 오류를 정리해 교수님께 전달
- 디랩코딩 학원 코딩 강사 (2026.03 ~ 2026.12)
  - 파이썬 기본·심화, 스크래치 기본·심화 수업, 방학 파이썬 특강
- 천안시청 행정복지센터 동계 청년 행정체험 프로그램 (2025.01 ~ 2025.02)
- 카투사 복무 (2023.01 ~ 2024.07)

## 기술

| 분야 | 내용 |
|---|---|
| 언어 | Python, C, Java |
| 머신러닝 | 추천 시스템(CF, CBF, Hybrid), 앙상블 학습, 자연어처리(Word2Vec, RNN, Self-Attention, RAG) |
| 도구 | Git, Docker, Kubernetes, MLflow |
| 자격 | SQLD, 컴퓨터활용능력 2급, TOEIC 905 |

## 요즘 공부하는 것

- 실험 기록과 모델 관리 (MLflow)
- Docker 이미지와 Kubernetes 배포 흐름
- 강화학습, VLA 모델(smolVLA)을 실제 장비(Xavier)에 올리는 과정
