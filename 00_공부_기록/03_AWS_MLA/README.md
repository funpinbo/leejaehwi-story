# AWS MLA (Machine Learning Engineer – Associate)

> 사내 로컬 서버에서 LLM 서빙과 에이전트 환경을 구축하면서, **같은 일을 클라우드에서는 어떻게 설계하고 운영하는지** 궁금해졌습니다.
> 클라우드 기반 AI/LLM 파이프라인을 체계적으로 공부하려고 시작했고, **2026.12.23 시험**까지 과정을 블로그에 남기고 있습니다.

블로그 카테고리: [AWS MLA](https://blog.jimmy-home.com/@jaehwi?category=aws-mla#posts) · 시작 글: [MLA 공부 시작](https://blog.jimmy-home.com/@jaehwi/mla-01)

| # | 글 | 다루는 것 | 상태 |
|---|---|---|---|
| 00 | [데이터 형식](https://blog.jimmy-home.com/@jaehwi/mla-02) | Parquet, ORC, Avro, CSV / JSON, RecordIO-protobuf, File / Pipe / Fast File mode | 완료 |
| 01 | [저장소 (1)](https://blog.jimmy-home.com/@jaehwi/mla-03) | S3, S3 Glacier, EBS, EFS | 완료 |
| 01 | [저장소 (2)](https://blog.jimmy-home.com/@jaehwi/mla-04) | FSx, RDS, DynamoDB, Storage Gateway, DataSync | 작성 중 |
| — | [AWS-MLA 프로그램](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8) | 비용 걱정 없이 실습하려고 만든 mini SageMaker 소개 | 완료 |

## 모의고사 오답 풀이

AI로 만든 문제를 풀고, 틀린 문제를 중심으로 조건과 탈락 이유를 적었습니다.

| 회차 | 정답률 | 주로 다룬 조건 |
|---|---|---|
| [01](https://blog.jimmy-home.com/@jaehwi/aws-mla-01) | 20/40 | 일부 컬럼만 조회 · Athena 비용 최소 → Parquet / ORC, 파티셔닝 |
| [02](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-02) | 25/40 | 라벨 없는 계정 · IP 이상 로그인 탐지에 맞는 내장 알고리즘 |
| [03](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-03) | 9/20 | Kinesis 샤드 수 계산 (쓰기 · 읽기 처리량, 소비자 수) |
| [04](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-04) | 6/20 | 400TB를 3주 안에 옮기기 — 회선 대역폭 계산과 전송 방법 비교 |
| [05](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-05) | 13/20 | 결측이 많은 변수 처리 — 행 삭제 · 평균 · 학습 데이터 중앙값 비교, 정보 누수 |
| [06](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-06) | 14/20 | NFS 20TB를 기존 Direct Connect로 3일 안에 — 대역폭 계산, 암호화 · 무결성 검증 |
| [07](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-07) | 12/20 | target leakage, Feature Correlation과 Multicollinearity 구분 |
| [07-2](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-07-2) | 15/20 | Data Wrangler 데이터 균형(SMOTE), EventBridge로 자동 배포 |
| [08](https://blog.jimmy-home.com/@jaehwi/aws-mla-%ED%85%8C%EC%8A%A4%ED%8A%B8-08) | 11/20 | Batch Transform의 InputFilter · JoinSource · OutputFilter, 최소 용량 0 오토스케일링 |

## 실습 프로그램 — mini SageMaker

실제 AWS에서 이것저것 돌려 보기에는 비용이 부담돼서, 시험 범위를 직접 실습할 수 있는 환경을 만들었습니다. 주소: [saga.nolreogaja.site](https://saga.nolreogaja.site/account)

- 시험 지도, 시나리오 따라하기, 문제 풀기, 개념 랩(계산기 포함), 용어집.
- 로컬 KANANA 8B로 띄운 AI 튜터. AWS 문서와 시험 내용을 넣었고, 오답노트와 연동해 틀린 개념을 이어서 설명합니다.
- IAM · CloudTrail · KMS · Secrets Manager · Macie, Kinesis · Firehose · Glue · Athena, DataBrew · Data Wrangler · Feature Store · Ground Truth, Training · Clarify, CloudWatch 등의 동작을 작게 옮겨 두었습니다.
- 보안을 보완하는 중이라 지금은 접속 · 가입을 막아 두었고, 이후 MLA를 공부하는 사람에게 공개할 예정입니다.

## 정리한 핵심

### 데이터 형식

| 형식 | 시험에서의 핵심 |
|---|---|
| Parquet | 컬럼 지향. **특정 컬럼만 읽어야 할 때** |
| ORC | 컬럼 기반, 대용량 분석. Parquet과 비슷 (Hive에서 출발) |
| Avro | row 기반. **스트리밍(Kafka)**, 레코드 단위로 계속 쓰는 작업, 스키마가 변하는 작업 |
| CSV / JSON | row 기반. 사람이 확인할 때. SageMaker 입력(CSV), Firehose 변환 입력(JSON) |
| RecordIO-protobuf | SageMaker 내장 알고리즘의 바이너리 형식. **희소 데이터, Factorization Machines**(Float32 tensor만) |
| File / Fast File / Pipe mode | 전체 다운로드 후 학습 / 필요할 때 스트리밍 / S3에서 FIFO로 스트리밍. 대용량이라 학습 시작이 느리면 Pipe |

### 저장소

| 서비스 | 시험에서의 핵심 |
|---|---|
| S3 | 학습 데이터의 기본 저장소. 접근 빈도와 성능에 맞춰 스토리지 클래스 선택. SageMaker 학습 입력은 같은 리전 |
| S3 Glacier | 가끔 쓰는 장기 보관. **얼마나 빨리 꺼내야 하느냐**로 클래스 선택 |
| EBS | IOPS가 중요하면 SSD, 처리량이 중요하면 HDD. 높은 지속 IOPS는 Provisioned IOPS(io1 / io2) |
| EFS | 여러 컴퓨트가 같은 파일을 공유, 용량 관리 없이 자동 확장 |
| FSx | 파일 시스템을 SageMaker 학습 입력으로 쓸 때는 EFS 또는 **FSx for Lustre** |
| RDS / DynamoDB | 정형(관계형) 데이터의 원천 / 키-값 · 문서 NoSQL 데이터의 원천 |
| Storage Gateway | 온프레미스 앱이 클라우드 스토리지를 로컬처럼 쓰는 하이브리드 |
| DataSync | 온프레미스나 다른 클라우드에서 S3 · EFS · FSx로 대량 이전 |

---

- [공부 기록 목록](../README.md)
