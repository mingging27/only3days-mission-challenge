<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F7FD5,100:86A8E7&height=200&section=header&text=%EC%9E%91%EC%8B%AC%203%EC%9D%BC&fontSize=48&fontColor=ffffff&desc=%EB%9E%9C%EB%8D%A4%20%EB%AF%B8%EC%85%98%EA%B3%BC%20%EC%84%B1%EC%B7%A8%20%EA%B8%B0%EB%A1%9D%EC%9C%BC%EB%A1%9C%20%EB%AA%A9%ED%91%9C%20%EB%8B%AC%EC%84%B1%EC%9D%84%20%EB%8F%95%EB%8A%94%20%EB%AF%B8%EC%85%98%20%EC%B1%8C%EB%A6%B0%EC%A7%80%20%EC%9B%B9%EC%95%B1&descSize=17&descAlignY=72" width="100%"/>

<img src="docs/slides/01-cover.png" width="520" alt="작심3일 표지"/>

**신년 목표 달성을 지원하는 3일 단위 미션 챌린지**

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
| **담당 역할** | **프론트엔드** · 전체 미션·성취 미션 화면, 사이드바, 프론트엔드·백엔드 연동 · UI 디자인 일부 · 중간발표 자료 조사·PPT · 최종발표 시연 |
| **원본 레포** | 프론트엔드 [N3W-CORNERTHON3/N3W_FE](https://github.com/N3W-CORNERTHON3/N3W_FE) (본 레포는 포크) · 백엔드 [N3W-CORNERTHON3/N3W_BE](https://github.com/N3W-CORNERTHON3/N3W_BE) |

> 프론트엔드 코드를 포함하며, 백엔드는 팀 레포를 `backend/` **서브모듈**로 연결하였다.
> ```bash
> git clone --recurse-submodules https://github.com/mingging27/only3days-mission-challenge
> ```

<br/>

## 💡 서비스 소개

**작심 3일**은 목표를 지속하기 어려운 사용자를 위한 **미션 챌린지 웹앱**이다.

- 사용자가 목표(미션)를 작성하고 **난이도(상·중·하)** 와 **카테고리(자기계발·공부·건강·취미·기타)** 를 선택한다.
- **랜덤 미션 뽑기**로 3일 챌린지를 시작하고, 매일 진행 상황을 기록한다.
- 3일을 완료한 미션은 **성취 미션**으로 분류하여 성취도를 확인할 수 있다.

<br/>

## ✨ 주요 기능

| 기능 | 설명 |
| :-- | :-- |
| 🔐 **회원가입·로그인** | 아이디 중복 확인, JWT 로그인 |
| 🎯 **첫 미션 등록** | 신규 사용자의 미션 다중 등록 |
| 🎲 **랜덤 미션 뽑기** | 난이도·카테고리별 랜덤 챌린지 선택 |
| 📅 **3일 챌린지 진행** | 날짜별 체크·메모, 진행 상태 기록, 결과 차트 |
| 📋 **전체 미션 목록** | 카테고리별 보기, 미션 추가·수정·삭제 팝업 |
| 🏆 **성취 미션** | 완료한 챌린지의 카테고리별 조회 |
| 👤 **프로필** | 사이드바에서 닉네임·프로필 사진 수정 (S3 업로드), 진행 중인 미션 확인 |

<br/>

## 🙋‍♀️ 담당 업무

> 프론트엔드 최종 코드(`src`) 약 4,100줄 중 **약 1,700줄(41%)** 작성 (`git blame` 기준)<br/>
> 팀 프론트 레포 커밋 33개 중 11개 · 2025.02.15 ~ 02.16

**1. 전체 미션 목록 (`AllList`)**
- 카테고리별 미션 목록, 미션 카드 (`Mission`)
- 미션 추가·수정·삭제 팝업 (`AddPopup`, `EditPopup`, `DeletePopup`, `FuncPopup`)과 API 연동 (`POST`·`PUT`·`DELETE /api/missions`)

**2. 성취 미션 (`Complete`)**
- 완료한 미션 목록 조회 (`GET /api/achive`) 및 카테고리 필터링

**3. 사이드바 · 공통 레이아웃**
- 사이드바 (`Sidebar`): 프로필 조회·수정, 진행 중인 미션, 페이지 이동
- 헤더·푸터, 챌린지 카드 및 카드 상세 (`Cards`, `CardDetail`), 라우터 연결

**4. 프론트엔드·백엔드 연동**
- 백엔드 서버를 직접 실행하여 API 연동 완료 (2/15~16)

**5. 기획·디자인·발표**
- Figma 기반 담당 화면 UI 디자인
- 중간발표 자료 조사 및 PPT 제작, 최종발표회 **결과물 시연 발표**

<br/>

## 🗓️ 진행 과정

| 날짜 | 내용 |
| :-- | :-- |
| 02.05 ~ 02.07 | 서비스 기획, 주요 기능 정리 (화상 회의) |
| 02.08 | UI/UX 디자인 (Figma) |
| 02.08 ~ 02.09 | 중간발표 준비 (자료 조사, PPT) |
| 02.10 | 중간발표, 교수님 피드백 |
| 02.11 ~ 02.15 | 프론트엔드 개발 |
| 02.15 ~ 02.16 | 백엔드·프론트엔드 연동, 최종발표 준비 |
| 02.17 | 최종발표회, 결과물 시연 (프론트엔드·백엔드 진행률 100%) |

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

### 최종발표 자료

| 서비스 소개 | 시스템 구조 |
| :--: | :--: |
| <img src="docs/slides/02-service.png" width="420"/> | <img src="docs/slides/05-architecture.png" width="420"/> |
| **주요 기능: 미션 (담당 화면)** | **주요 기능: 성취 (담당 화면)** |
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
# 백엔드 (backend/ 서브모듈, MySQL·S3 설정 필요)
cd backend && ./gradlew bootRun

# 프론트엔드 (package.json의 proxy: localhost:8080)
npm install && npm start
```

<br/>

## 💬 회고

**받은 피드백 (중간발표)**
- 만보 걷기 목표를 스마트폰 피트니스 기록과 연동하여 성공 여부를 자동으로 기록하는 등 디지털 기기와의 연동을 제안받았으나, 개발 기간이 짧아 반영하지 못하였다.

**잘한 점**
- 프론트엔드 팀원과 push·pull 시점을 공유하여 Git 충돌 없이 작업하였다.
- 백엔드 서버 실행과 API 연동 중 발생한 문제를 적극적으로 질문하여, 이전 프로젝트에서 완료하지 못한 **API 연동을 처음으로 완수**하였다.

**아쉬운 점**
- 알림창 방식(기본 alert, 라이브러리)을 사전에 통일하지 못해 화면마다 상이하였다.
- 작업량에 맞는 일정 배분이 부족하여 마지막 3일에 작업이 집중되었으므로, 이후에는 일정을 세분화해야 한다.

> 블로그: 동아리 해커톤 후기 (2025.03.03)
