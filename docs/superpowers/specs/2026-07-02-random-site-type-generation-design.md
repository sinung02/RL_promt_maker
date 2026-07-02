# 사이트 유형(기능/구조) 랜덤 생성 — 설계 문서

## 배경 및 목적

`mockup.html`은 PPO 에이전트 훈련용 프롬프트를 랜덤 생성하는 도구다. 현재는 기술 스택(frontend/backend/database/infrastructure/design)과 버그 3개만 랜덤화되고, 사이트의 실제 기능·페이지 구조·폴더 구조는 항상 고정 템플릿(`frontend/`, `backend/`, `db/`, `infra/`)이었다.

PPO 에이전트가 다양한 상황에 일반화되려면, 매번 다른 종류의 웹사이트(이커머스, 블로그, 대시보드 등)와 그에 맞는 기능·페이지·폴더 구조가 생성되어야 한다. 이 문서는 "사이트 유형"이라는 새 랜덤 축을 추가하는 설계를 다룬다.

## 데이터 스키마

새 파일 `siteTypes.json`을 추가한다. 배열 형태이며 각 원소는 다음 필드를 가진다.

```json
{
  "name": "이커머스",
  "targetUsers": "온라인으로 상품을 구매하는 일반 소비자 (B2C)",
  "pages": ["상품목록", "상품상세", "장바구니", "결제", "마이페이지"],
  "features": ["장바구니 담기", "결제 연동", "리뷰/평점", "찜하기"]
}
```

- `name`: 사이트 유형 라벨
- `targetUsers`: 대상 사용자층/업종 설명 (한 문장)
- `pages`: 핵심 페이지 목록 (문자열 배열, 폴더명으로도 그대로 사용됨)
- `features`: 핵심 기능 목록 (문자열 배열)

`stackOptions`(기술 스택)와는 완전히 독립적인 카테고리로 취급한다 — 기술 스택과 사이트 유형이 자유롭게 조합되어야 훈련 샘플의 다양성이 극대화된다 (예: React+이커머스, Vue+블로그 등 모든 조합이 가능).

초안 데이터는 Claude가 약 100개 사이트 유형으로 작성하며, 사용자가 이후 검토/수정한다.

## 랜덤 생성 로직

`generateSample()`에 `siteType: pickRandom(siteTypes)` 필드를 추가한다. 기존 stack/errors 선택 로직과 동일한 방식(균등 랜덤, 카테고리당 1개)을 따른다.

## 폴더 구조 반영

`buildFolderStructure(sample)`을 확장해 `frontend`와 `backend` 아래에 유형별 페이지를 반영한다.

```
site042/
├── frontend/  (React + Vite)
│   ├── pages/상품목록/
│   ├── pages/상품상세/
│   ├── pages/장바구니/
│   ├── pages/결제/
│   └── pages/마이페이지/
├── backend/   (FastAPI (Python))
│   ├── routes/상품목록/
│   ├── routes/상품상세/
│   ├── routes/장바구니/
│   ├── routes/결제/
│   └── routes/마이페이지/
├── db/        (PostgreSQL)
└── infra/     (Docker + Compose)
```

`db/`, `infra/`는 기존과 동일하게 기술 스택만 표시하고 페이지 단위로 나뉘지 않는다 (도메인 페이지와 무관한 계층이므로).

## UI 반영

왼쪽 패널의 "기술 스택 후보 풀" 그리드에 `Design Concept`와 동일하게 전체 너비 항목으로 "사이트 유형"을 추가한다 (`stackSiteType` 후보 목록 표시).

오른쪽 "선택된 기술 스택" 카드에도 사이트 유형 배지를 추가한다.

## 프롬프트(promptOutput) 반영

"최종 생성 프롬프트" 카드에 새 섹션을 추가한다 (기존 `## 기술 스택` 섹션 뒤, `## 의도된 오류 주입 규칙` 앞):

```
## 사이트 유형 및 대상
유형: 이커머스
대상: 온라인으로 상품을 구매하는 일반 소비자 (B2C)

## 페이지 구성
- 상품목록, 상품상세, 장바구니, 결제, 마이페이지

## 핵심 기능
- 장바구니 담기, 결제 연동, 리뷰/평점, 찜하기
```

`## 폴더 구조` 섹션은 위에서 확장된 `buildFolderStructure` 결과를 그대로 출력한다 (변경 없음, 이미 확장된 트리를 사용).

## 데이터 로딩

`loadData()`에서 `dummy-data.json`, `errors.json`과 함께 `siteTypes.json`을 `fetch`로 불러온다 (기존 `Promise.all` 패턴 확장).

## 영향받지 않는 부분

- 복사 버튼 로직(`copyFinalPrompt`)은 이미 `promptOutput.textContent`를 그대로 복사하므로 별도 수정 불필요.
- 에러 풀(`errorPool`) 및 버그 주입 로직은 그대로 유지.
- "기본 뼈대 프롬프트" 텍스트박스는 여전히 참고용으로만 존재, 로직에 영향 없음.
