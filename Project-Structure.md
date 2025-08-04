## 📁 프로젝트 구조

```
📁 project-root/
├── index.html               # 진입점 HTML
├── vite.config.js           # Vite 설정 파일
└── src/
    ├── assets/              # 이미지, 폰트 등 정적 리소스
    ├── components/          # 기능별 컴포넌트 (일정, 체크리스트 등)
    │   ├── Checklist/
    │   ├── Schedule/
    │   ├── Weather/
    │   └── Currency/
    ├── data/                # JSON 등 외부 데이터
    ├── pages/               # 메인 페이지, 서브 페이지
    ├── styles/              # 공통 스타일, SCSS 변수 등
    ├── utils/               # 공통 유틸 함수 (날짜 처리 등)
    └── main.js              # 진입점 JavaScript
```

## 📝 설명

- `components/`: 기능 단위로 나눈 UI 컴포넌트 폴더입니다.
- `data/`: 일정, 환율 등 JSON 기반의 외부 데이터 관리.
- `styles/`: 전체 페이지에 적용되는 전역 스타일 및 SCSS 변수 구성.
- `utils/`: 날짜 포맷, 환율 계산 등 공통 함수 정의.