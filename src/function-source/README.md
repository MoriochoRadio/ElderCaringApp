# Firebase Cloud Functions

> Node 18 / firebase-functions v2.
> 심박 · 걸음의 LiveData → StatsData 자동 집계 트리거.

## 핵심 함수

| Trigger | 파일 | 동작 |
|---|---|---|
| `/USER/LiveData/heartRate` 쓰기 시 | `src/heartRateFunctions.js` | 심박수 통계 (`/USER/StatsData/heartRate/YYYY/MM/weekN/`) 자동 계산 |
| `/USER/LiveData/steps` 쓰기 시 | `src/stepsFunctions.js` | 걸음수 (움직임) 통계 자동 계산 |

→ 이 저장소에는 심박 · 걸음 함수 두 개만 있습니다. 수면 · 화장실 함수는 최종 보고서에 실려 있습니다.

## 빌드 / 배포

```bash
cd functions
npm install
firebase deploy --only functions
```

## `database.rules.json` — 학습 기록

```json
{ "rules": { ".read": false, ".write": false } }
```

학부 데모 단계 (학기 중) 에는 `read: true, write: true` 였습니다 (누구나 DB 전체 r/w 가능). GitHub push 전 `false/false` 로 차단했고, 그 사실을 학습 기록으로 그대로 남깁니다.

## 두 Firebase 프로젝트

본 코드는 두 Firebase 프로젝트를 가리킵니다:

- **`monitoring-a6b20`** — Android 앱 + 로드셀 · 걸음 · PIR 펌웨어 마지막 판 (LiveData 쓰기)
- **`wearable-e1302`** — 심박 펌웨어 마지막 판 + Cloud Functions (LiveData 를 읽어 StatsData 계산)

그래서 공개된 코드를 그대로 돌리면 한 곳으로 이어지지 않으며, 주소를 하나로 맞춰야 합니다.

학기 중간에 프로젝트가 둘로 분리된 이유는 기록에 남아 있지 않습니다.

## 의존성 (functions/package.json)

```json
{
  "engines": { "node": "18" },
  "dependencies": {
    "firebase-admin": "^12.6.0",
    "firebase-functions": "^6.0.1"
  }
}
```

## 외부 자격증명 (실제 배포 시)

- `serviceAccountKey.json` 은 본 레포에 포함되지 않습니다. 로컬 에뮬레이션 시 `index.js` 가 참조하므로 Firebase 콘솔에서 다운로드 필요.
- 배포 환경에서는 `admin.credential.applicationDefault()` 사용 → IAM 권한 기반.
