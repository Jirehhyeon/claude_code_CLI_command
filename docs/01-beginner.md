# 📘 Level 1: 초급자 가이드 (1-7일)

## 🎯 학습 목표

초급 단계에서는 Claude Code의 기본 명령어를 익히고, 간단한 프로젝트를 완성할 수 있는 능력을 기릅니다.

---

## Day 1: 첫 시작

### 오전: 설치 및 환경 설정

```bash
# Claude Code 설치
npm install -g @anthropic/claude-code

# 설치 확인
claude --version

# 첫 실행
claude
```

### 오후: 첫 명령어 실습

```bash
# 1. 간단한 분석
/sc:analyze

# 2. 프로젝트 폴더 분석
/sc:analyze @Desktop/my-project

# 3. 도움말 확인
/help
```

**✅ Day 1 체크리스트**
- [ ] Claude Code 설치 완료
- [ ] 첫 analyze 명령어 실행
- [ ] 기본 명령어 구조 이해

---

## Day 2: 기본 명령어 4종

### 1. 분석 (Analyze)

```bash
# 기본 분석
/sc:analyze

# 특정 폴더 분석
/sc:analyze @Desktop/project

# 특정 파일 분석
/sc:analyze @Desktop/project/main.js
```

### 2. 구현 (Implement)

```bash
# 기능 구현
/sc:implement "사용자 로그인 기능"

# 컴포넌트 구현
/sc:implement "헤더 컴포넌트"
```

### 3. 빌드 (Build)

```bash
# 기본 빌드
/sc:build

# UI 컴포넌트 빌드
/sc:build "네비게이션 바"
```

### 4. 개선 (Improve)

```bash
# 기본 개선
/sc:improve

# 특정 파일 개선
/sc:improve @Desktop/project/app.js
```

**🔥 실습 과제**
```bash
# 순서대로 실행해보세요
/sc:analyze @Desktop/test-project
/sc:implement "간단한 계산기"
/sc:build "계산기 UI"
/sc:improve
```

---

## Day 3-4: 기본 플래그 학습

### 사고 깊이 플래그

```bash
# Level 1: 기본 분석
/sc:analyze

# Level 2: 깊은 분석 (--think)
/sc:analyze --think
# 약 4,000 토큰 사용
# 모듈 수준 분석

# Level 3: 매우 깊은 분석 (--think-hard)
/sc:analyze --think-hard
# 약 10,000 토큰 사용
# 시스템 전체 분석
```

### 실전 예제

```bash
# 간단한 파일 → 기본 분석
/sc:analyze @simple.js

# 복잡한 로직 → think 사용
/sc:analyze @complex-logic.js --think

# 전체 시스템 → think-hard 사용
/sc:analyze @entire-project --think-hard
```

---

## Day 5-6: 첫 프로젝트 - Todo 앱

### 프로젝트 구조

```
todo-app/
├── index.html
├── style.css
├── script.js
└── README.md
```

### Step 1: 프로젝트 초기화

```bash
# 폴더 생성
mkdir todo-app
cd todo-app

# Claude 시작
claude

# 프로젝트 분석
/sc:analyze
```

### Step 2: HTML 구조 생성

```bash
/sc:implement "Todo 앱 HTML 구조"
```

### Step 3: 스타일링 추가

```bash
/sc:build "Todo 앱 CSS 스타일"
```

### Step 4: JavaScript 기능 구현

```bash
# 할일 추가 기능
/sc:implement "할일 추가 기능"

# 할일 삭제 기능
/sc:implement "할일 삭제 기능"

# 할일 완료 체크 기능
/sc:implement "할일 완료 체크 기능"
```

### Step 5: 개선

```bash
# 코드 품질 개선
/sc:improve

# 한 번 더 개선 (선택사항)
/sc:improve
```

---

## Day 7: 복습 및 평가

### 종합 실습

**미니 프로젝트: 메모장 앱**

```bash
# 1. 프로젝트 설정
mkdir notepad-app
cd notepad-app
claude

# 2. 구조 분석 및 설계
/sc:analyze
/sc:implement "메모장 앱 기본 구조"

# 3. 기능 구현
/sc:implement "메모 작성 기능"
/sc:implement "메모 저장 기능"
/sc:implement "메모 삭제 기능"

# 4. UI 개선
/sc:build "메모장 UI 디자인"

# 5. 최종 개선
/sc:improve --think
```

### 🎓 초급자 졸업 시험

다음 작업을 독립적으로 수행할 수 있다면 중급으로 진급!

**과제: 간단한 계산기 앱 만들기**

1. 프로젝트 폴더 생성 및 초기화
2. 4가지 기본 연산 구현 (+, -, *, /)
3. UI 생성
4. 코드 개선

**평가 기준:**
- [ ] 모든 명령어를 올바르게 사용
- [ ] 프로젝트가 정상 작동
- [ ] 코드가 깔끔하게 정리됨

---

## 💡 초급자 팁

### Do's ✅
- 한 번에 하나씩 명령어 실행
- 결과 확인 후 다음 단계 진행
- 작은 프로젝트부터 시작
- 에러 메시지 꼼꼼히 읽기

### Don'ts ❌
- 여러 명령어 동시 실행
- 복잡한 플래그 조합 시도
- 대규모 프로젝트 시작
- 결과 확인 없이 진행

---

## 🚀 다음 단계

초급 과정을 마쳤다면 [Level 2: 중급자](./02-intermediate.md)로 진행하세요!

### 중급에서 배울 내용
- MCP 서버 활용
- 플래그 조합
- 페르소나 시스템
- 중규모 프로젝트

---

## 📚 추가 학습 자료

- [Claude Code 공식 문서](https://docs.anthropic.com/claude-code)
- [초급자 FAQ](./faq-beginner.md)
- [문제 해결 가이드](./troubleshooting.md)

---

<div align="center">

**[← 메인으로](../README.md) | [중급자 가이드 →](./02-intermediate.md)**

</div>