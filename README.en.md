<img src="docs/readme/banner_en.png" width="100%" alt="ElderCaringApp — health monitoring for seniors living alone. 4 sensors connected to the app, load cell circuit and firmware, 3 statistics screens">

<div align="center">

![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white) ![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32_·_Arduino-00979D?logo=arduino&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB_·_Functions-DD2C00?logo=firebase&logoColor=white) ![Sensors](https://img.shields.io/badge/Sensors-4-2B3038)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> An undergraduate course team project. This repository keeps the code as it was at the December 2024 demo, and it is a learning prototype, not a medical device.

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>Let a guardian who lives apart check a parent's day in an app</td></tr>
<tr><th align="left">Period · Team</th><td>Sep 25 – Nov 27, 2024 (9 weeks) · team of 4 · Konyang University, Dept. of Medical IT Engineering, Design and Project Basics II</td></tr>
<tr><th align="left">Stack</th><td>Java (Android) · ESP32 (Arduino) · load cell (weight sensor) · Firebase (Realtime Database · Functions)</td></tr>
<tr><th align="left">My role</th><td><b>ENG — load cell circuit · firmware · 3 statistics screens (heart rate · sleep · movement) · statistics calculation (Firebase Functions) · midterm · final presentations</b></td></tr>
<tr><th align="left">Key results</th><td>Completed, in 9 weeks, a system where <b>values from 4 sensors go through Firebase to graphs in the guardian's app</b><br>Built and connected <b>a circuit that measures time seated on the toilet</b> with only the parts on hand (2 half-bridge load cells)</td></tr>
</table>

<p align="center">
<a href="#1-why-we-built-it">Why we built it</a> ·
<a href="#2-what-it-does">What it does</a> ·
<a href="#3-how-we-built-it">How we built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#code-and-running-it">Code and running it</a>
</p>

## 1. Why we built it

More seniors live alone, but a guardian who lives apart has little way of knowing how a parent is doing right now. When we surveyed existing products, each fell short on one side.

| Problem | Today | This project |
|---|---|---|
| **Wearing&nbsp;burden** | Smartwatches measure accurately but are hard for seniors to wear and operate | Sensors placed around the home measure during daily life |
| **What&nbsp;is&nbsp;measured** | Senior-care products are easy to use but measure few items | Measures heart rate · movement · sleep · toilet use together |
| **How&nbsp;to&nbsp;check** | The guardian has to call or visit to know | The guardian checks day · week · month · year statistics in the app |

## 2. What it does

Four sensors each measure one thing, and each value leads to a statistics screen in the guardian's app.

<img src="docs/readme/sensors_en.png" width="100%" alt="Left: photos of the devices built around the sensors. Right: sensor, what it measures, and the guardian app screen. The MAX30102 heart rate sensor measures heart rate for the heart rate statistics, the MPU-6050 gyro sensor measures step count for the movement statistics, the HC-SR501 PIR sensor measures sleep time for the sleep statistics, and the load cell with HX711 measures time seated on the toilet for the toilet statistics">

<img src="docs/readme/screens_en.png" width="100%" alt="Four heart rate statistics screens. Today is hourly, Week is daily, Month is weekly and Year is monthly bar graphs, with max, average and min below. On the right, the screen layout: pick a unit, move the date, bar graph, summary numbers">

<p align="center"><sub>The heart rate screen, one of the 3 statistics screens I built (heart rate · sleep · movement) — from the slides</sub></p>

## 3. How we built it

Each sensor has its own ESP32 board that uploads values to Firebase over Wi-Fi, and the app reads the statistics stored in Firebase and draws graphs. My part is shown below.

```mermaid
flowchart LR
    subgraph HW[Sensors · ESP32 boards]
        L[Load cell<br/>circuit · firmware]
        O[Heart rate · gyro · PIR<br/>sensor firmware]
    end
    L --> LD[(Firebase<br/>LiveData)]
    O --> LD
    LD --> FN[Firebase Functions<br/>heart rate · step statistics]
    FN --> SD[(Firebase<br/>StatsData)]
    SD --> S1[3 statistics screens<br/>heart rate · sleep · movement]
    SD --> S2[Toilet statistics screen]
    SD --> A[Overall statistics screen<br/>main · login screens]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class L,FN,S1 mine
    class S2 shared
    class O,A,LD,SD plain
    style HW fill:#F6F7F9,stroke:#C9CDD3,color:#2B3038
```

<p align="center"><sub>Thick red border = my part · dashed red = shared with teammates · gray = teammates' parts and storage</sub></p>

**What I did**

- **Load cell circuit · firmware** — I soldered a circuit connecting 2 load cells, an amplifier (HX711) and an ESP32, and wrote the firmware that measures sitting time and uploads it to Firebase.
- **3 statistics screens** — I built the layout, the reading of Firebase values and the graph drawing for the heart rate · sleep · movement screens. The toilet statistics screen was built together with teammates.
- **Statistics calculation moved to Firebase Functions** — Computing statistics on the board makes the code longer and uses more memory, so I proposed and built Functions that compute the statistics each time a heart rate · step value comes in.
- **Presentations · documents** — I gave the midterm · final presentations and wrote 4 manuals: load cell wiring and the 3 statistics screens.

<img src="docs/readme/loadcell_en.png" width="100%" alt="Left: a photo of the circuit connecting 2 load cells, the HX711 amplifier and an ESP32. Right: four steps. 1 Soldered 2 half-bridge load cells into one set. 2 Amplify the weak signal with HX711 for the ESP32. 3 Counts as use only after 15 seconds or more of sitting. 4 On standing up, record the sitting time to Firebase. Measured sitting time with only the parts on hand">

<p align="center"><sub>Load cell — joined the 2 parts on hand to measure sitting time.</sub></p>

<table>
<tr><th width="90" align="left">Situation</th><td>The load cells available at school were the half-bridge type, which needs several joined together to measure weight, and there were only 2.</td></tr>
<tr><th align="left">Action</th><td>I looked up how to wire them, soldered the 2 into one set, and connected them to the ESP32 through the amplifier. So that clothing briefly touching the sensor is not recorded, only sitting for 15 seconds or more counts as toilet use.</td></tr>
<tr><th align="left">Result</th><td><b>Sitting down and standing up recorded the sitting time in Firebase.</b> One limit remained: when the same weight rests on both load cells, the signals cancel out.</td></tr>
</table>

## 4. Results and limits

| Item | Result |
|---|---|
| System | 4 sensors → Firebase → Android app connected end to end, kept as a **demo video** (final presentation Dec 10, 2024) |
| Load cell | **Sitting time measured** with 2 half-bridge load cells; the 15-second rule filters out false records |
| Statistics screens | The heart rate · sleep · movement screens show **day · week · month · year** graphs with max · average · min |
| Statistics calculation | Firebase Functions compute the heart rate · step statistics instead of the board → the app reads the statistics Functions saved and draws the graphs |
| Documents | 252-page final report · 51 slides · 4 manuals written by me |

> [!WARNING]
> **Limits** — The load cell is not calibrated to actual weight (kg); it only judges sitting from the change in value. Alerts to the guardian on warning signs and a senior-friendly screen were not built. This is a prototype that connects sensors to an app end to end, not a verification of measurement accuracy.

## 5. Review

Moving the statistics calculation from the ESP32 to Firebase Functions, I learned that **deciding where to process something is also design**.

**If I did it again**, I would calibrate the load cell to actual weight and send the guardian an alert on warning signs.

## Code and running it

| Location | Contents |
|---|---|
| [`src/firmware/`](src/firmware/) | ESP32 firmware per sensor (Arduino) — the load cell is `loadcell.v.2.0.0.ino` |
| [`src/android/`](src/android/) | Android app (Java) — the statistics screens are `activity_*_statistics.java` |
| [`src/function-source/`](src/function-source/) | Firebase Functions that compute statistics (JavaScript) |

This is the code as of the December 2024 demo, with Firebase keys and Wi-Fi details replaced by placeholders. Running it needs your own Firebase project plus the sensors · boards; the steps are in the [Android build guide](src/android/README.md) and the [firmware guide](src/firmware/README.md) (both in Korean).

## More

| Document | Contents |
|---|---|
| [Full&nbsp;project&nbsp;notes](docs/project-notes.en.md) | The entire previous README (market research · technical choice Q&A · system structure · schedule · references) |
| [Demo&nbsp;video](assets/videos/demo_video.mp4) | 53 seconds |
| [Final&nbsp;report](docs/final_report_redacted.pdf) · [Slides](docs/presentation_final_redacted.pptx) | 252-page report · 51 slides (in Korean) |
| [4&nbsp;manuals](docs/manuals/) | Load cell wiring and setup · the 3 statistics screens (in Korean) |

## Team

| Role | Work |
|---|---|
| **ENG Taekyoung Kim** | **Load cell circuit · firmware, 3 statistics screens, statistics calculation (Firebase Functions), midterm · final presentations** |
| 3 teammates (PM · QA · CM) | Heart rate · gyro · PIR sensor firmware, login · main · overall statistics screens |
| Together | Toilet statistics screen, initial Firebase setup |
