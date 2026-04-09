# AI 활용 포트폴리오

> **프로젝트**: brand-social-crawler — 무신사 브랜드 소셜 미디어 크롤링 파이프라인  
> **기간**: 2026.03.20 ~ 2026.04.02 (드롭) | **커밋 수**: 46+  
> **기술 스택**: Python 3.11 · Java 21 / Spring Boot 3.3 · React 18 / TypeScript 5.5 · MySQL 8.0 · Docker Compose

---

## 항목 1. AI를 활용해 해결한 문제 또는 자동화 사례

### 문제 상황

멀티 모듈 모노레포(crawler / backend / frontend / db) 구조에서 하나의 기능을 추가하면 **4개 모듈을 순서에 맞게 동시에 수정**해야 한다.

예: "Instagram 크롤링 계정에 지역(region) 필드 추가"
- `db`: DDL ALTER TABLE
- `crawler`: Python Repository SQL, 타입 추가
- `backend`: Entity / DTO / Controller / Repository 수정
- `frontend`: 타입 정의, UI 컬럼 추가

기존 방식으로는 이 작업을 **모듈 간 계약을 수동으로 추적하며** 순차 작업해야 했고, 특히 backend–frontend 타입 불일치나 DB 스키마–ORM 불일치 같은 실수가 빈번하게 발생했다.

### AI 활용 방법 — `/orchestrate` 스킬

단일 명령으로 4개 모듈의 변경을 **의존성 순서에 따라 병렬 에이전트로 분배**하는 오케스트레이터를 Claude Code 커스텀 스킬로 구성했다.

```
/orchestrate Instagram 크롤링 계정에 region 필드 추가 (brand_social_channel 테이블 반영)
```

오케스트레이터 실행 흐름:

```
① 영향 모듈 분석 → 실행 계획 사용자 보고
② 모듈별 변경 명세 생성 (파일 목록, 인터페이스 계약 포함)
③ 에이전트 실행
   - db 에이전트 (선행)
   - crawler 에이전트 ‖ backend 에이전트 (병렬)
   - frontend 에이전트 (후행)
④ CLAUDE.md / docs/architecture.md 자동 업데이트
⑤ 통합 리뷰 (계약 일치 + 사이드 이펙트 검증)
```

**의존성 그래프 결정 규칙** ([`portfolio-assets/project-claude/commands/orchestrate.md`](portfolio-assets/project-claude/commands/orchestrate.md) 참조):

```
db 변경 있음    → db 먼저 → (crawler ‖ backend) 병렬 → frontend 마지막
API 계약 변경   → backend 먼저 → frontend
크롤러만 변경   → crawler 독립 실행
```

**통합 리뷰 체크리스트** (자동 실행):
- Backend API 응답 형식 ↔ Frontend TypeScript 타입 일치 여부
- DB 스키마 변경이 Crawler Repository SQL과 Backend Entity에 모두 반영되었는지
- 기존 엔드포인트 Breaking change 없음 여부
- TypeScript `any` 타입 신규 사용 없음

### 개선 결과

| 항목 | 기존 | 개선 후 |
|------|------|---------|
| 멀티 모듈 작업 흐름 | 수동 순차 + 계약 추적 | 단일 명령 → 자동 분배 |
| 모듈 간 불일치 감지 | 런타임/빌드 오류 시점 | 통합 리뷰 단계에서 즉시 감지 |
| 문서 업데이트 | 누락 빈번 | 변경 조건 충족 시 자동 갱신 |

**본인 기여도**: 오케스트레이터 설계 100%, 커스텀 스킬 프롬프트 작성 100%, Claude Code 에이전트 실행 검증 100%

---

## 항목 4. AI를 개발 워크플로에 통합한 사례

### 통합 구조: Jira → 코드 → 리뷰 전 자동화 파이프라인

```
Jira 티켓 (MZMSS-33)
    │
    ▼
jira-task-planner 에이전트
    │  · Jira 티켓 + Confluence 문서 자동 분석
    │  · 프로젝트 아키텍처 컨텍스트 참조
    │  · 구현 계획 + 파일 단위 변경 명세 출력
    ▼
jira-task-coder 에이전트
    │  · 명세 기반 실제 코드 구현
    │  · 기존 컨벤션 자동 준수 (패턴 참조)
    ▼
jira-task-code-reviewer 에이전트
    │  · 변경 전/후 diff 기반 리뷰
    │  · 사이드 이펙트 분석 (아키텍처 메모리 참조)
    │  · Approve / Request Changes / Reject 판정
    ▼
(Request Changes 시 coder 재실행 — 최대 2회 루프)
```

### 에이전트 핸드오프 규칙 ([`portfolio-assets/global-claude/CLAUDE.md`](portfolio-assets/global-claude/CLAUDE.md) 참조)

각 단계가 다음 단계로 **무엇을** 전달해야 하는지 명시적으로 정의했다.

```markdown
### ③ coder → reviewer 핸드오프 포함 항목
1. 변경된 파일 목록과 구현 요약
2. 변경 전/후 diff 스니펫
3. 비교 기준 코드 스니펫 (일관성 검증용)
4. CLAUDE.md Project Analysis 섹션
5. Serena 메모리 (architecture/* 항목)
```

> 핸드오프 데이터를 프롬프트에 직접 포함하여 **reviewer가 파일을 재탐색하는 토큰 낭비를 방지**했다.

### 실제 적용 사례 — MZMSS-33

Jira 에픽 MZMSS-33(Instagram 크롤러 개발)에서 파이프라인 전체 사이클을 반복 적용했다.

주요 구현 항목:
- `InstagramCrawler` (Playwright async 기반, 계정별 세션 파일 분리)
- `SocialCrawlAccount` CRUD + AES-256-GCM 암복호화 (`AesEncryptionUtil`)
- 크롤 계정 관리 React 페이지 (`CrawlAccountPage.tsx`)
- 해시태그·멘션·썸네일 URL 수집 및 저장

### 핵심 설계 선택: project-analyzer 캐싱

매 대화 시작 시 프로젝트를 재분석하는 비용을 줄이기 위해, `project-analyzer` 결과를 `CLAUDE.md`의 `## Project Analysis` 섹션과 `.claude/agent-memory/` 파일에 **영속 캐싱**했다.

```
project-analyzer 최초 실행
    → CLAUDE.md ## Project Analysis 갱신
    → .claude/agent-memory/project-analyzer/project_analysis.md 저장

이후 대화: CLAUDE.md 로드 시 자동 참조 → analyzer 재실행 생략
```

관련 파일:
- [`portfolio-assets/global-claude-agents/project-analyzer.md`](portfolio-assets/global-claude-agents/project-analyzer.md)
- [`portfolio-assets/global-claude-agents/jira-task-planner.md`](portfolio-assets/global-claude-agents/jira-task-planner.md)
- [`portfolio-assets/global-claude-agents/jira-task-coder.md`](portfolio-assets/global-claude-agents/jira-task-coder.md)
- [`portfolio-assets/global-claude-agents/jira-task-code-reviewer.md`](portfolio-assets/global-claude-agents/jira-task-code-reviewer.md)
- [`portfolio-assets/project-claude/agent-memory/project_analysis.md`](portfolio-assets/project-claude/agent-memory/project_analysis.md)
- [`portfolio-assets/project-claude/CLAUDE.md`](portfolio-assets/project-claude/CLAUDE.md)
- [`portfolio-assets/memory/MEMORY.md`](portfolio-assets/memory/MEMORY.md)
- [`portfolio-assets/memory/feedback_orchestrate_subagent.md`](portfolio-assets/memory/feedback_orchestrate_subagent.md)

### 효과

| 항목 | 개선 내용 |
|---|---|
| Jira 티켓 → 구현 사이클 | 티켓 분석·계획·구현·리뷰를 별도 도구 전환 없이 단일 컨텍스트에서 처리 |
| 코드 리뷰 부담 | 사이드 이펙트·계약 불일치를 reviewer 에이전트가 1차 자동 검증 |
| 컨텍스트 재구성 비용 | project-analyzer 캐싱으로 매 대화마다 프로젝트 재탐색 제거 |
| 핸드오프 누락 | 단계별 전달 항목 명세로 에이전트 간 정보 누락 방지 |

**본인 기여도**: 파이프라인 아키텍처 설계 100%, 에이전트 프롬프트 엔지니어링 100%, 코드 구현 AI 보조 약 40~50%

---

## 항목 6. AI를 활용한 프로토타입 제작 사례

### 프로젝트: brand-social-crawler

| 항목 | 내용 |
|------|------|
| **개발 기간** | 약 2주 (2026.03.20 ~ 2026.04.02, 프로젝트 드롭) |
| **팀 구성** | 3인 개발 |
| **모듈 수** | 4개 (crawler / backend / frontend / db) |

### 시스템 구조

```
[Instagram] → [Python Crawler] → [MySQL 8.0]
                                      │
                         ┌────────────┴────────────┐
                         ▼                         ▼
              Spring Boot REST API         (예정) Claude 요약
                         │                         │
                         ▼                         ▼
              React Admin Dashboard        Slack 알림
```

**컨테이너 통신 구조:**
```
crawler ──write──► db:3306
backend ──read───► db:3306
frontend :80 ──/api/*──► backend:8080 (nginx 프록시)
```

### 역할 분담

| 팀원 | 담당 |
|------|------|
| **본인** | 전체 아키텍처 설계, Docker Compose / IntelliJ 구성, 비즈니스 로직, GraphQL 크롤링 방식 의사결정, 봇 우회 설계, AES-256-GCM 보안 설계, 기능 구현 |
| 팀원 A | DB 스키마 설계 (7개 테이블, 정규화, Unique constraint) |
| 팀원 B | Crawler 모듈 구조 설계 (6계층), HTML 기반 크롤링 PoC, 기능 구현 참여 |

### 크롤링 방식 기술 의사결정

팀원이 HTML 파싱 기반 PoC를 먼저 시도했으나 Instagram의 동적 렌더링과 구조 변화로 파싱 실패율이 높았다.

**문제**: Instagram 피드는 서버사이드 렌더링이 아닌 JavaScript 기반 동적 렌더링이라 HTML 셀렉터가 자주 깨졌고, 로그인 상태 유지와 봇 감지 우회도 HTML 접근 방식으로는 처리가 어려웠다.

**본인 제안**: Playwright로 실제 브라우저를 구동하면서 Instagram 내부 **GraphQL API 네트워크 요청을 인터셉트**하는 방식으로 전환.

- HTML 파싱 → 구조 변경 시 즉시 깨짐
- GraphQL 응답 인터셉트 → 구조화된 JSON 직접 수집, 파싱 안정성 확보
- 로그인 세션 쿠키를 계정별 파일로 분리하여 세션 혼용 방지

이 방식으로 팀 전체 크롤링 방향이 결정되었고, 이후 `InstagramCrawler` 구현의 기반이 되었다.

### 봇 차단 우회 설계 — Claude Code에 구현 요청

GraphQL 인터셉트 방식을 채택한 후에도 Instagram의 봇 감지를 통과하는 것이 과제였다. 봇 차단 가능성을 인지하고 **모바일 기기와 동일한 환경을 브라우저 수준에서 재현**하도록 Claude Code에 구현을 요청했다.

**요청한 구현 내용:**

1. **모바일 환경 에뮬레이션** — iPhone 14 Pro Max로 브라우저 컨텍스트 설정

```python
context_options = {
    "user_agent": self._user_agent,
    "viewport": {"width": 430, "height": 932},  # iPhone 14 Pro Max
    "device_scale_factor": 3,
    "is_mobile": True,
    "has_touch": True,
    "locale": "ko-KR",
    "timezone_id": "Asia/Seoul",
}
```

2. **navigator 속성 재정의** — `webdriver` 플래그 제거, 플랫폼을 `'iPhone'`으로 위장

```javascript
// 봇 감지 우회 init 스크립트 (page 로드 전 실행)
Object.defineProperty(navigator, 'webdriver', { get: () => undefined });
Object.defineProperty(navigator, 'platform',  { get: () => 'iPhone' });
Object.defineProperty(navigator, 'plugins',   { get: () => [] });
Object.defineProperty(navigator, 'hardwareConcurrency', { get: () => 6 });
```

3. **인간형 스크롤 구현** — 뷰포트의 60\~100% 범위를 4\~8단계로 나눠 랜덤 지터 포함 스크롤

```python
# 뷰포트의 60~100% 범위를 4~8 단계로 나눠 스크롤 (사람 패턴 모사)
viewport_height = await page.evaluate("window.innerHeight")
scroll_target = int(viewport_height * random.uniform(0.6, 1.0))
steps = random.randint(4, 8)
step_size = scroll_target // steps
for _ in range(steps):
    jitter = random.randint(-10, 10)
    await page.evaluate(f"window.scrollBy(0, {step_size + jitter})")
    await asyncio.sleep(random.uniform(0.05, 0.18))
```

4. **랜덤 딜레이** — 모든 액션 사이에 `random.uniform(min, max)` 기반 대기 삽입

```python
@staticmethod
async def _random_delay(min_sec: float = 1.0, max_sec: float = 3.0) -> None:
    """봇 감지 방지를 위한 랜덤 대기"""
    await asyncio.sleep(random.uniform(min_sec, max_sec))
```

이 구현 요청의 **핵심은 설계 판단이 본인에게 있었다는 점**이다. "모바일 에뮬레이션 + 인간형 스크롤이 필요하다"는 방향을 정하고 Claude Code에 구체적인 코드 생성을 요청했으며, 생성된 코드의 파라미터 튜닝(스크롤 단계 수, 딜레이 범위 등)은 직접 검토하고 조정했다.

### AI 활용 범위 (본인 담당 작업 기준)

| 작업 영역 | AI 활용 비율 | 상세 |
|---|---|---|
| 아키텍처 설계 | 약 20% | 4모듈 모노레포, 컨테이너 간 의존성 방향, API 계약 설계 |
| Docker Compose 구성 | 약 50% | 서비스별 healthcheck, 컨테이너 의존성 순서, 환경변수 설계 |
| IntelliJ 구성 | 약 70% | Run Configuration 구성 요청 → AI 생성, 실행 검증 및 조정 본인 |
| Makefile | 약 70% | 개발 편의 명령어 전체 설계 (`make up`, `make db`, `make crawler` 등) |
| Crawler 핵심 로직 | 약 40% | GraphQL 인터셉트, Playwright async, 멀티 계정 랜덤 선택, 봇 우회 |
| 비즈니스 로직 (CrawlService) | 약 30% | 크롤 파이프라인 오케스트레이션, ContentFilter, 플랫폼별 분기 |
| Backend API | 약 70% | Entity/DTO/Controller 보일러플레이트, QueryDSL, AES-256-GCM 암복호화 |
| Frontend 컴포넌트 | 약 70% | MUI DataGrid 연동, axios API 클라이언트 |
| 문서화 | 약 70% | architecture.md, CLAUDE.md 프로젝트 컨텍스트 구조 설계 |

### 핵심 구현 — 크롤링 파이프라인

**InstagramCrawler** (`crawler/src/social/instagram.py`) — Playwright 기반 브라우저 자동화로 로그인 세션을 유지하며 계정별 세션 파일을 분리 관리한다.

```python
class InstagramCrawler(BaseCrawler):
    """Playwright 기반 Instagram 크롤러"""
    platform = "instagram"

    def __init__(self, username=None, password=None, headless=False, ...):
        # 계정별 세션 파일 분리 (세션 혼용 방지)
        safe_name = username.replace("@", "").replace("/", "_")
        self._storage_file = self._storage_dir / f"instagram_storage_{safe_name}.json"
```

**CrawlService** (`crawler/src/service/crawl_service.py`) — 멀티 계정 랜덤 선택 + 복호화 실패 계정 자동 건너뜀:

```python
def _pick_random_crawl_account(self, platform_id):
    accounts = self.account_repo.list_active(platform_id)
    random.shuffle(accounts)
    for account in accounts:
        try:
            login_id = self._decryption.decrypt(account.login_id)
            login_pw = self._decryption.decrypt(account.login_pw)
            return login_id, login_pw
        except Exception:
            continue  # 복호화 실패 → 다음 계정 시도
    return None
```

### 크롤 계정 보안 — AES-256-GCM 암복호화

크롤 계정 자격증명을 평문 저장하지 않고 AES-256-GCM으로 암호화하여 DB에 저장한다.

```java
// Backend: SocialCrawlAccountService.java
public SocialCrawlAccountResponse create(SocialCrawlAccountRequest request) {
    String encryptedId  = aesEncryptionUtil.encrypt(request.loginId());
    String encryptedPw  = aesEncryptionUtil.encrypt(request.loginPw());
    // ...저장
}
```

```python
# Crawler: crawl_service.py
login_id = self._decryption.decrypt(account.login_id)
login_pw = self._decryption.decrypt(account.login_pw)
```

### AI가 틀리게 만든 부분과 수정 과정

**사례 1 — 테이블명 불일치**

AI가 생성한 Repository SQL이 `social_posts`를 참조했으나 실제 DDL 테이블명은 `post`였다. 런타임 `Table 'social_posts' doesn't exist` 오류 발생.

→ 수정: DDL과 ORM/Repository를 직접 대조하고, [`portfolio-assets/project-claude/commands/orchestrate.md`](portfolio-assets/project-claude/commands/orchestrate.md) 통합 리뷰 체크리스트에 "DB 스키마 변경이 Crawler Repository와 Backend Entity에 모두 반영되었는가" 항목 추가.

**사례 2 — SQLAlchemy vs PyMySQL 혼용**

AI가 SQLAlchemy 세션 기반 코드를 생성했으나, 이 프로젝트는 PyMySQL raw cursor를 사용하도록 설계되어 있었다 (SQLAlchemy 코드는 전체 주석 처리 상태).

→ 수정: [`portfolio-assets/project-claude/commands/orchestrate.md`](portfolio-assets/project-claude/commands/orchestrate.md) 크롤러 에이전트 지침에 "SQLAlchemy 코드(db.py, models.py)는 주석 처리 상태 — 건드리지 말 것" 명시.

**사례 3 — Service 레이어 누락**

AI가 Controller → Repository 직접 호출 코드를 생성했다. 프로젝트 컨벤션은 Controller → Service → Repository 3계층.

→ 수정: [`portfolio-assets/project-claude/commands/orchestrate.md`](portfolio-assets/project-claude/commands/orchestrate.md) backend 에이전트 지침에 "기존 코드가 Controller → Repository 직접 호출이더라도 새 코드는 Service 레이어를 추가" 명시.

### 구현 결과

- 4모듈 Docker Compose 풀스택 약 2주 내 구현 (3인 개발, 2026.04.02 드롭)
- Instagram 공식 계정 크롤링 파이프라인 동작 확인
- AES-256-GCM 암호화 기반 멀티 계정 관리 시스템
- React Admin 대시보드 (게시물 목록, 상세, 크롤 계정 CRUD)

**본인 기여도** (3인 팀): 아키텍처 설계 100%, 비즈니스 로직 및 보안 설계 100%, GraphQL 방식 기술 의사결정 100%, 인프라·환경 구성 담당(AI 보조 포함), 본인 담당 코드 구현 AI 보조 평균 약 40~70%

> **GitHub**: https://github.com/BeingApple/social-crawler  
> **데모 영상**: [`portfolio-assets/instagram-crawler-demo.mov`](portfolio-assets/instagram-crawler-demo.mov) — Instagram 크롤링 파이프라인 실제 동작

---

> **보안 준수**: 본 문서에 포함된 코드는 내부 인프라 정보(DB 접속 정보, Slack Webhook URL, 암호화 키 등)를 제외한 비즈니스 로직 부분만 발췌했습니다.
