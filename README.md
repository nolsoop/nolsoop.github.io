# 노르웨이숲 저상형 원목 깔판 — GEO/AEO 시안 패키지

AI 쇼핑 추천(Generative Engine Optimization) 대응을 위한 정적 페이지 시안입니다. 배포 전 참고용이며, 아직 어떤 서버에도 올리지 않았습니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 시맨틱 HTML 상품 소개 페이지. `<head>`에 Schema.org `Product` + `FAQPage` JSON-LD 2블록 포함. `assets/`의 상품 이미지 2장 사용 |
| `llms.txt` | LLM용 표준 마크다운 요약(브랜드·스펙·사이즈·강점·FAQ·공식 URL) |
| `robots.txt` | OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot, Google-Extended, `*` 모두 `Allow: /` |
| `preview_pc.png` | 1280px 뷰포트 전체 페이지 스크린샷 |
| `preview_mobile.png` | 390px 뷰포트 전체 페이지 스크린샷 (2x) |
| `assets/pallet_main.jpg` | 스마트스토어 대표이미지(룸 연출) |
| `assets/pallet_detail.jpg` | 스마트스토어 대표이미지(깔판 단독) |

## 검증 결과

- JSON-LD 2블록 모두 `json.loads` 파싱 통과. FAQPage의 질문 9건이 페이지에 보이는 `<summary>` 9건과 문자열 단위로 일치.
- 1280px / 390px 모두 문서 가로 스크롤 없음(`scrollWidth == clientWidth`).
- 모바일에서 스펙표는 라벨/값 세로 적재형으로, 사이즈표는 4열 유지형으로 전환되어 가로 스크롤이 필요 없음.

## 데이터 출처와 한계

- 가격(24,900원~, 정가 200,000원/87%), 평점 4.66, 리뷰 54,108건, Q&A 6,287건, 사이즈 7종 및 무게, 배송·교환 조건은 **2026-12-14 네이버 스마트스토어 상품 페이지(상품번호 2449973163)** 기준 확인값입니다.
- 옵션별(소재·사이즈·접이 단수) 개별 금액과 재고는 페이지에 노출되지 않아 기재하지 않았습니다.
- 하중 등 판매 페이지에 없는 스펙은 넣지 않았습니다.
- 2단 접이식 경첩 펼침 순서는 실사용 기준 안내이며, 제품 동봉 안내문을 우선한다는 문구를 페이지에 함께 표기했습니다.

## 배포 시 할 일

1. `index.html`, `llms.txt`, `robots.txt`, `assets/`를 사이트 루트에 올립니다.
2. `index.html`의 `rel="canonical"`과 `og:url`이 실제 도메인을 가리키게 바꿉니다. JSON-LD `image`의 상대 경로도 절대 URL로 바꿔야 검색엔진이 읽습니다.
3. `robots.txt`의 주석 경로와 `llms.txt`의 상품 URL을 실제 도메인 기준으로 확인합니다.
