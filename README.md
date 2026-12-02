# Hansol Studio

아이폰에서 여는 개인 대시보드. GitHub Pages로 열리고, 화면 내용은 `data.json` 하나에서 읽어요.

- 주소: <https://1sound1.github.io/HANSOL-STUDIO/>
- 첫 화면 비밀번호 잠금이 걸려 있어요. 한 번 열면 그 브라우저에서는 다시 묻지 않고, 우측 상단 **잠금** 버튼으로 다시 잠글 수 있어요.

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면·디자인·동작 전부 (보통 건드리지 않아요) |
| `data.json` | 내용 전부 — 숫자, 일정, 목록, 업데이트 시각 |
| `assets/office-map.jpg` | 오피스 아이소메트릭 일러스트 |

## 매일 갱신하는 법

1. `data.json`의 `updated_at`을 `"YYYY-MM-DD HH:MM"` 형식으로 바꿔요.
2. 숫자·일정·목록을 고쳐요. 날짜는 `12/2`, `12/3`처럼 확정 날짜로 적고 "오늘", "내일" 같은 표현은 쓰지 않아요.
3. 커밋하고 푸시하면 1분 안에 사이트에 반영돼요.

```bash
cd /workspace/hansol-studio-repo
# data.json 수정 후
git add data.json
git commit -m "chore: data.json 갱신 (YYYY-MM-DD HH:MM)"
git push
```

사이트가 캐시를 잡고 있으면 `https://1sound1.github.io/HANSOL-STUDIO/?t=...`처럼 뒤에 아무 값이나 붙여 새로 열면 돼요. `index.html`이 `data.json`을 `?t=` 붙여 불러오니 보통은 그냥 새로고침해도 최신이 보여요.

## 개인정보 원칙

이 저장소는 공개예요. `data.json`에는 품목명, 건수, 포인트 잔액, 일정, 날짜 같은 요약 정보만 넣어요. 이름·주소·전화번호·생일·계정 아이디·블로그 주소는 넣지 않아요.

## data.json 구조

```jsonc
{
  "updated_at": "2026-12-02 11:50",   // 헤더의 "업데이트 ..." 표시
  "hero":    { "title_html": "...<mark>...</mark>...", "pills": [...] },
  "office":  { "rows": [ { "when": "12/3", "sub": "목", "title": "...", "desc": "...", "tag": "4건+", "tab": "experience", "focus": "exp-pending" } ] },
  "experience": { "stats": [...], "note": "...", "timeline": [...], "holds": [...] },
  "blog":    { "stats": [...], "drafts": [...], "routines": [...], "principles": [...] },
  "rewards": { "naver": {...}, "minis": [...], "progs": [...] },
  "memo":    { "routines": [...], "special": [...], "switches": [...], "todos": [...] }
}
```

`tab`/`focus`는 그 줄을 눌렀을 때 이동할 탭과 강조할 카드예요 (`office`, `experience`, `blog`, `rewards`, `memo` / `blog-drafts`, `exp-pending`, `reward-naver`, `memo-special`, `memo-criteria`).
