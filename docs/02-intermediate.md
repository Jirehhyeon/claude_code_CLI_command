# 📙 Level 2: 중급자 가이드 (8-21일)

## 🎯 학습 목표

중급 단계에서는 MCP 서버를 활용하고, 플래그를 조합하며, 페르소나 시스템을 이해하여 중규모 프로젝트를 완성합니다.

---

## Day 8-10: MCP 서버 마스터

### MCP 서버란?

MCP(Model Context Protocol) 서버는 Claude Code의 특수 기능을 제공하는 확장 시스템입니다.

### 1. Sequential (--seq) - 복잡한 분석

```bash
# 기본 사용
/sc:analyze --seq

# 깊은 분석과 조합
/sc:analyze --think --seq

# 실제 사용 예
/sc:troubleshoot "버그 찾기" --seq --think
```

**Sequential이 유용한 경우:**
- 🔍 복잡한 버그 추적
- 🧩 시스템 설계
- 📊 다단계 문제 해결

### 2. Context7 (--c7) - 문서 참조

```bash
# 라이브러리 문서 참조
/sc:implement "React 컴포넌트" --c7

# API 문서 기반 구현
/sc:build "REST API" --c7

# 프레임워크 패턴 적용
/sc:improve --c7
```

**Context7이 유용한 경우:**
- 📚 외부 라이브러리 사용
- 📖 공식 문서 참조
- 🎯 베스트 프랙티스 적용

### 3. Magic (--magic) - UI 생성

```bash
# UI 컴포넌트 생성
/sc:build --magic "로그인 폼"

# 대시보드 생성
/sc:build --magic "관리자 대시보드"

# 반응형 디자인
/sc:build --magic "모바일 반응형 네비게이션"
```

**Magic이 생성하는 것들:**
- 🎨 모던 UI 컴포넌트
- 📱 반응형 디자인
- ♿ 접근성 준수 코드
- ⚡ 최적화된 성능

### 4. Playwright (--play) - 테스트

```bash
# E2E 테스트 생성
/sc:test --play "사용자 플로우 테스트"

# 성능 테스트
/sc:test --play --focus performance

# 크로스 브라우저 테스트
/sc:test --play "브라우저 호환성"
```

---

## Day 11-14: 플래그 조합 마스터

### 반복 개선 (Loop)

```bash
# 기본 반복 (3회)
/sc:improve --loop

# 횟수 지정
/sc:improve --loop --iterations 5

# 성능 집중 반복 개선
/sc:improve --perf --loop --iterations 10
```

### 압축 모드 (Ultra Compressed)

```bash
# 토큰 절약 모드
/sc:analyze --uc

# 깊은 분석 + 압축
/sc:analyze --think-hard --uc

# 대규모 작업시 필수
/sc:task "대규모 리팩토링" --uc
```

### 검증 모드 (Validate)

```bash
# 구현 전 검증
/sc:implement "결제 시스템" --validate

# 보안 검증
/sc:implement "인증 시스템" --validate --focus security

# 성능 검증
/sc:improve --validate --focus performance
```

### 실전 조합 예제

```bash
# 최적 UI 생성
/sc:build --magic --c7 --validate

# 완벽한 개선
/sc:improve --loop --iterations 5 --validate --uc

# 깊은 분석 + 해결
/sc:analyze --think-hard --seq --uc
```

---

## Day 15-17: 페르소나 시스템

### 페르소나란?

각 분야의 전문가 AI 성격으로, 특정 도메인에 최적화된 응답을 제공합니다.

### 주요 페르소나

```bash
# 1. Frontend 전문가
/sc:build "대시보드" --persona-frontend --magic
# → UI/UX 최적화, 접근성, 반응형

# 2. Backend 전문가
/sc:implement "API 서버" --persona-backend --c7
# → 성능, 보안, 확장성

# 3. 보안 전문가
/sc:analyze --persona-security --focus security
# → 취약점 분석, 보안 강화

# 4. 아키텍트
/sc:design "시스템 구조" --persona-architect
# → 확장 가능한 설계, 패턴 적용

# 5. QA 전문가
/sc:test --persona-qa --play
# → 완벽한 테스트 커버리지
```

### 다중 페르소나 활용

```bash
# Frontend + Performance
/sc:build "고성능 UI" --persona-frontend --persona-performance

# Backend + Security
/sc:implement "보안 API" --persona-backend --persona-security

# 전체 팀 협업
/sc:task "프로젝트" --persona-architect --persona-frontend --persona-backend
```

---

## Day 18-21: 중급 프로젝트 - 블로그 플랫폼

### 프로젝트 개요

풀스택 블로그 플랫폼 구축 (Frontend + Backend + Database)

### Phase 1: 설계 및 준비

```bash
# Day 18: 아키텍처 설계
/sc:design "블로그 플랫폼 아키텍처" --think-hard --persona-architect

# 데이터베이스 스키마
/sc:implement "데이터베이스 스키마" --c7 --persona-backend

# API 설계
/sc:design "RESTful API 명세" --c7
```

### Phase 2: 백엔드 개발

```bash
# Day 19: API 구현
/sc:implement "사용자 인증 API" --persona-backend --validate
/sc:implement "포스트 CRUD API" --persona-backend --c7
/sc:implement "댓글 시스템 API" --persona-backend

# 보안 강화
/sc:improve --persona-security --focus security --validate
```

### Phase 3: 프론트엔드 개발

```bash
# Day 20: UI 구현
/sc:build --magic "블로그 메인 페이지" --persona-frontend
/sc:build --magic "포스트 작성 에디터" --persona-frontend
/sc:build --magic "댓글 시스템 UI" --persona-frontend

# 반응형 디자인
/sc:improve --persona-frontend --focus responsive
```

### Phase 4: 통합 및 최적화

```bash
# Day 21: 통합 테스트
/sc:test --play "전체 사용자 플로우" --persona-qa

# 성능 최적화
/sc:improve --perf --loop --iterations 5 --persona-performance

# 최종 검증
/sc:analyze --think-hard --seq --validate
```

---

## 🎓 중급자 실력 테스트

### 과제: RESTful API + SPA 구축

**요구사항:**
1. Node.js 백엔드 (Express)
2. React 프론트엔드
3. MongoDB 데이터베이스
4. JWT 인증
5. 실시간 업데이트 (WebSocket)

**평가 명령어 시퀀스:**

```bash
# 1. 설계
/sc:design "실시간 채팅 앱" --think-hard --persona-architect

# 2. 백엔드
/sc:implement "WebSocket 서버" --persona-backend --c7
/sc:implement "JWT 인증" --persona-security --validate

# 3. 프론트엔드
/sc:build --magic "채팅 UI" --persona-frontend

# 4. 테스트
/sc:test --play "실시간 통신 테스트" --persona-qa

# 5. 최적화
/sc:improve --perf --loop --iterations 3
```

**통과 기준:**
- [ ] 모든 MCP 서버 활용
- [ ] 적절한 페르소나 선택
- [ ] 플래그 조합 능숙
- [ ] 실시간 기능 구현

---

## 💡 중급자 프로 팁

### 효율적인 작업 순서

```bash
1. 분석 → --think --seq
2. 설계 → --persona-architect
3. 구현 → --c7 --validate
4. UI → --magic --persona-frontend
5. 테스트 → --play --persona-qa
6. 최적화 → --perf --loop
```

### 플래그 조합 공식

```bash
# 분석 공식
/sc:analyze --think[깊이] --seq --uc

# 구현 공식
/sc:implement --c7 --validate --persona-[domain]

# 개선 공식
/sc:improve --loop --iterations [N] --focus [area]
```

---

## 🚀 다음 단계

중급 과정을 마쳤다면 [Level 3: 고급자](./03-advanced.md)로 진행하세요!

### 고급에서 배울 내용
- Wave 모드 마스터
- 병렬 처리 및 위임
- 대규모 프로젝트 관리
- 엔터프라이즈 패턴

---

<div align="center">

**[← 초급자 가이드](./01-beginner.md) | [메인으로](../README.md) | [고급자 가이드 →](./03-advanced.md)**

</div>