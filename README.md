# 노르웨이숲 공식 상품 가이드 (nolsoop.github.io)

AI 검색·쇼핑 추천(Generative Engine Optimization) 대응을 위해 노르웨이숲 스마트스토어 주력 상품 5개 라인업을 정리한 정적 사이트입니다.

- 공개 주소: https://nolsoop.github.io/
- 호스팅: GitHub Pages (`main` 브랜치 루트, build_type legacy, HTTPS 강제)
- 스마트스토어: https://smartstore.naver.com/nolsoop

## 구성

| 경로 | 역할 |
| --- | --- |
| `/index.html` | 허브 — 브랜드 소개, 5개 라인업 카드, 요약표, `Organization` / `ItemList` / `WebSite` JSON-LD |
| `/pallet/index.html` | 저상형 원목 깔판 (상품번호 2449973163) |
| `/topper/index.html` | 접이식 토퍼 매트리스 5cm (3568267947) |
| `/woodslab/index.html` | 뉴송 원목 우드슬랩 식탁 1600·1800·2000mm (6236285847 / 3485331771 / 3501645741) |
| `/mirror/index.html` | 원목 대형·초대형 와이드 전신거울 700·1000 (3337479628 / 4510936115) |
| `/mattress/index.html` | 포레스트 본넬 스프링 매트리스 21cm (3274688963) |
| `/assets/site.css` | 공통 디자인 시스템 (모든 페이지가 링크) |
| `/assets/*.jpg` | 각 라인업 대표 이미지 (스마트스토어 판매 페이지 이미지, 1000px 이하로 축소) |
| `/llms.txt` | 브랜드·5개 라인업의 스펙·가격·URL·배송 조건을 정리한 LLM용 문서 |
| `/sitemap.xml` | 6개 페이지 URL |
| `/robots.txt` | AI 봇 5종 + `*` Allow, `Sitemap:` 경로 포함 |

각 라인업 페이지는 같은 구조를 씁니다: 히어로 → 한눈에 보기(GEO 요약) → 특징 → 스펙표 → 사이즈/모델 비교표 → 사용·설치 안내 → 배송·교환 → FAQ → 구매 CTA. `<head>`에는 `Product`(또는 `ItemList`) + `FAQPage` + `BreadcrumbList` JSON-LD가 들어갑니다.

## 데이터 출처

- 가격·평점·리뷰 수·옵션·배송 조건: **2026-12-14 네이버 스마트스토어 상품 페이지**에서 직접 확인한 값.
- 옵션별 개별 금액과 재고, 확인되지 않은 수치(하중 등)는 넣지 않고 "판매 페이지에서 확인"으로 처리했습니다.
- 이미지는 각 상품 판매 페이지의 대표 이미지를 사용했습니다.

## 수정 시

가격·평점·리뷰가 바뀌면 해당 라인업의 `index.html`(본문 표 + JSON-LD `offers`/`aggregateRating`)과 `/llms.txt`, 허브의 카드·요약표를 함께 고친 뒤 `main`에 푸시하면 1분 내 재게시됩니다.
