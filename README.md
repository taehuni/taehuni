![Taehun Min · Software Developer · Game Systems, AI × Hardware, Web](assets/profile-banner.png)

# 민태훈 · Taehun Min

“이런 것도 만들 수 있을까?”라는 생각이 들면 작은 기능부터 직접 만들어 봅니다.  
운동 코칭 서비스와 학습 플랫폼에서 팀의 개발 범위를 정하고 직접 API를 구현했습니다. Unity 협동 게임에서는 플레이어의 움직임과 아이템 상태를 여러 기기에서 동기화했습니다.

**팀과 함께 제품을 만들고 개선할 인턴 기회를 찾고 있습니다.**

## 대표 프로젝트

### [CrewFit](https://github.com/taehuni/CrewFit#readme) · 운동 기록과 AI 코칭

**2인 캡스톤 · PM · 백엔드 및 DB 설계**　 `React` `Node.js` `Supabase` `PostgreSQL`

운동과 식단을 기록하고 목표에 맞춰 코칭을 받는 서비스입니다. 요구사항과 역할을 정리하고, 두 사람이 나눠 개발할 수 있도록 공통 화면 구조와 API를 설계했습니다.

**지난 코칭을 읽을 때마다 AI를 다시 호출해야 할까?** 화면에서는 저장된 답변을 먼저 보여주고, 사용자가 요청할 때만 생성을 시도하도록 구현했습니다. 입력과 모델이 같으면 기존 답변을 재사용하고, 동시에 들어온 요청은 한 서버 안에서 하나의 작업으로 처리합니다.

[설계 결정](https://github.com/taehuni/CrewFit/blob/render_test/docs/architecture/decisions.md) · [코칭 로직](https://github.com/taehuni/CrewFit/blob/render_test/server/services/feedback.js) · [중복 요청 테스트](https://github.com/taehuni/CrewFit/blob/render_test/server/services/feedback.test.js) · [최신 구현](https://github.com/taehuni/CrewFit/tree/render_test)

### [설스터디](https://github.com/Team-Wego/SeolStudy-BE) · 학습 코칭 서비스

**PM · 백엔드 개발**　 `Java 17` `Spring Boot` `JPA` `MySQL`

10일간 진행한 해커톤에서 팀과 함께 MVP에 담을 기능과 우선순위를 정하고, 개발 일정 조율과 최종 발표를 맡았습니다. 백엔드에서는 로그인, 회원 정보 조회·수정, 멘토가 학생별로 메모를 남기고 다시 확인하는 API를 구현했습니다.

[로그인 구현](https://github.com/Team-Wego/SeolStudy-BE/commit/27cbbb5ee1cc2473a28f477f6abf3584b4fe002a) · [회원 정보 API](https://github.com/Team-Wego/SeolStudy-BE/commit/f63ebabc3c185553d3d2e0e81a2a4efa2300cd30) · [학생별 메모 API](https://github.com/Team-Wego/SeolStudy-BE/commit/a9da4c0c716d41bb87ae3d161b06cff50558124e)

### [Escape the Cave](https://github.com/TheVarco/TheVarco) · 1~4인 잠수함 협동 게임

**플레이어 시스템 · 멀티플레이 개발**　 `Unity 6` `C#` `Photon Fusion 2`

한 대의 잠수함을 함께 운용하는 게임에서 이동, 카메라, 아이템 상호작용과 네트워크 동기화를 맡았습니다.

- **두 명이 같은 아이템을 집으면?** 호스트가 먼저 받은 요청만 승인하도록 했습니다. 아이템이 손보다 늦게 따라오는 현상을 줄이기 위해 소유자 ID를 동기화하고, 각 기기에서 캐릭터의 손 위치에 아이템을 붙였습니다. [동기화 코드](https://github.com/TheVarco/TheVarco/commit/9241c42e0ff6ba40caaa1df8eb5270ee565ac459)
- **아래를 볼 때 카메라가 바닥을 뚫는 이유는?** 시선을 아래로 돌릴 때 눈의 위치까지 함께 회전하고 있었습니다. 눈의 위치에는 좌우 회전만 적용하고, 상하 회전은 시선에 반영했습니다. [카메라 수정](https://github.com/TheVarco/TheVarco/commit/e9e8501a05f8b213c770cb6065e5a55d3d889960)

[코드 리뷰 후 회오리 물리 연산과 관전 카메라를 개선한 기록](https://github.com/TheVarco/TheVarco/commit/e0afcbc76cc382b81856448112ce2b2560a98f15)

## 다른 프로젝트

### [CANARY](https://github.com/taehuni/Canary) · AI 작업 승인 장치

작업의 위험도를 작은 로봇의 표정과 움직임으로 전달하는 해커톤 팀 프로젝트입니다. 규칙 기반 시연에서 파일 14개를 삭제하라는 요청을 보내면 로봇이 경고 표정을 짓고 사용자의 터치를 기다립니다.

[실물 시연 영상 · 29초](https://taehuni.github.io/Canary/media/canary-hardware-demo.mp4) · [브라우저에서 표정 바꿔 보기](https://taehuni.github.io/Canary/) · [Python 승인 로직](https://github.com/taehuni/Canary/blob/main/host/controller.py#L76-L135)

### [SkyLiner](https://github.com/taehuni/SkyLiner) · 도쿄 지하철 주변 장소 탐색

모바일 노선도에서 역을 눌러 다음 열차와 주변 장소를 확인하는 학교 팀 프로젝트입니다. Node.js로 여섯 단계의 데이터 수집·생성 작업을 한 명령으로 실행하도록 묶고, DeepL을 이용한 번역 기능을 구현했습니다.

[동기화 스크립트](https://github.com/taehuni/SkyLiner/commit/6d4a1f5b8dcb3d814ae7a20946acf9062258d99e) · [번역 기능](https://github.com/taehuni/SkyLiner/commit/83a6bbf54e1b5a9833b2e36b30c543d829004a15) · [구현 범위와 한계](https://github.com/taehuni/SkyLiner#feature-status)
