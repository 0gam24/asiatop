# 네이버 웹문서 4~30위 글 (2026-11-30)

`scripts/audit/site-rank-sample.mjs` 가 만든다(손으로 고치면 다음 실행에 덮인다). 계획 docs/28 §1-5.

- 글마다 대표 검색어(targetQuery, 없으면 keywords 첫 항목) 하나를 네이버 공식 웹문서 검색 API 30위까지 잰 값이다. 통합검색 첫 화면 순위와 다르다.
- /topics 리프레시 후보 입력이다. 본문을 실질적으로 고칠 때만 updatedAt 을 바꾼다(날짜만 바꾸기 금지).

## 지난 표본(2026-11-23) 대비 10위 안 들고 남

- 빠짐: 초등 예체능 학원비 세액공제 8 → 18 (elementary-arts-sports-academy-tax-credit-2026)

## 4~30위 중 검색량이 잡히는 글 1편 (리프레시 먼저)

- 검색량은 검색어 트렌드 최근 30일, 실업급여 30일 평균 = 100 눈금이다(0.5 이상만, 측정 2026-11-30). 순위와 검색량이 둘 다 측정된 글이라 이 목록부터 고친다.

| 검색량 | 순위 | 검색어 | 웹문서 결과 수 | 발행 | 글 |
|---|---|---|---|---|---|
| 103.9 | 15 | 연말정산 미리보기 | 10만~100만 | 2026-08-20 | yearend-tax-preview-service-guide |

## 4~30위 7편

| 순위 | 검색어 | 웹문서 결과 수 | 검색량 | 발행 | 글 |
|---|---|---|---|---|---|
| 4 | 부양가족 소득요건 2026 | 10만~100만 | 0 | 2026-08-08 | dependent-deduction-income-threshold-300m-2026 |
| 5 | 근로장려금 기초생활수급 | 10만~100만 | 0 | 2026-08-19 | eitc-basic-livelihood-recipient-income |
| 15 | 근로장려금 압류 | 10만~100만 | 0 | 2026-08-18 | earned-income-credit-seizure-protection-account |
| 15 | 연말정산 미리보기 | 10만~100만 | 103.9 | 2026-08-20 | yearend-tax-preview-service-guide |
| 17 | 근로계약서 갱신 | 100만+ | 0 | 2026-05-13 | labor-contract-1year-auto-vs-renewal |
| 18 | 초등 예체능 학원비 세액공제 | 3만~10만 | 0 | 2026-08-05 | elementary-arts-sports-academy-tax-credit-2026 |
| 30 | 생활비 증여세 | 10만~100만 | 0 | 2026-08-18 | parent-living-expense-allowance-gift-tax |
