# NSMC 한국어 영화 리뷰 감성 분석 프로젝트

## 1. 과제 개요
- **과제명:** 딥러닝 자연어처리 프로젝트 과제
- **주제:** Naver Sentiment Movie Corpus(NSMC) 기반 한국어 리뷰 감성 분석(긍정 `1` / 부정 `0` 이진 분류)
- **평가 지표:** Accuracy, Macro-F1, 클래스별 혼동 행렬(Confusion Matrix)
- **제출 구성:** GitHub 저장소 및 4~6쪽 보고서 PDF 제출

## 2. 파이프라인 구성
- 전처리(`src preprocess.ipynb`): 데이터 다운로드, 결측치·중복·누수 제거, URL/반복 문자 정규화, train/valid/test 분할
- 어휘 구축(`build vocab.ipynb`): 빈도 기반 어휘 구축 및 Validation OOV 비율 확인
- 학습 및 평가(`train eval.ipynb`): TF-IDF + Naive Bayes 베이스라인, 단방향 GRU, 양방향 GRU 비교 및 혼동 행렬·오류 사례(10건) 저장

## 3. 실행 방법
1. `pip install -r requirements.txt`
2. 노트북을 순서대로 실행합니다.
