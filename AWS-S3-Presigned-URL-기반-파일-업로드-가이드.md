## 개요
이 프로젝트에서는 AWS S3 Presigned URL을 사용하여 파일 업로드를 처리합니다.
→ 서버가 직접 파일을 받아 저장하지 않고, 클라이언트가 S3에 바로 업로드하도록 설계되었습니다.
이를 통해 서버 부하를 줄이고 업로드 속도를 개선합니다.


---

## 클라이언트 흐름 (FE)

### ① Presigned URL 요청
- 요청: `POST /uploads/presigned`
```json
{
  "domain": "events",
  "kind": "image",
  "contentType": "image/jpeg",
  "size": 12345,
  "totalSize": 0,
  "batchCount": 0

}
```



- 응답:
```json
{
  "uploadUrl": "https://s3.amazonaws.com/bucket/....",
  "key": "uploads/events/image/2025/09/16/uuid.png",
  "publicUrl": "https://cdn.example.com/uploads/events/image/2025/09/16/uuid.png",
  "expiresIn": 600,
  "upload": {
    "id": "7",
    "domain": "events",
    "kind": "image",
    "key": "uploads/events/image/2025/09/16/uuid.png",
    "url": "https://cdn.example.com/uploads/events/image/2025/09/16/uuid.png",
    "mimeType": "image/jpeg",
    "size": 12345,
    "createdAt": "2025-09-16T00:00:00.000Z"
  }
}
```
👉 uploadUrl은 S3에 직접 PUT 요청을 보낼 때 사용

👉 upload.id는 DB에 기록된 업로드 레코드 ID (이후 이벤트 API에서 참조)

👉 publicUrl은 업로드가 끝난 후 사용자가 접근할 수 있는 실제 파일 경로 (CDN 경유 주소) 입니다.


---

### ② S3 업로드
- FE는 uploadUrl 로 파일을 PUT 요청
- 성공 시, S3와 DB(Upload)에 모두 파일 정보 확보

---
### ③ 이벤트 생성/수정 API 호출
- 이벤트 API 호출 시 uploadIds 배열 전달

```json
{
  "title": "공연 제목",
  "startDate": "2025-10-01",
  "endDate": "2025-10-02",
  "category": "뮤지컬",
  "uploadIds": [7, 8, 9]
}
```
- 서버는 해당 ID를 event_image 테이블에 연결 저장

---

## 서버 처리 (BE, NestJS)
### Presigned URL 발급 로직 (AwsS3Service)
- MIME 검증 (허용된 확장자만 처리)
- 용량 정책 (개별 파일/총합/배치 개수 제한)
- Key 생성 규칙: `uploads/{domain}/{kind}/{yyyy}/{mm}/{dd}/{uuid}.{ext}`

---

### 이벤트 생성 API
1. DTO 검증
2. 이벤트 저장 (event 테이블)
3. dto.images 가 있을 경우:
  - 순서(index)를 order 로 저장
  - event_image 테이블에 bulk insert

---

### 이벤트 수정 API
 1. 기존 이벤트 조회 및 권한 검증
 2. 값이 없는 필드는 기존 데이터 유지
 3. 이미지 처리 로직 ⭐️:
  - dto.images === undefined → 기존 이미지 유지
  - dto.images === [] → 기존 이미지 전부 삭제
  - dto.images === [’…’] → 기존 이미지 전부 삭제 후, 새 배열대로 저장

---

## 예시 시나리오

### 이벤트 생성
```json
POST /events
{
  "title": "테스트 이벤트",
  "startDate": "2025-09-15",
  "endDate": "2025-09-16",
  "category": "교육",
  "images": [
    "https://cdn.example.com/1.jpg",
    "https://cdn.example.com/2.jpg"
  ]
}
```
➡ event_image 에 2건 저장

---

### 이벤트 수정 (이미지 미전송)
```json
PATCH /events/12
{
  "title": "테스트 이벤트 (수정)"
}
```
➡ 기존 이미지 유지

---

### 이벤트 수정 (빈 배열)
```json
PATCH /events/12
{
  "images": []
}
```
➡ 기존 이미지 전부 삭제

---

### 이벤트 수정 (새 배열 전달)
```json
PATCH /events/12
{
  "images": ["https://cdn.example.com/3.jpg"]
}
```

➡ 기존 이미지 삭제 후 새 이미지 1건 저장



---

## Presigned URL 요청 DTO 항목 설명
- domain (필수): 업로드되는 파일이 속하는 도메인입니다.
  - 예시: "events", "community"
  - 이벤트 관련 파일인지, 커뮤니티 관련 파일인지 구분할 때 사용합니다.
- kind (필수): 업로드할 파일의 종류를 나타냅니다.
  - 예시: "image", "video"
  - 이미지 업로드인지, 비디오 업로드인지에 따라 검증 로직과 용량 정책이 달라집니다.
- contentType (필수): 업로드할 파일의 MIME 타입입니다.
  - 예시: "image/jpeg", "image/png", "video/mp4"
  - 서버에서 허용된 타입만 Presigned URL을 발급합니다.
- size (선택): 현재 업로드하려는 단일 파일의 크기(byte) 입니다.
  - 예시: 12345
  - 단일 파일이 정책 상한(MAX_IMAGE_SIZE, MAX_VIDEO_SIZE)을 초과하지 않는지 검증할 때 사용됩니다.
- totalSize (선택): 배치 업로드 전체 용량(byte) 입니다.
  - 예시: 0 또는 여러 개 파일을 업로드할 경우 합계 값
  - 여러 이미지를 한 번에 업로드할 때 전체 용량 제한(MAX_TOTAL_IMAGE_SIZE) 검증에 사용됩니다.
- batchCount (선택): 업로드할 총 파일 개수를 의미합니다.
  - 예시: 0 (단일 파일일 경우), 5 (파일 5개 업로드)
  - 이미지 업로드 시 최대 30개(MAX_BATCH_IMAGES)를 초과할 수 없습니다.

### 주의사항
- domain, kind, contentType은 필수 값입니다.
- size, totalSize, batchCount 는 선택 값이지만, 업로드 정책(최대 용량, 개수 제한 등)을 서버에서 검증하기 때문에 가능한 한 정확히 전달하는 것이 좋습니다.
- batchCount 가 30을 초과하면 예외 발생 (ImageMaximumBatchCountExceededException)
- size, totalSize 값이 정책 상한(MAX_IMAGE_SIZE, MAX_TOTAL_IMAGE_SIZE, MAX_VIDEO_SIZE)을 초과하면 업로드 불가

---

## FE 주의사항
- 반드시 Presigned URL을 사용해 업로드해야 함
- 이벤트 API 호출 시 Upload.id 배열 (uploadIds) 전달 필수
- images 필드 동작 규칙:
  - undefined → 기존 이미지 유지
  - [] → 모든 이미지 삭제
  - [URL…] → 기존 삭제 후 교체

