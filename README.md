# 선행연구 분석 실습 교안 (겨울 워크숍)

연세대학교 BK21 대학원생 겨울 워크숍에서 쓰는 웹 교안입니다.
학술 DB(Web of Science, Scopus)와 Claude로 선행연구를 따라가며 내 핵심 연구 질문 하나를 찾습니다.

**교안 열기: https://kimpick.github.io/yonsei-bk21-winter-lms/**

## 고치는 법

- 교안은 `index.html` 한 파일입니다.
- 단계·칸·프롬프트 내용은 `index.html` 안 `<script id="content" type="application/json">`에 있습니다.
  - 프롬프트: 각 세부 단계의 `template`. `{{칸 id}}` 자리에 학생이 먼저 적은 내용이 들어갑니다.
  - 먼저 적기 칸: `before` (label·sample)
  - 첫 화면 시간표·준비물: `intro.schedule`, `intro.prep`
- 학생이 내려받는 `CLAUDE.md`·`연구자_노트.md`·`AI_활용_기록.md`는 `<script id="files">`에 있습니다.
- Claude Code에 이 폴더를 열고 「2-1 프롬프트를 이렇게 바꿔 줘」처럼 요청하면 고치기 쉽습니다.
- main에 푸시하면 1~2분 뒤 위 주소에 반영됩니다.

## 입력 내용 저장

- 학생이 적은 내용은 그 브라우저에만 저장됩니다. 서버로 전송되지 않습니다.
- '내 기록 내보내기'로 마크다운 파일을 내려받아 보관합니다.
