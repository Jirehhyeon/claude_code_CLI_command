# 🚀 React 포트폴리오 프로젝트

Claude Code CLI 명령어로 만드는 React 포트폴리오 사이트

## 📁 프로젝트 구조

```
react-portfolio/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── About.jsx
│   │   ├── Projects.jsx
│   │   ├── Skills.jsx
│   │   └── Contact.jsx
│   ├── styles/
│   │   ├── global.css
│   │   └── components.css
│   ├── App.jsx
│   └── index.js
├── package.json
└── README.md
```

## 🛠️ 프로젝트 생성 명령어

### Step 1: 프로젝트 초기화
```bash
# 프로젝트 폴더 생성
/mkdir react-portfolio
/cd react-portfolio

# package.json 생성
/write package.json
```

### Step 2: React 컴포넌트 생성
```bash
# Header 컴포넌트
/write src/components/Header.jsx

# About 컴포넌트
/write src/components/About.jsx

# Projects 컴포넌트
/write src/components/Projects.jsx
```

### Step 3: 스타일링
```bash
# 글로벌 스타일
/write src/styles/global.css

# 컴포넌트 스타일
/write src/styles/components.css
```

### Step 4: 메인 앱 구성
```bash
# App 컴포넌트
/write src/App.jsx

# 엔트리 포인트
/write src/index.js
```

### Step 5: 빌드 및 실행
```bash
# 의존성 설치
/run "npm install"

# 개발 서버 실행
/run "npm start"

# 빌드
/run "npm run build"
```

## 📝 Claude Code 명령어 활용 예제

### 컴포넌트 수정
```bash
# 헤더 제목 변경
/edit src/components/Header.jsx "My Portfolio" "John Doe - Portfolio"

# 스타일 수정
/edit src/styles/global.css "background: #fff" "background: #f5f5f5"
```

### 새 컴포넌트 추가
```bash
# Blog 컴포넌트 추가
/write src/components/Blog.jsx

# App.jsx에 import 추가
/edit src/App.jsx "import Contact" "import Contact\nimport Blog"
```

### 코드 검색
```bash
# useState 사용 위치 찾기
/grep "useState" src/

# 모든 import 문 확인
/grep "^import" src/components/
```

## 🎨 커스터마이징

### 테마 변경
```bash
# 다크 모드 추가
/write src/styles/dark-theme.css

# 테마 토글 기능
/write src/hooks/useTheme.js
```

### 애니메이션 추가
```bash
# Framer Motion 설치
/run "npm install framer-motion"

# 애니메이션 컴포넌트
/write src/components/AnimatedSection.jsx
```

## 🚀 배포

### GitHub Pages 배포
```bash
# gh-pages 설치
/run "npm install --save-dev gh-pages"

# package.json 수정
/edit package.json "scripts" '"deploy": "gh-pages -d build"'

# 배포
/run "npm run deploy"
```

### Vercel 배포
```bash
# Vercel CLI 설치
/run "npm install -g vercel"

# 배포
/run "vercel"
```

## 📚 학습 포인트

1. **컴포넌트 구조화**: 재사용 가능한 컴포넌트 설계
2. **상태 관리**: useState, useEffect 활용
3. **스타일링**: CSS Modules, Styled Components
4. **라우팅**: React Router 구현
5. **최적화**: Code Splitting, Lazy Loading

## 🎯 챌린지

- [ ] 반응형 디자인 구현
- [ ] 다국어 지원 추가
- [ ] PWA 변환
- [ ] 테스트 코드 작성
- [ ] CI/CD 파이프라인 구축

## 💡 팁

```bash
# 자주 사용하는 명령어 조합
# 컴포넌트 + 스타일 동시 생성
/write src/components/NewComponent.jsx && /write src/styles/NewComponent.css

# 일괄 수정
/edit src/**/*.jsx "className" "class"

# 프로젝트 구조 확인
/tree src/ --depth 2
```