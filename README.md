# dbt Core Demo

[dbt Core](https://docs.getdbt.com/docs/core/installation-overview)로 데이터 변환 파이프라인을 정의·실행하는 연습용 저장소입니다.

## 사전 요구 사항

- Python 3.9 이상 (권장: 3.11+)
- 대상 웨어하우스/DB 접속 정보 (예: DuckDB, PostgreSQL, Snowflake, BigQuery 등)

## 설치

가상 환경을 만든 뒤 dbt와 어댑터를 설치합니다. 사용하는 DB에 맞는 패키지 이름을 선택하세요.

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install dbt-core dbt-<adapter>
```

예시:

- DuckDB: `pip install dbt-core dbt-duckdb`
- PostgreSQL: `pip install dbt-core dbt-postgres`

## 프로젝트 초기화 (아직 없을 때)

이 저장소에 dbt 프로젝트가 없다면:

```bash
dbt init <프로젝트_이름>
```

생성된 디렉터리의 `dbt_project.yml`, `models/` 등을 이 repo 루트나 원하는 구조로 맞춥니다.

## 연결 설정 (`profiles.yml`)

`~/.dbt/profiles.yml`에 대상 환경별 프로필을 둡니다. 팀/CI에서는 환경 변수로 민감 정보를 주입하는 방식을 권장합니다.

```yaml
# 예시 구조 (실제 키는 어댑터 문서 참고)
your_profile_name:
  target: dev
  outputs:
    dev:
      type: <adapter>
      # host, user, password, database, schema 등
```

## 자주 쓰는 명령

| 명령 | 설명 |
|------|------|
| `dbt debug` | 프로필·연결 검증 |
| `dbt run` | 모델 실행 |
| `dbt test` | 테스트 실행 |
| `dbt build` | run + test 등 일괄 실행 |
| `dbt docs generate` / `dbt docs serve` | 문서 생성·로컬 서빙 |

## 권장 디렉터리 구조 (참고)

```
.
├── dbt_project.yml
├── models/
│   ├── staging/
│   ├── intermediate/
│   └── marts/
├── seeds/
├── tests/
├── macros/
└── analyses/
```

레이어링·네이밍은 팀 규칙에 맞게 조정하면 됩니다.

## 참고 자료

- [dbt 공식 문서](https://docs.getdbt.com/)
- [dbt 학습 가이드 (Jinja, 테스트, 문서화)](https://docs.getdbt.com/docs/introduction)

## 라이선스

이 저장소에 라이선스 파일이 없다면 필요 시 `LICENSE`를 추가하세요.
