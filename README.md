<img src="https://capsule-render.vercel.app/api?type=waving&color=0:A3B3F6,50:D9C2FF,100:EEB7E4&height=220&section=header&text=Data%20Engineering&fontSize=52&fontColor=27173F&desc=Python%20%C2%B7%20SQL%20%C2%B7%20Docker&fontAlignY=37&descAlignY=59&descSize=18" alt="Data Engineering · Python · SQL · Docker" width="100%" />

<div align="center">

[![Data Modeling & Quality Checks · Manufacturing & Logistics Data · Batch Processing & Recovery](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=8967C4&center=true&vCenter=true&width=650&lines=Data+Modeling+%26+Quality+Checks;Manufacturing+%26+Logistics+Data;Batch+Processing+%26+Recovery)](#featured-projects)

<br/>

![아주대학교 산업공학 학사](https://img.shields.io/badge/Ajou-%EC%82%B0%EC%97%85%EA%B3%B5%ED%95%99%20%ED%95%99%EC%82%AC-BBC9FC?style=flat-square&logo=googlescholar&logoColor=white&labelColor=51416E)
![SSAFY 15기 Java 트랙](https://img.shields.io/badge/SSAFY-15%EA%B8%B0%20Java%20%ED%8A%B8%EB%9E%99-D5BDFA?style=flat-square&logo=samsung&logoColor=white&labelColor=51416E)
![제조·물류](https://img.shields.io/badge/Focus-%EC%A0%9C%EC%A1%B0%20%C2%B7%20%EB%AC%BC%EB%A5%98-F2C9EA?style=flat-square&labelColor=51416E)

<br/>

[![GitHub WJLee0417](https://img.shields.io/badge/GitHub-WJLee0417-BBC9FC?style=for-the-badge&logo=github&logoColor=white&labelColor=51416E)](https://github.com/WJLee0417)
[![Solved.ac dnjswns041797](https://img.shields.io/badge/Solved.ac-dnjswns041797-D5BDFA?style=for-the-badge&logo=codeforces&logoColor=white&labelColor=51416E)](https://solved.ac/dnjswns041797)
[![이메일](https://img.shields.io/badge/Email-Contact%20Me-F2C9EA?style=for-the-badge&logo=gmail&logoColor=white&labelColor=51416E)](mailto:dnjswns041797@gmail.com)

</div>

---

## About

산업공학을 전공했고, 제조·물류 분야의 데이터 엔지니어를 목표로 합니다. Python과 SQL로 여러 출처의 데이터를 연결합니다. 정제 과정에서 누락된 기록이 없는지, 같은 배치를 다시 실행해도 결과가 유지되는지 검증합니다.

<div align="center">

[![원본 584,385행 전수 대조](https://img.shields.io/badge/%EC%9B%90%EB%B3%B8%20%EC%A0%84%EC%88%98%20%EB%8C%80%EC%A1%B0-584%2C385%ED%96%89-BBC9FC?style=for-the-badge&labelColor=51416E)](https://github.com/WJLee0417/seoul-franchise-recommender/blob/main/docs/v2/phase3-4-4-p0-mysql-quality-validation.md)
[![재실행 시 추가·변경 0건](https://img.shields.io/badge/%EC%9E%AC%EC%8B%A4%ED%96%89-%EC%B6%94%EA%B0%80%C2%B7%EB%B3%80%EA%B2%BD%200%EA%B1%B4-D5BDFA?style=for-the-badge&labelColor=51416E)](https://github.com/WJLee0417/seoul-franchise-recommender/blob/main/docs/v2/phase3-4-4-p0-mysql-quality-validation.md)
[![월 매출 대조 23개월 일치](https://img.shields.io/badge/%EC%9B%94%20%EB%A7%A4%EC%B6%9C%20%EB%8C%80%EC%A1%B0-23%EA%B0%9C%EC%9B%94%20%EC%9D%BC%EC%B9%98-F2C9EA?style=for-the-badge&labelColor=51416E)](https://github.com/WJLee0417/data-science-lab/blob/main/01_Data_Analysis/03_sql-analysis/assets/monthly-revenue-verification.md)

</div>

- **아주대학교 산업공학 학사** · 상권 데이터 모델링과 산업안전 설문 분석
- **SSAFY 15기 Java 트랙** · 자율 프로젝트 **1등** (2026.12)
- **데이터 자격증** · SQLD(2023.10) · DAsP(2024.10)

```yaml
open_to: ["Data Engineering", "Java Backend"]
```

---

## Featured Projects

<details open>
<summary><b>서울 상권 데이터 통합과 프랜차이즈 추천</b></summary>

- **기간**　2023.11 ~ 2023.12 · 2026.10 후속 검증
- **인원**　4명 · 대학 데이터베이스 팀 프로젝트
- **개요**　유사 상권의 업종별 매출과 브랜드 지표를 활용한 프랜차이즈 후보 추천
- **배경**　서울시 상권 데이터와 공정거래위원회 가맹사업 정보가 분리돼 지역별 매출과 브랜드별 비용을 함께 비교하기 어려움
- **주요 구현**
  - 공통 업종 코드로 두 자료를 연결하고 MySQL 테이블 정규화
  - 코사인 유사도로 상권을 선별하고 매출·수익성·초기 비용을 반영해 추천 순위 산출
- **후속 검증**
  - 상권·매출·점포 원본 **584,385행**과 정제 결과의 일대일 대응 확인
  - 검토가 필요한 **25,434행**을 별도 뷰로 분리
  - 동일 배치 재실행 시 **추가·변경 0건** 확인 · 행 ID, 결과 해시, 기록 시각 모두 일치
- **기술**　`Python` `SQL` `MySQL` `Docker Compose`

[저장소](https://github.com/WJLee0417/seoul-franchise-recommender) · [정제 코드](https://github.com/WJLee0417/seoul-franchise-recommender/blob/main/src/franchise_dw/transform_p0_quality.py) · [SQL 검증](https://github.com/WJLee0417/seoul-franchise-recommender/blob/main/scripts/verify_p0_quality_sql.py) · [실행 기록](https://github.com/WJLee0417/seoul-franchise-recommender/blob/main/docs/v2/phase3-4-4-p0-mysql-quality-validation.md)

</details>

<details>
<summary><b>주문 데이터 분석 — 23개월치 매출 교차 검증</b></summary>

- **기간**　2026.09 · SQL 분석 및 검증
- **인원**　1명 · 개인 프로젝트
- **개요**　배송 완료 주문의 월별 매출을 pandas와 MySQL로 각각 집계해 교차 검증
- **배경**　주문 상태, 배송비 포함 여부, 집계 기준일에 따라 같은 주문 데이터의 월별 매출이 달라질 수 있음
- **주요 구현**
  - 배송 완료 주문만 선별해 구매 월별로 상품 가격과 배송비 합산
  - 두 집계의 월별 절대 차이가 0.01 이하면 통과하도록 검증 기준 설정
- **결과**　23개월 전체에서 월별 매출의 최대 절대 차이 **0.00** 확인
- **기술**　`Python` `pandas` `MySQL` `Docker`

[저장소](https://github.com/WJLee0417/data-science-lab) · [월별 매출 대조 결과](https://github.com/WJLee0417/data-science-lab/blob/main/01_Data_Analysis/03_sql-analysis/assets/monthly-revenue-verification.md)

</details>

<details>
<summary><b>산업안전 설문 군집분석 — 데이터 누수 방지와 재현성 검증</b></summary>

- **기간**　2025.05 ~ 2025.06 · 2026.09 후속 검증
- **인원**　4명 · 대학 기계학습 팀 프로젝트
- **개요**　제조업·서비스업 사업장의 산업안전 설문을 바탕으로 유사한 특성을 가진 사업장 분류
- **배경**　산업재해 예방을 위해 여러 위험 요인이 함께 나타나는 사업장의 공통 특성 파악 필요
- **주요 분석**
  - 제조업·서비스업 설문 항목 간 상관관계 분석 및 주성분 분석(PCA)
  - 사업장별 설문 응답을 바탕으로 군집을 나누고 군집별 특성 비교
- **후속 검증**
  - 합성 데이터로 분석 절차를 재구성하고 학습 데이터에서만 결측치 대체값, 스케일링 계수, 군집 수 결정
  - 군집 수를 6개로 설정한 기존 분석의 실루엣 점수가 재현되지 않아 해당 수치를 성과에서 제외
- **기술**　`Python` `pandas` `scikit-learn` `pytest` `GitHub Actions`

[저장소](https://github.com/WJLee0417/industrial-safety-clustering-audit) · [학습·검증 데이터 분리 기준](https://github.com/WJLee0417/industrial-safety-clustering-audit/blob/main/docs/TRAIN_ONLY_VALIDATION.md)

</details>

<details>
<summary><b>SSAFIT PlayList — 러닝 음악 추천과 운동 리포트</b></summary>

- **기간**　2026.06.22 ~ 2026.06.26
- **인원**　2명 · SSAFY 관통 프로젝트
- **개요**　러닝 조건에 맞는 음악 추천과 운동 기록 요약을 제공하는 서비스
- **배경**　러닝 기록과 음악 탐색 기능이 서로 다른 앱에 있어 운동 강도에 맞는 곡을 직접 찾아야 하는 문제
- **주요 구현**
  - 러닝 케이던스와 곡의 BPM을 비교해 음악 추천 및 Spotify 플레이리스트 내보내기
  - 서버에서 거리와 페이스를 집계하고 동일한 입력에는 저장된 리포트 재사용
- **예외 처리**　언어 모델 호출이나 응답 검증에 실패해도 서버 집계값으로 러닝 요약 제공
- **기술**　`Java` `Spring Boot` `MyBatis` `MySQL` `Vue`

[저장소](https://github.com/WJLee0417/ssafit-playlist) · [리포트 처리 흐름](https://github.com/WJLee0417/ssafit-playlist/blob/main/docs/ai-running-report.md)

</details>

<details>
<summary><b>Java 게시판 — Spring Boot 전환과 권한 검증</b></summary>

- **기간**　2026.04 Servlet/JSP 구현 · 2026.08 Spring Boot 전환
- **인원**　1명 · 개인 프로젝트
- **개요**　기존 게시판의 세션 로그인과 작성자 권한 규칙을 유지하며 Spring Boot로 전환
- **배경**　JDBC 기반 구현에서 데이터베이스 변경 이력을 관리하고 계층별로 동작을 검증하기 어려움
- **주요 구현**
  - Spring Data JPA로 데이터 접근 로직을 분리하고 Flyway로 스키마 변경 이력 관리
  - Spring Security로 세션 인증과 보호된 페이지의 접근 제어 구현
- **검증**　미로그인 사용자의 접근 제한과 타인 게시글 수정·삭제 차단을 테스트로 확인
- **기술**　`Java` `Spring Boot` `Spring Security` `Spring Data JPA` `Flyway`

[저장소](https://github.com/WJLee0417/servlet-to-spring-boot) · [테스트 가이드](https://github.com/WJLee0417/servlet-to-spring-boot/blob/main/docs/testing.md)

</details>

---

## Achievements

<div align="center">

![SSAFY 자율 프로젝트 1등](https://img.shields.io/badge/SSAFY%20%EC%9E%90%EC%9C%A8%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-1%EB%93%B1-DFBDF6?style=for-the-badge&labelColor=51416E)

<br/>

| | Recognition | When |
|:---:|:---|:---:|
| ![1st](https://img.shields.io/badge/1st-705097?style=flat-square) | **SSAFY 15기 자율 프로젝트 1등** | 2026.12 |

</div>

---

## Tech Stack

<div align="center">

### Languages
<img src="https://skillicons.dev/icons?i=python,java&theme=light" alt="Python · Java" />

### Data & Databases
<img src="https://skillicons.dev/icons?i=mysql,sqlite,sklearn&theme=light" alt="MySQL · SQLite · scikit-learn" />

### Backend
<img src="https://skillicons.dev/icons?i=spring,hibernate,fastapi&theme=light" alt="Spring · Hibernate · FastAPI" />

### DevOps & Tooling
<img src="https://skillicons.dev/icons?i=git,docker,githubactions&theme=light" alt="Git · Docker · GitHub Actions" />

</div>

---

## Certifications

<div align="center">

### 데이터 자격증

![SQLD · SQL 개발자 · 2023.10](https://img.shields.io/badge/SQLD-2023.10-C1C6FC?style=for-the-badge&logo=mysql&logoColor=white&labelColor=51416E)
![DAsP · 데이터아키텍처 준전문가 · 2024.10](https://img.shields.io/badge/DAsP-2024.10-E1C0F6?style=for-the-badge&logo=googletasks&logoColor=white&labelColor=51416E)

</div>

---

## Coding Profiles

<div align="center">

[![Solved.ac 프로필](https://mazassumnida.wtf/api/v2/generate_badge?boj=dnjswns041797)](https://solved.ac/dnjswns041797/)

[![Baekjoon dnjswns041797](https://img.shields.io/badge/Baekjoon-dnjswns041797-D5BDFA?style=for-the-badge&logo=baekjoon&logoColor=white&labelColor=51416E)](https://www.acmicpc.net/user/dnjswns041797)

</div>

---

## Current Focus

**어제 반납한 기록이 오늘 도착하면 어느 날의 실적에 반영해야 할까?**

Python과 SQLite로 합성 대여·반납 기록을 집계했습니다. 수신 시각으로 집계에 포함할 기록을 고르고, 발생 시각으로 집계 날짜를 정했습니다. 뒤늦게 도착한 반납은 어제 실적에 반영하고 중복 전송된 대여는 한 번만 집계했습니다.

```yaml
verified:
  - "같은 입력으로 재실행해도 지점별 일일 합계 유지"
  - "재집계 도중 실패하면 이전 결과로 롤백"
next:
  - "Kafka로 대여·반납 이벤트를 수집하고 중복 전송 처리 검증"
  - "Airflow로 늦게 도착한 기록의 발생일만 재집계"
```

---

## Connect

<div align="center">

[![이메일](https://img.shields.io/badge/Email-Contact%20Me-F2C9EA?style=for-the-badge&logo=gmail&logoColor=white&labelColor=51416E)](mailto:dnjswns041797@gmail.com)
[![GitHub WJLee0417](https://img.shields.io/badge/GitHub-WJLee0417-BBC9FC?style=for-the-badge&logo=github&logoColor=white&labelColor=51416E)](https://github.com/WJLee0417)
[![Solved.ac dnjswns041797](https://img.shields.io/badge/Solved.ac-dnjswns041797-D5BDFA?style=for-the-badge&logo=codeforces&logoColor=white&labelColor=51416E)](https://solved.ac/dnjswns041797)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:A3B3F6,50:D9C2FF,100:EEB7E4&height=150&section=footer" alt="" width="100%" />
