# Once Human Memetic Note

> 우리 하이브에서 ‘연료 정제 시설 강화’를 배운 캐릭터가 누구였지?

*Once Human*에서 여러 캐릭터를 키우면 각자 배운 특성인 **메메틱**을 하나씩 기억하기 어렵습니다. 같은 팀인 **하이브** 멤버들의 캐릭터까지 합치면, 필요한 특성을 가진 사람이 누구인지 찾는 일도 생깁니다.

이 문제를 풀기 위해 캐릭터별 기록을 하이브에서 함께 검색할 수 있는 웹 앱을 만들었습니다. 게임 화면을 캡처해 붙여 넣으면 브라우저에서 메메틱 이름을 읽고, 선택한 캐릭터의 빈 레벨 칸에 기록합니다.

[서비스 주소](https://memeticnote.kr) · [메메틱 등록 화면 코드](client/src/pages/MyMemetics.jsx) · [하이브 화면 코드](client/src/pages/ClanDetails.jsx) · [화면 캡처 가이드](docs/screenshots)

## 스크린샷 한 장이 기록이 되기까지

가장 신경 쓴 부분은 **읽어 낸 이름을 어느 캐릭터의 몇 레벨에 저장할지** 정하는 과정이었습니다. OCR로 이름을 정확히 읽어도 이전에 등록한 특성일 수 있고, 배울 수 있는 레벨에 이미 다른 특성이 있을 수도 있습니다.

1. **이미지 준비** — 파일 선택, 드래그 앤 드롭, 붙여넣기 중 하나로 한글 스크린샷을 넣습니다. 브라우저의 Canvas에서 3배로 확대하고 글자와 배경의 명암을 반전합니다. 선명도와 대비를 조절한 뒤 Otsu 방식으로 이진화합니다.
2. **이름 대조** — 이미지를 처리할 때 Tesseract.js를 불러와 한국어와 영어를 인식합니다. 줄바꿈과 연속 공백으로 결과를 나눈 후 [메메틱 목록](client/src/data/memetics.json)과 비교합니다. 전체 일치, 일부 일치, 단어 일치에 서로 다른 점수를 줍니다.
3. **레벨 배정** — 같은 캐릭터가 이미 가진 특성은 건너뜁니다. 새 특성은 배울 수 있는 범위 안에서 낮은 레벨부터 5씩 증가시키며 처음으로 비어 있는 칸에 저장합니다. 빈칸이 없으면 건너뜁니다.
4. **하이브 공유** — [서버](server/routes/memetics.js)에서 하이브 소속 캐릭터와 메메틱을 연결해 레벨별로 묶습니다. 하이브 화면에서는 메메틱 이름이나 캐릭터 이름으로 검색할 수 있습니다.

### 레벨을 배정하는 예

‘연료 정제 시설 강화’의 습득 가능 범위는 20~35레벨입니다.

| 선택한 캐릭터의 현재 기록 | 자동 등록 결과 |
| --- | --- |
| 20레벨만 다른 특성이 차지함 | 25레벨에 등록 |
| 30레벨에 같은 특성이 있음 | 중복 등록 생략 |
| 20·25·30·35레벨이 모두 채워짐 | 기존 기록 유지 |

**자동 배정한 레벨은 실제로 배운 레벨과 다를 수 있습니다.** 인식한 이름과 레벨을 확인하고, 잘못 등록된 항목은 직접 수정하거나 삭제한 뒤 다시 추가해 주세요. 인식에 실패한 경우에는 목록에서 직접 선택할 수 있습니다.

## 하이브와 거래 기능

- [하이브](server/routes/clans.js)에서는 초대 코드로 가입을 신청하고 하이브장이 승인합니다. 캐릭터를 기준으로 소속과 보유 메메틱을 관리합니다.
- [거래 게시판](server/routes/trades.js)에서 물품을 검색하고, [거래 채팅](client/src/components/ChatBox.jsx)으로 상대와 대화합니다. 채팅창은 주기적으로 새 메시지를 조회합니다. 판매자와 구매자가 모두 확인하면 거래가 완료되고 후기를 남길 수 있습니다.
- 이메일 또는 Discord 계정으로 로그인하고 프로필과 신뢰 점수를 확인할 수 있습니다. 스쿼드 모집, 신고, 알림을 지원하며 모바일과 데스크톱에서 밝은 테마와 어두운 테마를 제공합니다.

## 로컬 실행

Node.js 18 이상과 npm, Discord OAuth 앱 정보를 준비합니다. 아래 예시는 Bash 기준입니다. PowerShell에서는 `cp` 대신 `Copy-Item`을 사용해도 됩니다.

```bash
git clone https://github.com/gksmfahd78/oncehuman-memeticnote.git
cd oncehuman-memeticnote
cd server
npm install
cp .env.example .env
```

[서버 설정 예시](server/.env.example)를 복사한 뒤 `server/.env`에 아래 항목을 맞춥니다. 꺾쇠 부분은 본인 환경의 값으로 교체합니다. [Discord 개발자 포털](https://discord.com/developers/applications)에도 같은 콜백 URL을 등록하세요.

```dotenv
PORT=5000
NODE_ENV=development
JWT_SECRET=<로컬 개발용으로 새로 생성한 값>
DISCORD_CLIENT_ID=<Discord 앱 ID>
DISCORD_CLIENT_SECRET=<Discord 앱 비밀 키>
DISCORD_CALLBACK_URL=http://localhost:5000/api/auth/discord/callback
FRONTEND_URL=http://localhost:5173
CORS_ORIGINS=http://localhost:5173
```

**첫 번째 터미널**에서 `server` 디렉터리의 API 서버를 시작합니다.

```bash
npm run dev
```

[상태 확인 API](http://localhost:5000/api/health)에서 `"status": "OK"`가 보이는지 확인합니다. [DB 초기화 코드](server/config/db.js)가 `server/database/once_human_memetics.db`를 열고 테이블을 준비합니다.

**두 번째 터미널**에서는 저장소 루트에서 시작합니다.

```bash
cd client
npm install
cp .env.example .env
npm run dev -- --port 5173 --strictPort
```

[로컬 화면](http://localhost:5173)을 엽니다. [Vite 설정](client/vite.config.js)의 기본 포트가 80이어서 위 명령에서 5173을 명시했습니다. [클라이언트 설정 예시](client/.env.example)의 값은 `VITE_API_URL=http://localhost:5000/api`입니다. [공용 Axios 인스턴스](client/src/utils/axios.js)는 상대 경로 `/api`를 쓰며, 개발 중에는 Vite가 `/api`와 `/uploads`를 5000번 포트로 전달합니다.

프런트엔드를 빌드하려면 `client`에서 `npm run build`를 실행합니다. 생성한 `client/dist`는 [Express 서버](server/index.js)에서도 제공합니다.

<details>
<summary>프로젝트 구조와 API 경로</summary>

| 경로 | 역할 |
| --- | --- |
| [client/src](client/src) | React 19, React Router 7, Vite, Tailwind CSS, Axios, Tesseract.js |
| [client/src/pages](client/src/pages) · [components](client/src/components) · [contexts](client/src/contexts) | 화면, 공용 컴포넌트, 로그인과 테마 상태 |
| [server/config](server/config) · [middleware](server/middleware) | SQLite3 연결, Passport와 Discord OAuth, JWT 인증 |
| [server/routes](server/routes) | Node.js와 Express 기반 API, bcryptjs 비밀번호 처리, Multer 파일 업로드 |
| [server/migrations](server/migrations) | 기존 데이터베이스 구조 변경 스크립트 |

| API 기본 경로 | 처리하는 작업 |
| --- | --- |
| `/api/auth` | 회원가입, 로그인, Discord 인증, 프로필 조회·수정 |
| `/api/characters` · `/api/memetics` | 캐릭터와 메메틱 등록·조회·수정·삭제 |
| `/api/clans` | 하이브 생성, 초대, 가입 승인, 구성원 조회 |
| `/api/chat` · `/api/trades` · `/api/reviews` | 거래 채팅, 게시물, 거래 완료 확인, 후기 |

</details>

## 기여와 라이선스

[이슈](https://github.com/gksmfahd78/oncehuman-memeticnote/issues)와 풀 리퀘스트를 환영합니다. OCR 관련 제보에는 예상한 이름과 실제 등록된 이름을 함께 남겨 주세요.

[MIT License](LICENSE)
