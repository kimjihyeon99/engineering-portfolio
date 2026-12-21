# 템플릿 기반 비동기 문서 인식

사용자가 템플릿에 필요한 필드를 지정하면 PDF, 이미지, Office 문서 또는 ZIP에서 해당 값을 추출한다. 결과는 JSON이나 Excel로 제공하고 웹훅 또는 이메일로 전달할 수 있다.

## 요청 한 건이 처리되는 과정

```mermaid
flowchart TD
  A[문서와 템플릿 접수] --> B{작업 우선순위}
  B --> C[일반 스트림]
  B --> D[높은 우선순위 스트림]
  C --> E[워커 프로세스]
  D --> E
  E --> F[문서 처리]
  A -. 템플릿 키 .-> G[동적 JSON Schema]
  F --> H[LLM 필드 추출]
  G --> H
  H --> I[JSON 또는 Excel]
  I --> J[웹훅 또는 이메일]
```

## 설계 판단

| 경계 | 처리 방식 | 확인할 점 |
| --- | --- | --- |
| 접수와 실행 | FastAPI가 요청을 받고 별도 워커가 Redis Streams의 consumer group으로 작업을 소비한다. | 접수 성공만으로 추출과 전달의 성공 여부를 알 수 없다. |
| 작업 우선순위 | 일반 작업과 우선 작업을 두 스트림으로 분리한다. | 스트림 분리만으로 처리 순서와 대기 시간은 보장되지 않는다. |
| 템플릿과 모델 | 사용자 정의 키에 맞춰 JSON Schema를 생성하고 Gemini 또는 Azure OpenAI의 구조화 출력을 이용한다. | 스키마에 맞는 값도 문서 원문과 다를 수 있다. |

### 예시 · 한 문서에 서로 다른 템플릿을 적용하면

가상의 청구서에서 경리팀은 청구번호와 합계가 필요하고, 지급 담당자는 청구번호와 지급기한이 필요하다고 가정한다. 공통 처리 경로를 유지하면서 템플릿에 따라 기대하는 필드를 바꿀 수 있다.

| 템플릿 | 예시 출력 |
| --- | --- |
| 경리 | `{"invoice_id":"A-17","total":32000}` |
| 지급 | `{"invoice_id":"A-17","due_date":"2026-12-31"}` |

## 구현 및 운영 구성

- **API** — Python 3.11, FastAPI, Pydantic v2
- **문서 처리** — PyMuPDF, LibreOffice(.doc → PDF), openpyxl, python-docx, python-pptx
- **모델** — Gemini (google-genai), Azure OpenAI
- **데이터** — MySQL 8, SQLAlchemy 2, Alembic
- **배포** — Docker, Kubernetes Deployment, HPA, KEDA. 대안으로 systemd 또는 supervisor를 고려할 수 있다.
- **관측** — Grafana 대시보드, 모니터링 API 전송, 워커 상태 API

## 테스트 범위와 추가 검증 제안

pytest 단위 테스트에서 LLM 호출은 모의 응답으로 대체한다. 실제 문서의 값이 정확히 추출되는지는 별도 평가가 필요하다.

1. 정답이 있는 문서로 필드별 일치율과 누락률을 측정한다.
2. 우선 작업이 몰릴 때 일반 작업의 대기 시간을 함께 확인한다.
3. 추출 완료 후 웹훅이 지연되는 상황을 재현해 결과 전달과 중복 수신 여부를 확인한다.

[포트폴리오로 돌아가기](../README.md)
