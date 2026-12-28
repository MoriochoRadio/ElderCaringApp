<img src="docs/readme/banner.png" width="100%" alt="ElderCaringApp — 독거노인 건강 모니터링. 센서 4종을 앱에 연결, 무게 센서 회로와 펌웨어 제작, 통계 화면 3개 구현">

<div align="center">

![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white) ![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32_·_Arduino-00979D?logo=arduino&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB_·_Functions-DD2C00?logo=firebase&logoColor=white) ![Sensors](https://img.shields.io/badge/센서-4종-2B3038)

**한국어** | [English](README.en.md)

</div>

> [!IMPORTANT]
> 학부 수업 팀 프로젝트입니다. 2024년 12월 시연 시점의 코드를 그대로 보관한 저장소이고, 의료기기가 아니라 학습용 시제품입니다.

## 한눈에 보기

<table>
<tr><th width="110" align="left">기획 의도</th><td>떨어져 사는 보호자가 부모님의 하루를 앱으로 확인할 수 있게 하자</td></tr>
<tr><th align="left">기간 · 인원</th><td>2024.09.25 ~ 11.27 (9주) · 4인 팀 · 건양대학교 의료IT공학과 설계및프로젝트기본Ⅱ</td></tr>
<tr><th align="left">기술</th><td>Java(Android) · ESP32(Arduino) · 무게 센서(로드셀) · Firebase (Realtime Database · Functions)</td></tr>
<tr><th align="left">내 역할</th><td><b>ENG — 무게 센서(로드셀) 회로 · 펌웨어 · 통계 화면 3개 (심박 · 수면 · 움직임) · 통계 계산(Firebase Functions) · 중간 · 최종 발표</b></td></tr>
<tr><th align="left">주요 결과</th><td><b>센서 4종의 값이 Firebase를 거쳐 보호자 앱 그래프까지</b> 이어지는 시스템을 9주에 완성<br>가진 부품(반쪽 방식 로드셀 2개)만으로 <b>화장실에 앉은 시간을 재는 회로</b>를 만들어 연결</td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-하나">무엇을 하나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-결과와-한계">결과와 한계</a> ·
<a href="#5-리뷰">리뷰</a> ·
<a href="#코드와-실행">코드와 실행</a>
</p>

## 1. 왜 만들었나

혼자 사는 노인이 늘고 있지만, 떨어져 사는 보호자는 부모님이 지금 어떤 상태인지 알기 어렵습니다. 기존 제품을 조사해 보니 한쪽씩 아쉬운 점이 있었습니다.

| 문제 | 지금은 | 이 프로젝트는 |
|---|---|---|
| **착용 부담** | 스마트워치는 측정은 정확하지만 노인이 차고 조작하기 어려움 | 집 안에 둔 센서가 생활 속에서 재도록 함 |
| **측정 범위** | 노인용 돌봄 제품은 쓰기 쉽지만 재는 항목이 적음 | 심박 · 움직임 · 수면 · 화장실 사용 네 가지를 함께 측정 |
| **확인 방법** | 보호자가 전화하거나 찾아가야 상태를 앎 | 보호자가 앱에서 오늘 · 주 · 월 · 년 단위 통계를 확인 |

## 2. 무엇을 하나

센서 네 개가 각각 한 가지를 재고, 그 값이 보호자 앱의 통계 화면으로 이어집니다.

<img src="docs/readme/sensors.png" width="100%" alt="왼쪽은 센서를 넣어 만든 기기 사진. 오른쪽은 센서, 재는 것, 보호자 앱 화면의 대응. 심박 센서 MAX30102는 심박수를 재어 심박수 통계로, 자이로 센서 MPU-6050은 걸음 수를 재어 움직임 통계로, PIR 센서 HC-SR501은 수면 시간을 재어 수면 통계로, 무게 센서 로드셀과 HX711은 화장실에 앉은 시간을 재어 화장실 통계로 이어진다">

<img src="docs/readme/screens.png" width="100%" alt="심박수 통계 화면 네 장. 오늘은 시간별, 주는 일별, 월은 주별, 년은 월별 막대그래프이고 아래에 최고, 평균, 최저가 나온다. 오른쪽에 화면 구성 설명: 단위 고르기, 날짜 옮기기, 막대그래프, 요약 숫자">

<p align="center"><sub>내가 만든 통계 화면 3개(심박 · 수면 · 움직임) 중 심박수 화면 (발표 자료)</sub></p>

## 3. 어떻게 만들었나

센서마다 ESP32 보드를 하나씩 두어 Wi-Fi로 Firebase에 값을 올리고, 앱은 Firebase에 쌓인 통계를 읽어 그래프로 보여 줍니다. 그중 내가 맡은 부분은 아래와 같습니다.

```mermaid
flowchart LR
    subgraph HW[센서 · ESP32 보드]
        L[무게 센서 · 로드셀<br/>회로 · 펌웨어]
        O[심박 · 자이로 · PIR<br/>센서 펌웨어]
    end
    L --> LD[(Firebase<br/>LiveData)]
    O --> LD
    LD --> FN[Firebase Functions<br/>심박 · 걸음 통계 계산]
    FN --> SD[(Firebase<br/>StatsData)]
    SD --> S1[통계 화면 3개<br/>심박 · 수면 · 움직임]
    SD --> S2[화장실 통계 화면]
    SD --> A[전체 통계 화면<br/>메인 · 로그인 화면]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class L,FN,S1 mine
    class S2 shared
    class O,A,LD,SD plain
    style HW fill:#F6F7F9,stroke:#C9CDD3,color:#2B3038
```

<p align="center"><sub>빨간 굵은 테두리 = 내가 맡은 부분 · 빨간 점선 = 팀원과 함께 한 부분 · 회색 = 팀원이 맡은 부분과 저장소</sub></p>

**내가 한 일**

- **무게 센서(로드셀) 회로 · 펌웨어** — 로드셀 2개와 증폭기(HX711), ESP32를 연결하는 회로를 납땜해 만들고, 앉은 시간을 재서 Firebase에 올리는 펌웨어를 짰습니다.
- **통계 화면 3개** — 심박 · 수면 · 움직임 화면의 화면 배치와 Firebase 값 읽기, 그래프 그리기를 만들었습니다. 화장실 통계 화면은 팀원과 함께 만들었습니다.
- **통계 계산을 Firebase Functions로** — 보드에서 통계까지 내면 코드가 길어지고 메모리를 많이 써서, 심박 · 걸음 값이 들어올 때마다 Functions가 통계를 계산하도록 제안하고 만들었습니다.
- **발표 · 문서** — 중간 · 최종 발표를 맡았고, 로드셀 연결과 통계 화면 3개의 매뉴얼 4개를 썼습니다.

<img src="docs/readme/loadcell.png" width="100%" alt="왼쪽은 로드셀 2개, 증폭기 HX711, ESP32를 연결한 회로 사진. 오른쪽은 네 단계. 1 반쪽 방식 로드셀 2개를 한 벌로 이어 납땜. 2 약한 신호를 HX711로 증폭해 ESP32로. 3 15초 이상 앉아 있어야 사용으로 인정. 4 일어나면 앉은 시간을 Firebase에 기록. 가진 부품만으로 앉은 시간 측정에 성공">

<p align="center"><sub>무게 센서(로드셀) — 가진 부품 2개를 이어 앉은 시간을 쟀습니다.</sub></p>

<table>
<tr><th width="70" align="left">상황</th><td>학교에 있던 로드셀은 여러 개를 묶어야 무게를 잴 수 있는 반쪽 방식(하프 브리지)이었는데, 2개뿐이었습니다.</td></tr>
<tr><th align="left">한 일</th><td>연결 방법을 찾아 2개를 한 벌처럼 이어 납땜하고, 증폭기를 거쳐 ESP32에 연결했습니다. 옷이 잠깐 닿는 것까지 기록되지 않도록 15초 이상 앉아 있을 때만 화장실 사용으로 인정했습니다.</td></tr>
<tr><th align="left">결과</th><td><b>앉았다 일어나면 앉은 시간이 Firebase에 기록</b>됐습니다. 다만 두 로드셀에 같은 무게가 실리면 신호가 서로 지워지는 한계가 남았습니다.</td></tr>
</table>

## 4. 결과와 한계

| 항목 | 결과 |
|---|---|
| 시스템 | 센서 4종 → Firebase → Android 앱까지 연결하고 **시연 영상**으로 남김 (최종 발표 2024.12.10) |
| 무게 센서 | 반쪽 방식 로드셀 2개로 **앉은 시간 측정**, 15초 기준으로 잘못된 기록을 걸러 냄 |
| 통계 화면 | 심박 · 수면 · 움직임 3개 화면에서 **오늘 · 주 · 월 · 년** 단위 그래프와 최고 · 평균 · 최저 표시 |
| 통계 계산 | 심박 · 걸음 통계를 보드 대신 Firebase Functions가 계산 → 앱은 Functions가 저장한 통계를 읽어 그래프로 보여 줌 |
| 문서 | 최종 보고서 252쪽 · 발표 자료 51장 · 내가 쓴 매뉴얼 4개 |

> [!WARNING]
> **한계** — 무게 센서는 실제 무게(kg)로 보정하지 않고 값의 변화로만 앉았는지 판단합니다. 이상 징후가 있을 때 보호자에게 알림을 보내는 기능과 노인이 쓰기 쉬운 화면은 만들지 못했습니다. 측정 정확도를 검증한 것이 아니라, 센서에서 앱까지 이어지는 흐름을 만들어 본 시제품입니다.

## 5. 리뷰

통계 계산을 ESP32 대신 Firebase Functions로 옮기며, **어디서 처리할지 정하는 것도 설계**임을 알게 되었습니다.

**다시 한다면** 무게 센서를 실제 무게로 보정하고, 이상 징후가 있을 때 보호자에게 알림이 가도록 만들겠습니다.

## 코드와 실행

| 위치 | 내용 |
|---|---|
| [`src/firmware/`](src/firmware/) | 센서별 ESP32 펌웨어 (Arduino) — 로드셀은 `loadcell.v.2.0.0.ino` |
| [`src/android/`](src/android/) | Android 앱 (Java) — 통계 화면은 `activity_*_statistics.java` |
| [`src/function-source/`](src/function-source/) | 통계를 계산하는 Firebase Functions (JavaScript) |

2024년 12월 시연 시점의 코드이고, Firebase 키와 Wi-Fi 정보는 자리표시자로 바꿔 두었습니다. 실행하려면 본인 Firebase 프로젝트와 센서 · 보드가 필요하며, 순서는 [Android 빌드 안내](src/android/README.md)와 [펌웨어 안내](src/firmware/README.md)에 있습니다.

## 더 보기

| 문서 | 내용 |
|---|---|
| [프로젝트&nbsp;기록&nbsp;전체](docs/프로젝트_기록.md) | 이전 README 전체 (시장 조사 · 기술 선택 Q&A · 시스템 구조 · 일정 · 참고 자료) |
| [시연&nbsp;영상](assets/videos/demo_video.mp4) | 53초 |
| [최종&nbsp;보고서](docs/final_report_redacted.pdf) · [발표&nbsp;자료](docs/presentation_final_redacted.pptx) | 보고서 252쪽 · 발표 51장 |
| [매뉴얼&nbsp;4개](docs/manuals/) | 로드셀 연결과 설정 · 통계 화면 3개 |

## 팀

| 역할 | 맡은 일 |
|---|---|
| **ENG 김태경** | **무게 센서(로드셀) 회로 · 펌웨어, 통계 화면 3개, 통계 계산(Firebase Functions), 중간 · 최종 발표** |
| 팀원 3명 (PM · QA · CM) | 심박 · 자이로 · PIR 센서 펌웨어, 로그인 · 메인 · 전체 통계 화면 |
| 함께 | 화장실 통계 화면, Firebase 초기 설정 |
