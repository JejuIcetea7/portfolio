# 유다연 | 포트폴리오  

<br>

## 소개

머신러닝 엔지니어를 목표로, 데이터 파이프라인 구축, 모델 학습 및 서빙, LLM 에이전트 등 다양한 경험을 쌓고 있습니다.  
좋은 선택을 위해 고민하는 머신러닝 엔지니어로 성장하고 싶습니다.  

<br>

## 대표 프로젝트  

### 수어 인식 모델 개발 및 서빙
직접 촬영한 수어 영상으로 단어 인식 모델을 학습하고, 추론 API로 서빙  
- 수어 영상에서 MediaPipe를 이용하여 손 키포인트 추출 후 시계열 학습 데이터로 가공
- 분류 모델 6가지 비교를 통해 GRU 채택 및 학습  
- 영상 읽기 병목 개선을 통해 p50 지연시간 486ms → 418ms 단축

`PyTorch` `scikit-learn` `MediaPipe` `OpenCV` `FastAPI`

**[Repository](https://github.com/JejuIcetea7/sign-language-recognition-v2)**

---
### 채용 공고 검색 구현  
여러 기업의 채용 공고 데이터를 자동으로 수집하고, 유사도 기반 공고 검색 구현  
- 채용 공고를 cron을 통해 12시간마다 자동 수집
- LLM을 사용해 공고 본문을 직무, 경력 등의 필드로 구조화
- 구조화된 공고를 임베딩하여 벡터 데이터베이스 구축

`Playwright` `OpenAI API` `sentence-transformers` `ChromaDB`

**[Repository](https://github.com/JejuIcetea7/job-posting-search)**

---
### 대화형 일정 생성 AI Agent 개발 | 같이 가는 제주
이동 약자와 동반자의 이동 조건을 고려해 여행지를 찾고 일정을 구성하는 AI 여행 플래너  
- 공공데이터의 무장애 관광지 데이터를 통합하여 관광지 170곳 DB 구축
- LangChain Agent에 관광지 검색 및 조회 도구를 연결해 일정 생성
- 생성된 일정을 실제 조회 데이터와 대조해서 미충족 조건을 확인하고 LLM에 전달하여 일정 수정

`LangChain` `OpenAI API` `FastAPI`

**[Repository](https://github.com/JejuIcetea7/gachi-jeju)**
