# 설계 요약 · 두 목록 비교(대사) 도구 (PRJ-0468)

- 한 줄: 엑셀에서 복사한 두 목록을 붙여 넣으면 한쪽에만 있는 항목, 금액이 다른 항목, 중복을 바로 표시하는 도구
- 사용자: 정산·회계 담당, SI 개발자·이관 담당, 재고·물류 담당
- 화면 흐름: 붙여 넣기 → 열 고르기 → 결과 → 기록·설정
- 범위 밖: xlsx 파일 직접 읽기(1차 범위 밖, 붙여 넣기로 대신), 3개 이상 목록 동시 비교, 서버 저장·공유 링크
- 강조색: `#2F5FD0` (나머지는 회색 계열)

## 핵심 모듈
- `parseTable(text)` → {headers, rows} (탭/쉼표 자동 판별, 따옴표 안 구분자 무시)
- `normalize(value, opts)` → 정리된 값 (공백·대소문자·쉼표·소수 정규화)
- `buildIndex(rows, keyCols)` → Map<키, 행[]> (중복 키는 배열에 모아 둠)
- `reconcile(a, b, cfg)` → {matched, onlyA, onlyB, diff, dup} (Web Worker에서 실행, 진행률 이벤트)
- `toCsv(rows)` → CSV 문자열 (UTF-8 BOM, 따옴표 이스케이프)

## 데이터
- **CompareSetting**: id, name, keyColsA[], keyColsB[], valueCol, options{trim, ignoreCase, tolerance}, savedAt
- **Result**: group(matched|onlyA|onlyB|diff|dup), key, rowA, rowB, delta

## 위험
- 큰 데이터(수만 행)에서 화면 멈춤 → Web Worker로 비교 처리, 5만 행 기준 성능 시험
- 숫자 형식(1,000 / 1000.0) 차이로 오탐 → 숫자 열은 쉼표·소수 정규화 후 비교, 허용 오차 옵션
- 키 열을 잘못 고름 → 첫 5행 미리보기와 키 중복 경고를 비교 전에 보여 줌

작성: 2026-12-18, 이미지 없이 문서·HTML만 포함.
