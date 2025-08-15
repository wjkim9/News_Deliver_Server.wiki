##  ERD

<img width="100%" alt="Copy of Copy of news-deliver" src="https://github.com/user-attachments/assets/64e254e0-9ad3-4b29-b770-5c2464b5b1ef" />



# ERD 다이어그램

> 본 프로젝트는 사용자의 뉴스 구독 설정을 기반으로 키워드 매칭된 뉴스를 수집·전달하는 시스템입니다.
> 아래는 전체 테이블 구조와 관계를 요약한 설명입니다.

---

## 📄 테이블 요약

### `user`

* 카카오 로그인을 통해 식별되는 사용자 정보 저장
* 설정(`setting`)과 인증(`auth`)의 기준이 되는 사용자 식별자

### `auth`

* 카카오 로그인 시 발급되는 리프레시 토큰 관리
* 사용자(`user`)와 1:1 매핑

### `news`

* 외부 뉴스 API로부터 수집된 뉴스 데이터 저장
* 섹션, 제목, 발행처, 작성일 등을 포함
* Elasticsearch 색인 대상이 되며, 중복 제거 및 발송 여부도 함께 관리

### `setting`

* 사용자가 설정한 뉴스 구독 시간 및 기간, 연관 키워드 관리
* 유저(`user`)와 N:1 관계
* 키워드 및 제외 키워드, 발송 요일 정보와 연계됨

### `setting_keyword`

* 사용자가 구독하고 싶은 키워드 저장
* 하나의 설정(`setting`)에 다수의 키워드 등록 가능

### `setting_block_keyword`

* 설정 내에서 제외하고 싶은 키워드 관리
* 하나의 설정(`setting`)에 다수의 제외 키워드 등록 가능

### `days`

* 뉴스 수신을 원하는 요일 설정 (1=일요일 \~ 7=토요일)
* 설정(`setting`) 기준으로 요일을 N개까지 등록 가능

### `history`

* 어떤 뉴스가 어떤 설정에 의해 발송되었는지 기록
* 발송 당시의 키워드 및 제외 키워드 스냅샷도 함께 저장
* 설정(`setting`)과 뉴스(`news`)를 N:1 관계로 참조

### `feedback`

* 발송된 뉴스에 대한 사용자 피드백 기록
* 히스토리(`history`)와 1:1로 매핑되어 키워드 적합도, 콘텐츠 품질 등의 평가를 저장

### `hot_topic`

* 전일 기준 뉴스 데이터를 분석하여 추출한 인기 키워드
* 순위, 키워드별 빈도, 분석 날짜 등 저장
* 통계/분석 및 추천 기능에 활용

---

## 🔗 테이블 관계 요약

* **user 1\:N setting**
* **user 1:1 auth**
* **setting 1\:N setting\_keyword**
* **setting 1\:N setting\_block\_keyword**
* **setting 1\:N days**
* **setting 1\:N history**
* **news 1\:N history**
* **history 1:1 feedback**

---

## 인덱스 최적화 포인트

* `news` 테이블에는 **중복 제거** 및 **빠른 조회**를 위한 다수의 인덱스 존재

  * `published_at`, `title`, `publisher` 복합 인덱스로 중복 뉴스 제거 최적화
  * `sections`, `published_at` 기반의 조건 검색 성능 개선

---


