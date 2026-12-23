![Taehun Min · Software Developer · Game Systems, AI × Hardware, Web](assets/profile-banner.png)

<div align="center">

**“이런 것도 만들 수 있을까?”**

궁금한 게 생기면 작은 기능부터 직접 만들어 보는 민태훈입니다.  
팀과 함께 제품을 만들고 개선할 인턴 기회를 찾고 있습니다.

</div>

## 📚 [설스터디](https://github.com/Team-Wego/SeolStudy-BE) · 수능 학습 코칭 플랫폼

**10일 해커톤　·　PM & 백엔드**

![Java 17](https://img.shields.io/badge/Java_17-213452?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-397840?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-475569?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-326589?style=flat-square&logo=mysql&logoColor=white)

멘토가 학생별로 국어·영어·수학 학습을 관리하고 메모를 남기는 서비스입니다.

- **기획과 진행** — 팀과 함께 10일 안에 완성할 기능을 추리고, 개발 일정 조율과 최종 발표를 맡았습니다.
- **백엔드 개발** — 로그인, 회원 정보 조회·수정, 학생별 메모 작성·조회 API를 구현했습니다.

[로그인 구현](https://github.com/Team-Wego/SeolStudy-BE/commit/27cbbb5ee1cc2473a28f477f6abf3584b4fe002a) · [회원 정보 API](https://github.com/Team-Wego/SeolStudy-BE/commit/f63ebabc3c185553d3d2e0e81a2a4efa2300cd30) · [학생별 메모 API](https://github.com/Team-Wego/SeolStudy-BE/commit/a9da4c0c716d41bb87ae3d161b06cff50558124e)

## More Projects

<table>
<tr>
<td width="50%" valign="top">

### 🏃 [CrewFit](https://github.com/taehuni/CrewFit#readme)

운동과 식단을 기록하고 AI 코칭을 받는 서비스

**PM · 백엔드**　같은 기록에 대한 코칭 요청이 겹치면 한 번만 생성하도록 구현했습니다.

`Node.js` `Supabase`

</td>
<td width="50%" valign="top">

### 🌊 [Escape the Cave](https://github.com/TheVarco/TheVarco)

잠수함 한 대를 함께 조종하는 1~4인 협동 게임

**멀티플레이**　두 명이 같은 아이템을 집으면 호스트가 첫 요청만 승인하도록 했습니다.

`Unity 6` `C#` `Fusion 2`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🐤 [CANARY](https://github.com/taehuni/Canary)

AI가 위험한 작업을 요청하면 표정으로 알리는 로봇

**팀 프로토타입**　파일 삭제 전 로봇이 경고 표정을 짓고 터치 승인을 기다립니다.

[영상 29초](https://taehuni.github.io/Canary/media/canary-hardware-demo.mp4) · [웹 데모](https://taehuni.github.io/Canary/)

`Python` `Arduino`

</td>
<td width="50%" valign="top">

### 🚇 [SkyLiner](https://github.com/taehuni/SkyLiner)

도쿄 지하철역별 열차 시간과 주변 장소를 보여주는 노선도

**데이터 처리**　여섯 단계의 데이터 수집·생성 과정을 한 명령으로 묶었습니다.

[구현 범위와 한계](https://github.com/taehuni/SkyLiner#feature-status)

`Node.js` `MySQL`

</td>
</tr>
</table>

<details>
<summary><b>개발 과정과 코드 보기</b> · AI 코칭, 멀티플레이, 로봇 제어, 교통 데이터</summary>

#### CrewFit · 지난 코칭을 열 때마다 AI를 호출해야 할까?

저장된 답변을 먼저 보여주고 사용자가 요청할 때만 생성을 시도합니다. 입력과 모델이 같으면 기존 답변을 재사용하고, 한 서버에 동시에 들어온 동일 요청은 하나로 합칩니다.

[설계 결정](https://github.com/taehuni/CrewFit/blob/render_test/docs/architecture/decisions.md) · [코칭 로직](https://github.com/taehuni/CrewFit/blob/render_test/server/services/feedback.js) · [중복 요청 테스트](https://github.com/taehuni/CrewFit/blob/render_test/server/services/feedback.test.js) · [최신 구현](https://github.com/taehuni/CrewFit/tree/render_test)

#### Escape the Cave · 아이템이 손보다 늦게 움직이는 문제

아이템 소유자 ID를 동기화하고 각 기기에서 아이템을 캐릭터의 손에 붙였습니다. 아래를 볼 때 카메라가 바닥을 뚫는 문제는 눈 위치에 좌우 회전만 적용하고 상하 회전은 시선에만 반영해 해결했습니다.

[동기화 코드](https://github.com/TheVarco/TheVarco/commit/9241c42e0ff6ba40caaa1df8eb5270ee565ac459) · [카메라 수정](https://github.com/TheVarco/TheVarco/commit/e9e8501a05f8b213c770cb6065e5a55d3d889960) · [코드 리뷰 후 물리·관전 카메라 개선](https://github.com/TheVarco/TheVarco/commit/e0afcbc76cc382b81856448112ce2b2560a98f15)

#### CANARY · 위험한 작업을 승인하는 과정

규칙 기반 시연에서는 파일 14개를 삭제하라는 요청을 받으면 로봇이 경고합니다. 사용자가 30초 안에 승인하지 않으면 요청을 거부합니다.

[Python 승인 로직](https://github.com/taehuni/Canary/blob/main/host/controller.py#L76-L135)

#### SkyLiner · 데이터 수집과 번역

두 노선의 시간표와 주변 장소를 조회할 수 있도록 데이터를 준비하고 DeepL 번역 기능을 구현했습니다.

[동기화 스크립트](https://github.com/taehuni/SkyLiner/commit/6d4a1f5b8dcb3d814ae7a20946acf9062258d99e) · [번역 기능](https://github.com/taehuni/SkyLiner/commit/83a6bbf54e1b5a9833b2e36b30c543d829004a15)

</details>
