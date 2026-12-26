# 2026 F1 ABILITY TEST

**FORMULA ONE KNOWLEDGE CHALLENGE** — 팬 커뮤니티를 위한 독립형 온라인 F1 능력평가 웹 애플리케이션입니다. 별도의 백엔드 서버, 유료 API, 데이터베이스 없이 **HTML, CSS, JavaScript**만으로 동작하며 **GitHub Pages**에 바로 배포할 수 있도록 구성했습니다.

---

## 주요 특징

- **시험 구성**: 고정 30문항 / 100점 만점 (객관식 22문항 68점, 단답형 8문항 32점)
- **제한 시간**: 25분 (0초 도달 시 자동 제출)
- **출제 영역**: 2026 시즌·드라이버, 컨스트럭터·팀, 2026 기술 규정·파워유닛, 액티브 에어로, 타이어·피트스톱 전략, 레이스 규정·페널티, 역사·기록, 서킷·GP, 드라이버/팀 상식, 심화 응용
- **응시 제한 및 복구**: `localStorage` 기반 브라우저별 1회 응시 제한, 새로고침 시 응시 상태·답변·타이머 복구, 제출 후 수정 불가
- **결과 및 해설**: 총점, 정·오답 수, 소요 시간, 6단계 등급 판정, 문항별 선택 답안·정답·배점·상세 해설
- **로컬 리더보드**: 점수 → 정답 수 → 소요 시간 순 정렬, **JSON 내보내기 / 불러오기** (중복 기록 병합/처리 지원)
- **디자인**: 다크/차콜 레이싱 타이밍 화면 컨셉, 포인트 컬러 `#E10600`, `Barlow Condensed` + `Noto Sans KR`, 반응형 레이아웃

---

## 등급 체계

| 점수 범위 | 등급 |
| :--- | :--- |
| 95 ~ 100점 | **F1 GRAND MASTER** |
| 85 ~ 94점 | **PADDOCK INSIDER** |
| 70 ~ 84점 | **RACE STRATEGIST** |
| 50 ~ 69점 | **GRID REGULAR** |
| 30 ~ 49점 | **ROOKIE DRIVER** |
| 0 ~ 29점 | **PIT LANE** |

---

## 프로젝트 구조

```text
2026-f1-ability-test/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   ├── questions.js
│   ├── scoring.js
│   ├── leaderboard.js
│   └── storage.js
├── assets/
│   ├── logo/
│   └── images/
└── README.md
