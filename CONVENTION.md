# 프로젝트 코드 및 커밋 컨벤션

## 📌 코드 컨벤션

### 기본 규칙

1. **파일당 하나의 컴포넌트 파일만 포함합니다.**
   - 다수의 Stateless 또는 Pure Components는 파일에 존재할 수 있습니다. (eslint: react/no-multi-comp)
2. **항상 TSX 구문을 사용합니다.**
   - TSX를 사용하는 경우 `React.createElement` 구문을 사용하지 않습니다.

### 네이밍

- **컴포넌트 및 Context**: PascalCase로 작성합니다.
- **속성 이름**: camelCase로 작성합니다.
  - 예: `<Hoo userName='soi'>`
- **폴더명**: 소문자로 구성합니다.
  - 예: `style`, `pages`
- **React 컴포넌트 내부 폴더명**: PascalCase로 구성합니다.
  - 예: `MySchedulePage`
- **파일 및 클래스 네임**: camelCase로 작성합니다.
  - 예: `stylePage`
- **이미지 파일 네이밍**: 브랜치명 + kebab-case로 작성합니다.
  - 예: `page-mesh-back-pack.svg`, `schedule-hotel-room`
- **변수명**:
  - 일반적인 변수, 함수, 커스텀 훅, props: camelCase
  - 상수: 영문 대문자로 선언, 여러 단어일 경우 snake_case 사용
    - 예: `VITE_PB_URL`
- **컴포넌트**:
  - React 컴포넌트: PascalCase
  - Page 컴포넌트: 이름 + Page로 지정
    - 예: `HomePage`

### 함수

- **화살표 함수**: `map`, `filter`, 이벤트 위임, ...(spread syntax) 등의 경우 사용
- **일반 함수**: 위 예시를 제외한 나머지 경우 사용
- **이벤트 함수**: `handle-` 접두사 사용
  - 예: `handleClick`, `handleScrollUp`
- **값을 가져오는 함수**: `get-` 접두사 사용
  - 예: `getProductName`
- **값을 설정하는 함수**: `set-` 접두사 사용
  - 예: `setProductName`
- **불린형 변수**: `is` + 명사 형식 사용
  - 예: `isLoading()`
- **조건부 렌더링**: 삼항 연산자를 우선 사용
- **중괄호 생략 금지**: 일반 함수, `for`, `if` 등 한 줄 짜리 코드도 중괄호 사용

### Export / Import

- **컴포넌트 내보내기**: `export` 키워드를 코드 맨 아래에 작성
  - 예: `export default function Greeting`

### 기타

- **늘여 쓰기를 권장**: `btn` 보다는 `button`, `e` 보다는 `event` 사용
- **변수는 `const` 사용**: 필요 시 `let` 사용 (var 금지)
  - 예: `const a = 1`
- **주석 작성**: 설명이 필요한 기능에 대해 주석 작성
- **Styled Component**: tsx 파일 내에서 작성

## 📌 커밋 컨벤션

### 주제별 키워드

- `Feat`: 새로운 기능 추가
- `Fix`: 버그 수정
- `Bug`: 버그 발생 시
- `Refactor`: 코드 리팩토링
- `MarkUp`: 마크업 (HTML) 변경
- `Style`: 코드 형식, 세미콜론 추가 등 스타일 변경
- `Design`: 사용자 UI 디자인 변경
- `Docs`: 문서 수정 (문서 추가, 수정, 삭제, README)
- `Init`: 초기 생성, 라이브러리, 프레임워크 설치
- `Rename`: 파일 또는 폴더명을 수정하거나 옮기는 작업
- `Remove`: 파일 삭제 작업
- `Sync`: 팀원들과 동기화
- `Deploy`: 배포
- `Assets`: 사진 파일 추가

### 필수가 아닌 Optional

- `Fixes`: 이슈 수정 중 (아직 해결되지 않은 경우)
- `Resolves`: 이슈 해결
- `Ref`: 참고할 이슈가 있을 때 사용
- `Related to`: 해당 커밋에 관련된 이슈 번호 (아직 해결되지 않은 경우)
  - 예: `Fixes: #47 Related to: #32, #21`
