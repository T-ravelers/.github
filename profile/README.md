<div align="center">

<img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/Overview.png" alt="NAWA — 방한 외국인 관광객의 탐색부터 여행 후 소비 기록까지. 탐색·여정·동행·결제와 정산·리포트 다섯 기능을 제공한다">

**[서비스 열기 →](https://na-wa.cloud)** · KB IT's Your Life 7기 파이널 프로젝트

`English` `日本語` `繁體中文` `Tiếng Việt`

</div>

---

## 무엇을 해결하는가

여행 중에 쓴 돈은 여정과 떨어져 있으면 정리되지 않는다. 결제는 각자 앱에서 한다.
누가 얼마를 냈는지는 메신저에 흩어진다. 정산은 집에 돌아와서 한다.

NA-WA는 **여정을 짜는 곳과 돈을 쓰는 곳을 한 앱에 둔다.** 이벤트를 찾아 여정에 담고,
같이 갈 사람을 모은다. 현장에서 QR로 결제하면 그 결제가 곧 정산 대상이 된다.
여행이 끝나면 같은 기록이 리포트가 된다.

서비스 언어는 영어·일본어·번체중국어·베트남어 넷이다. **한국어는 서비스 언어가 아니다** —
한국을 여행하는 외국인이 쓰는 앱이기 때문이다.

## 화면

|                                                                               `01` 탐색                                                                                |                                                                                  `02` 여정                                                                                  |                                                                                    `03` 동행                                                                                     |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-explore.png" width="200" alt="이벤트와 장소를 지역·분류로 걸러 찾는 탐색 화면"> | <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-journey.png" width="200" alt="진행 중인 여정을 티켓 모양 카드로 보여주는 목록 화면"> | <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-appointment.png" width="200" alt="이벤트마다 열린 약속을 사용 언어로 걸러 참여하는 화면"> |
|                                                         파이프라인이 매일 채우는<br>이벤트에서 갈 곳을 고른다                                                          |                                                               고른 이벤트와 장소를<br>날짜별 일정으로 담는다                                                                |                                                                   같은 언어를 쓰는<br>여행자를 모아 함께 간다                                                                    |

|                                                                                  `04` 결제                                                                                  |                                                                                       `04` 정산                                                                                        |                                                                                     `05` 리포트                                                                                     |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-pay.png" width="200" alt="QR을 찍어 받는 사람과 금액, 결제 후 잔액을 확인하는 화면"> | <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-settlement.png" width="200" alt="결제 하나를 골라 참여자에게 균등 분할로 정산을 요청하는 화면"> | <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-report-en.png" width="200" alt="여행이 끝난 뒤 소비 유형과 분류별 지출을 보여주는 리포트 화면"> |
|                                                            지갑 포인트로 QR 결제하고<br>소비 분류를 함께 남긴다                                                             |                                                                      남긴 결제를 골라<br>나눠 낼 사람에게 보낸다                                                                       |                                                                      소비 기록이 그대로<br>여행 리포트가 된다                                                                       |

## 네 개 언어를 말이 아니라 화면으로

네 장 모두 같은 리포트 화면이다. UI 문구뿐 아니라 소비 분류와 분석 문장까지 로케일마다
다시 쓴다. `#FLAVORSEEKER` 같은 칭호는 일부러 번역하지 않는다.

| English | 日本語 | 繁體中文 | Tiếng Việt |
| :-----: | :----: | :------: | :--------: |
| <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-report-en.png" width="180" alt="영어로 표시된 리포트 화면"> | <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-report-ja.png" width="180" alt="같은 리포트 화면을 일본어로 표시한 모습"> | <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-report-zhTW.png" width="180" alt="같은 리포트 화면을 번체중국어로 표시한 모습"> | <img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/screen-report-vi.png" width="180" alt="같은 리포트 화면을 베트남어로 표시한 모습"> |

## 구조

NA-WA는 서비스와 수집, 두 시스템으로 돌아간다. 운영 MySQL이 컨테이너 안에만 열려 있어
**수집 파이프라인은 백엔드의 적재 API 하나로만 데이터를 넘긴다.** 두 데이터베이스를 잇는
키도 `pipeline_id` 하나뿐이다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/architecture-dark.png">
  <img alt="여행자가 쓰는 NA-WA 앱은 백엔드를 거쳐 MySQL과 Redis에 닿고, 별도 EC2에서 매일 04시에 도는 수집 파이프라인은 PostgreSQL에 쌓은 뒤 적재 API 하나로만 백엔드에 넘긴다" src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/architecture-light.png">
</picture>

<details>
<summary><b>서비스 운영 EC2 안쪽 — 배포 구조 펼치기</b></summary>

<br>

<img src="https://raw.githubusercontent.com/T-ravelers/.github/main/profile/img/arch1.png" alt="사용자 브라우저는 Vercel에서 프론트엔드를 받는다. HTTPS API 요청은 EC2 한 대의 Docker Compose 안에서 Nginx가 TLS를 종료한 뒤 Tomcat 9로 넘기고, Tomcat은 MyBatis로 MySQL 8을, 캐시와 토큰으로 Redis 7을 쓴다">

</details>

## 저장소

| 저장소                                                           | 내용                                                     |
| ---------------------------------------------------------------- | -------------------------------------------------------- |
| [**NA-WA**](https://github.com/T-ravelers/NA-WA)                 | 본 서비스. Vue 3 프론트엔드와 Spring MVC 백엔드          |
| [**NA-WA-crawler**](https://github.com/T-ravelers/NA-WA-crawler) | 이벤트·장소를 모아 네 언어로 번역해 매일 넣는 파이프라인 |
| [**.github**](https://github.com/T-ravelers/.github)             | 조직 공통 Issue·PR 템플릿                                |

## 기술 스택

| 영역     | 기술                                                                    |
| -------- | ----------------------------------------------------------------------- |
| Frontend | Vue 3.5 · TypeScript 6 · Vite 8 · Tailwind CSS 4 · TanStack Query · PWA |
| Backend  | Java 17 · Spring MVC 5.3 · MyBatis · MySQL 8.4 · Redis 7 · Tomcat 9     |
| Pipeline | n8n · PostgreSQL 16 · OpenAI 번역                                       |
| 배포     | Vercel(프론트) · AWS EC2 + Docker Compose + Nginx(백엔드·파이프라인)    |

## 팀

|        |                                            |             |
| ------ | ------------------------------------------ | ----------- |
| 정민규 | [@samu9nai](https://github.com/samu9nai)   | FE Lead     |
| 김정하 | [@jkjungha](https://github.com/jkjungha)   | BE Lead     |
| 이지은 | [@JIEUN233](https://github.com/JIEUN233)   | Team Leader |
| 김민건 | [@TIRIOM](https://github.com/TIRIOM)       | Infra       |
| 오진호 | [@softcatch](https://github.com/softcatch) | PM          |

## 협업

이 저장소에 조직 공통 [Issue 템플릿](https://github.com/T-ravelers/.github/tree/main/.github/ISSUE_TEMPLATE)
네 종류(bug·feature·task·refactor)와 [PR 템플릿](https://github.com/T-ravelers/.github/blob/main/.github/PULL_REQUEST_TEMPLATE.md)이
있다. 조직 안의 모든 저장소가 이것을 쓴다.
