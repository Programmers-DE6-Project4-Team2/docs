# 🧴 Beauty Commerce Data Pipeline

뷰티커머스 상품 및 리뷰 데이터를 자동 수집·정제·감성 분석하고, 시각화까지 연결하는 End-to-End 데이터 파이프라인 프로젝트입니다.

---

## 📌 프로젝트 개요

본 프로젝트는 올리브영, 무신사 뷰티, 네이버 쇼핑 플랫폼의 상품·리뷰 데이터를 수집·정제하고, 감성 분석을 거쳐 시각화하는 **데이터 파이프라인과 분석 시스템을 구축**하는 것이 목표입니다.

### 🎯 주요 목표
- 플랫폼별 상품 및 리뷰 데이터 자동 수집
- 데이터 정제 및 통합 (Bronze → Silver → Gold)
- 감성 분석 모델 적용 (BERT 기반)
- Superset/Streamlit을 활용한 시각화 대시보드 구축
- Airflow & GitHub Actions 기반 자동화 운영

---

## 🧱 시스템 아키텍처

### 🔌 GCP 인프라 구성도
![GCP Infra](./images/infra.png)

- GCP 기반의 서버리스 및 컴퓨팅 자원 활용 (Cloud Run, Compute Engine, GCS, BigQuery 등)
- Cloud Run Job과 Airflow, dbt, Spark 등 다양한 컴포넌트 통합

### 🧭 전체 데이터 파이프라인 흐름도

![전체 파이프라인](./images/data_pipeline.png)

- 데이터 수집부터 감성 분석, 시각화까지 전 과정을 자동화
- ETL + ELT 혼합 구조
- Medallion Architecture 기반 계층화 설계

---

## 🔄 데이터 파이프라인

### 1. 데이터 수집
- 플랫폼별 맞춤형 크롤러 (Selenium, GraphQL, API 등)
- Dockerized Crawler → Cloud Run Job으로 실행
- Airflow DAG에서 동적 Task 병렬 실행

### 2. 데이터 정제 (Bronze → Silver)
- 중복 제거 / 최신 데이터 유지
- dbt incremental 모델 기반 UPSERT 처리

### 3. 데이터 모델링 (Silver → Gold)
- Star Schema 기반 모델링  
- fact_reviews, fact_products, predicted_reviews 등 구성  
- dim_platform, dim_category, dim_date 등 차원 테이블 설계

### 🧮 데이터 모델 ERD

![ERD](./images/erd.png)

---

## 🤖 감성 분석 파이프라인

- 모델: `WhitePeak/bert-base-cased-Korean-sentiment`  
- PySpark + pandas_udf 기반 병렬 처리
- GPU 기반 GCP VM (Tesla T4)에서 추론 가속화  
- 결과는 Gold 스키마의 `predicted_reviews` 테이블에 저장

---

## 📊 시각화 구성

- Superset: 플랫폼별 평점 추이, 키워드 긍정률 등
- Streamlit: 감정별 리뷰 샘플 UI, 상품 상세 분석 제공

---

## ⚙️ CI/CD 파이프라인

### GitHub Actions + Artifact Registry + Cloud Run

![CI/CD](./images/cicd.png)

- DAG 변경 시 Airflow VM에 자동 배포
- 크롤링 코드 변경 시 Docker 이미지 빌드 및 Cloud Run Job 재배포

---

## 🗂️ DAG 흐름도

![DAG 흐름도](./images/dag_flow.png)

- 총 20개 이상의 DAG으로 구성
- 상품/리뷰 수집, 데이터 정제, 모델링 포함

---

## 🛠️ 기술 스택

| 범주 | 기술 |
|------|------|
| 언어 | Python, SQL |
| 크롤링 | Selenium, BeautifulSoup, GraphQL |
| 데이터 처리 | BigQuery, dbt, PySpark |
| 머신러닝 | Transformers, BERT, PyTorch |
| 배포 | Docker, Cloud Run, Artifact Registry |
| 오케스트레이션 | Apache Airflow |
| 자동화 | GitHub Actions |
| 시각화 | Superset, Streamlit |
| 인프라 | GCP (Compute Engine, GCS, BigQuery, Cloud Run 등) |

---

## 📈 프로젝트 성과

| 항목 | 수치 |
|------|------|
| 수집 상품 수 | 약 33,000건 |
| 수집 리뷰 수 | 약 840,000건 |
| 감성 분석 리뷰 수 | 약 580,000건 |
| 운영 DAG 수 | 20개 이상 |
| 사용된 플랫폼 수 | 3곳 (올리브영, 무신사, 네이버) |

---

## 🔧 운영 및 최적화

- Airflow 로그 기반 모니터링, Task 실패 감지 및 재시도
- Spark 감성 분석 병렬화 및 GPU 최적화

---

## 🧩 개선 사항

- Cloud Run 로그를 Airflow DAG에서 확인 가능하도록 연동 필요
- 메타데이터 업데이트 로직에 원자성 적용 필요
- Spark 감성 분석 자동화를 위한 DAG 추가 예정

---


