# Mood EQ Backend

영상을 받으면 [업로드 API](api/upload.py)가 오디오 트랙을 확인하고 [Mood-EQ 워커](core/pipeline_runner.py)를 백그라운드에서 실행합니다. 앱은 작업 상태를 조회해 처리가 끝나면 원본과 EQ 적용본을 내려받습니다.

## 사전 요구사항

- Python 3.10 이상
- 설치 확인: `python --version`
- 업로드 검사에는 `ffprobe`가 필요합니다. 실제 처리에는 FFmpeg, 콘텐츠 처리 의존성, 외부 백본과 학습 체크포인트가 필요합니다. 워커가 사용하는 Python 경로는 저장소 루트의 `venv/bin/python`입니다. [모델 실행 조건](../README.md#실행-조건과-확인-방법)

## 설치 방법

```bash
cd backend
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

## 실행 방법

```bash
python main.py
```

서버가 `http://0.0.0.0:8000`에서 실행됩니다. `http://localhost:8000/docs`에서 Swagger UI에 접근할 수 있습니다.

## API 사용 예시 (curl)

### 헬스 체크
```bash
curl http://localhost:8000/api/health
```

### 영상 업로드
```bash
curl -X POST -F "file=@test.mp4" http://localhost:8000/api/upload
```

아래 명령의 `JOB_ID`에는 업로드 응답의 `job_id`를 넣습니다.

### Job 상태 조회
```bash
JOB_ID='업로드 응답의 job_id'
curl "http://localhost:8000/api/jobs/$JOB_ID/status"
```

### 원본 다운로드
```bash
curl -o original.mp4 "http://localhost:8000/api/jobs/$JOB_ID/download/original"
```

### 처리된 영상 다운로드
```bash
curl -o processed.mp4 "http://localhost:8000/api/jobs/$JOB_ID/download/processed"
```

### Job 삭제
```bash
curl -X DELETE "http://localhost:8000/api/jobs/$JOB_ID"
```

## 환경 변수 설명

| 변수 | 기본값 | 설명 |
|------|--------|------|
| `HOST` | `0.0.0.0` | 서버 바인딩 호스트 |
| `PORT` | `8000` | 서버 포트 |
| `MAX_UPLOAD_SIZE_MB` | `500` | 최대 업로드 파일 크기 (MB) |
| `UPLOAD_TMP_DIR` | `./tmp/uploads` | 업로드 중 임시 파일 저장 경로 |
| `JOBS_DATA_DIR` | `./data/jobs` | Job 데이터 영구 저장 경로 |
| `CORS_ORIGINS` | `http://localhost:8081,http://localhost:3000` | 허용할 CORS origin 목록 (쉼표 구분). 와일드카드 `*` 사용 금지 |
| `ALLOWED_EXTENSIONS` | `mp4,mov,mkv,avi,webm` | 허용할 영상 확장자 (쉼표 구분) |
| `DEV_FAKE_PROCESSED` | `false` | `true` 설정 시 `/download/processed`가 원본을 반환. **개발/테스트 전용, 운영 배포 시 반드시 `false`** |

## 업로드와 파일 관리에 쓰는 경로

```
backend/
├── main.py              # FastAPI 앱 진입점
├── config.py            # pydantic-settings 환경 변수 관리
├── api/
│   ├── health.py        # GET /api/health
│   ├── upload.py        # POST /api/upload
│   └── jobs.py          # job 상태/타임라인/다운로드/삭제
├── core/
│   └── storage.py       # job 디렉토리 관리 헬퍼 함수
├── models/
│   └── schemas.py       # API 응답 Pydantic 스키마
├── tmp/uploads/         # 업로드 중 임시 파일. 완료 시 자동 이동.
└── data/jobs/{job_id}/  # Job 단위 영구 저장소
    ├── original.{ext}   # 업로드 완료 시 생성
    ├── meta.json        # 상태와 메타데이터
    ├── timeline.json    # 분석 완료 후 생성
    └── processed.mp4    # EQ 처리 완료 후 생성
```

## 자주 발생하는 문제

- **포트 8000 충돌**: `.env`의 `PORT` 값을 다른 포트로 변경하세요.
- **파일 업로드 실패**: `tmp/uploads/`, `data/jobs/` 폴더 권한을 확인하세요.
- **`pydantic-settings` 설치 오류**: pydantic 2.x 버전이 설치되어 있는지 확인하세요.
- **처리본 다운로드에서 409 응답**: 먼저 job 상태를 조회하세요. `completed`가 되기 전에는 처리본을 받을 수 없습니다. 작업이 실패했다면 상태 응답의 `error_message`를 확인하세요.
