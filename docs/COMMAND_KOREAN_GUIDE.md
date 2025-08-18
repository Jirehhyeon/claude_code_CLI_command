# 🇰🇷 Claude Code 명령어 한국어 완벽 가이드

모든 SuperClaude 명령어와 플래그의 한국어 해석 및 설명

## 📚 목차

1. [기본 명령어 해석](#기본-명령어-해석)
2. [고급 플래그 설명](#고급-플래그-설명)
3. [SuperClaude 특수 명령어](#superclaude-특수-명령어)
4. [실전 명령어 조합 분석](#실전-명령어-조합-분석)

---

## 🔤 기본 명령어 해석

### 파일 작업 명령어

| 영어 명령어 | 한국어 의미 | 작업 설명 | 사용 예시 |
|------------|------------|-----------|----------|
| `/read` | 읽기 | 파일 내용을 읽어옵니다 | `/read README.md` |
| `/write` | 쓰기 | 새 파일을 생성하거나 덮어씁니다 | `/write app.js "코드"` |
| `/edit` | 수정 | 기존 파일의 내용을 수정합니다 | `/edit config.js "old" "new"` |
| `/ls` | 목록 | 디렉토리 내용을 표시합니다 | `/ls src/` |
| `/mkdir` | 폴더생성 | 새 디렉토리를 만듭니다 | `/mkdir components` |
| `/rm` | 삭제 | 파일이나 폴더를 삭제합니다 | `/rm temp.txt` |
| `/cp` | 복사 | 파일을 복사합니다 | `/cp original.js backup.js` |
| `/mv` | 이동 | 파일을 이동하거나 이름을 변경합니다 | `/mv old.js new.js` |

### 검색 및 분석 명령어

| 영어 명령어 | 한국어 의미 | 작업 설명 |
|------------|------------|-----------|
| `/grep` | 텍스트검색 | 파일 내용에서 특정 패턴을 검색합니다 |
| `/find` | 파일찾기 | 파일명이나 패턴으로 파일을 찾습니다 |
| `/analyze` | 분석 | 코드나 프로젝트를 분석합니다 |
| `/debug` | 디버그 | 오류를 찾고 해결합니다 |

### 실행 명령어

| 영어 명령어 | 한국어 의미 | 작업 설명 |
|------------|------------|-----------|
| `/run` | 실행 | 명령어나 스크립트를 실행합니다 |
| `/build` | 빌드 | 프로젝트를 빌드합니다 |
| `/test` | 테스트 | 테스트를 실행합니다 |
| `/deploy` | 배포 | 애플리케이션을 배포합니다 |

---

## 🚀 고급 플래그 설명

### 사고 깊이 플래그 (Thinking Flags)

| 플래그 | 한국어 의미 | 토큰 사용량 | 설명 |
|--------|------------|------------|------|
| `--think` | 깊은 생각 | ~4K | 기본적인 심층 분석을 수행합니다 |
| `--think-hard` | 매우 깊은 생각 | ~10K | 시스템 전체를 분석합니다 |
| `--ultrathink` | 초월적 사고 | ~32K | 최대 깊이로 문제를 분석합니다 |

**예시 설명:**
```bash
/analyze project --ultrathink
# 해석: "프로젝트를 초월적 사고 모드로 분석하라"
# 작업: 32,000 토큰까지 사용하여 프로젝트의 모든 측면을 깊이 있게 분석
```

### Wave 시스템 플래그

| 플래그 | 한국어 의미 | 설명 |
|--------|------------|------|
| `--wave-mode` | 파도 모드 | 다단계 실행 방식을 활성화 |
| `--wave-strategy` | 파도 전략 | 실행 전략을 선택 |
| `--wave-count` | 파도 횟수 | 반복 실행 횟수 |
| `--wave-validation` | 파도 검증 | 각 단계마다 검증 수행 |

**Wave 전략 종류:**
- `progressive` (점진적): 단계별로 개선
- `systematic` (체계적): 방법론적 접근
- `adaptive` (적응형): 상황에 따라 조정
- `enterprise` (기업용): 대규모 프로젝트용

**예시 설명:**
```bash
--wave-mode force --wave-strategy enterprise
# 해석: "파도 모드를 강제로 켜고, 기업용 전략을 사용하라"
# 작업: 대규모 프로젝트에 적합한 다단계 실행 방식으로 작업 수행
```

### 병렬 처리 플래그

| 플래그 | 한국어 의미 | 설명 |
|--------|------------|------|
| `--delegate` | 위임 | 작업을 하위 에이전트에게 위임 |
| `--concurrency` | 동시실행수 | 동시에 실행할 작업 수 |
| `--parallel` | 병렬처리 | 병렬로 작업 실행 |
| `--multi-agent` | 다중에이전트 | 여러 AI 에이전트 사용 |
| `--parallel-focus` | 병렬집중 | 여러 영역에 동시 집중 |

**예시 설명:**
```bash
--delegate auto --concurrency 15
# 해석: "자동으로 작업을 위임하고, 15개까지 동시에 실행하라"
# 작업: AI가 자동으로 작업을 분할하여 최대 15개의 병렬 작업 수행
```

### MCP 서버 플래그

| 플래그 | 한국어 의미 | 용도 |
|--------|------------|------|
| `--seq` | 순차처리 | Sequential 서버 - 복잡한 논리 분석 |
| `--c7` | 컨텍스트7 | Context7 서버 - 문서/라이브러리 참조 |
| `--magic` | 매직 | Magic 서버 - UI 컴포넌트 생성 |
| `--play` | 플레이 | Playwright 서버 - 브라우저 자동화/테스트 |
| `--all-mcp` | 모든MCP | 모든 MCP 서버 동시 활성화 |

**예시 설명:**
```bash
--all-mcp
# 해석: "모든 MCP 서버를 활성화하라"
# 작업: Sequential, Context7, Magic, Playwright 서버를 모두 사용하여 종합적인 작업 수행
```

### 페르소나 플래그

| 플래그 | 한국어 의미 | 전문 분야 |
|--------|------------|-----------|
| `--persona-architect` | 설계자 페르소나 | 시스템 아키텍처 전문가 |
| `--persona-frontend` | 프론트엔드 페르소나 | UI/UX 전문가 |
| `--persona-backend` | 백엔드 페르소나 | 서버/API 전문가 |
| `--persona-security` | 보안 페르소나 | 보안 전문가 |
| `--persona-qa` | QA 페르소나 | 품질 보증 전문가 |
| `--persona-devops` | 데브옵스 페르소나 | 인프라/배포 전문가 |

### 기타 중요 플래그

| 플래그 | 한국어 의미 | 설명 |
|--------|------------|------|
| `--loop` | 반복 | 작업을 반복 실행 |
| `--iterations` | 반복횟수 | 반복 실행 횟수 지정 |
| `--validate` | 검증 | 작업 전후 검증 수행 |
| `--safe-mode` | 안전모드 | 안전한 실행 모드 |
| `--cache` | 캐시 | 결과를 캐싱하여 재사용 |
| `--uc` | 초압축 | 토큰 사용량 최소화 |

---

## 🌟 SuperClaude 특수 명령어

### /sc:task (슈퍼클로드 작업)

```bash
/sc:task "작업명" [플래그들]
```
**의미**: SuperClaude 프레임워크를 사용한 고급 작업 실행

### /sc:analyze (슈퍼클로드 분석)

```bash
/sc:analyze "분석대상" [플래그들]
```
**의미**: SuperClaude의 고급 분석 기능 사용

### /spawn (스폰)

```bash
/spawn workflow [플래그들]
```
**의미**: 새로운 작업 흐름을 생성하고 실행

---

## 🔥 실전 명령어 조합 분석

### 예시 1: 당신이 제시한 명령어

```bash
/spawn workflow \
  --ultrathink \
  --wave-mode force \
  --wave-strategy enterprise \
  --all-mcp \
  --multi-agent \
  --parallel-focus \
  --delegate auto \
  --concurrency 15 \
  --loop \
  --iterations 99
```

**🇰🇷 한국어 해석:**
```
/spawn workflow = "작업 흐름을 생성하라"
--ultrathink = "초월적 사고 모드 (32K 토큰)"
--wave-mode force = "파도 모드를 강제로 활성화"
--wave-strategy enterprise = "기업용 전략 사용"
--all-mcp = "모든 MCP 서버 활성화"
--multi-agent = "여러 AI 에이전트 사용"
--parallel-focus = "여러 영역에 동시 집중"
--delegate auto = "자동으로 작업 위임"
--concurrency 15 = "15개 작업 동시 실행"
--loop = "반복 실행 모드"
--iterations 99 = "99번 반복"
```

**🎯 이 명령어가 하는 작업:**
1. **초기화**: 새로운 작업 흐름을 생성
2. **분석**: 32,000 토큰을 사용하여 초심층 분석 수행
3. **전략**: 기업 규모의 체계적 접근 방식 적용
4. **서버**: 모든 AI 서버(Sequential, Context7, Magic, Playwright) 동시 사용
5. **병렬화**: 여러 AI 에이전트가 15개의 작업을 동시에 처리
6. **반복**: 전체 과정을 99번 반복하여 지속적으로 개선
7. **최적화**: 각 반복마다 결과를 개선하고 최적화

### 예시 2: 풀스택 개발 명령어

```bash
/sc:task "풀스택 앱 개발" \
  --ultrathink \
  --wave-mode \
  --wave-strategy progressive \
  --persona-architect \
  --persona-frontend \
  --persona-backend \
  --focus performance \
  --focus security
```

**🇰🇷 한국어 해석:**
```
"풀스택 앱을 개발하라"
"초월적 사고로 분석하라"
"점진적 파도 전략을 사용하라"
"설계자, 프론트엔드, 백엔드 전문가 모드를 활성화하라"
"성능과 보안에 집중하라"
```

**작업 내용:**
- 시스템 아키텍처 설계
- 프론트엔드 UI/UX 구현
- 백엔드 API 개발
- 성능 최적화
- 보안 강화

### 예시 3: 디버깅 명령어

```bash
/debug "버그 수정" \
  --think-hard \
  --seq \
  --persona-qa \
  --validate \
  --safe-mode
```

**🇰🇷 한국어 해석:**
```
"버그를 수정하라"
"매우 깊게 생각하라 (10K 토큰)"
"Sequential 서버로 논리 분석하라"
"QA 전문가 모드를 사용하라"
"검증을 수행하라"
"안전 모드로 실행하라"
```

---

## 📊 플래그 조합 효과

### 시너지 조합

| 조합 | 효과 | 사용 시기 |
|------|------|----------|
| `--ultrathink + --all-mcp` | 최대 분석력 | 복잡한 문제 해결 |
| `--wave-mode + --loop` | 지속적 개선 | 품질 향상 작업 |
| `--multi-agent + --concurrency` | 초고속 처리 | 대규모 작업 |
| `--validate + --safe-mode` | 안전한 실행 | 프로덕션 작업 |

### 권장 조합

**초보자용:**
```bash
--think --validate --safe-mode
```

**중급자용:**
```bash
--think-hard --wave-mode --delegate auto
```

**전문가용:**
```bash
--ultrathink --wave-mode force --wave-strategy enterprise \
--all-mcp --multi-agent --concurrency 20
```

---

## 💡 실용 팁

### 토큰 절약 팁
1. `--uc` 플래그로 압축 모드 사용
2. 필요한 MCP 서버만 선택적 사용
3. `--cache` 로 결과 재사용

### 속도 향상 팁
1. `--concurrency` 값 증가
2. `--delegate auto` 로 자동 분할
3. `--parallel` 플래그 활용

### 품질 향상 팁
1. `--loop --iterations` 로 반복 개선
2. `--validate` 로 검증 추가
3. 적절한 페르소나 선택

---

> 🎯 **핵심**: 각 플래그는 특정 목적이 있으며, 적절한 조합으로 강력한 작업을 수행할 수 있습니다!