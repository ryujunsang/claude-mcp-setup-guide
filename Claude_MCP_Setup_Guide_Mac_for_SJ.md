# 🍎 Claude MCP 서버 완벽 설치 가이드 (Mac 버전)
> **이 가이드는 아기 냥냥이도 따라할 수 있도록 Mac에서의 모든 단계를 아주 자세하게 설명합니다.**  
> MacBook Air, MacBook Pro, iMac 모두 동일하게 적용됩니다! 💪

---

## 📋 목차
1. [MCP가 뭔가요?](#1-mcp가-뭔가요)
2. [설치 전 준비물 확인](#2-설치-전-준비물-확인)
3. [STEP 1 - 내 Mac 종류 확인 (Intel vs Apple Silicon)](#step-1--내-mac-종류-확인-intel-vs-apple-silicon)
4. [STEP 2 - Homebrew 설치](#step-2--homebrew-설치)
5. [STEP 3 - Node.js 설치](#step-3--nodejs-설치)
6. [STEP 4 - Claude Desktop 설치 및 계정 만들기](#step-4--claude-desktop-설치-및-계정-만들기)
7. [STEP 5 - 설정 파일 위치 찾기](#step-5--설정-파일-위치-찾기)
8. [STEP 6 - MCP 서버 1: Filesystem (파일 접근)](#step-6--mcp-서버-1-filesystem-파일-접근)
9. [STEP 7 - MCP 서버 2: Memory (기억 저장)](#step-7--mcp-서버-2-memory-기억-저장)
10. [STEP 8 - MCP 서버 3: GitHub (코드 저장소)](#step-8--mcp-서버-3-github-코드-저장소)
11. [STEP 9 - MCP 서버 4: Tavily (웹 검색)](#step-9--mcp-서버-4-tavily-웹-검색)
12. [STEP 10 - MCP 서버 5: Desktop Commander (컴퓨터 제어)](#step-10--mcp-서버-5-desktop-commander-컴퓨터-제어)
13. [STEP 11 - MCP 서버 6: Notion (노트 앱)](#step-11--mcp-서버-6-notion-노트-앱)
14. [STEP 12 - MCP 서버 7: Supabase (데이터베이스)](#step-12--mcp-서버-7-supabase-데이터베이스)
15. [STEP 13 - MCP 서버 8: Playwright (웹 자동화)](#step-13--mcp-서버-8-playwright-웹-자동화)
16. [STEP 14 - MCP 서버 9: Google Drive (구글 드라이브)](#step-14--mcp-서버-9-google-drive-구글-드라이브)
17. [STEP 15 - 최종 설정 파일 작성](#step-15--최종-설정-파일-작성)
18. [STEP 16 - 설정 완료 확인 방법](#step-16--설정-완료-확인-방법)
19. [❗ 자주 발생하는 오류 해결법](#-자주-발생하는-오류-해결법)

---

## 1. MCP가 뭔가요?

**MCP(Model Context Protocol)** 는 Claude AI에게 특별한 능력을 추가해주는 도구입니다.

예를 들면:
- 🗂️ **내 Mac 파일**을 직접 읽고 쓸 수 있게 해줍니다
- 🌐 **실시간 인터넷 검색**을 직접 할 수 있게 해줍니다
- 📝 **Notion 노트**를 읽고 쓸 수 있게 해줍니다
- 💾 **GitHub 코드**를 관리할 수 있게 해줍니다
- 🗄️ **Supabase 데이터베이스**를 조회하고 관리할 수 있습니다
- 🌍 **Google Drive** 파일을 검색하고 읽을 수 있습니다

이 가이드에서는 **9가지 MCP 서버**를 한꺼번에 설치합니다.

---

## 2. 설치 전 준비물 확인

| 필요한 것 | 용도 | 무료 여부 |
|---|---|---|
| macOS Monterey 이상 (12.0+) | 운영체제 | ✅ |
| Claude 계정 | Claude Desktop 사용 | ✅ 무료 플랜 있음 |
| Homebrew | Mac용 패키지 관리자 | ✅ 무료 |
| Node.js | MCP 서버 실행 엔진 | ✅ 무료 |
| GitHub 계정 | 코드 저장소 연동 | ✅ 무료 |
| Tavily 계정 | AI 웹 검색 | ✅ 월 1,000회 무료 |
| Notion 계정 | 노트 앱 연동 | ✅ 무료 플랜 있음 |
| Supabase 계정 | 데이터베이스 연동 | ✅ 무료 플랜 있음 |
| Google 계정 | 구글 드라이브 연동 | ✅ 무료 |

> ⏱️ **예상 소요 시간**: 처음 하는 경우 약 **1~2시간**

---

## STEP 1 – 내 Mac 종류 확인 (Intel vs Apple Silicon)

> **왜 확인해야 하나요?** Mac 종류에 따라 **Node.js 설치 경로가 다릅니다**.  
> 이 경로를 설정 파일에 입력해야 하므로 반드시 먼저 확인해야 합니다.

### 확인 방법

1. 화면 왼쪽 위 🍎 **(애플 로고)** 클릭
2. **"이 Mac에 관하여"** 클릭
3. **칩** 항목 확인:

| 칩 종류 | 예시 | 분류 |
|---|---|---|
| **Apple M1 / M2 / M3 / M4** | Apple M2 Pro | ✅ **Apple Silicon** |
| **Intel Core i5 / i7 / i9** | 2.4GHz Intel Core i5 | ✅ **Intel Mac** |

### 각 경우의 Node.js 경로

| Mac 종류 | Node.js 실행 파일 경로 | npm 전역 모듈 경로 |
|---|---|---|
| **Apple Silicon** (M1~M4) | `/opt/homebrew/bin/node` | `/opt/homebrew/lib/node_modules/` |
| **Intel Mac** | `/usr/local/bin/node` | `/usr/local/lib/node_modules/` |

> 💡 이 경로를 나중에 설정 파일에 사용합니다. 지금은 기억만 해두세요!

---

## STEP 2 – Homebrew 설치

> **Homebrew가 뭔가요?** Mac에서 각종 프로그램을 쉽게 설치해주는 **앱스토어 같은 도구**입니다.

### 2-1. Terminal(터미널) 열기

> **Terminal이 뭔가요?** Mac에서 명령어를 직접 입력하는 검은 창입니다.  
> Windows의 "명령 프롬프트(cmd)" 와 같은 역할입니다.

1. 키보드에서 `Command(⌘) + Space` 동시에 누르기 (Spotlight 검색 열기)
2. `terminal` 이라고 입력
3. **"Terminal"** 앱을 클릭하여 실행

또는:
1. Finder → 응용 프로그램 → 유틸리티 → Terminal

### 2-2. Homebrew 설치

1. Terminal 창에 아래 명령어를 **그대로** 복사하여 붙여넣기 (`Command + V`) 후 Enter:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. 비밀번호 입력 요청이 오면 **Mac 로그인 비밀번호** 입력
   - ⚠️ 입력해도 화면에 아무것도 안 보이는 것이 정상입니다. 그냥 입력 후 Enter!
3. "Press RETURN/ENTER to continue" 메시지가 나오면 **Enter** 누르기
4. 설치 완료까지 3~5분 대기

### 2-3. Apple Silicon Mac 추가 설정

> Apple Silicon Mac(M1/M2/M3/M4) 사용자만 해당됩니다. Intel Mac은 건너뛰세요!

설치 완료 후 Terminal에 아래 두 줄을 순서대로 입력하세요:
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### 2-4. 설치 확인

```bash
brew --version
```
`Homebrew 4.x.x` 처럼 버전이 나오면 ✅ 성공!

---

## STEP 3 – Node.js 설치

> **Node.js가 뭔가요?** MCP 서버들을 실행시켜주는 "엔진"입니다.

### 3-1. Homebrew로 Node.js 설치

Terminal에 아래 입력 후 Enter:
```bash
brew install node
```
완료될 때까지 1~3분 대기합니다.

### 3-2. 설치 확인

```bash
node --version
```
`v20.x.x` 처럼 버전이 나오면 ✅ 성공!

```bash
npm --version
```
`10.x.x` 처럼 버전이 나오면 ✅ 완료!

### 3-3. Node.js 실제 경로 확인 (중요! 📌)

나중에 설정 파일에 사용할 경로를 지금 확인합니다:
```bash
which node
```

| 출력 결과 | Mac 종류 |
|---|---|
| `/opt/homebrew/bin/node` | Apple Silicon |
| `/usr/local/bin/node` | Intel Mac |

> 📝 이 경로를 메모장 앱에 복사해 두세요!

### 3-4. npm 전역 모듈 경로 확인

```bash
npm root -g
```

| 출력 결과 | Mac 종류 |
|---|---|
| `/opt/homebrew/lib/node_modules` | Apple Silicon |
| `/usr/local/lib/node_modules` | Intel Mac |

> 📝 이 경로도 메모해 두세요!

---

## STEP 4 – Claude Desktop 설치 및 계정 만들기

### 4-1. Claude 계정 만들기

1. 브라우저(Safari, Chrome 등)에서 `https://claude.ai` 접속
2. 오른쪽 위 **"Sign up"** 버튼 클릭
3. 이메일 주소 입력 → **"Continue"**
4. 이메일 받은편지함에서 인증 메일 열고 **확인 링크** 클릭
5. 이름, 비밀번호 설정
6. 요금제는 **"Free"** 플랜 선택

### 4-2. Claude Desktop 다운로드

1. 브라우저에서 `https://claude.ai/download` 접속
2. **"Download for macOS"** 버튼 클릭
3. 다운로드된 `.dmg` 파일을 더블클릭

### 4-3. Claude Desktop 설치

1. 창이 열리면 **Claude 아이콘을 Applications 폴더로 드래그**
2. Finder → 응용 프로그램 → **Claude** 더블클릭
3. "인터넷에서 다운로드된 앱입니다" 경고 → **"열기"** 클릭
4. Claude 앱 실행 후 방금 만든 계정으로 **로그인**

---

## STEP 5 – 설정 파일 위치 찾기

MCP 서버 설정은 아래 경로의 파일에서 관리합니다:
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

### 5-1. 설정 파일 열기 (방법 1 - 앱에서 직접)

1. Claude Desktop 실행
2. 화면 상단 메뉴바에서 **"Claude"** 클릭
3. **"Settings..."** 클릭 (`Command + ,`)
4. 왼쪽 메뉴에서 **"Developer"** 탭 클릭
5. **"Edit Config"** 버튼 클릭
6. 설정 파일이 기본 텍스트 편집기로 열림

### 5-2. 설정 파일 열기 (방법 2 - Terminal)

Terminal에 아래 입력:
```bash
open ~/Library/Application\ Support/Claude/
```
Finder 창이 열리면 `claude_desktop_config.json` 파일을 **더블클릭**하거나  
마우스 오른쪽 클릭 → **"연결 프로그램"** → **"텍스트 편집기"** 선택

### 5-3. VS Code로 열기 (권장 - 가장 편함!)

VS Code 설치 후:
```bash
code ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

> 💡 **VS Code란?** 코드/텍스트 파일을 편집하는 전문 편집기입니다.  
> 설치: `https://code.visualstudio.com` → Download for Mac

---

## STEP 6 – MCP 서버 1: Filesystem (파일 접근)

> **역할**: Claude가 내 Mac의 **바탕화면, 문서, 다운로드 폴더** 파일을 읽고 쓸 수 있게 합니다.

### 설치 방법
**별도 설치 불필요!** `npx`가 자동 처리합니다.

### 내 사용자 이름 확인

Terminal에서:
```bash
echo $USER
```
출력된 이름이 내 Mac 사용자 이름입니다.  
예) `johndoe`, `myname`, `apple` 등

### Mac 설정 내용
```json
"filesystem": {
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "/Users/여기에_사용자이름/Desktop",
    "/Users/여기에_사용자이름/Documents",
    "/Users/여기에_사용자이름/Downloads"
  ]
}
```

**예시** (사용자 이름이 `johndoe` 인 경우):
```json
"/Users/johndoe/Desktop",
"/Users/johndoe/Documents",
"/Users/johndoe/Downloads"
```

---

## STEP 7 – MCP 서버 2: Memory (기억 저장)

> **역할**: Claude가 대화 내용을 **기억**하고 다음 대화에서도 기억할 수 있게 합니다.

### 7-1. memory 서버 설치

Terminal에서:
```bash
npm install -g @modelcontextprotocol/server-memory
```
완료될 때까지 1~3분 대기합니다.

### 7-2. 설치 위치 확인

```bash
npm root -g
```
출력된 경로 + `/@modelcontextprotocol/server-memory/dist/index.js` 가 설정에 들어갈 경로입니다.

### Mac 설정 내용 (Apple Silicon)
```json
"memory": {
  "command": "/opt/homebrew/bin/node",
  "args": [
    "/opt/homebrew/lib/node_modules/@modelcontextprotocol/server-memory/dist/index.js"
  ]
}
```

### Mac 설정 내용 (Intel Mac)
```json
"memory": {
  "command": "/usr/local/bin/node",
  "args": [
    "/usr/local/lib/node_modules/@modelcontextprotocol/server-memory/dist/index.js"
  ]
}
```

> 💡 어느 경로인지 모르겠다면 Terminal에서 직접 확인:
> ```bash
> ls $(npm root -g)/@modelcontextprotocol/server-memory/dist/index.js
> ```
> 파일 경로가 출력되면 ✅ 정상!

---

## STEP 8 – MCP 서버 3: GitHub (코드 저장소)

> **역할**: Claude가 **GitHub**에서 코드를 읽고, 이슈를 만들고, PR을 관리할 수 있게 합니다.

### 8-1. GitHub 계정 만들기

1. `https://github.com` 접속
2. 오른쪽 위 **"Sign up"** 클릭
3. **이메일** 입력 → Continue
4. **비밀번호** 설정 (8자 이상)
5. **사용자 이름** 설정 (영어+숫자)
6. 이메일 인증 코드 입력 → 완료!

### 8-2. GitHub MCP Server 다운로드 (Mac용)

1. 브라우저에서 아래 접속:
   ```
   https://github.com/github/github-mcp-server/releases/latest
   ```
2. **"Assets"** 섹션 스크롤
3. 내 Mac에 맞는 파일 다운로드:

| Mac 종류 | 다운로드 파일 |
|---|---|
| **Apple Silicon** (M1~M4) | `github-mcp-server_darwin_arm64.tar.gz` |
| **Intel Mac** | `github-mcp-server_darwin_amd64.tar.gz` |

### 8-3. 설치

Terminal에서 다운로드 폴더로 이동 후 압축 해제:
```bash
# 다운로드 폴더로 이동
cd ~/Downloads

# Apple Silicon의 경우
tar -xzf github-mcp-server_darwin_arm64.tar.gz

# Intel Mac의 경우
tar -xzf github-mcp-server_darwin_amd64.tar.gz
```

압축 해제된 파일을 적절한 위치로 이동:
```bash
# 설치 폴더 생성
mkdir -p /usr/local/bin

# 파일 이동 (실행 권한 포함)
mv github-mcp-server /usr/local/bin/github-mcp-server
chmod +x /usr/local/bin/github-mcp-server
```

### 8-4. 설치 확인
```bash
github-mcp-server --version
```
버전 정보가 출력되면 ✅ 완료!

> ❌ `command not found` 오류 시:
> ```bash
> sudo mv ~/Downloads/github-mcp-server /usr/local/bin/
> sudo chmod +x /usr/local/bin/github-mcp-server
> ```

### 8-5. GitHub Personal Access Token (PAT) 발급

1. `https://github.com` 로그인
2. 오른쪽 위 **프로필 사진** 클릭 → **"Settings"**
3. 왼쪽 메뉴 맨 아래 **"Developer settings"**
4. **"Personal access tokens"** → **"Tokens (classic)"**
5. **"Generate new token"** → **"Generate new token (classic)"**
6. 설정:
   - **Note**: `Claude MCP`
   - **Expiration**: `No expiration`
   - **권한 체크**:
     - ✅ `repo` (전체)
     - ✅ `read:org`
     - ✅ `user:email`
     - ✅ `read:user`
7. **"Generate token"** 클릭
8. 표시된 토큰(`ghp_xxxx...`) **즉시 복사** 🔑
   - ⚠️ 이 페이지 벗어나면 다시 못 봅니다! 메모장에 바로 저장!

### Mac 설정 내용
```json
"github": {
  "command": "/usr/local/bin/github-mcp-server",
  "args": ["stdio"],
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_여기에_GitHub_PAT_입력"
  }
}
```

---

## STEP 9 – MCP 서버 4: Tavily (웹 검색)

> **역할**: Claude가 **실시간 인터넷 검색**을 할 수 있게 합니다.

### 9-1. Tavily 계정 및 API Key 발급

1. `https://app.tavily.com` 접속
2. **"Sign Up"** → Google 계정 또는 이메일로 가입
3. 이메일 인증 완료
4. 대시보드에서 `tvly-dev-xxxx...` 형태의 **API Key** 복사 🔑

### 설치
별도 설치 불필요!

### Mac 설정 내용
```json
"tavily-mcp": {
  "command": "npx",
  "args": [
    "-y",
    "tavily-mcp@latest"
  ],
  "env": {
    "TAVILY_API_KEY": "tvly-dev-여기에_Tavily_API_Key_입력"
  }
}
```

---

## STEP 10 – MCP 서버 5: Desktop Commander (컴퓨터 제어)

> **역할**: Claude가 **Terminal 명령 실행, 파일 편집, 프로세스 관리** 등을 할 수 있게 합니다.

### 설치
별도 설치 불필요!

### Mac 설정 내용
```json
"desktop-commander": {
  "command": "npx",
  "args": [
    "-y",
    "@wonderwhy-er/desktop-commander"
  ]
}
```

> ⚠️ **주의**: Mac의 파일, 터미널을 직접 제어하는 강력한 도구입니다. 신중하게 사용하세요.

---

## STEP 11 – MCP 서버 6: Notion (노트 앱)

> **역할**: Claude가 **Notion 페이지를 읽고 수정**할 수 있게 합니다.

### 11-1. Notion 계정 만들기

1. `https://www.notion.so` 접속
2. **"Get Notion free"** 클릭
3. Google 계정 또는 이메일로 가입

### 11-2. Notion Integration 토큰 발급

1. `https://www.notion.so/my-integrations` 접속
2. **"+ New integration"** 클릭
3. 설정:
   - **Name**: `Claude MCP`
   - **Associated workspace**: 내 워크스페이스 선택
4. **"Submit"** 클릭
5. **"Internal Integration Secret"** 의 `ntn_xxxx...` 토큰 복사 🔑

### 11-3. notion-mcp-server 설치

Terminal에서:
```bash
# 설치 폴더 생성
mkdir -p ~/dev/notion-mcp-server
cd ~/dev/notion-mcp-server

# 서버 설치
npm install @sueran/notion-mcp-server
```

### 11-4. 각 Notion 페이지에 Integration 연결

Claude가 접근할 각 Notion 페이지마다:
1. 페이지 오른쪽 위 **"..."** 클릭
2. **"Add connections"** 클릭
3. `Claude MCP` Integration 선택 → **"Confirm"**

### Mac 설정 내용 (Apple Silicon)
```json
"notion-mcp": {
  "command": "/opt/homebrew/bin/node",
  "args": [
    "/Users/여기에_사용자이름/dev/notion-mcp-server/node_modules/@sueran/notion-mcp-server/bin/cli.mjs",
    "stdio"
  ],
  "env": {
    "NOTION_TOKEN": "ntn_여기에_Notion_토큰_입력"
  }
}
```

### Mac 설정 내용 (Intel Mac)
```json
"notion-mcp": {
  "command": "/usr/local/bin/node",
  "args": [
    "/Users/여기에_사용자이름/dev/notion-mcp-server/node_modules/@sueran/notion-mcp-server/bin/cli.mjs",
    "stdio"
  ],
  "env": {
    "NOTION_TOKEN": "ntn_여기에_Notion_토큰_입력"
  }
}
```

---

## STEP 12 – MCP 서버 7: Supabase (데이터베이스)

> **역할**: Claude가 **Supabase 데이터베이스**를 조회하고 관리할 수 있게 합니다.

### 12-1. Supabase 계정 만들기

1. `https://supabase.com` 접속
2. **"Start your project"** → GitHub 계정 또는 이메일로 가입
3. 이메일 인증 완료

### 12-2. Personal Access Token 발급

1. `https://supabase.com/dashboard/account/tokens` 접속
2. **"Generate new token"** 클릭
3. 토큰 이름: `Claude MCP`
4. **"Generate token"** → `sbp_xxxx...` 토큰 즉시 복사 🔑

### 설치
별도 설치 불필요!

### Mac 설정 내용
```json
"supabase-mcp": {
  "command": "npx",
  "args": ["-y", "@supabase/mcp-server-supabase@latest"],
  "env": {
    "SUPABASE_ACCESS_TOKEN": "sbp_여기에_Supabase_토큰_입력"
  }
}
```

---

## STEP 13 – MCP 서버 8: Playwright (웹 자동화)

> **역할**: Claude가 **웹 브라우저를 자동 조작**할 수 있게 합니다.

### Playwright 브라우저 설치 (권장)
```bash
npx playwright install
```
크롬, 파이어폭스 등 브라우저가 자동 설치됩니다 (5~10분 소요).

### Mac 설정 내용
```json
"playwright": {
  "command": "npx",
  "args": [
    "-y",
    "@executeautomation/playwright-mcp-server"
  ]
}
```

---

## STEP 14 – MCP 서버 9: Google Drive (구글 드라이브)

> **역할**: Claude가 **Google Drive** 파일을 읽고 검색할 수 있게 합니다.

### 14-1. gdrive 서버 설치

Terminal에서:
```bash
npm install -g @modelcontextprotocol/server-gdrive
```

### 14-2. Google Cloud Console에서 OAuth 인증 설정

#### 프로젝트 만들기
1. `https://console.cloud.google.com` 접속 (Google 계정 로그인)
2. 상단 **"프로젝트 선택"** 드롭다운 → **"새 프로젝트"**
3. 이름: `claude-mcp-gdrive` → **"만들기"**

#### Google Drive API 활성화
4. 왼쪽 메뉴 → **"API 및 서비스"** → **"라이브러리"**
5. `Google Drive API` 검색 → 클릭 → **"사용 설정"**

#### OAuth 동의 화면 설정
6. **"OAuth 동의 화면"** → **"외부"** → **"만들기"**
7. 앱 이름: `Claude MCP`, 이메일 입력 → **"저장 후 계속"**
8. **"범위 추가 또는 삭제"** → `drive` 검색 →  
   `https://www.googleapis.com/auth/drive.readonly` 선택 → **"업데이트"**
9. 테스트 사용자에 **본인 Google 이메일 추가** → **"저장"**

#### OAuth 클라이언트 ID 만들기
10. **"사용자 인증 정보"** → **"+ 사용자 인증 정보 만들기"** → **"OAuth 클라이언트 ID"**
11. 애플리케이션 유형: **"데스크톱 앱"** → 이름: `claude-mcp-client` → **"만들기"**
12. **JSON 다운로드** 클릭

#### 인증 파일 저장

Terminal에서:
```bash
# Claude 설정 폴더로 복사 (사용자 이름을 본인 것으로 변경)
cp ~/Downloads/client_secret_*.json ~/Library/Application\ Support/Claude/gdrive-credentials.json
```

또는 Finder에서:
1. 다운로드된 JSON 파일을 찾기
2. `~/Library/Application Support/Claude/` 폴더에 복사
3. 파일 이름을 `gdrive-credentials.json` 으로 변경

### 14-3. 최초 인증 실행

Apple Silicon의 경우:
```bash
node /opt/homebrew/lib/node_modules/@modelcontextprotocol/server-gdrive/dist/index.js
```

Intel Mac의 경우:
```bash
node /usr/local/lib/node_modules/@modelcontextprotocol/server-gdrive/dist/index.js
```

→ 브라우저가 열리면 Google 계정 선택 → **"허용"**  
→ "Authentication successful" 메시지 확인 후 `Control + C` 로 종료

### Mac 설정 내용 (Apple Silicon)
```json
"gdrive": {
  "command": "node",
  "args": [
    "/opt/homebrew/lib/node_modules/@modelcontextprotocol/server-gdrive/dist/index.js"
  ],
  "env": {
    "GDRIVE_CREDENTIALS_PATH": "/Users/여기에_사용자이름/Library/Application Support/Claude/gdrive-credentials.json"
  }
}
```

### Mac 설정 내용 (Intel Mac)
```json
"gdrive": {
  "command": "node",
  "args": [
    "/usr/local/lib/node_modules/@modelcontextprotocol/server-gdrive/dist/index.js"
  ],
  "env": {
    "GDRIVE_CREDENTIALS_PATH": "/Users/여기에_사용자이름/Library/Application Support/Claude/gdrive-credentials.json"
  }
}
```

---

## STEP 15 – 최종 설정 파일 작성

이제 모든 토큰과 경로를 설정 파일에 입력합니다!

### 15-1. 설정 파일 열기

```bash
open -a "TextEdit" ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

또는 VS Code 사용 시:
```bash
code ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

### 15-2. Apple Silicon (M1/M2/M3/M4) 최종 설정

> ⚠️ 기존 내용을 **전부 지우고** 아래 내용 전체를 붙여넣으세요!  
> `여기에_사용자이름` → 내 Mac 사용자 이름으로 교체  
> 각 토큰 값은 앞 단계에서 발급받은 것으로 교체

```json
{
  "globalShortcut": "Ctrl+Space",
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/여기에_사용자이름/Desktop",
        "/Users/여기에_사용자이름/Documents",
        "/Users/여기에_사용자이름/Downloads"
      ]
    },
    "memory": {
      "command": "/opt/homebrew/bin/node",
      "args": [
        "/opt/homebrew/lib/node_modules/@modelcontextprotocol/server-memory/dist/index.js"
      ]
    },
    "github": {
      "command": "/usr/local/bin/github-mcp-server",
      "args": ["stdio"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_여기에_GitHub_PAT_입력"
      }
    },
    "tavily-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "tavily-mcp@latest"
      ],
      "env": {
        "TAVILY_API_KEY": "tvly-dev-여기에_Tavily_API_Key_입력"
      }
    },
    "desktop-commander": {
      "command": "npx",
      "args": [
        "-y",
        "@wonderwhy-er/desktop-commander"
      ]
    },
    "notion-mcp": {
      "command": "/opt/homebrew/bin/node",
      "args": [
        "/Users/여기에_사용자이름/dev/notion-mcp-server/node_modules/@sueran/notion-mcp-server/bin/cli.mjs",
        "stdio"
      ],
      "env": {
        "NOTION_TOKEN": "ntn_여기에_Notion_토큰_입력"
      }
    },
    "supabase-mcp": {
      "command": "npx",
      "args": ["-y", "@supabase/mcp-server-supabase@latest"],
      "env": {
        "SUPABASE_ACCESS_TOKEN": "sbp_여기에_Supabase_토큰_입력"
      }
    },
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@executeautomation/playwright-mcp-server"
      ]
    },
    "gdrive": {
      "command": "node",
      "args": [
        "/opt/homebrew/lib/node_modules/@modelcontextprotocol/server-gdrive/dist/index.js"
      ],
      "env": {
        "GDRIVE_CREDENTIALS_PATH": "/Users/여기에_사용자이름/Library/Application Support/Claude/gdrive-credentials.json"
      }
    }
  },
  "preferences": {
    "coworkWebSearchEnabled": true,
    "coworkScheduledTasksEnabled": false,
    "sidebarMode": "chat"
  }
}
```

### 15-3. Intel Mac 최종 설정

Intel Mac 사용자는 `memory`와 `notion-mcp`, `gdrive` 의 node 경로만 다릅니다:
```json
"memory": {
  "command": "/usr/local/bin/node",
  "args": [
    "/usr/local/lib/node_modules/@modelcontextprotocol/server-memory/dist/index.js"
  ]
},
"notion-mcp": {
  "command": "/usr/local/bin/node",
  "args": [
    "/Users/여기에_사용자이름/dev/notion-mcp-server/node_modules/@sueran/notion-mcp-server/bin/cli.mjs",
    "stdio"
  ],
  "env": {
    "NOTION_TOKEN": "ntn_여기에_Notion_토큰_입력"
  }
},
"gdrive": {
  "command": "node",
  "args": [
    "/usr/local/lib/node_modules/@modelcontextprotocol/server-gdrive/dist/index.js"
  ],
  "env": {
    "GDRIVE_CREDENTIALS_PATH": "/Users/여기에_사용자이름/Library/Application Support/Claude/gdrive-credentials.json"
  }
}
```

### 15-4. 파일 저장

- TextEdit: `Command + S`
- VS Code: `Command + S`

---

## STEP 16 – 설정 완료 확인 방법

### 16-1. Claude Desktop 완전 종료 후 재시작

1. 화면 상단 메뉴바에서 **"Claude"** → **"Quit Claude"** 클릭  
   또는 `Command + Q`
2. Dock에서 Claude 아이콘 더블클릭으로 재시작

### 16-2. MCP 서버 작동 확인

1. Claude Desktop 실행 후 새 대화 시작
2. 채팅창 아래쪽 **🔌 플러그 아이콘** 또는 **🔨 망치 아이콘** 클릭
3. 아래 9개 서버가 모두 보이면 ✅ 성공!
   ```
   ✅ filesystem
   ✅ memory
   ✅ github
   ✅ tavily-mcp
   ✅ desktop-commander
   ✅ notion-mcp
   ✅ supabase-mcp
   ✅ playwright
   ✅ gdrive
   ```

### 16-3. 실제 동작 테스트

**Filesystem 테스트:**
```
내 Mac 바탕화면에 있는 파일 목록을 보여줘
```

**Tavily 웹 검색 테스트:**
```
오늘 최신 AI 뉴스를 검색해줘
```

**GitHub 테스트:**
```
내 GitHub 레포지토리 목록을 보여줘
```

**Memory 테스트:**
```
내 이름은 윤서진이야. 기억해줘.
```
(Claude 재시작 후)
```
내 이름이 뭐야?
```

---

## ❗ 자주 발생하는 오류 해결법

### 오류 1: "command not found: brew"
```
zsh: command not found: brew
```
**해결법**: STEP 2-3 의 Apple Silicon 추가 설정을 다시 실행하세요:
```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

---

### 오류 2: "command not found: npx"
```
zsh: command not found: npx
```
**해결법**: Terminal을 완전히 닫고 새로 열어서 다시 시도하세요.  
그래도 안 되면:
```bash
brew reinstall node
```

---

### 오류 3: MCP 서버가 목록에 안 보임
**해결법**:
1. 설정 파일 JSON 문법 오류 확인
2. `https://jsonlint.com` 에서 설정 파일 내용 붙여넣고 **"Validate JSON"** 클릭
3. 빨간 오류 줄이 있으면 해당 위치 수정
4. Claude 완전 종료 후 재시작

---

### 오류 4: "permission denied" 오류
```
permission denied: /usr/local/bin/github-mcp-server
```
**해결법**:
```bash
sudo chmod +x /usr/local/bin/github-mcp-server
```
Mac 비밀번호 입력 후 Enter

---

### 오류 5: node 경로 오류
```
Error: Cannot find module '...'
```
**해결법**: 실제 node 경로를 다시 확인하고 설정 파일에 반영:
```bash
which node
npm root -g
```

---

### 오류 6: GitHub 인증 오류
```
Error: Bad credentials
```
**해결법**: GitHub PAT를 새로 발급받아 설정 파일의  
`GITHUB_PERSONAL_ACCESS_TOKEN` 값을 교체하세요.

---

### 오류 7: Google Drive 인증 실패
**해결법**:
1. `gdrive-credentials.json` 경로에 공백이 있는 경우 따옴표로 감싸기
2. Google Cloud Console → OAuth 동의 화면 → 테스트 사용자에 본인 이메일 추가 확인
3. STEP 14-3 최초 인증 다시 실행

---

### 오류 8: macOS Gatekeeper 차단
```
"github-mcp-server"은(는) 개발자를 확인할 수 없기 때문에 열 수 없습니다.
```
**해결법**:
```bash
sudo xattr -rd com.apple.quarantine /usr/local/bin/github-mcp-server
```

---

## 🎉 완료! 요약 체크리스트

- [ ] Mac 종류 확인 (Apple Silicon / Intel) 완료
- [ ] Homebrew 설치 완료 (`brew --version` 확인)
- [ ] Node.js 설치 완료 (`node --version` 확인)
- [ ] Node.js 경로 메모 완료 (`which node`, `npm root -g`)
- [ ] Claude Desktop 설치 및 로그인 완료
- [ ] `@modelcontextprotocol/server-memory` npm 전역 설치 완료
- [ ] `@modelcontextprotocol/server-gdrive` npm 전역 설치 완료
- [ ] github-mcp-server Mac 바이너리 다운로드 및 설치 완료
- [ ] GitHub Personal Access Token 발급 완료
- [ ] Tavily API Key 발급 완료
- [ ] Notion Integration 토큰 발급 완료
- [ ] Notion 페이지에 Integration 연결 완료
- [ ] Supabase Personal Access Token 발급 완료
- [ ] Google Drive OAuth JSON 파일 저장 완료
- [ ] 최초 Google Drive 인증 실행 완료
- [ ] `claude_desktop_config.json` 파일에 모든 토큰/경로 입력 완료
- [ ] Claude Desktop 재시작 후 9개 서버 모두 ✅ 확인

---

## 📊 Windows vs Mac 경로 비교표

| 항목 | Windows | Mac (Apple Silicon) | Mac (Intel) |
|---|---|---|---|
| 설정 파일 위치 | `%APPDATA%\Claude\claude_desktop_config.json` | `~/Library/Application Support/Claude/claude_desktop_config.json` | 동일 |
| node 실행 파일 | `C:\Program Files\nodejs\node.exe` | `/opt/homebrew/bin/node` | `/usr/local/bin/node` |
| npm 전역 모듈 경로 | `C:\Users\[이름]\AppData\Roaming\npm\node_modules\` | `/opt/homebrew/lib/node_modules/` | `/usr/local/lib/node_modules/` |
| 홈 폴더 | `C:\Users\[이름]\` | `/Users/[이름]/` | 동일 |
| 터미널 앱 | cmd / PowerShell | Terminal | 동일 |
| 사용자 이름 확인 | `echo %USERNAME%` | `echo $USER` | 동일 |

---

> 📌 **보안 주의사항**  
> 이 설정 파일에는 **민감한 비밀 토큰**들이 포함되어 있습니다.  
> - 설정 파일을 타인에게 공유하지 마세요
> - GitHub 등에 절대 올리지 마세요  
> - 토큰이 유출되었다면 즉시 각 서비스에서 토큰을 삭제하고 재발급하세요

---

*가이드 작성 기준: 2026년 3월 | macOS Monterey 이상 기준 (Apple Silicon / Intel 모두 포함)*
