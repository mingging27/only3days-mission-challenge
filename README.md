<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F7FD5,100:86A8E7&height=200&section=header&text=%EC%9E%91%EC%8B%AC%203%EC%9D%BC&fontSize=48&fontColor=ffffff&desc=%EB%9E%9C%EB%8D%A4%20%EB%AF%B8%EC%85%98%EA%B3%BC%20%EC%84%B1%EC%B7%A8%20%EA%B8%B0%EB%A1%9D%EC%9C%BC%EB%A1%9C%20%EB%AA%A9%ED%91%9C%20%EB%8B%AC%EC%84%B1%EC%9D%84%20%EB%8F%95%EB%8A%94%20%EB%AF%B8%EC%85%98%20%EC%B1%8C%EB%A6%B0%EC%A7%80%20%EC%9B%B9%EC%95%B1&descSize=17&descAlignY=72" width="100%"/>

<img src="docs/slides/01-cover.png" width="520" alt="작심3일 표지"/>

**혹시 올해도 신년 목표 달성에 실패했나요? 작심 3일과 함께라면 성공할 수 있어요.**

덕성여대 개발 동아리 Corner · 제3회 코너톤 · 팀 N3W

<br/>

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white"/>
<img src="https://img.shields.io/badge/styled--components-DB7093?style=flat-square&logo=styledcomponents&logoColor=white"/>
<img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white"/>
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white"/>

</div>

<br/>

## 📌 프로젝트 개요

| 항목 | 내용 |
| :-- | :-- |
| **기간** | 2025.02.05 ~ 2025.02.17 (개발 2025.02.08 ~ 02.16, 최종발표 2025.02.17) |
| **소속** | 덕성여자대학교 개발 동아리 Corner · 제3회 코너톤 |
| **팀 구성** | 5명 (프론트엔드 2, 백엔드 3) |
| **내 역할** | **프론트엔드** · 전체 미션·성취 미션 화면, 사이드바, 프론트·백 연동 · UI 디자인 일부 · 중간발표 자료 조사·PPT · 최종발표 시연 |
| **원본 레포** | 프론트엔드 [N3W-CORNERTHON3/N3W_FE](https://github.com/N3W-CORNERTHON3/N3W_FE) (이 레포는 포크) · 백엔드 [N3W-CORNERTHON3/N3W_BE](https://github.com/N3W-CORNERTHON3/N3W_BE) |

> 이 레포에는 프론트엔드 코드가 있고, 백엔드는 팀 레포를 `backend/` **submodule**로 연결해 두었어요.
> ```bash
> git clone --recurse-submodules https://github.com/mingging27/jaksim3il-mission-challenge
> ```

<br/>

## 💡 서비스 소개

**작심 3일**은 목표를 세워도 며칠 못 가는 사람을 위한 **미션 챌린지 웹앱**이에요.

- 사용자가 목표(미션)를 작성하고 **난이도(상·중·하)** 와 **카테고리(자기계발·공부·건강·취미·기타)** 를 고르면
- **랜덤 미션 뽑기**로 3일 챌린지를 시작하고, 매일 체크하며 기록해요.
- 3일을 채운 미션은 **성취 미션**으로 모여서 성취감을 느낄 수 있어요.

<br/>

## ✨ 주요 기능

| 기능 | 설명 |
| :-- | :-- |
| 🔐 **회원가입·로그인** | 아이디 중복 확인, JWT 로그인 |
| 🎯 **첫 미션 등록** | 처음 가입한 사용자가 미션을 여러 개 등록 |
| 🎲 **랜덤 미션 뽑기** | 난이도·카테고리를 골라 랜덤으로 오늘의 챌린지 선택 |
| 📅 **3일 챌린지 진행** | 날짜별 체크·메모, 진행 상태 기록, 결과 차트 |
| 📋 **전체 미션 목록** | 카테고리별 보기, 미션 추가·수정·삭제 팝업 |
| 🏆 **성취 미션** | 3일 챌린지를 끝낸 미션을 카테고리별로 모아 보기 |
| 👤 **프로필** | 사이드바에서 닉네임·프로필 사진 수정 (S3 업로드), 진행 중인 미션 확인 |

<br/>

## 🙋‍♀️ 내가 맡은 부분

> 프론트엔드 최종 코드(`src`) 약 4,100줄 중 **약 1,700줄(41%)** 이 제 커밋이에요. (`git blame` 기준)<br/>
> 팀 프론트 레포 커밋 33개 중 11개 · 2025.02.15 ~ 02.16

**1. 전체 미션 목록 (`AllList`)**
- 카테고리별 미션 목록, 미션 카드 (`Mission`)
- 미션 추가·수정·삭제 팝업 (`AddPopup`, `EditPopup`, `DeletePopup`, `FuncPopup`)과 API 연동 (`POST`·`PUT`·`DELETE /api/missions`)

**2. 성취 미션 (`Complete`)**
- 3일 챌린지를 끝낸 미션 목록 조회 (`GET /api/achive`)와 카테고리 필터링

**3. 사이드바 · 공통 레이아웃**
- 사이드바 (`Sidebar`): 프로필 조회·수정, 진행 중인 미션, 페이지 이동
- 헤더·푸터, 챌린지 카드와 카드 상세 (`Cards`, `CardDetail`), 라우터 연결

**4. 프론트엔드·백엔드 연동**
- 개발 마지막 이틀(2/15~16) 동안 백엔드 서버를 직접 띄우고 API 연동을 마무리

**5. 기획·디자인·발표**
- Figma로 맡은 화면 UI 디자인
- 중간발표 자료 조사와 PPT 제작, 최종발표회 **결과물 시연 발표**

<br/>

## 🗓️ 진행 과정

| 날짜 | 내용 |
| :-- | :-- |
| 02.05 ~ 02.07 | 화상 회의로 서비스 기획, 주요 기능 정리 |
| 02.08 | Figma로 UI/UX 디자인 |
| 02.08 ~ 02.09 | 중간발표 준비 (자료 조사, PPT) |
| 02.10 | 중간발표, 교수님 피드백 |
| 02.11 ~ 02.15 | 프론트엔드 개발 |
| 02.15 ~ 02.16 | 백엔드·프론트엔드 연동, 최종발표 준비 |
| 02.17 | 최종발표회, 결과물 시연 (프론트·백 진행률 100%) |

<br/>

## 🖥️ 화면 구성

| 구분 | 화면 | 담당 |
| :-- | :-- | :-- |
| 인증 | 로그인 · 회원가입 | 박소이 |
| 첫 미션 | 첫 미션 등록 | 박소이 |
| 챌린지 | 랜덤 미션 뽑기 · 3일 챌린지 진행 · 결과 | 박소이 |
| 전체 미션 | 전체 미션 목록 · 추가·수정·삭제 팝업 | **박민주** |
| 성취 미션 | 성취 미션 목록 | **박민주** |
| 공통 | 사이드바(프로필) · 헤더 · 푸터 · 챌린지 카드 | **박민주** |

### 최종 발표 자료 중에서

| 서비스 소개 | 시스템 구조 |
| :--: | :--: |
| <img src="docs/slides/02-service.png" width="420"/> | <img src="docs/slides/05-architecture.png" width="420"/> |
| **주요 기능: 미션 (내가 맡은 화면)** | **주요 기능: 성취 (내가 맡은 화면)** |
| <img src="docs/slides/03-mission-features.png" width="420"/> | <img src="docs/slides/04-achievement-features.png" width="420"/> |
| **적용 기술** | **개발 일정** |
| <img src="docs/slides/06-tech-stack.png" width="420"/> | <img src="docs/slides/07-schedule.png" width="420"/> |

<br/>

## 🛠️ 기술 스택

| 분야 | 사용 기술 |
| :-- | :-- |
| **Frontend** | React 18, React Router 7, styled-components, axios, Chart.js, react-toastify |
| **Backend** | Java, Spring Boot 3, Spring Security, JWT, Spring Data JPA, MySQL, Amazon S3 |
| **협업** | GitHub, Notion, Figma |

<br/>

## 👥 팀원

| <img src="https://github.com/mj12130.png" width="90"/> | <img src="https://github.com/mingging27.png" width="90"/> | <img src="https://github.com/soyyyyy.png" width="90"/> | <img src="https://github.com/jujukim00.png" width="90"/> | <img src="https://github.com/ssxbin.png" width="90"/> |
| :--: | :--: | :--: | :--: | :--: |
| 정민주 | **박민주** | 박소이 | 김미주 | 심수빈 |
| 팀장 · Backend | **Frontend** | Frontend | Backend | Backend |
| [@mj12130](https://github.com/mj12130) | [@mingging27](https://github.com/mingging27) | [@soyyyyy](https://github.com/soyyyyy) | [@jujukim00](https://github.com/jujukim00) | [@ssxbin](https://github.com/ssxbin) |

<br/>

## ▶️ 실행 방법

```bash
# 백엔드 (backend/ submodule, MySQL·S3 설정 필요)
cd backend && ./gradlew bootRun

# 프론트엔드 (package.json의 proxy가 localhost:8080을 가리켜요)
npm install && npm start
```

<br/>

## 💬 회고

**받은 피드백 (중간발표)**
- 목표를 입력받아 기록하는 데 그치지 말고, 예를 들어 만보 걷기 목표라면 스마트폰 피트니스 기록과 연동해 성공·실패를 자동으로 남기는 식으로 디지털 기기와 연결해 보면 좋겠다는 의견을 받았어요. 개발 기간이 짧아 반영하지 못한 점이 아쉬워요.

**잘한 점**
- 다른 프론트엔드 팀원과 push·pull 할 때마다 공유하며 진행해서 Git 충돌 없이 작업했어요.
- 백엔드 서버 실행과 API 연동 중 막히는 부분을 적극적으로 질문해서, 이전 프로젝트에서 하지 못했던 **API 연동을 처음으로 끝까지 완료**했어요.

**아쉬운 점**
- 팀원과 알림창 방식(기본 alert와 라이브러리)을 미리 맞추지 못해 화면마다 달랐어요.
- 작업량에 맞춰 시간을 나누지 못해 마지막 3일을 밤새며 개발했어요. 다음에는 일정을 더 촘촘히 나누려고 해요.

> 블로그: 동아리 해커톤 후기 (2025.03.03)
