# 📍 Git, HTML/CSS, JavaScript 컨벤션 가이드
본 문서는 프로젝트 진행 시 팀원 간의 일관된 개발 문화를 유지하기 위해 작성되었습니다.  
모든 팀원은 아래 규칙을 준수하여 협업의 효율을 높이고 코드의 가독성을 향상시켜주시기 바랍니다.

## 🧷 1. Git 컨벤션

### ✅ 1.1 Git Commit
- 커밋 메시지 형식: 타입 : 메시지 내용 (+ 필요 시 이슈 번호 기재)
- 각 항목마다 스페이스 1회 이상 간격 유지

**✍️ 커밋 타입 예시**
| 타입      | 설명                                                       |
|-----------|------------------------------------------------------------|
| `init`      | 초기 설정                                                  |
| `feat`      | 기능 추가, 변경                                            |
| `remove`    | 파일이나 코드 삭제                                         |
| `fix`       | 버그, 오류 수정                                            |
| `docs`      | 문서 수정, 라이브러리 설치 등 (코드 수정 없음)             |
| `style`     | CSS 등 사용자 UI 디자인 변경 (코드 형식, 주석 등)          |
| `refactor`  | 코드 리팩토링                                              |
| `test`      | 테스트 코드 관련 변경 (코드 수정 없음)                     |
| `ci`        | npm 모듈 설치 등 CI 관련 작업                              |
| `chore`     | 패키지 매니저 설정 등 기타 작업                            |

**예시 커밋 메시지**
```
remove : 로그인 페이지 파일 삭제

기획 변경으로 인해 로그인 기능 제거
```

### ✅ 1.2 Git Branch

**📁 브랜치 타입 및 용도**

| 브랜치명              | 용도                              |
|----------------------|-----------------------------------|
| `main`                 | 최종 배포 브랜치 (🔒 직접 작업 금지 🚫) |
| `develop`              | 개발용 통합 브랜치                    |
| `feature/기능명/이름`  | 기능 개발 브랜치                      |
| `hotfix/버그명`        | 긴급 오류 수정 브랜치                  |
| `docx/문서명`          | 문서 작성/관리 브랜치                  |  

**💡 브랜치명 예시**

| 작업 내용           | 브랜치명                    |
|--------------------|-----------------------------|
| 로그인 페이지 구현  | `feature/login/hyun`          |
| 폼 오류 수정       | `hotfix/form-validation`      |
| README 작성        | `docx/readme`                 |

**예시 커밋 & 브랜치 조합 **

```
feat : 로그인 폼 입력 검증 기능 추가

- 이메일, 비밀번호 입력 시 실시간 유효성 검사 추가
- 에러 메시지 UI 스타일 적용

Resolves #7
```
> 🔗 참고 문서 : https://velog.io/@archivvonjang/Git-Commit-Message-Convention

---

## 🎨 2. HTML & CSS 컨벤션

### ✅ 2-1. 들여쓰기
- **2칸 들여쓰기**를 기본으로 합니다.

### ✅ 2-2. 중첩 (Nesting)
- 중첩은 **최대 3 Depth**까지만 허용합니다.

### ✅ 2-3. 네이밍 컨벤션
- **kebab-case** 사용 (예: .card-component)

### ✅ 2-4. CSS 작성 방법론
- **BEM** 방식 사용

```
<article class="card card--featured">
  <h2 class="card__title">Special Article</h2>
  <p class="card__description">This is a featured article.</p>
  <button class="card__button card__button--large">Read More</button>
</article>
```
> 🔗 BEM 참조 문서 : https://nykim.work/15

### ✅ 2-5. CSS 속성 작성 순서

1. `display` / `visibility`
2. `overflow`
3. `float` / `clear`
4. `position` / `top`, `right`, `bottom`, `left`, `z-index`
5. `width` & `height` (`inline-size`, `block-size`)
6. `margin` & `padding`
7. `border`
8. `background`
9. `font`, `color`, `text-align` 등 텍스트 관련
10. `animation`, `transform` 등 동작 관련
11. 기타 속성 (자유 순서)

### ✅ 2-6. 경로 설정

**상대 경로**만 사용합니다.

```
<!-- ✅ 올바른 방식 -->
<link rel="stylesheet" href="./styles/main.css" />

<!-- ❌ 잘못된 방식 -->
<link rel="stylesheet" href="src/styles/main.css" />
```

### ✅ 2-7. 단위 사용

- 기본적으로 `rem` 사용
- 간격은 `px`, `vw` 등 상황에 따라 사용
- `1rem = 16px`

---

## 📟 3. JavaScript 컨벤션

### ✅ 3-1. 변수명
- **camelCase** 사용 (예: `let itemList = []`)

### ✅ 3-2. 함수명
- 의미 있는 동사 + **camelCase** 조합
- 예: `function getUserProfile() {}`

### ✅ 3-3. 상수명
- 대문자 + **snake_case** 사용 (예: `const API_KEY = "abcd"`)

### ✅ 3-4. 함수 선언 방식
- 일반 함수는 함수 선언식, 콜백 함수는 화살표 함수 사용

```
// 선언식
function fetchData() { ... }

// 콜백 함수
button.addEventListener('click', () => { ... });
```

### ✅ 3-5. 모듈 구조
- `type="module"` 사용
- 공통 함수는 `utils/` 폴더에 정리 → `export/import` 방식으로 사용

---

📌 위 가이드는 프로젝트 전반에 걸쳐 일관성과 품질을 유지하기 위한 약속입니다.  
작성되지 않은 부분이나 변경이 필요한 사항은 팀 내 협의를 통해 업데이트해주세요.