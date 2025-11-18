# 🛣️ 도로날씨 정보 API

기상청 CCTV 기반 실시간 도로날씨 정보를 제공하는 RESTful API 서버입니다.

## 📋 목차

- [기능](#기능)
- [기술 스택](#기술-스택)
- [설치 및 실행](#설치-및-실행)
- [API 엔드포인트](#api-엔드포인트)
- [환경 변수 설정](#환경-변수-설정)

## ✨ 기능

- ✅ 전국 고속도로 실시간 도로날씨 조회
- ✅ 노선별 날씨 정보 필터링
- ✅ 온도 범위 기반 검색
- ✅ 위험 구간 자동 감지 및 순위 제공
- ✅ 통계 데이터 제공 (평균 온도, 습도, 위험 구간 수)
- ✅ 위험도 자동 계산 (5단계)

## 🛠 기술 스택

- **Runtime**: Node.js
- **Framework**: Express.js
- **HTTP Client**: Axios
- **XML Parser**: xml2js
- **환경 변수**: dotenv

## 📦 설치 및 실행

### 1. 저장소 클론 또는 다운로드

```bash
cd road-weather-api
```

### 2. 의존성 설치

```bash
npm install
```

### 3. 환경 변수 설정

`.env.example` 파일을 복사하여 `.env` 파일을 만들고 API 키를 입력하세요.

```bash
cp .env.example .env
```

`.env` 파일 편집:
```
KMA_SERVICE_KEY=여기에_발급받은_API_키_입력
```

**API 키 발급 방법:**
1. [기상청 API Hub](https://apihub.kma.go.kr/) 접속
2. 회원가입 및 로그인
3. "CCTV 기반 도로날씨정보 조회" API 신청
4. 발급받은 서비스키 복사

### 4. 서버 실행

```bash
# 개발 모드 (nodemon 사용)
npm run dev

# 프로덕션 모드
npm start
```

서버가 `http://localhost:3000` 에서 실행됩니다.

## 📡 API 엔드포인트

### 1. 기본 정보

```http
GET /
```

서버 정보 및 사용 가능한 엔드포인트 목록을 반환합니다.

### 2. 전체 도로날씨 조회

```http
GET /api/road-weather/current
```

**Query Parameters:**
- `minTemp` (optional): 최소 온도 필터
- `maxTemp` (optional): 최대 온도 필터

**응답 예시:**
```json
{
  "success": true,
  "count": 5,
  "data": [
    {
      "routeCode": "10",
      "routeName": "경부고속도로",
      "location": "서울TG",
      "temperature": 5.2,
      "humidity": 65,
      "windSpeed": 3.5,
      "visibility": 800,
      "roadState": "정상"
    }
  ]
}
```

### 3. 노선별 도로날씨 조회

```http
GET /api/road-weather/current/:routeCode
```

**Path Parameters:**
- `routeCode`: 노선 코드 (예: 10, 15, 30)

**노선 코드 목록:**
- `10`: 경부고속도로
- `12`: 남해고속도로
- `15`: 서해안고속도로
- `25`: 중부고속도로
- `30`: 영동고속도로
- `35`: 중부내륙고속도로
- `45`: 중앙고속도로

**응답 예시:**
```json
{
  "success": true,
  "routeCode": "10",
  "count": 2,
  "data": [...]
}
```

### 4. 위험 구간 조회 (TOP 10)

```http
GET /api/road-weather/dangerous
```

위험도가 높은 상위 10개 구간을 반환합니다.

**응답 예시:**
```json
{
  "success": true,
  "count": 10,
  "data": [
    {
      "routeName": "영동고속도로",
      "location": "둔내IC",
      "temperature": -5.3,
      "dangerLevel": 5,
      "warnings": ["결빙 주의", "빙판길 주의"]
    }
  ]
}
```

### 5. 통계 정보

```http
GET /api/statistics/summary
```

전체 도로날씨 통계를 반환합니다.

**응답 예시:**
```json
{
  "success": true,
  "data": {
    "totalRoads": 150,
    "averageTemp": 5.2,
    "averageHumidity": 65.3,
    "dangerousCount": 12
  }
}
```

## 🎯 위험도 계산 기준

위험도는 1~5단계로 자동 계산됩니다:

- **온도**
  - ≤ -5°C: +2
  - ≤ 0°C: +1
  - ≥ 35°C: +1

- **습도**
  - ≥ 80%: +1

- **시정거리**
  - < 100m: +2
  - < 500m: +1

- **노면 상태**
  - 결빙/적설: +2
  - 습윤: +1

**위험도 단계:**
1. 안전
2. 보통
3. 주의
4. 경고
5. 위험

## 📁 프로젝트 구조

```
road-weather-api/
├── src/
│   ├── server.js              # 메인 서버 파일
│   ├── routes/
│   │   ├── weather.routes.js  # 날씨 관련 라우트
│   │   └── stats.routes.js    # 통계 관련 라우트
│   ├── controllers/
│   │   ├── weather.controller.js  # 날씨 컨트롤러
│   │   └── stats.controller.js    # 통계 컨트롤러
│   └── services/
│       └── weather.service.js     # 기상청 API 호출
├── package.json
├── .env.example
└── README.md
```

## 🐛 문제 해결

### API 키 오류
```
기상청 API 호출 실패: Request failed with status code 401
```
→ `.env` 파일의 `KMA_SERVICE_KEY`가 올바른지 확인하세요.

### CORS 오류
프론트엔드에서 API 호출 시 CORS 오류가 발생하면, `.env` 파일의 `CORS_ORIGIN`을 프론트엔드 주소로 변경하세요.

### 포트 충돌
```
Error: listen EADDRINUSE: address already in use :::3000
```
→ `.env` 파일에서 `PORT`를 변경하세요.

## 📄 라이선스

ISC

## 👤 개발자

백엔드 개발 포트폴리오 프로젝트

---

**참고:**
- 개발 모드에서는 API 호출 실패 시 샘플 데이터가 반환됩니다.
- 실제 운영 환경에서는 유효한 API 키가 필수입니다.
