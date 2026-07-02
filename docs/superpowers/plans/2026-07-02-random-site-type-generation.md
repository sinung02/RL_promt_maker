# 사이트 유형(기능/구조) 랜덤 생성 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `mockup.html`이 기술 스택/버그와 별개로 "사이트 유형"(이커머스, 블로그 등)도 랜덤 선택하게 하여, 결과 프롬프트의 페이지/기능/폴더 구조가 매번 달라지게 한다.

**Architecture:** 새 데이터 파일 `siteTypes.json`(약 100개 유형, 각 유형은 name/targetUsers/pages/features)을 추가하고, `mockup.html`의 `loadData/generateSample/buildFolderStructure/renderResult`를 확장해 이를 읽고 반영한다. 순수 정적 HTML/JS라 빌드 도구나 테스트 러너가 없으므로, 각 단계는 브라우저 수동 확인 또는 `node -e` 스크립트로 검증한다.

**Tech Stack:** Vanilla JS (ES2020+), 정적 JSON 데이터 파일, 로컬 정적 서버(`python -m http.server` 등)로 `file://` 제약 회피.

## Global Constraints

- 이 디렉토리는 git 저장소가 아니므로(`Is a git repository: false`) 각 태스크의 "커밋" 단계는 생략한다. 대신 각 태스크 종료 시 파일 저장 확인으로 대체한다.
- 기존 카테고리(frontend/backend/database/infrastructure/design/errors)의 랜덤 로직과 UI는 변경하지 않는다. 사이트 유형은 완전히 독립적인 새 카테고리로 추가한다.
- `siteTypes.json`의 각 항목은 `{ name: string, targetUsers: string, pages: string[], features: string[] }` 형태를 따른다 (설계 문서 `docs/superpowers/specs/2026-07-02-random-site-type-generation-design.md` 참조).
- `pages` 배열의 각 문자열은 폴더명으로 그대로 재사용되므로 `/`, `\`, 개행 문자를 포함하지 않는다.

---

### Task 1: `siteTypes.json` 데이터 파일 작성

**Files:**
- Create: `C:\Users\user\Downloads\claude_ai\siteTypes.json`
- Test: 임시 검증 스크립트(`node -e ...`, 파일로 저장하지 않음)

**Interfaces:**
- Produces: `siteTypes.json` — 최상위가 배열이며 각 원소는 `{ name, targetUsers, pages: string[], features: string[] }`. Task 2 이후 모든 태스크가 이 파일을 `fetch`로 읽는다.

- [ ] **Step 1: `siteTypes.json` 작성**

`C:\Users\user\Downloads\claude_ai\siteTypes.json`을 새로 만들고, 서로 다른 도메인을 다루는 사이트 유형을 최소 90개 이상 작성한다. 각 원소는 다음 형태를 따른다 (예시 5개, 실제로는 90개 이상):

```json
[
  {
    "name": "이커머스",
    "targetUsers": "온라인으로 상품을 구매하는 일반 소비자 (B2C)",
    "pages": ["상품목록", "상품상세", "장바구니", "결제", "마이페이지"],
    "features": ["장바구니 담기", "결제 연동", "리뷰/평점", "찜하기"]
  },
  {
    "name": "블로그/미디어",
    "targetUsers": "글을 쓰고 읽는 개인 크리에이터와 독자",
    "pages": ["글목록", "글상세", "카테고리", "작성/수정", "댓글"],
    "features": ["마크다운 에디터", "댓글", "태그 필터", "좋아요"]
  },
  {
    "name": "실시간 채팅",
    "targetUsers": "친구/팀과 실시간으로 대화하는 사용자",
    "pages": ["채팅목록", "채팅방", "친구목록", "프로필설정"],
    "features": ["실시간 메시지 전송", "읽음 표시", "파일 전송", "이모지 반응"]
  },
  {
    "name": "예약 시스템",
    "targetUsers": "매장/서비스를 예약하는 고객과 매장 운영자",
    "pages": ["매장목록", "매장상세", "예약캘린더", "예약내역", "관리자대시보드"],
    "features": ["날짜/시간 선택", "예약 확정 알림", "예약 취소", "노쇼 관리"]
  },
  {
    "name": "온라인 강의 (LMS)",
    "targetUsers": "강의를 수강하는 학생과 강의를 개설하는 강사",
    "pages": ["강의목록", "강의상세", "수강페이지", "수료증", "강사대시보드"],
    "features": ["동영상 스트리밍", "진도율 추적", "퀴즈", "수료증 발급"]
  }
]
```

90개 이상을 채울 때는 다음과 같은 다양한 카테고리에서 고르게 뽑아 중복 없이 작성한다 (각 카테고리에서 여러 개씩): 커머스(중고거래, 구독박스, 경매), 콘텐츠/미디어(뉴스, 웹툰, 팟캐스트), 커뮤니케이션(SNS, 포럼, 화상회의), 생산성(할일관리, 노트, 프로젝트관리), 헬스/라이프스타일(운동기록, 식단관리, 명상), 금융(가계부, 투자, 결제/송금), 교육(LMS, 어학, 시험문제은행), 여행/예약(숙박, 항공, 레스토랑 예약), 부동산, 채용/구인구직, 헬스케어/원격진료, 반려동물, 육아, 이벤트/티켓팅, 크라우드펀딩, 중고/렌탈, 배달/음식주문, 물류/재고관리, 고객지원(헬프데스크), 설문/투표, 사내 인트라넷/HR, IoT 대시보드, 게임 커뮤니티, 예술/전시 플랫폼, 법률/계약관리.

`name`은 모두 서로 달라야 하며, `pages`와 `features`는 각 유형당 최소 3개 이상씩 작성한다.

- [ ] **Step 2: 구조 검증**

Run:
```bash
node -e "
const data = require('./siteTypes.json');
if (!Array.isArray(data)) throw new Error('최상위는 배열이어야 함');
if (data.length < 90) throw new Error('90개 미만: ' + data.length);
const names = new Set();
for (const item of data) {
  if (typeof item.name !== 'string' || !item.name) throw new Error('name 누락: ' + JSON.stringify(item));
  if (names.has(item.name)) throw new Error('중복 name: ' + item.name);
  names.add(item.name);
  if (typeof item.targetUsers !== 'string' || !item.targetUsers) throw new Error('targetUsers 누락: ' + item.name);
  if (!Array.isArray(item.pages) || item.pages.length < 3) throw new Error('pages 부족: ' + item.name);
  if (!Array.isArray(item.features) || item.features.length < 3) throw new Error('features 부족: ' + item.name);
  for (const p of item.pages) {
    if (/[\\/\\\\\\n]/.test(p)) throw new Error('pages에 폴더명으로 쓸 수 없는 문자: ' + p);
  }
}
console.log('OK:', data.length, '개 사이트 유형 검증 통과');
"
```
Expected: `OK: <N>개 사이트 유형 검증 통과` (N >= 90). 에러가 나면 해당 항목을 고치고 재실행한다.

---

### Task 2: `siteTypes.json` 로딩 + 후보 목록 UI 추가

**Files:**
- Modify: `C:\Users\user\Downloads\claude_ai\mockup.html:341-344` (UI에 사이트 유형 후보 박스 추가)
- Modify: `C:\Users\user\Downloads\claude_ai\mockup.html:427` (`let stackOptions = {}; let errorPool = []; let currentSample = null;` 옆에 `siteTypes` 전역 변수 추가)
- Modify: `C:\Users\user\Downloads\claude_ai\mockup.html:545-564` (`loadData()`에서 `siteTypes.json` 함께 fetch)

**Interfaces:**
- Consumes: Task 1에서 만든 `siteTypes.json` (배열, 각 원소 `{name, targetUsers, pages, features}`)
- Produces: 전역 변수 `siteTypes` (배열). Task 3이 `pickRandom(siteTypes)`로 사용한다. DOM에 `id="stackSiteType"` 요소가 후보 이름 목록을 표시한다.

- [ ] **Step 1: UI에 사이트 유형 후보 박스 추가**

`mockup.html:341-344`의 다음 블록:

```html
        <div class="stack-item" style="grid-column: 1 / -1;">
          <label>Design Concept</label>
          <div class="candidate-list" id="stackDesign"></div>
        </div>
```

바로 뒤에 아래 블록을 추가한다:

```html
        <div class="stack-item" style="grid-column: 1 / -1;">
          <label>Site Type</label>
          <div class="candidate-list" id="stackSiteType"></div>
        </div>
```

- [ ] **Step 2: `siteTypes` 전역 변수 추가**

`mockup.html:427`의 다음 줄:

```javascript
  let stackOptions = {};
  let errorPool = [];
  let currentSample = null;
```

을 다음으로 교체한다:

```javascript
  let stackOptions = {};
  let errorPool = [];
  let siteTypes = [];
  let currentSample = null;
```

- [ ] **Step 3: `loadData()`에서 `siteTypes.json` 함께 로드**

`mockup.html:545-564`의 `loadData()` 전체를:

```javascript
  async function loadData() {
    try {
      const [dummyRes, errorsRes] = await Promise.all([
        fetch('./dummy-data.json'),
        fetch('./errors.json'),
      ]);
      const dummyData = await dummyRes.json();
      stackOptions = dummyData.stackOptions;
      errorPool = await errorsRes.json();

      document.getElementById('stackFrontend').textContent = stackOptions.frontend.join(', ');
      document.getElementById('stackBackend').textContent = stackOptions.backend.join(', ');
      document.getElementById('stackDatabase').textContent = stackOptions.database.join(', ');
      document.getElementById('stackInfrastructure').textContent = stackOptions.infrastructure.join(', ');
      document.getElementById('stackDesign').textContent = stackOptions.design.join(', ');
      document.getElementById('errorPoolCount').textContent = errorPool.length;
    } catch (err) {
      console.error('dummy-data.json/errors.json 로드 실패 (file:// 로 직접 열었다면 로컬 서버로 실행해야 합니다):', err);
    }
  }
```

다음으로 교체한다:

```javascript
  async function loadData() {
    try {
      const [dummyRes, errorsRes, siteTypesRes] = await Promise.all([
        fetch('./dummy-data.json'),
        fetch('./errors.json'),
        fetch('./siteTypes.json'),
      ]);
      const dummyData = await dummyRes.json();
      stackOptions = dummyData.stackOptions;
      errorPool = await errorsRes.json();
      siteTypes = await siteTypesRes.json();

      document.getElementById('stackFrontend').textContent = stackOptions.frontend.join(', ');
      document.getElementById('stackBackend').textContent = stackOptions.backend.join(', ');
      document.getElementById('stackDatabase').textContent = stackOptions.database.join(', ');
      document.getElementById('stackInfrastructure').textContent = stackOptions.infrastructure.join(', ');
      document.getElementById('stackDesign').textContent = stackOptions.design.join(', ');
      document.getElementById('stackSiteType').textContent = siteTypes.map(t => t.name).join(', ');
      document.getElementById('errorPoolCount').textContent = errorPool.length;
    } catch (err) {
      console.error('dummy-data.json/errors.json/siteTypes.json 로드 실패 (file:// 로 직접 열었다면 로컬 서버로 실행해야 합니다):', err);
    }
  }
```

- [ ] **Step 4: 브라우저에서 로딩 확인**

Run (프로젝트 루트에서):
```bash
python -m http.server 8080
```

브라우저로 `http://localhost:8080/mockup.html` 접속 후:
1. 왼쪽 패널 "기술 스택 후보 풀"에 새 "Site Type" 박스가 보이고 Task 1에서 만든 유형 이름들이 콤마로 나열되는지 확인한다.
2. 개발자 도구 콘솔에 에러가 없는지 확인한다.

Expected: "Site Type" 박스에 90개 이상의 유형명이 나열됨, 콘솔 에러 없음. 서버는 확인 후 Ctrl+C로 종료한다.

---

### Task 3: `generateSample()`에 사이트 유형 랜덤 선택 추가

**Files:**
- Modify: `C:\Users\user\Downloads\claude_ai\mockup.html:466-481`

**Interfaces:**
- Consumes: 전역 `siteTypes` (Task 2), 함수 `pickRandom(list)` (기존, mockup.html:438-440)
- Produces: `generateSample()`이 반환하는 sample 객체에 `siteType: {name, targetUsers, pages, features}` 필드 추가. Task 4, 5가 `sample.siteType`을 사용한다.

- [ ] **Step 1: `generateSample()` 수정**

`mockup.html:466-481`의 다음 블록:

```javascript
  function generateSample(label) {
    const siteId = (label || '').trim() || 'untitled';
    return {
      siteId,
      createdAt: formatNow(),
      port: nextPort(),
      stack: {
        frontend: pickRandom(stackOptions.frontend),
        backend: pickRandom(stackOptions.backend),
        database: pickRandom(stackOptions.database),
        infrastructure: pickRandom(stackOptions.infrastructure),
        design: pickRandom(stackOptions.design),
      },
      errors: pickRandomUnique(errorPool, 3),
    };
  }
```

을 다음으로 교체한다:

```javascript
  function generateSample(label) {
    const siteId = (label || '').trim() || 'untitled';
    return {
      siteId,
      createdAt: formatNow(),
      port: nextPort(),
      stack: {
        frontend: pickRandom(stackOptions.frontend),
        backend: pickRandom(stackOptions.backend),
        database: pickRandom(stackOptions.database),
        infrastructure: pickRandom(stackOptions.infrastructure),
        design: pickRandom(stackOptions.design),
      },
      siteType: pickRandom(siteTypes),
      errors: pickRandomUnique(errorPool, 3),
    };
  }
```

- [ ] **Step 2: 브라우저 콘솔에서 확인**

`http://localhost:8080/mockup.html`을 다시 서빙한 상태로(Task 2 Step 4와 동일하게 `python -m http.server 8080` 실행) 개발자 도구 콘솔을 열고 다음을 실행한다:

```javascript
generateSample('test')
```

Expected: 반환된 객체에 `siteType` 필드가 있고, `siteType.name`, `siteType.targetUsers`, `siteType.pages`(배열), `siteType.features`(배열)가 모두 채워져 있음. 여러 번 실행해 `siteType.name`이 매번 달라질 수 있음을 확인한다.

---

### Task 4: `buildFolderStructure()`에 페이지별 폴더 반영

**Files:**
- Modify: `C:\Users\user\Downloads\claude_ai\mockup.html:490-498`

**Interfaces:**
- Consumes: `sample.siteType.pages` (Task 3에서 추가된 필드, string 배열)
- Produces: `buildFolderStructure(sample)`이 반환하는 문자열 배열에 `frontend/pages/<page>/`, `backend/routes/<page>/` 항목 포함. Task 5의 `renderResult()`가 그대로 사용한다.

- [ ] **Step 1: `buildFolderStructure()` 수정**

`mockup.html:490-498`의 다음 블록:

```javascript
  function buildFolderStructure(sample) {
    return [
      `${sample.siteId}/`,
      `├── frontend/  (${sample.stack.frontend})`,
      `├── backend/   (${sample.stack.backend})`,
      `├── db/        (${sample.stack.database})`,
      `└── infra/     (${sample.stack.infrastructure})`,
    ];
  }
```

을 다음으로 교체한다:

```javascript
  function buildFolderStructure(sample) {
    const pages = sample.siteType.pages;
    const frontendPages = pages.map((page, i) =>
      `│   ${i === pages.length - 1 ? '└──' : '├──'} pages/${page}/`
    );
    const backendRoutes = pages.map((page, i) =>
      `│   ${i === pages.length - 1 ? '└──' : '├──'} routes/${page}/`
    );
    return [
      `${sample.siteId}/`,
      `├── frontend/  (${sample.stack.frontend})`,
      ...frontendPages,
      `├── backend/   (${sample.stack.backend})`,
      ...backendRoutes,
      `├── db/        (${sample.stack.database})`,
      `└── infra/     (${sample.stack.infrastructure})`,
    ];
  }
```

- [ ] **Step 2: 브라우저 콘솔에서 확인**

`python -m http.server 8080`을 실행한 채로 `http://localhost:8080/mockup.html`의 콘솔에서:

```javascript
buildFolderStructure(generateSample('test')).join('\n')
```

Expected: 출력에 `frontend/`와 `backend/` 아래로 `siteType.pages`에 있는 각 페이지명이 `pages/<page명>/`, `routes/<page명>/` 형태로 나타남. `db/`, `infra/` 줄은 이전과 동일하게 페이지 하위 항목 없이 한 줄만 있음.

---

### Task 5: `renderResult()`에 사이트 유형 배지 + 프롬프트 섹션 추가

**Files:**
- Modify: `C:\Users\user\Downloads\claude_ai\mockup.html:500-534`

**Interfaces:**
- Consumes: `sample.siteType` (Task 3), `buildFolderStructure(sample)` (Task 4, 이미 페이지 반영됨)
- Produces: `#stackSummary`에 Site Type 배지 추가, `#promptOutput`에 `## 사이트 유형 및 대상`, `## 페이지 구성`, `## 핵심 기능` 섹션 추가 (기존 `## 기술 스택` 뒤, `## 의도된 오류 주입 규칙` 앞).

- [ ] **Step 1: `renderResult()` 수정**

`mockup.html:500-534`의 다음 블록:

```javascript
  function renderResult(sample) {
    currentSample = sample;
    document.getElementById('resultSiteId').textContent = sample.siteId;
    document.getElementById('resultCreatedAt').textContent = sample.createdAt;
    document.getElementById('resultPort').textContent = `PORT ${sample.port}`;

    const stackLabels = { frontend: 'Frontend', backend: 'Backend', database: 'DB', infrastructure: 'Infra', design: 'Design' };
    document.getElementById('stackSummary').innerHTML = Object.entries(stackLabels)
      .map(([key, label]) => `<span class="stack-badge">${label}: ${escapeHtml(sample.stack[key])}</span>`)
      .join('');

    const errorLines = sample.errors
      .map(title => `// INTENTIONAL GUI BUG: ${escapeHtml(title)}`)
      .join('\n');

    document.getElementById('promptOutput').innerHTML =
`<span class="cmt"># SITE ID: ${escapeHtml(sample.siteId)} | PORT: ${sample.port} | AUTO-GENERATED PROMPT</span>

<span class="kw">## 프로젝트 개요</span>
아래 명세에 따라 풀스택 웹 프로젝트를 즉시 빌드하라.
폴더명: <span class="val">${escapeHtml(sample.siteId)}/</span>
로컬 포트: <span class="val">${sample.port}</span>

<span class="kw">## 기술 스택</span>
- Frontend : <span class="val">${escapeHtml(sample.stack.frontend)}</span>
- Backend  : <span class="val">${escapeHtml(sample.stack.backend)}</span>
- Database : <span class="val">${escapeHtml(sample.stack.database)}</span>
- Infra    : <span class="val">${escapeHtml(sample.stack.infrastructure)}</span>
- Design   : <span class="val">${escapeHtml(sample.stack.design)}</span>

<span class="kw">## 의도된 오류 주입 규칙</span>
<span class="err">${errorLines}</span>

<span class="kw">## 폴더 구조</span>
${buildFolderStructure(sample).map(escapeHtml).join('\n')}`;

    document.getElementById('errorList').innerHTML = sample.errors.map(title =>
      `<div class="error-row">
        <span class="e-desc">${escapeHtml(title)}</span>
      </div>`
    ).join('');

    renderErrorsBox(sample.errors);
  }
```

을 다음으로 교체한다:

```javascript
  function renderResult(sample) {
    currentSample = sample;
    document.getElementById('resultSiteId').textContent = sample.siteId;
    document.getElementById('resultCreatedAt').textContent = sample.createdAt;
    document.getElementById('resultPort').textContent = `PORT ${sample.port}`;

    const stackLabels = { frontend: 'Frontend', backend: 'Backend', database: 'DB', infrastructure: 'Infra', design: 'Design' };
    document.getElementById('stackSummary').innerHTML = Object.entries(stackLabels)
      .map(([key, label]) => `<span class="stack-badge">${label}: ${escapeHtml(sample.stack[key])}</span>`)
      .join('') + `<span class="stack-badge">Site Type: ${escapeHtml(sample.siteType.name)}</span>`;

    const errorLines = sample.errors
      .map(title => `// INTENTIONAL GUI BUG: ${escapeHtml(title)}`)
      .join('\n');

    const pageLines = sample.siteType.pages.map(escapeHtml).join(', ');
    const featureLines = sample.siteType.features.map(escapeHtml).join(', ');

    document.getElementById('promptOutput').innerHTML =
`<span class="cmt"># SITE ID: ${escapeHtml(sample.siteId)} | PORT: ${sample.port} | AUTO-GENERATED PROMPT</span>

<span class="kw">## 프로젝트 개요</span>
아래 명세에 따라 풀스택 웹 프로젝트를 즉시 빌드하라.
폴더명: <span class="val">${escapeHtml(sample.siteId)}/</span>
로컬 포트: <span class="val">${sample.port}</span>

<span class="kw">## 기술 스택</span>
- Frontend : <span class="val">${escapeHtml(sample.stack.frontend)}</span>
- Backend  : <span class="val">${escapeHtml(sample.stack.backend)}</span>
- Database : <span class="val">${escapeHtml(sample.stack.database)}</span>
- Infra    : <span class="val">${escapeHtml(sample.stack.infrastructure)}</span>
- Design   : <span class="val">${escapeHtml(sample.stack.design)}</span>

<span class="kw">## 사이트 유형 및 대상</span>
유형: <span class="val">${escapeHtml(sample.siteType.name)}</span>
대상: ${escapeHtml(sample.siteType.targetUsers)}

<span class="kw">## 페이지 구성</span>
- ${pageLines}

<span class="kw">## 핵심 기능</span>
- ${featureLines}

<span class="kw">## 의도된 오류 주입 규칙</span>
<span class="err">${errorLines}</span>

<span class="kw">## 폴더 구조</span>
${buildFolderStructure(sample).map(escapeHtml).join('\n')}`;

    document.getElementById('errorList').innerHTML = sample.errors.map(title =>
      `<div class="error-row">
        <span class="e-desc">${escapeHtml(title)}</span>
      </div>`
    ).join('');

    renderErrorsBox(sample.errors);
  }
```

- [ ] **Step 2: 브라우저에서 전체 흐름 수동 확인**

`python -m http.server 8080`을 실행한 채로 `http://localhost:8080/mockup.html`에서:

1. "랜덤 생성" 버튼을 클릭한다.
2. "선택된 기술 스택" 카드에 `Site Type: <유형명>` 배지가 보이는지 확인한다.
3. "최종 생성 프롬프트" 카드에 `## 사이트 유형 및 대상`, `## 페이지 구성`, `## 핵심 기능` 섹션이 순서대로 나타나고, `## 폴더 구조`에 `pages/`, `routes/` 하위 항목이 페이지 수만큼 나타나는지 확인한다.
4. "복사" 버튼을 클릭하고, 텍스트 편집기에 붙여넣어 위 3번과 동일한 내용(HTML 태그 없이 순수 텍스트)이 복사되었는지 확인한다.
5. "랜덤 생성"을 5회 이상 반복 클릭해 매번 Site Type/페이지/기능이 바뀌는지 확인한다.

Expected: 모든 항목이 매 클릭마다 갱신되고, 복사된 텍스트가 화면에 보이는 프롬프트와 정확히 일치함. 콘솔 에러 없음.

---

## Self-Review Notes

- 스펙의 데이터 스키마, 폴더 반영 범위(frontend+backend 양쪽), UI 배치(Design Concept 옆 전체 너비 항목), 프롬프트 섹션 위치(기술 스택 뒤, 의도된 오류 주입 규칙 앞) 모두 Task 1~5에서 다뤄짐.
- `copyFinalPrompt()`는 이미 `promptOutput.textContent`를 복사하므로 별도 태스크 불필요 (스펙의 "영향받지 않는 부분"과 일치).
- 모든 코드 스텝에 실제 diff 전문을 포함했고, "TBD"/"적절히 처리" 같은 플레이스홀더 없음.
