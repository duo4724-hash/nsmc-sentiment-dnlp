
# NSMC 한국어 영화 리뷰 감성 분석 프로젝트

## 1. 과제 개요
- **과제명:** 딥러닝 자연어처리 프로젝트 과제
- **주제:** Naver Sentiment Movie Corpus(NSMC) 기반 한국어 리뷰 감성 분석(긍정 `1` / 부정 `0` 이진 분류)
- **평가 지표:** Accuracy, Macro-F1, 클래스별 혼동 행렬(Confusion Matrix)
- **제출 구성:** GitHub 저장소 및 4~6쪽 보고서 PDF 제출

## 2. 데이터 출처 및 다운로드 방법
- **출처:** NSMC (`https://github.com/e9t/nsmc`)의 `ratings_train.txt`, `ratings_test.txt` 활용
- **다운로드 및 분할:** `src/preprocess.py` 실행 시 원본 데이터를 자동 다운로드하고 결측치·공백 문장·중복 문장을 제거한 뒤 `train` / `valid` / `test`로 분할 저장함
- **주의사항:** 원본 데이터 전체, 대용량 체크포인트, 가상환경, 캐시 파일은 저장소에 포함하지 않음

## 3. 설치 및 실행 방법

### 환경 설치
```bash
pip install -r requirements.txt
