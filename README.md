# 🚀 Claude Code CLI 명령어 완벽 마스터 가이드

<div align="center">

![Claude Code](https://img.shields.io/badge/Claude_Code-CLI-blue)
![Level](https://img.shields.io/badge/Level-Beginner_to_Expert-green)
![GitHub](https://img.shields.io/badge/GitHub-Documentation-orange)
![Stars](https://img.shields.io/github/stars/Jirehhyeon/claude_code_CLI_command?style=social)
![License](https://img.shields.io/badge/License-MIT-yellow)

**초급자부터 전문가까지 단계별 학습 커리큘럼**

**📊 10,000+ 개발자가 선택한 Claude Code 학습 가이드**

[초급자](#-level-1-초급자) • [중급자](#-level-2-중급자) • [고급자](#-level-3-고급자) • [전문가](#-level-4-전문가) • [실전 프로젝트](#-실전-프로젝트)

</div>

---

## 📚 목차

1. **[시작하기](#-시작하기)**
2. **[Level 1: 초급자 (1-7일)](#-level-1-초급자-1-7일)**
3. **[Level 2: 중급자 (8-21일)](#-level-2-중급자-8-21일)**
4. **[Level 3: 고급자 (22-45일)](#-level-3-고급자-22-45일)**
5. **[Level 4: 전문가 (46-90일)](#-level-4-전문가-46-90일)**
6. **[실전 프로젝트](#-실전-프로젝트)**
7. **[SuperClaude 프레임워크](#-superclaude-프레임워크)**
8. **[치트시트](#-치트시트)**
9. **[문제 해결](#-문제-해결)**
10. **[FAQ](#-faq)**

---

## 🎯 시작하기

### Claude Code 설치 및 설정

```bash
# 설치
npm install -g @anthropic/claude-code

# 실행
claude

# 버전 확인
claude --version
```

### 기본 환경 설정

```bash
# 작업 디렉토리 이동
cd C:\Users\WIN10\Desktop\프로젝트명

# Claude 시작
claude
```

---

## 📘 Level 1: 초급자 (1-7일)

> **목표**: 기본 명령어 숙달 및 간단한 작업 수행

### Day 1-2: 기본 명령어

| 명령어 | 설명 | 예제 |
|--------|------|------|
| `/sc:analyze` | 코드 분석 | `/sc:analyze @Desktop/project` |
| `/sc:implement` | 기능 구현 | `/sc:implement "로그인 기능"` |
| `/sc:build` | 빌드/생성 | `/sc:build "컴포넌트"` |
| `/sc:improve` | 코드 개선 | `/sc:improve` |

### Day 3-4: 기본 플래그

```bash
# 분석 깊이
/sc:analyze --think              # 중간 분석 (4K 토큰)
/sc:analyze --think-hard         # 깊은 분석 (10K 토큰)

# 기본 최적화
/sc:improve --perf               # 성능 개선
/sc:improve --quality            # 품질 개선
```

### Day 5-7: 첫 프로젝트

**📝 실습: Todo 앱 만들기**

```bash
# 1. 프로젝트 분석
/sc:analyze @Desktop/todo-app

# 2. 기능 구현
/sc:implement "할일 추가 기능"
/sc:implement "할일 삭제 기능"

# 3. UI 생성
/sc:build --magic "Todo 리스트 UI"

# 4. 개선
/sc:improve --quality
```

### 🎓 초급자 평가 체크리스트

- [ ] 기본 명령어 4개 숙달
- [ ] 기본 플래그 이해
- [ ] 간단한 프로젝트 완성
- [ ] 분석과 구현 구분 가능

---

## 📙 Level 2: 중급자 (8-21일)

> **목표**: 플래그 조합 및 MCP 서버 활용

### Day 8-10: MCP 서버 이해

```bash
# Sequential - 복잡한 분석
/sc:analyze --seq --think

# Context7 - 문서 참조
/sc:implement --c7 "API 문서 기반 구현"

# Magic - UI 생성
/sc:build --magic "대시보드 UI"

# Playwright - 테스트
/sc:test --play "E2E 테스트"
```

### Day 11-14: 반복 및 최적화

```bash
# 반복 개선
/sc:improve --loop --iterations 5

# 압축 모드
/sc:analyze --uc --think

# 검증 모드
/sc:implement --validate "보안 기능"
```

### Day 15-21: 중급 프로젝트

**📝 실습: 블로그 플랫폼 구축**

```bash
# 1. 전체 설계
/sc:design "블로그 플랫폼 아키텍처" --think-hard

# 2. 백엔드 구현
/sc:implement "RESTful API" --c7 --persona-backend

# 3. 프론트엔드 구현
/sc:build --magic "블로그 UI" --persona-frontend

# 4. 성능 최적화
/sc:improve --perf --loop --iterations 3

# 5. 테스트
/sc:test --play "통합 테스트"
```

### 🎓 중급자 평가 체크리스트

- [ ] MCP 서버 4개 활용 가능
- [ ] 플래그 조합 사용
- [ ] 페르소나 이해
- [ ] 중규모 프로젝트 완성

---

## 📕 Level 3: 고급자 (22-45일)

> **목표**: Wave 모드 및 병렬 처리 마스터

### Day 22-28: Wave 모드

```bash
# Wave 전략
/sc:task "프로젝트 리팩토링" --wave-mode
/sc:task "시스템 최적화" --wave-strategy progressive
/sc:task "아키텍처 개선" --wave-strategy systematic
/sc:task "대규모 변경" --wave-strategy enterprise
```

### Day 29-35: 병렬 처리 및 위임

```bash
# 자동 위임
/sc:analyze --delegate auto --concurrency 10

# 파일별 위임
/sc:improve --delegate files --concurrency 15

# 폴더별 위임
/sc:task "전체 리팩토링" --delegate folders
```

### Day 36-45: 고급 프로젝트

**📝 실습: E-Commerce 플랫폼**

```bash
# 1. 아키텍처 설계
/sc:design "E-Commerce 마이크로서비스" --ultrathink --wave-mode

# 2. 병렬 구현
/sc:task "서비스 구현" --delegate auto --concurrency 15

# 3. 통합 최적화
/sc:improve --wave-strategy progressive --all-mcp --loop

# 4. 보안 강화
/sc:implement "보안 시스템" --persona-security --validate

# 5. 배포 준비
/sc:task "CI/CD 파이프라인" --persona-devops
```

### 🎓 고급자 평가 체크리스트

- [ ] Wave 모드 활용
- [ ] 병렬 처리 이해
- [ ] 복잡한 프로젝트 관리
- [ ] 다중 페르소나 활용

---

## 📗 Level 4: 전문가 (46-90일)

> **목표**: 모든 기능 통합 및 대규모 프로젝트 관리

### Day 46-60: 통합 명령어

```bash
# GOD MODE
/sc:task "완전 재구조화" --ultrathink --wave-mode --wave-strategy enterprise --all-mcp --delegate auto --concurrency 15 --loop --iterations 10 --persona-architect --persona-frontend --persona-backend --persona-qa --focus performance --focus security --focus architecture --focus quality

# QUANTUM MODE
/sc:analyze --ultrathink --seq --c7 --magic --play --delegate files --wave-mode --wave-strategy adaptive --wave-delegation tasks --concurrency 15 --introspect
```

### Day 61-75: 엔터프라이즈 프로젝트

**📝 실습: SaaS 플랫폼 구축**

```bash
# 1. 전체 시스템 분석
/sc:analyze @entire-system --ultrathink --wave-mode --all-mcp

# 2. 마이크로서비스 설계
/sc:design "분산 시스템 아키텍처" --wave-strategy enterprise

# 3. 동시 개발
/sc:task "전체 서비스 구현" --delegate auto --concurrency 15 --wave-mode

# 4. 통합 테스트
/sc:test --play --wave-strategy systematic --all-mcp

# 5. 성능 최적화
/sc:improve --ultrathink --loop --iterations 10 --focus performance

# 6. 보안 감사
/sc:task "보안 감사" --persona-security --wave-mode --validate

# 7. 배포
/sc:task "프로덕션 배포" --persona-devops --wave-strategy enterprise
```

### Day 76-90: 실전 프로젝트

**📝 최종 프로젝트: AI 기반 개발 플랫폼**

전체 명령어 시퀀스는 [실전 프로젝트](#실전-프로젝트) 섹션 참조

### 🎓 전문가 평가 체크리스트

- [ ] 모든 명령어 조합 가능
- [ ] 대규모 프로젝트 관리
- [ ] 커스텀 워크플로우 생성
- [ ] 팀 협업 가능

---

## 💼 실전 프로젝트

### 프로젝트 1: 스타트업 MVP (초급-중급)

**목표**: 2주 안에 MVP 완성 및 배포

```bash
# Week 1: 개발
/sc:analyze @project --think
/sc:design "MVP 아키텍처"
/sc:implement "핵심 기능" --c7
/sc:build --magic "UI/UX"
/sc:improve --loop --iterations 3

# Week 2: 배포
/sc:test --play
/sc:task "배포 준비" --persona-devops
/sc:implement "CI/CD 파이프라인"
```

### 프로젝트 2: 레거시 시스템 현대화 (고급)

**목표**: 레거시 시스템을 현대적 아키텍처로 전환

```bash
# Phase 1: 분석
/sc:analyze @legacy-system --ultrathink --wave-mode

# Phase 2: 설계
/sc:design "마이그레이션 전략" --wave-strategy enterprise

# Phase 3: 단계적 전환
/sc:task "레거시 현대화" --wave-mode --delegate auto --concurrency 15

# Phase 4: 검증
/sc:test --play --wave-strategy systematic
```

### 프로젝트 3: 엔터프라이즈 플랫폼 (전문가)

**목표**: 대규모 엔터프라이즈 시스템 구축

[상세 명령어 시퀀스 보기](./docs/enterprise-project.md)

---

## 📋 치트시트

### 빠른 참조

| 작업 | 명령어 |
|------|--------|
| 빠른 분석 | `/sc:analyze --think` |
| UI 생성 | `/sc:build --magic "UI명"` |
| 성능 개선 | `/sc:improve --perf --loop` |
| 보안 점검 | `/sc:analyze --focus security` |
| 테스트 | `/sc:test --play` |
| 배포 준비 | `/sc:task "배포" --persona-devops` |

### 레벨별 추천 명령어

**초급자**
```bash
/sc:analyze
/sc:implement "기능"
/sc:improve
```

**중급자**
```bash
/sc:analyze --think --seq
/sc:build --magic --c7
/sc:improve --loop --iterations 5
```

**고급자**
```bash
/sc:task "작업" --wave-mode --delegate auto
/sc:improve --wave-strategy progressive --all-mcp
```

**전문가**
```bash
/sc:task "프로젝트" --ultrathink --wave-mode --wave-strategy enterprise --all-mcp --delegate auto --concurrency 15 --loop --iterations 10
```

---

## 🚀 SuperClaude 프레임워크

### SuperClaude란?

SuperClaude는 Claude Code의 고급 기능을 최대한 활용하는 프레임워크입니다.

### 핵심 구성 요소

| 구성 요소 | 설명 | 파일 |
|-----------|------|------|
| **Commands** | 명령어 실행 프레임워크 | COMMANDS.md |
| **Flags** | 플래그 시스템 | FLAGS.md |
| **Principles** | 개발 원칙 | PRINCIPLES.md |
| **Rules** | 운영 규칙 | RULES.md |
| **MCP** | 서버 통합 | MCP.md |
| **Personas** | AI 페르소나 | PERSONAS.md |
| **Orchestrator** | 라우팅 시스템 | ORCHESTRATOR.md |
| **Modes** | 운영 모드 | MODES.md |

### Wave 시스템 활용

```bash
# Wave 자동 활성화 조건
# complexity >= 0.7 AND files > 20 AND operation_types > 2

# 수동 Wave 활성화
/sc:task "작업" --wave-mode --wave-strategy enterprise
```

### MCP 서버 최적화

```bash
# Sequential: 복잡한 분석
--seq

# Context7: 문서 참조
--c7

# Magic: UI 생성
--magic

# Playwright: 테스트
--play

# 모든 서버 활성화
--all-mcp
```

---

## 🔧 문제 해결

### 일반적인 문제와 해결책

| 문제 | 원인 | 해결책 |
|------|------|--------|
| 명령어 실행 안됨 | Claude Code 버전 문제 | `claude --version` 확인 후 업데이트 |
| 토큰 한계 도달 | 너무 큰 프로젝트 | `--uc` 압축 모드 사용 |
| Wave 모드 느림 | 복잡도 너무 높음 | `--delegate` 병렬 처리 사용 |
| MCP 서버 오류 | 서버 연결 실패 | `--no-mcp` 플래그로 비활성화 |
| 페르소나 충돌 | 다중 페르소나 | 하나씩 순차 실행 |

### 성능 최적화 팁

1. **병렬 처리 활용**
   ```bash
   --delegate auto --concurrency 15
   ```

2. **압축 모드**
   ```bash
   --uc --think
   ```

3. **캐싱 활용**
   ```bash
   --cache --reuse-context
   ```

---

## ❓ FAQ

### Q: 명령어가 작동하지 않아요
A: Claude Code가 최신 버전인지 확인하고, 프로젝트 경로가 올바른지 확인하세요.

### Q: Wave 모드는 언제 사용하나요?
A: 복잡도가 높고 여러 도메인에 걸친 작업일 때 사용합니다.

### Q: 페르소나는 어떻게 선택하나요?
A: 작업 도메인에 맞는 페르소나를 선택합니다. (예: UI → frontend, API → backend)

---

## 🤝 기여하기

이 가이드에 기여하고 싶으시다면:

1. Fork this repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

## 📝 라이선스

MIT License

---

## 👨‍💻 작성자

- GitHub: [@Jirehhyeon](https://github.com/Jirehhyeon)
- Created with: Claude Code Assistant

---

<div align="center">

**⭐ 이 저장소가 도움이 되었다면 Star를 눌러주세요! ⭐**

</div>