## 네이밍 컨벤션
- 컴포넌트 : 파스칼케이스 ex)`Header.tsx`
- 그 외 함수(유틸, 훅 등) - 카멜케이스 ex) `useInput.ts`
- 변수명 줄임말 사용하지 않기 - ex)`btn❌ / button⭕️`

## 코드 스타일
- 화살표 함수 사용

## Git Commit 컨벤션

```
gitmoji type (#issue-number): Subject
(한 줄 띄기)
body

Ex)

✨ feat #3: 메인 페이지 토글 기능 추가
(한 줄 띄기)
- 토글 버튼 클릭 시, 팝업창 on
- 토글 버튼 클릭 시, 팝업창 off
```

- `✨ feat` : 새로운 기능 추가
- `🐛 fix` : 버그 수정
- `♻️ refactor` : 코드 리팩토링
- `🎨 style` : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- `💄 design` : CSS 등 사용자 UI 디자인 변경
- `✅ test` : 테스트 코드
- `📝 docs` : 문서 수정
- `🔧 chore` : 빌드 업무 수정, 패키지 매니저 수정 → 패키지 설치할때 chore 쓴다!, lint, prettier 설치 등
- `🔥 remove` :  디렉토리 및 파일명 변경


## Git 컨벤션
- branch naming : `feat/구현기능`
  - 이슈별로 개인 작업 브랜치 생성
  - 개인 작업 브랜치 -> 페이지별 브랜치 -> develop브랜치 -> main브랜치 순으로 머지 후 main브랜치 배포
- issue 및 PR 제목 : `feat(기능) : 내용 설명`



## 스타일 컨벤션
- 라이브러리: styled-components 사용
- 각 페이지별 폴더 하위에 style.ts파일 생성 ex)`RootPage.style.ts`
```jsx
import * as S from '/styled_file'
<S.Component></S.Component>
```