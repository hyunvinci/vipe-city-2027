# VIPE CITY COMM

[English](README.md) | **한국어**

네온이 빛나는 해변 도시의 가상 크루를 위한 모바일 전용 채팅 UI입니다. 프레임워크, 빌드 과정, 백엔드 없이 순수 HTML과 CSS로 만들었습니다.

## 제작 동기

갱단 크루의 커뮤니티 채팅은 어떤 모습일까요? 심야의 작전 모의, 물건 놓는 장소, 자동차 사진, "경찰 쫙 깔렸어", 그리고 전화 좀 하라는 엄마의 연락까지.

분위기와 색감은 **GTA VI**에서 영감을 받았습니다. 노을 진 하늘, 핫핑크와 청록색 네온, 야자수, 아르데코 거리가 그 바탕입니다.

> [!IMPORTANT]
> 이 프로젝트는 GTA 공식 코드나 에셋을 복사한 것이 **아닙니다**. 직접 고른 색상 코드와 생성한 이미지만으로 화면을 꾸몄으며, 게임, 트레일러, 웹사이트에서 가져온 파일은 없습니다.
> 비공식 개인 프로젝트이며, Rockstar Games 및 Take-Two Interactive와 제휴 관계가 없고 두 회사의 보증을 받지 않았습니다.

## 직접 작성한 코드

**코드 작업은 모두 제 손으로 직접 했습니다. AI는 전혀 사용하지 않았습니다.**

## 화면 소개

휴대폰에 맞춰 만든 앱입니다. 아래 스크린샷은 390 × 844 크기에서 촬영했습니다.

### 시작

| 스플래시 | 로그인 |
|:---:|:---:|
| <img src="docs/screenshots/splash.jpg" width="300" alt="해변 노을 위에 VIPE CITY COMM 제목과 왕관이 있는 스플래시 화면"> | <img src="docs/screenshots/login.jpg" width="300" alt="네온 VIPE CHAT 제목과 반투명 유리 느낌의 입력 폼이 있는 로그인 화면"> |
| 화면을 가득 채운 타이틀이 2초 뒤 사라지며 친구 화면이 나타납니다. | 네온 "VIPE CHAT" 로고, 키 아트, 반투명 유리 느낌의 "Log in to the crew" 패널. |

로그인은 모형입니다. 버튼을 누르면 아무 확인 없이 친구 화면으로 이동합니다. 폼이 `GET` 방식이라 입력한 내용이 URL에 그대로 보이므로, 실제 비밀번호는 입력하지 마세요.

### 크루와 대화

| 친구 & 크루 | 채팅 목록 |
|:---:|:---:|
| <img src="docs/screenshots/friends.jpg" width="300" alt="프로필, 필터 버튼, 접속 중인 친구가 보이는 친구 화면"> | <img src="docs/screenshots/chats.jpg" width="300" alt="활동 중인 연락처와 안 읽은 메시지 배지가 있는 채팅 목록"> |
| 내 프로필, 필터 버튼, 대기 중인 친구 요청, 접속 중인 친구와 위치를 보여 줍니다. 채팅·통화 버튼은 네온관처럼 빛납니다. | 활동 중인 연락처를 옆으로 넘겨 보고, 그 아래에서 시간과 안 읽은 개수가 표시된 대화를 확인합니다. |

| 채팅방 | 채팅방 (아래로 스크롤) |
|:---:|:---:|
| <img src="docs/screenshots/chat.jpg" width="300" alt="메시지와 머슬카 사진이 오간 Mikari와의 채팅"> | <img src="docs/screenshots/chat-bottom.jpg" width="300" alt="분홍색 말풍선 답장과 입력 중 표시"> |
| 상대의 상태를 보여 주는 고정 헤더와, 어둡게 깔린 도시 배경 위의 글·사진 메시지. | 내 답장은 주황색에서 분홍색으로 이어지는 말풍선에 담깁니다. 움직이는 점이 "Mikari is typing..."을 알립니다. |

### 찾기와 설정

| 찾기 | 더보기 | 설정 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/find.jpg" width="240" alt="친구 추가 방법과 오픈 채팅 카드가 있는 찾기 화면"> | <img src="docs/screenshots/more.jpg" width="240" alt="프로필, 바로가기, 추천 메뉴가 있는 더보기 화면"> | <img src="docs/screenshots/settings.jpg" width="240" alt="공지, 랩, 버전 항목이 있는 설정 화면"> |
| QR 코드, 연락처, ID, 초대로 친구를 추가하고 오픈 채팅을 둘러봅니다. | 프로필, 바로가기, 크루 분위기의 추천 메뉴. | 공지, "Vipe City Lab 2027", 앱 버전. |

## PC에서 보면

데스크톱 화면은 일부러 만들지 않았습니다. 넓은 화면에는 커버 이미지와 휴대폰으로 접속하라는 뜻의 메시지 하나만 나타납니다.

<img src="docs/screenshots/desktop.jpg" alt="PC 화면: VIPE CITY COMM 네온사인 커버와 'Bro, your screen is too big.' 메시지">

*1920 × 1080 (16:9)에서 촬영했습니다.*

이 커버는 창 너비가 **645px보다 넓고** 화면이 **가로 방향**일 때 나타납니다. 휴대폰을 옆으로 눕히면 대개 두 조건에 모두 해당하므로 세로로 들고 보세요.

## 색상 팔레트

[`assets/css/variables.css`](assets/css/variables.css)에 정의되어 있습니다.

| 색상 | Hex | 변수 | 주요 용도 |
|---|---|---|---|
| 핫핑크 | `#EF559D` | `--hot-pink` | 제목, 선택된 버튼, 네온 광채 |
| 네온 청록 | `#42C3D6` | `--neon-teal` | 헤더 아이콘, PC 메시지 |
| 하늘색 | `#58A8CD` | `--light-blue` | 로고, "online friends" 제목 |
| 노을 주황 | `#EE7464` | `--orange` | 주소 문구, 링크, 말풍선 그라데이션 |
| 밤보라 | `#1B1A3A` | `--purple` | 패널, 받은 메시지 말풍선 |
| 짙은 보라 | `#0E0A1F` | `--dark-purple` | 앱 배경 |
| 짙은 청록 | `#112C41` | `--dark-teal` | 배경 모서리 광채 |

## 사용 기술

- HTML5, CSS3 (사용자 정의 속성, Flexbox, 키프레임 애니메이션, `backdrop-filter`)
- [Font Awesome](https://fontawesome.com/) 아이콘
- [Google Fonts](https://fonts.google.com/): MuseoModerno, Roboto

## 로컬에서 실행하기

```bash
git clone https://github.com/hyunvinci/vipe-city-2027.git
cd vipe-city-2027
python3 -m http.server 8000
```

<http://localhost:8000>에 접속한 다음, 브라우저의 기기 툴바를 켜고(Chrome DevTools에서 `Cmd+Shift+M` 또는 `Ctrl+Shift+M`) 휴대폰 크기를 선택하세요. 아이콘과 글꼴은 인터넷에서 불러옵니다.

## 프로젝트 구조

```text
.
├── index.html       # 로그인
├── friends.html     # 스플래시 + 친구 & 크루
├── chats.html       # 채팅 목록
├── chat.html        # 채팅방
├── find.html        # 찾기
├── more.html        # 더보기
├── settings.html    # 설정
├── README_KO.md     # 한국어 README
├── assets/
│   ├── css/         # styles.css, variables.css, components/, screens/
│   └── images/      # 배경, 프로필, 채팅 사진
└── docs/
    └── screenshots/ # README에 사용한 이미지
```

## 현재 상태

UI/UX 프로토타입입니다. 인물, 메시지, 숫자는 모두 고정된 예시 데이터이며, 대부분의 버튼은 아직 동작하지 않습니다.
