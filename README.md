# Sumteo · 숨터

![숨터 3D 광장](assets/sumteo-world.png)

**함께 머물며 읽는 3D 온라인 독서 공간입니다. 읽은 시간은 기록으로 쌓이고, 완독의 순간은 Solana cNFT 카드로 남길 수 있습니다.**

[웹에서 숨터 체험하기](https://sumteo.xyz)

## 서비스 소개

혼자 읽으면 쉽게 멈추게 됩니다. 숨터는 카페에서 공부할 때처럼 "옆에 누군가 읽고 있다"는 느낌을 온라인으로 옮긴 서비스입니다. 아늑한 3D 마을에 들어가 자리에 앉아 실제 책을 읽고, 읽은 시간과 쪽수를 남깁니다.

- **3D 마을**: 광장·도서관·정원·카페·산책로·비밀 서재로 이어지는 공간, 낮과 밤의 변화, 의자와 벤치에 앉아 읽기
- **실시간 존재감**: 같은 공간에서 읽고 있는 다른 독자의 모습과 간단한 대화
- **독서 기록**: 집중 타이머, 쪽수와 진행률, 책갈피, 감상, 앱을 벗어나면 멈추는 타이머와 이어 읽기
- **내 방**: 읽는 중인 책, 독서 캘린더, 연속 독서와 퀘스트, 기록별 공개 범위(모두 공개·서로 팔로우·비공개)
- **독서 정원**: 책 한 권을 읽는 동안 나무 한 그루가 자라고, 다시 읽으면 새 나무가 생깁니다
- **완독 카드**: 완독하면 카드가 만들어지고, 원하면 Solana cNFT와 Arweave에 영구 보관할 수 있습니다
- **모바일 독서 편의**: 독서 절전 화면, 주머니에 넣어도 눌리지 않는 터치 잠금
- 한국어·영어 지원, 웹과 Android 앱

숨터의 동기는 토큰 보상이 아니라 함께 읽는 존재감입니다. 읽으면 토큰을 주는 구조는 의도적으로 넣지 않았고, 독서 기록과 완독 카드는 민팅하지 않아도 그대로 남습니다.

<table>
  <tr>
    <td width="50%"><img src="assets/sumteo-reading-record.jpg" alt="독서 기록 화면"></td>
    <td width="50%"><img src="assets/sumteo-power-saver.jpg" alt="독서 절전과 터치 잠금 화면"></td>
  </tr>
  <tr>
    <td align="center">독서 기록: 쪽수, 책갈피, 감상</td>
    <td align="center">독서 절전 화면과 터치 잠금</td>
  </tr>
</table>

![내 방](assets/sumteo-my-room.png)

<p align="center">내 방: 읽는 중인 책, 독서 캘린더, 공개 범위 설정</p>

## 제가 맡은 일

기획, 디자인, 프런트엔드, 백엔드, 온체인 연동, 배포와 운영까지 혼자 진행한 1인 프로젝트입니다.

- **3D 월드**: React Three Fiber로 여섯 구역의 마을, 낮밤 조명, 원·사각 장애물 충돌, 가구에 앉기를 구현했습니다. 저사양·터치 기기에서는 프레임이 떨어지면 움직이는 오브젝트 수를 줄이도록 했습니다.
- **실시간 공간**: Fastify WebSocket으로 접속·이동 상태와 알림을 전달합니다. 연결할 때는 30초 안에 한 번만 쓸 수 있는 티켓을 발급받고, 서버는 티켓의 해시만 저장해 재사용을 막습니다.
- **독서 기록 저장**: 읽은 시간과 쪽수를 서버에 저장합니다. 중단한 책을 이어 읽는 흐름, 앱을 벗어났을 때 타이머를 멈추는 처리, 책 검색(알라딘·Google Books·Open Library)을 만들었습니다.
- **인증과 데이터**: Privy 이메일·Google 로그인과 내장 Solana 지갑, Supabase PostgreSQL 데이터 모델, 서버를 거쳐서만 DB에 접근하는 구조와 RLS, 기록 공개 범위를 설계했습니다.
- **완독 카드 민팅 파이프라인**: 카드 이미지를 서버에서 렌더링해 Arweave에 올리고 Bubblegum V2 cNFT로 발행합니다. 전송 전에 서명과 트랜잭션을 기록해 두어, 실패하면 같은 트랜잭션으로만 다시 보내도록 했습니다.
- **Android 앱**: Capacitor로 Android 앱을 빌드해 실제 기기에 설치·업데이트하며 검증했습니다(Play 스토어 배포는 아닙니다). 뒤로 가기, 시스템 바, Google 로그인 후 앱 복귀를 기기에서 맞췄습니다.
- **배포와 운영**: 운영과 스테이징 환경을 분리하고, 별도 관리자 앱, 암호화 DB 백업과 복원 확인, 오류 수집을 직접 구성했습니다. 테스트는 4,000개 이상을 자동으로 돌립니다(2026년 11월 기준).
- **성능 개선**: 광장에서 내 방으로 이동할 때 본문이 준비되는 시간을 p95 2,981ms에서 363ms로 줄였습니다(스테이징에서 각 20회 측정).

## 기술 구성

`Next.js 16` · `React 19` · `TypeScript` · `React Three Fiber` · `Three.js` · `Capacitor (Android)` · `Fastify` · `WebSocket` · `Supabase (PostgreSQL)` · `Privy` · `Solana` · `Metaplex Bubblegum V2` · `Arweave` · `Vercel` · `Render` · `Sentry`

웹 앱, 백엔드 API, 관리자 앱과 공유 패키지를 하나의 모노레포로 관리합니다. 관리자 앱과 서버 비밀값은 공개 서비스와 분리되어 있습니다.

## 솔라나를 쓰는 곳

![완독 카드](assets/sumteo-completion-card.png)

<p align="center">완독 카드 (devnet에서 발행한 화면)</p>

완독 카드는 수가 많고 한 장의 가격이 낮아야 합니다. cNFT는 카드마다 토큰 계정을 만들지 않고 하나의 머클 트리를 함께 쓰기 때문에 이 용도에 맞았습니다.

- **cNFT 발행**: Metaplex Bubblegum V2로 발행합니다. 소유자는 독자의 내장 Solana 지갑이고, 트랜잭션 수수료는 서버가 냅니다.
- **Arweave 영구 보관**: 완독 순간의 카드 이미지(PNG)와 메타데이터(JSON)를 Arweave에 올린 뒤 그 주소를 cNFT에 연결합니다.
- **서버 검증**: 민팅은 선택 사항이며 서버에서만 실행됩니다. 서버는 화면에서 보낸 값이 아니라 DB에 저장된 독서 기록으로 읽은 시간을 계산하고, 로그인한 계정의 지갑을 소유자로 고정합니다. 최소 독서 시간, 하루 발행 한도, SOL·Arweave 일일 예산을 통과해야 발행됩니다.
- **온체인 근거**: 발행 트랜잭션에 SPL Memo로 발행 시도 ID와 메타데이터의 SHA-256 해시를 남깁니다.
- **공개 범위**: 최소 공개를 고르면 책·저자·읽은 시간·쪽수·완독일·이미지만 영구 메타데이터에 들어가고, 닉네임과 감상은 독자가 공개를 선택했을 때만 포함합니다.
- **복구**: 전송 전에 서명과 트랜잭션 바이트를 기록합니다. 문제가 생기면 같은 바이트만 다시 보내고, 만료되면 자동으로 새로 서명하지 않고 사람이 확인하도록 멈춥니다. 발행 뒤에는 DAS로 자산 ID와 리프 위치를 조회해 DB와 맞춥니다.
- **메인넷 검증(2026년 10월)**: 메인넷에 전용 Bubblegum V2 트리를 만들고 첫 발행 1건을 finalized까지 확인했습니다. 사전 점검 18개 항목을 통과한 뒤 실행했고, DAS에서 소유자·트리·리프·메타데이터 주소가 DB와 일치하는지 확인했습니다. 첫 시도는 토큰 표준 값 오류(`InvalidTokenStandard`)로 실패했는데, 기록해 둔 시도를 이어받아 Arweave에 다시 올리지 않고 발행을 마쳤습니다.

일반 사용자 대상 메인넷 민팅은 아직 열지 않았습니다. 출시 플래그와 예산 검사를 통과해야만 켜지도록 되어 있습니다.

![장르별 카드 시안](assets/sumteo-card-study.png)

<p align="center">월드의 나무와 캐릭터를 그대로 카드에 담는 장르별 시안</p>

## 보안 및 소스 공개 범위

이 저장소는 포트폴리오용 공개 쇼케이스입니다. 실제 제품 소스 코드, API 구현, 데이터베이스 마이그레이션, 관리자 도구, 배포 설정과 비밀값은 포함하지 않으며 비공개 저장소에서 관리합니다.

---

## English

**Sumteo is a 3D online reading space where people read side by side. Reading time becomes a lasting record, and a finished book can be kept as a Solana cNFT card.**

Readers enter a cozy 3D village, sit down, read a real book and log time and pages. They see other readers in real time, grow a tree per book in their garden, and keep a calendar of their reading. There are no token rewards by design; records and completion cards exist with or without minting.

I built it solo: planning, design, the React Three Fiber world, the Fastify and WebSocket backend, Supabase data model, Privy login with embedded Solana wallets, the Android app (Capacitor), deployment and operations.

On Solana, a completion card is rendered on the server, stored on Arweave (PNG and JSON) and minted as a Metaplex Bubblegum V2 compressed NFT owned by the reader's wallet, with the server paying the fee. The server derives reading time from stored records, enforces limits and budgets, and writes the attempt ID and metadata hash in an SPL Memo. In October 2026 the first mainnet mint was confirmed as finalized and matched against DAS. Public mainnet minting is not open yet.

This public repository is a portfolio showcase only. Production source code, API implementation, database migrations, administrative tools and deployment secrets are kept private.

© 2026 Hyeonjeong Jang. All rights reserved.
