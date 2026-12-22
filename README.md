<img src="docs/images/readme/character.png" alt="LeafLog 대표 캐릭터" width="112">

# 🌱 LeafLog | 초보 식집사를 위한 AI 반려식물 관리 앱

> 내 식물 사진을 **도트 캐릭터**로 만들어 정원에 들이고, 물주기·성장 기록을 남기고, 캐릭터와 **대화**하고, 잎에 이상이 생기면 **유사 사례를 근거로 상담**받는 React Native 앱. 모든 AI 기능을 **RTX 3060 12GB GPU 한 장**에서 동작하도록 설계했습니다.

![app](https://img.shields.io/badge/app-React%20Native%20(Expo)-blue)
![server](https://img.shields.io/badge/server-FastAPI%20on%20AWS%20EC2-green)
![ai](https://img.shields.io/badge/AI-SDXL%20·%20Qwen3.5%20·%20CLIP-orange)
![gpu](https://img.shields.io/badge/GPU-RTX%203060%2012GB%20×1-76B900)

**숙명여자대학교 인공지능공학부 졸업 프로젝트** · 3인 팀 · 2026.03 ~ 2026.10

## 시연 영상

**앱 시연 (1분 47초)** — 사진으로 식물을 등록해 도트 캐릭터를 만들고, 물주기 · 꾸미기 · 캐릭터 대화 · 병해충 상담(유사 사례 근거 표)까지 이어지는 흐름입니다. 대기 시간을 줄여 편집한 영상입니다.

https://github.com/user-attachments/assets/3844f6d5-5290-4061-aa24-7e9e01534610

**튜토리얼 (1분 5초)** — 캐릭터 "스파"가 홈, 정원, 개체탭의 버튼을 차례로 안내하고 물주기와 쓰다듬기를 직접 해 보게 합니다. 멈춘 화면은 줄이고 짧은 안내는 읽을 수 있게 늘려 편집한 영상입니다.

https://github.com/user-attachments/assets/470a41e3-cbc0-4864-beca-0e1e7f92fbc2


| 정원 | 쓰다듬기 · 애정도 | 페르소나 대화 | 병해충 상담 근거 |
| :-: | :-: | :-: | :-: |
| <img src="docs/images/readme/garden-list.jpg" width="200"> | <img src="docs/images/readme/pet-affection-up.jpg" width="200"> | <img src="docs/images/readme/persona-chat.jpg" width="200"> | <img src="docs/images/readme/consult-rag-result.jpg" width="200"> |

---

## 목차

1. [프로젝트 현황](#1-프로젝트-현황)
2. [배경과 목적](#2-배경과-목적)
3. [주요 기능](#3-주요-기능)
4. [사용 흐름](#4-사용-흐름)
5. [시스템 아키텍처](#5-시스템-아키텍처)
6. [기술 스택](#6-기술-스택)
7. [핵심 구현](#7-핵심-구현)
8. [데이터와 검증](#8-데이터와-검증)
9. [저장소 구조](#9-저장소-구조)
10. [실행 방법](#10-실행-방법)
11. [팀원 역할](#11-팀원-역할)
12. [한계와 향후 과제](#12-한계와-향후-과제)
13. [졸업논문과 참고문헌](#13-졸업논문과-참고문헌)

---

## 1. 프로젝트 현황

2026년 9월 학교 서버에서 **AWS(EC2 · RDS · S3 · SQS)로 운영 환경을 이전**했고, 2026년 10월 졸업심사에서 실기기로 시연했습니다.

| 영역 | 상태 |
| --- | --- |
| 식물 등록 | 이름 검색(부분일치 → 유사도 → 위키 표제어) · PlantNet 사진 종 식별 · 등록 중 이탈 후 이어하기 |
| 도트 캐릭터 | 사진 → 후보 3개 생성(약 3분 40초) · 백그라운드 진행 · 완료 알림 · 상태별 표정 합성 |
| 정원·관리 | 날씨 배경 · 대기질 아이콘 · 물주기 알림 · 쓰다듬기/애정도 · 캘린더 · 성장 일지 · 추모정원 |
| 환경 데이터 | 기온·습도·대기질 일/주/월 그래프 · ESP32-S3 토양 수분 센서 연동 |
| 페르소나 대화 | 8가지 성격 · 날씨/물주기 일정 반영 · 말투 위반 감지·재생성 |
| 병해충 상담 | CLIP + Qdrant Visual RAG · 근거 토글 · 상담 기록 저장 |
| 운영 | AWS EC2(FastAPI · Nginx HTTPS · Qdrant) · RDS PostgreSQL · S3 · SQS + 교내 GPU 작업자 |

> **2026-12 기준:** 졸업 후 교내 GPU 서버를 반납하여 GPU가 필요한 기능(캐릭터 생성 · 페르소나 대화 · 병해충 상담)은 현재 중지 상태입니다. 위 시연 영상은 운영 당시에 촬영했습니다. 관리 기능과 API 서버는 AWS에서 그대로 동작합니다.

---

## 2. 배경과 목적

농촌진흥청 조사(2024)에 따르면 성인의 **34%가 반려식물을 기르고**, 국내 반려식물 인구는 약 1,745만 명으로 추산됩니다.[^1] 하지만 초보 식집사에게는 다음이 어렵습니다.

- 물주기 · 햇빛 · 온도 · 습도처럼 **챙길 요소가 많아** 꾸준히 관리하기 어렵습니다.
- 잎의 반점이나 변색이 **병해충 때문인지, 과습 같은 환경 문제인지** 사진만으로 판단하기 어렵습니다.
- 기존 식물 앱은 정보 제공과 알림 중심이라, 식물에 **애착을 갖고 관리를 이어가게 하는 장치**가 부족합니다.

**LeafLog**는 관리 기능에 **캐릭터와의 교감**을 더해, 사용자가 식물을 "관리 대상"이 아니라 "함께 자라는 대상"으로 느끼게 하는 것을 목표로 합니다. AI 상담은 확정 진단을 내리는 대신, **답변에 쓴 유사 사례를 사용자가 직접 확인**할 수 있게 설계했습니다.

### 차별점

| | 일반 식물 관리 앱 | LeafLog |
| --- | --- | --- |
| 식물 표현 | 종 사진 · 아이콘 | **내 식물 사진으로 만든 도트 캐릭터** (같은 종도 개체별로 다름) |
| 상호작용 | 알림 | 쓰다듬기 · 애정도 · **실제 날씨·물주기 일정을 아는 캐릭터와 대화** |
| 병해충 상담 | 답변만 제시 | 답변 + **검색된 유사 사례(사진·원인·유사도) 근거 카드** |
| AI 인프라 | 상용 API 의존 | 오픈 모델을 **소비자용 GPU 한 장**에서 자체 서빙 |

---

## 3. 주요 기능

### ① 식물 등록 — 이름을 몰라도 사진 한 장으로

<table>
<tr><th width="200">종 검색 결과</th><th width="200">종 확인</th><td rowspan="2">

- 이름으로 검색하거나, 종을 모르면 사진을 올려 **PlantNet**으로 종 후보를 받습니다.
- `떡갈고무나무`처럼 유통명·오타로 검색해도 찾을 수 있도록 **3단계 검색**(부분일치 → pg_trgm 유사도 → 위키백과 표제어)을 적용했습니다.
- 사진을 올리는 순간 **캐릭터 생성이 백그라운드에서 시작**되고, 사용자는 그동안 이름·물주기 주기 등 정보를 입력합니다.

</td></tr>
<tr><td align="center"><img src="docs/images/readme/register-search-result.jpg" width="180"></td><td align="center"><img src="docs/images/readme/register-confirm.jpg" width="180"></td></tr>
</table>

### ② 도트 캐릭터 생성 — 내 식물을 닮은 후보 3개

<table>
<tr><th width="440">사진 등록 → 캐릭터 후보 선택</th><td rowspan="2">

- **SDXL + ControlNet Canny + LoRA**로 사진 속 잎과 화분의 윤곽을 유지한 도트 캐릭터를 만듭니다.
- 후보 3개 중 하나를 고르고 이름을 붙이면 정원에 들어옵니다.
- 생성은 약 3분 40초가 걸리며, 그동안 다른 화면을 쓸 수 있습니다. 앱을 닫아도 정원의 진행 카드나 완료 알림에서 **이어서 등록**할 수 있습니다.

</td></tr>
<tr><td align="center"><img src="docs/images/readme/register-character-candidates.png" width="420"></td></tr>
</table>

### ③ 홈 화면 — 오늘 돌볼 식물이 먼저

실시간 날씨에 따라 홈 배경이 바뀝니다.

| 맑음 | 흐림 | 비 | 눈 |
| :-: | :-: | :-: | :-: |
| <img src="docs/images/readme/weather-sunny.jpg" width="180"> | <img src="docs/images/readme/weather-cloudy.jpg" width="180"> | <img src="docs/images/readme/weather-rain.jpg" width="180"> | <img src="docs/images/readme/weather-snow.jpg" width="180"> |

<table>
<tr><th width="250">정원</th><td rowspan="2">

- 사용자 지역의 **실시간 날씨에 따라 홈 배경**이 바뀌고, **대기질 4단계는 도트 화분 아이콘**으로 표시합니다 (기상청 · 에어코리아, 15분 캐시).
- 캐릭터는 정원을 돌아다니며 거리에 따라 크기가 달라져 원근감을 줍니다. **물이 필요한 식물과 즐겨찾는 식물**을 앞쪽에 배치합니다.
- 정원 목록에서는 식물마다 애정도와 물주기가 지난 날짜를 한눈에 봅니다.

<table><tr><td align="center"><img src="apps/mobile/assets/icons/air_good_icon.png" width="40"><br><sub>좋음</sub></td><td align="center"><img src="apps/mobile/assets/icons/air_moderate_icon.png" width="40"><br><sub>보통</sub></td><td align="center"><img src="apps/mobile/assets/icons/air_bad_icon.png" width="40"><br><sub>나쁨</sub></td><td align="center"><img src="apps/mobile/assets/icons/air_veryBad_icon.png" width="40"><br><sub>매우나쁨</sub></td></tr></table>

</td></tr>
<tr><td align="center"><img src="docs/images/readme/garden-list.jpg" width="220"></td></tr>
</table>

### ④ 돌봄 기록 — 물주기부터 성장 일지까지

| 물주기 | 쓰다듬기 · 애정도 | 애정도 보상 · 꾸미기 |
| :-: | :-: | :-: |
| <img src="docs/images/readme/care-watering.jpg" width="220"> | <img src="docs/images/readme/care-affection-full.jpg" width="220"> | <img src="docs/images/readme/care-decorate.jpg" width="220"> |
| **캘린더 · 성장 일지** | **센서 데이터** | **돌보기 정보** |
| <img src="docs/images/readme/care-calendar.jpg" width="220"> | <img src="docs/images/readme/care-sensor.jpg" width="220"> | <img src="docs/images/readme/care-info.jpg" width="220"> |

- 물주기 주기와 알림, 물주기·영양제·분갈이 기록, 사진 기반 **성장 일지**를 캘린더로 관리합니다.
- 캐릭터를 **쓰다듬으면 표정이 바뀌고 애정도가 오르며**, 단계에 따라 배경과 꾸미기 아이템이 열립니다.
- **센서 데이터 탭**에서 기온·습도·대기질과 **토양 수분 센서(ESP32-S3)** 값을 일/주/월 그래프로 보고, 종별 적정 범위를 벗어나면 `추워요` · `목말라요` 같은 태그로 요약합니다.
- 종별 물주기·광량·온도 가이드, 반려동물 독성 정보, 튜토리얼, 식물이 죽었을 때 기록을 남기는 **추모정원**도 제공합니다.

### ⑤ 페르소나 대화 — 내 식물의 성격으로 말하는 캐릭터

| 개체 화면 말풍선 | 대화 — "뭐하고 있었어?" | 대화 — "나 할 일이 너무 많아" |
| :-: | :-: | :-: |
| <img src="docs/images/readme/character-bubble.jpg" width="220"> | <img src="docs/images/readme/persona-chat.jpg" width="220"> | <img src="docs/images/readme/persona-chat-2.jpg" width="220"> |

- **햇살형 · 새침형 · 느긋형 · 소심형 · 현자형 · 장난꾸러기형 · 성실형 · 몽상가형** 중 하나를 고릅니다. 위 대화는 감성적이고 조용한 **몽상가형** 캐릭터 '스파'입니다.
- 캐릭터는 정해진 말투로 대화하면서 **오늘 날씨, 대기질, 다음 물주기까지 남은 일수**를 반영합니다.
- 개체 화면의 말풍선은 LLM을 부르지 않고 성격별로 미리 쓴 대사에서 골라 보여 줘서, 기다림 없이 캐릭터의 성격이 드러납니다.
- 병해충 질문에는 원인을 단정하지 않고 상담 탭으로 안내합니다.

같은 캐릭터라도 고른 성격에 따라 첫 대사가 달라집니다.

| 햇살형 | 새침형 | 소심형 | 현자형 |
| :-: | :-: | :-: | :-: |
| <img src="docs/images/readme/persona-sunny.jpg" width="180"> | <img src="docs/images/readme/persona-tsundere.jpg" width="180"> | <img src="docs/images/readme/persona-timid.jpg" width="180"> | <img src="docs/images/readme/persona-sage.jpg" width="180"> |

### ⑥ 병해충 상담 — 답변의 근거를 직접 확인

<table>
<tr><th width="200">상담 답변</th><th width="200">RAG 근거</th><td rowspan="2">

- 잎 사진과 질문을 보내고 증상 부위를 고르면, **유사한 병해충 사례를 검색(Visual RAG)** 해 가능한 원인 2~3가지와 확인할 점, 조치를 안내합니다.
- 답변 아래 **RAG 검색 결과**에서 AI가 참고한 사례의 사진 · 종 · 부위 · 증상 · 원인 · 유사도를 내 사진과 비교할 수 있습니다.
- 상담 기록은 저장되어 나중에 다시 열어볼 수 있습니다.

</td></tr>
<tr><td align="center"><img src="docs/images/readme/consult-answer.jpg" width="180"></td><td align="center"><img src="docs/images/readme/consult-rag-result.jpg" width="180"></td></tr>
</table>

---

## 4. 사용 흐름

```mermaid
flowchart LR
    A["📷 식물 사진 등록"] --> B["🔎 종 검색 · 식별<br/>(이름 검색 / PlantNet)"]
    A -.백그라운드.-> G["🎨 캐릭터 후보 3개 생성"]
    B --> C["📝 개체 정보 입력<br/>(물주기 주기 · 위치)"]
    C --> D["🪴 후보 선택 · 이름 붙이기"]
    G -.완료 알림.-> D
    D --> H["🏡 정원 홈"]
    H --> I["💧 물주기 · 일지 · 캘린더"]
    H --> J["💬 페르소나 대화"]
    H --> K["🩺 병해충 상담"]
    H --> L["📈 센서 데이터"]
```

등록은 **사진 → 종 선택 → 정보 입력 → 캐릭터 선택·이름** 순서이며, 약 3분 40초 걸리는 캐릭터 생성은 정보를 입력하는 동안 병행됩니다.

---

## 5. 시스템 아키텍처

```mermaid
flowchart TD
    app["📱 모바일 앱<br/>React Native · Expo"]
    sensor["🌡️ 토양 수분 센서<br/>ESP32-S3"]
    ext["외부 API<br/>PlantNet · 농사로 · 기상청 · 에어코리아"]
    subgraph aws["AWS"]
        api["FastAPI<br/>EC2 · Nginx HTTPS"]
        db[("RDS PostgreSQL<br/>사용자 · 식물 · 기록")]
        s3[("S3<br/>식물 사진 · 캐릭터")]
        vec[("Qdrant<br/>EC2 내부 · 병해충 사례 벡터")]
        sqs["SQS<br/>캐릭터 생성 작업 큐"]
    end
    subgraph gpu["교내 GPU 서버 · RTX 3060 12GB"]
        worker["생성 작업자<br/>Forge · SDXL + LoRA"]
        llm["Ollama · Qwen3.5-9B 4-bit<br/>대화 · 상담"]
        clip["CLIP ViT-L/14<br/>이미지 임베딩"]
    end
    app <--> api
    sensor -->|Wi-Fi| api
    api --- ext
    api --- db
    api --- s3
    api --- vec
    api -->|작업 등록| sqs
    sqs -->|작업 수신| worker
    api <-->|Tailscale VPN| llm
    api <-->|Tailscale VPN| clip
```

- **API 서버(AWS)** 가 앱의 유일한 접점입니다. 외부 API 키와 GPU 서버 주소는 서버에만 있습니다.
- **Qdrant**는 EC2 안의 Docker 컨테이너로 실행하고 루프백(127.0.0.1)에서만 접근하게 해 외부에 노출하지 않습니다.
- **GPU 서버**는 Tailscale VPN으로 EC2와 연결됩니다. 캐릭터 생성은 SQS 큐로 비동기 처리하고, 대화·상담은 Ollama를 직접 호출합니다.

---

## 6. 기술 스택

| 구분 | 기술 | 용도 |
| --- | --- | --- |
| 모바일 | React Native, Expo, TypeScript, Expo Router | 등록 · 정원 · 관리 · 대화 · 상담 UI |
| 서버 | Python, FastAPI, SQLAlchemy | 인증 · 식물/기록 API · AI 작업 관리 |
| 데이터베이스 | PostgreSQL (Amazon RDS), pg_trgm | 사용자 · 식물 · 돌봄 기록 · 종 마스터 · 상담 기록 |
| 벡터 DB | Qdrant (EC2 Docker) | 병해충 사례 이미지 벡터 검색 |
| 클라우드 | Amazon EC2, RDS, S3, SQS, Nginx | API 운영 · 이미지 저장 · 생성 작업 큐 |
| 이미지 생성 | SDXL (Pixel Art Diffusion XL), ControlNet Canny, LoRA, SD WebUI Forge | 식물 사진 → 도트 캐릭터 |
| 이미지 처리 | BiRefNet, ISNet, OpenCV | 배경 제거 · 표정 제거 · 표정 좌표 계산 |
| LLM | Qwen3.5-9B (4-bit), Ollama | 페르소나 대화 · 병해충 상담 (멀티모달) |
| 임베딩 | CLIP ViT-L/14 | 사진 → 768차원 벡터 |
| 외부 데이터 | PlantNet, 농사로 OpenAPI, 기상청, 에어코리아, Wikimedia Commons | 종 식별 · 관리 정보 · 날씨 · 대기질 · 종 이미지 |
| 하드웨어 | ESP32-S3 DevKitC-1, 토양 수분 센서 | 화분 토양 수분 측정 |
| 네트워크 | Tailscale | AWS ↔ 교내 GPU 서버 사설 연결 |

---

## 7. 핵심 구현

### 7-1. 12GB GPU 한 장에서 모든 AI 기능 서빙

초기에는 클라우드 GPU(RunPod)를 썼지만 GPU 할당이 반복적으로 실패해, 시연 안정성을 위해 **교내 RTX 3060 12GB 한 장**을 최종 추론 환경으로 확정했습니다. 이에 맞춰 세 가지를 결정했습니다.

| 문제 | 결정 |
| --- | --- |
| 상담용 멀티모달 LLM + 대화용 텍스트 LLM을 12GB에 함께 올릴 수 없음 | 멀티모달 모델이 텍스트 대화도 할 수 있다는 점에 착안해 **Qwen3.5-9B 4-bit 하나로 통합** |
| FLUX.1 Kontext(약 12B, 가중치 23.8GB)는 12GB에서 안정적으로 구동 불가 | **SDXL 기반 Pixel Art Diffusion XL**(6.94GB)로 전환하고 LoRA로 화풍 학습 |
| 이미지 생성 시 VRAM 최대 12.09GB 사용 → LLM과 동시 적재 불가 | **SQS 작업 큐 + GPU 잠금**: 작업자가 Ollama 중지 → Forge 생성 → Forge 종료 → Ollama 재시작 |

모델 전환은 서버에서 자동으로 처리되어 사용자는 별도 조작이 필요 없습니다. 생성 중 LLM이 멈춘 동안에도 캐릭터 말풍선은 **미리 작성한 페르소나별 기본 대사**로 표시해 상호작용이 끊기지 않게 했습니다.

### 7-2. 도트 캐릭터 생성 파이프라인

```mermaid
flowchart LR
    A["① 입력 전처리<br/>BiRefNet 배경 제거"] --> B["② 도트 캐릭터 생성<br/>SDXL img2img<br/>+ ControlNet Canny + LoRA"]
    B --> C["③ 후처리<br/>ISNet 배경 제거<br/>OpenCV 표정 제거"]
    C --> D["④ 후보 3개<br/>상태별 표정 레이어 합성"]
```

| 303쌍 | 약 3분 40초 | GPU 1장 |
| :-: | :-: | :-: |
| 직접 제작한 LoRA 학습 데이터<br/>(식물 사진 + 대응 캐릭터 이미지) | 후보 3개 생성 시간<br/>(약 30분에서 단축) | RTX 3060 12GB에서<br/>이미지 생성과 Qwen 추론을 순차 실행 |

| 단계 | 구현 |
| --- | --- |
| ① 입력 전처리 | 촬영 방향 보정 → **BiRefNet** 2단계 분할(전경 위치 탐색 후 재분할) + 알파 매팅 → 1024×1024 흰 배경 중앙 배치 |
| ② 캐릭터 생성 | **SDXL img2img** + **ControlNet Canny**(weight 0.45, 전반부만 적용)로 윤곽 유지 + **LoRA**(트리거 `plantpet_sprite`)로 화풍 적용. 시드를 바꿔 후보 3개 |
| ③ 후처리 | **ISNet** 배경 제거 → **OpenCV**로 눈 쌍 검출(실패 시 볼터치로 추정) → **Telea 인페인팅**으로 기존 얼굴 제거 → 화분 폭 기준 표정 좌표 계산 |
| ④ 표정 합성 | 얼굴 없는 투명 PNG + 표정 좌표를 저장하고, 앱이 물주기 시기 · 건강 · 쓰다듬기 상태에 맞는 **표정 레이어를 겹쳐 표시** → 상태가 바뀌어도 재생성 불필요 |

**LoRA 학습:** 식물 사진–도트 캐릭터 **303쌍**을 직접 제작해 학습했습니다 (Kohya, rank/alpha 64/64, 1024px, epoch 6, Adafactor, H100에서 학습).
**생성 시간:** 추론 스텝 축소(25→20), 배경 제거 세션 메모리 해제, 모델 전환 순서 최적화로 후보 3개 생성을 **약 30분 → 약 3분 40초**로 줄였습니다. 후처리에 실패한 후보는 다른 시드로 재생성하되 최대 6회로 제한합니다.

[캐릭터 생성 코드](apps/api/app/character_generation.py) · [GPU 작업자](apps/api/app/ai_worker.py) · [학습·추론 기록](ai/character-generation) · [등록 이탈·복귀 QA](docs/registration-recovery-qa.md)

### 7-3. 페르소나 대화 — 프롬프트 설계와 응답 보정

시스템 프롬프트를 세 계층으로 구성했습니다.

| 계층 | 내용 |
| --- | --- |
| 공통 프롬프트 | 최우선 규칙(반말 유지 · 1~2문장 · 제공된 수치 임의 변경 금지), 역할, 대화 원칙, 상상 표현과 사실 정보 구분 |
| 페르소나별 프롬프트 | 성격 · 관심사 · 말투 · 행동 원칙 + few-shot 대화 예시 6~10쌍 (어미만 다른 캐릭터가 되지 않도록) |
| 상황 정보 (동적 주입) | 식물 이름 · 종, 날씨 · 대기질 **범주**, 물주기까지 남은 일수, 최근 5턴 대화 |

세 계층에 현재 사용자 입력을 더해 **Qwen3.5-9B (4-bit)** 에 넘기면, 캐릭터가 1~2문장으로 답합니다.

<details>
<summary><b>few-shot 예시 — 성실형</b></summary>

| 사용자 | 캐릭터 |
| --- | --- |
| 나 오늘 좀 바빴어. | 고생 많았어!! 그래도 나 돌봐주는 건 챙겨줘. |
| 잎에 반점이 생겼어. | 지금 정보만으로 원인을 정하긴 어려워. 병해충 탭에서 증상을 하나씩 확인해보자. |
| 나갈까 말까 고민중이야. | 오늘 날씨면 나가도 괜찮을 것 같아. 다녀와서 물주기만 잊지 마! |

</details>

**틀리면 안 되는 값은 코드가 계산합니다.** 시험 중 모델이 "2일 남음"을 "내일"로 바꾸는 문제가 있어 남은 일수는 서버에서 계산해 그대로 전달하고, 날씨는 수치 대신 `맑음` · `나쁨` 같은 범주만 넘겨 수치를 지어내지 않게 했습니다.

**4-bit 모델의 규칙 위반을 3단계로 막습니다.**

```python
for attempt in range(3):
    temp = 0.6 if attempt == 0 else 0.3      # 재시도 시 temperature 하향
    answer = qwen(messages, temp)
    if not detect_violations(answer):        # 존댓말 · 한자 · 영어 · 이모지 정규식 검사
        return answer
return sanitize(answer)                       # 반말로 보정, 문장이 훼손되면 안전 문구로 대체
```

[대화 API](apps/api/app/persona_chat.py) · [페르소나 프롬프트](ai/persona-chat/prompts)

### 7-4. Visual RAG 병해충 상담

<p align="center"><img src="docs/images/readme/diagnosis-rag-flow.png" alt="Visual RAG 병해충 상담 흐름" width="700"></p>

**검색 순서** — 유사도 컷오프(실내식물 0.75, 농작물 0.80) 미만은 제외하고 아래 순서로 최대 5건을 채웁니다. 각 단계 안에서는 사용자가 고른 증상 부위와 같은 사례를 우선합니다.

1. **같은 종의 사례** — 한 원인이 결과를 독점하지 않도록 원인별 최고 유사도 1건만 남깁니다.
2. **다른 실내식물 사례** — 종과 관계없이 유사한 증상
3. **농작물 사례** — 다른 숙주의 병징이므로 원인별 신뢰도 가중치(0.5~0.9)를 곱해 순위를 정합니다. 가중치는 순위에만 쓰고, 사용자와 LLM에게는 **원래 코사인 유사도**를 보여줍니다.

**답변 형식** — 확정 진단 대신 *현재 상태 요약 → 가능성 높은 원인 2~3가지 → 확인할 점 → 조치 → 주의할 점* 순서로 안내하고, 유사 사례를 맹신하지 않도록 지시했습니다. 사진 없이 질문하면 검색을 생략하고 텍스트로만 상담합니다.

**구축과 서빙 분리** — 이미지가 있는 교내 PC에서 CLIP 임베딩을 만들어 JSONL로 저장 → Tailscale로 EC2에 전송 → EC2에서 Qdrant에 적재합니다. 덕분에 EC2에는 PyTorch 없이 가벼운 패키지만 설치하면 됩니다. 농작물 사례는 원본 이미지를 저장하지 않고 벡터와 메타데이터만 보관해 클라우드 저장 비용을 줄였습니다.

[상담 API](apps/api/app/diagnosis.py) · [RAG 구축 스크립트](ai/diagnosis/scripts) · [근거 카드 UI](apps/mobile/src/components/RagResultTable.jsx)

### 7-5. 종 마스터와 한글 검색

런타임에 외부 API를 부르지 않도록, 4개 공공 소스를 **배치로 병합해 `plant_species` 마스터 테이블**을 미리 채웁니다.

| 소스 | 담당 정보 |
| --- | --- |
| 농사로(농촌진흥청) OpenAPI | 광원 · 물주기 · 온습도 · 난이도 |
| 산림청 식물 자료 | 크기 · 개화기 · 결실기 |
| 국가생물종지식정보(nature.go.kr) | 국명 · 영문명 · 학명 · 과 |
| ASPCA | 반려동물(고양이 · 개) 독성 |

검색은 결과가 없을 때만 단계적으로 넓힙니다: **① 이름·별칭 부분일치 → ② pg_trgm 유사도(오타·표기 변형) → ③ 위키백과 표제어로 학명 확인 후 재조회**. ③에서 맞춘 검색어는 별칭 테이블에 저장해 다음부터 ①에서 바로 찾습니다.

[적재 스크립트](apps/api/scripts/ingest) · [DB 스키마](docs/database-schema.sql)

### 7-6. 환경 데이터와 토양 수분 센서

- 회원가입 시 GPS 좌표를 **229개 시·군·구** 매핑 테이블과 비교해 지역을 정하고, DB에는 좌표 대신 행정구역 이름만 저장합니다.
- 기상청 초단기실황 · 에어코리아 호출에 **15분 캐시**를 두고, 대기질 조회가 실패해도 날씨는 표시되도록 부분 실패를 허용합니다.
- 주/월 그래프는 기상청 ASOS 일자료를 사용합니다.
- 토양 수분은 **센서 → ESP32-S3 → Wi-Fi → API → 앱** 경로로 전달됩니다.

[센서 펌웨어](apps/firmware/soil-sensor) · [센서 데이터 화면](apps/mobile/src/screens/SensorDataScreen.jsx)

<p align="center"><img src="docs/images/readme/soil-sensor.jpg" alt="화분에 꽂은 토양 수분 센서" width="360"></p>

---

## 8. 데이터와 검증

### 병해충 검색 데이터 — 3,215장 · 원인 23개

실내식물 병해충 이미지는 공개 데이터셋에서 거의 구할 수 없어, **팀이 직접 수집·라벨링한 실내식물 사진을 주 데이터**로, AI-Hub 농작물 데이터를 **보완 데이터**로 썼습니다.

| 데이터 | 식물 종 | 이미지 | 원인 |
| --- | --- | ---: | ---: |
| 실내식물 (직접 수집 · 라벨링) | 국내 인기 실내식물 86종 | 221장 | 15개 |
| AI-Hub 농작물 병해충 (2개 데이터셋)[^2][^3] | 토마토 · 딸기 · 고추 · 시설포도 · 오이 · 파프리카 · 레몬 · 무화과 · 한라봉 · 올리브 (10종) | 2,994장 | 13개 |
| **합계** | **96종** | **3,215장** | **23개** |

- 실내식물 사진은 식물 커뮤니티(46%) · 개인 블로그(37%) · 뉴스/정보 사이트(17%)에서 수집하고, 출처 URL과 함께 **종 · 증상군 · 추정 원인 · 부위**를 직접 라벨링했습니다.
- AI-Hub 원본 38,097장을 그대로 쓰면 검색 결과가 농작물로 쏠리므로, **종 × 원인 조합마다 최대 100장**으로 층화 추출했습니다.
- 실내식물과 농작물은 별도 Qdrant 컬렉션에 저장하고 `domain` 값으로 출처를 구분합니다.

| 범위 | 원인 |
| --- | --- |
| 실내식물에만 (10) | 깍지벌레, 진딧물, 갈색무늬병, 과습, 뿌리파리, 잎마름병, 광 과다, 세균성 점무늬병, 진드기, 가루이 |
| 공통 (5) | 흰가루병, 탄저병, 총채벌레, 응애벌레, 일소현상 |
| 농작물에만 (8) | 다량원소 결핍, 잿빛곰팡이병, 노균병, 냉해피해, 귤굴나방, 점무늬병, 그을음병, 궤양병 |

### 검증 결과

| 항목 | 조건 | 결과 |
| --- | --- | --- |
| **CLIP 검색 품질** (kNN purity@5) | 실내식물 221장 · 원인 15개, 추가 학습 없음 | **0.458** — 무작위 기준선 0.096의 **약 4.8배** |
| 증상 부위 크롭 시 | 같은 조건 | 0.488 (실서비스 입력과 맞추기 위해 원본 이미지로 인덱스 구성) |
| **캐릭터 생성 시간** | RTX 3060 12GB, 후보 3개 | 약 30분 → **약 3분 40초** |
| **생성 시 VRAM** | 같은 GPU | 최대 약 12.09GB / 12.29GB → LLM과 순차 실행 필요 확인 |

kNN purity는 임베딩 공간에서 같은 원인의 사례가 얼마나 가까이 모이는지를 나타낼 뿐, 상담 답변의 진단 정확도를 뜻하지는 않습니다. 원인별 purity 편차를 확인해 품질이 낮은 원인의 데이터를 우선 보강했습니다.

[검색 평가 코드](ai/diagnosis/scripts/05_eval_retrieval.py) · [API 테스트](apps/api/tests) · [모바일 테스트](apps/mobile/tests)

---

## 9. 저장소 구조

```text
LeafLog-AI-Plant-Care/
├─ apps/
│  ├─ mobile/                 # React Native · Expo 앱
│  │  ├─ app/add-plant/       # 등록 흐름 (Expo Router)
│  │  ├─ src/screens/         # 정원 · 개체 상세 · 캘린더 · 센서 · 상담 · 추모정원 등
│  │  ├─ src/components/      # 공통 UI (도트 버튼, 말풍선, 근거 표 등)
│  │  ├─ constants/           # 색 · 폰트 디자인 토큰, 농사로 코드 표
│  │  ├─ services/            # 외부 API 호출 (PlantNet · 농사로)
│  │  └─ tests/
│  ├─ api/                    # FastAPI 서버
│  │  ├─ app/                 # 인증 · 식물 · 날씨/대기질 · 캐릭터 생성 · 대화 · 상담 · 센서
│  │  ├─ scripts/ingest/      # 종 마스터 적재 (4개 소스 병합)
│  │  └─ tests/
│  └─ firmware/soil-sensor/   # ESP32-S3 토양 수분 센서 펌웨어
├─ ai/
│  ├─ character-generation/   # LoRA 학습 · 추론 설정과 기록
│  ├─ diagnosis/              # Visual RAG 데이터 구축 · 인덱싱 · 평가
│  └─ persona-chat/           # 페르소나 프롬프트와 테스트
├─ ops/                       # AWS · GPU 서버 운영 설정
└─ docs/                      # DB 스키마, AWS 이전 기록, 기능별 QA
```

---

## 10. 실행 방법

> GPU가 필요한 기능(캐릭터 생성 · 대화 · 상담)은 별도 GPU 작업자와 Ollama가 있어야 동작합니다. 그 외 관리 기능은 API와 앱만으로 실행할 수 있습니다.

**API 서버**

```bash
cd apps/api
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

`DATABASE_URL`을 지정하지 않으면 로컬 SQLite로 실행됩니다. PostgreSQL 설정과 마이그레이션은 [API 안내](apps/api/README.md)를 참고하세요.

**모바일 앱**

```bash
cd apps/mobile
npm ci
npm start -- --clear
```

`apps/mobile/.env.local`의 `EXPO_PUBLIC_API_BASE_URL`에 API 주소를 지정합니다. 자세한 내용은 [모바일 안내](apps/mobile/README.md)를 참고하세요.

**토양 수분 센서** — [펌웨어 안내](apps/firmware/README.md)

API 키(PlantNet · 농사로 · 기상청 · 에어코리아)는 각 `.env`에만 두며 저장소에 커밋하지 않습니다.

---

## 11. 팀원 역할

| GitHub | 주요 기여 |
| --- | --- |
| [@rosy-n](https://github.com/rosy-n) | 모바일 앱 전반(정원 홈 · 개체 상세 · 캘린더 · 센서 데이터 탭), 애정도 시스템, 종 마스터 적재 파이프라인, 토양 수분 센서 펌웨어 |
| [@SoyunJung](https://github.com/SoyunJung) | 도트 캐릭터 생성(LoRA 학습 · 생성 파이프라인 · GPU 작업자), 등록 이어하기, AWS 이전 · 운영 문서, 테스트 |
| [@MinaSeoul](https://github.com/MinaSeoul) | Visual RAG 병해충 상담(데이터 수집 · 라벨링 · 인덱싱 · 검색 설계), 페르소나 대화 프롬프트, 날씨 · 대기질 연동, AWS Qdrant · API 운영 |

---

## 12. 한계와 향후 과제

| 한계 | 향후 과제 |
| --- | --- |
| AI 상담 답변의 정확도와, 캐릭터·애정도가 관리 지속성에 주는 효과를 정량 평가하지 못함 | 전문가 검토 평가 데이터로 검색 적절성 · 답변 정확성 검증, 사용자 평가 |
| 캐릭터 후보 3개 생성에 약 3분 40초 소요 | 생성 설정 · 실행 과정 추가 최적화 |
| GPU 한 장에서 생성과 LLM을 순차 실행 → 동시 요청 시 대기 증가 | 생성 작업자와 LLM을 별도 GPU · 서버로 분리 |
| 실내식물 병해충 사례가 부족해 농작물 사례로 보완 → 관련성 낮은 사례가 검색될 수 있음 | 실내식물 사례 확충 |

---

## 13. 졸업논문과 참고문헌

**노지은 · 정소윤 · 최미나**, 「LeafLog: 초보 식집사를 위한 AI 기반 반려식물 관리 애플리케이션」, 숙명여자대학교 공과대학 인공지능공학부 졸업논문, 2026년 10월

<p align="center"><img src="docs/images/readme/poster.jpg" alt="LeafLog 졸업 전시 포스터" width="560"></p>

[^1]: 농촌진흥청, 「국민 3명 중 1명 반려식물 키워, 산업 규모 2조 원 추산」, 보도자료, 2025.03.12.
[^2]: 팜한농, 「식물 병 유발 통합 데이터」, AI-Hub, dataset no. 525, 2022.
[^3]: 제주특별자치도, 「국내 재배 아열대·열대 병해충 데이터」, AI-Hub, dataset no. 71750, 2024.
