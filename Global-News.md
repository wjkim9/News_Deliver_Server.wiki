```
📁 News
├── Batch
│   ├── configuration
│   ├── controller
│   ├── dto
│   ├── entity
│   ├── listener
│   └── service
└── ElasticSearch
    ├── configuration
    ├── controller
    ├── dto
    └── service
```
---

### 역할 및 책임

- 전날 뉴스 데이터를 수집하고 정제하여 DB 및 Elasticsearch에 저장
- 중복 뉴스 제거 및 핫토픽 키워드 분석
- 배치 작업 기반의 뉴스 수집 자동화
- Elasticsearch 기반 검색 최적화

---

### 주요 구성 요소

| Layer       | 클래스명                     | 설명                                |
|-------------|------------------------------|-------------------------------------|
| Controller  | `NewsBatchController`        | 관리자용 배치 실행 트리거 API       |
| DTO         | `NewsRequestDTO`, `NewsResponseDTO` | 수집 및 검색 결과 포맷 정의   |
| Entity      | `NewsEntity`                 | 뉴스 데이터 JPA 매핑                |
| Service     | `NewsBatchService`, `ElasticNewsService` | 수집, 전처리, 검색 처리 로직 |
| Listener    | `JobCompletionListener`      | 배치 작업 완료 후 후처리 수행       |
| Elastic     | `NewsEsService`              | 뉴스 검색 및 인덱싱 서비스          |

---

### 주요 처리 흐름

#### 배치 수집

1. `Spring Batch`로 어제 뉴스 수집
2. 중복 제거 (`ROW_NUMBER() OVER ...`) SQL 적용
3. DB 저장 및 Elasticsearch 색인 처리

```
Scheduler → BatchService → News API → DB + ES 저장
```

---

### 기술적 포인트

- `Spring Batch`로 뉴스 수집 자동화
- 중복 제거: `ROW_NUMBER() OVER (PARTITION BY title, publisher)`
- Elasticsearch 8.x 연동 및 Nori 분석기 사용
- 불용어 필터링, 최소 길이 설정 등 분석기 커스터마이징 적용

---

### 기타

- 뉴스 수집은 `/api/admin/batch` API 또는 스케줄러로 실행

---
 