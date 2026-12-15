# 노을빛 픽셀노트 · Sunset Pixel Note

`https://sunsetpixelnote.github.io` — 2027년 달력과 엑셀 서식, 생활 정보 글을 모아 두는 정적 사이트입니다.

- 순수 HTML + CSS + 아주 작은 JS. Jekyll·번들러·빌드 단계 없음 (`.nojekyll` 포함, `main` 브랜치 `/` 루트에서 배포).
- 상품 구매는 크티(CTEE) `https://ctee.kr/place/noeulpixel` 로 연결됩니다.

## 구조

```
index.html                  홈 (히어로 · 대표 상품 3종 · 최근 글 3편)
store.html                  디지털 상점 (상품 6종)
posts.html                  글 목록
about.html                  소개
404.html
posts/
  2027-calendar-3-types-launch.html    2027 달력 3종 출시 소개
  2027-calendar-holidays-guide.html    2027 공휴일 72일 총정리
  ai-4-comparison-guide.html           AI 4종 비교 가이드
assets/css/style.css        전체 스타일 (브랜드 토큰은 :root)
assets/js/main.js           모바일 메뉴 · 헤더 그림자 · 연도
assets/img/                 상품 썸네일·미리보기·OG 이미지 (webp)
robots.txt · sitemap.xml
```

## 글 추가하기

1. `posts/` 에 HTML 파일을 만들고 기존 글 하나를 복사해 본문만 바꿉니다
   (머리말 canonical·og, JSON-LD `BlogPosting`, 헤더/푸터 경로 `../` 확인).
2. `posts.html` 과 `index.html` 의 카드 목록, `sitemap.xml` 에 주소를 추가합니다.
3. 이미지는 `assets/img/` 에 넣고 `width`/`height` 와 `loading="lazy"` 를 함께 적습니다.

## 브랜드

- 색: 딥 플럼 `#3b1a33` → 번트 코랄 `#b74a3a` → 웜 앰버 `#f59e0b`, 배경 크림 `#fff7ed`
- 글꼴: Pretendard (jsDelivr CDN, 시스템 폰트 폴백)
- 표기: `노을빛 픽셀노트` / 상점명 `노을픽셀` / `Sunset Pixel Note`

## 판매 상품 (크티)

| 상품 | 가격 | 링크 |
|---|---|---|
| 2027 달력 인쇄용+굿노트 올인원 PDF 6종 | 8,000원 | https://ctee.kr/item/store/124996 |
| 2027 엑셀 자동 달력+일정·가계부 올인원 | 6,000원 | https://ctee.kr/item/store/124999 |
| 2027 커플·가족 포토 달력 | 5,000원 | https://ctee.kr/item/store/125003 |
| 실속 결혼준비 올인원 엑셀 플래너 | 9,000원 | https://ctee.kr/item/store/123345 |
| 2026 연말정산 절세+2027 월급관리 올인원 엑셀 | 12,000원 | https://ctee.kr/item/store/123351 |
| AI 초보도 바로 쓰는 일상 프롬프트 만능 틀 18선 | 5,000원 | https://ctee.kr/item/store/124151 |
