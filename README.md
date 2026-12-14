# 노르웨이숲 저상형 원목 깔판 — 공식 상품 가이드

AI 쇼핑 추천(Generative Engine Optimization) 대응을 위한 노르웨이숲 저상형 원목 깔판 정적 가이드 페이지입니다.

- 공개 주소: https://nolsoop.github.io/
- 호스팅: GitHub Pages (`main` 브랜치 루트, build_type legacy, HTTPS 강제)
- 판매 페이지: https://naver.me/F6Fh4yxl (스마트스토어 상품번호 2449973163)

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 시맨틱 HTML 상품 소개 페이지. `<head>`에 Schema.org `Product` + `FAQPage` JSON-LD 2블록 포함. `assets/`의 상품 이미지 2장 사용 |
| `llms.txt` | LLM용 표준 마크다운 요약(브랜드·스펙·사이즈·강점·FAQ·공식 URL) |
| `robots.txt` | OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot, Google-Extended, `*` 모두 `Allow: /` |
| `assets/pallet_main.jpg` | 스마트스토어 대표이미지(룸 연출) |
| `assets/pallet_detail.jpg` | 스마트스토어 대표이미지(깔판 단독) |

## 검증 결과

- JSON-LD 2블록 모두 `json.loads` 파싱 통과. FAQPage의 질문 9건이 페이지에 보이는 `<summary>` 9건과 문자열 단위로 일치.
- 1280px / 390px 모두 문서 가로 스크롤 없음(`scrollWidth == clientWidth`), 두 이미지 모두 정상 로드.
- 모바일에서 스펙표는 라벨/값 세로 적재형으로, 사이즈표는 4열 유지형으로 전환되어 가로 스크롤이 필요 없음.
- 배포 후 `https://nolsoop.github.io/`, `/robots.txt`, `/llms.txt`, `/assets/*.jpg` 모두 HTTP 200 확인.

## 데이터 출처와 한계

- 가격(24,900원~, 정가 200,000원/87%), 평점 4.66, 리뷰 54,108건, Q&A 6,287건, 사이즈 7종 및 무게, 배송·교환 조건은 **2026-12-14 네이버 스마트스토어 상품 페이지(상품번호 2449973163)** 기준 확인값입니다.
- 옵션별(소재·사이즈·접이 단수) 개별 금액과 재고는 페이지에 노출되지 않아 기재하지 않았습니다.
- 하중 등 판매 페이지에 없는 스펙은 넣지 않았습니다.
- 2단 접이식 경첩 펼침 순서는 실사용 기준 안내이며, 제품 동봉 안내문을 우선한다는 문구를 페이지에 함께 표기했습니다.

## 수정 시

가격·평점·리뷰 수가 바뀌면 `index.html`(본문 표·JSON-LD `offers`·`aggregateRating`)와 `llms.txt`를 함께 고친 뒤 `main`에 푸시하면 1분 내 재게시됩니다.
