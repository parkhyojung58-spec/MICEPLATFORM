# PCO 루키 챌린지 · 회의 프로그램 설계

여수정보과학고등학교 1학년 40명(8모둠) 「컨벤션기획사 2급」 수업에서 쓰는 웹 게임입니다.
학생이 카카오톡으로 링크를 열어 3개 라운드를 풀고, 결과 화면에서 **학번·이름·모둠**을 적으면
점수가 Google Form으로 자동 제출됩니다.

- 게임 주소: https://parkhyojung58-spec.github.io/pco-program-game/
- 점수 취합: Google Form `PCO 루키 챌린지 점수 제출 · 여수정보과학고 1학년`
  (응답 → `build/pco-game/sync_form_to_sheet.py`로 Google Sheets 정리)

## 라운드

| 라운드 | 내용 | 배점 |
| --- | --- | --- |
| R1 | 개최 목적 vs 기대효과 · 프로그램 3단 분류 (카드 8장) | 40 |
| R2 | D-DAY 타임테이블 퍼즐 + 돌발 미션 2개 | 30 |
| R3 | D-10M ~ D-DAY 실무 타임라인 (카드 8장) | 30 |

## 파일

- `index.html` — 게임 전체(단일 파일, 외부 라이브러리 없음)
- `og.png`, `icon.png` — 카톡 공유 미리보기 이미지
- 원본(피클 미니앱): `miniapps/pco-program-game/index.html`

## 교구

짝 교구: `downloads/PCO_회의타워_젠가카드_교구세트.pdf` (8팀 기준)
