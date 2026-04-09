---
name: brand-social-crawler Project Analysis
description: 전체 프로젝트 정밀 분석 — 4모듈 구조, Crawler 레이어드 아키텍처(social/service/resource/common/notifier/config), DB 스키마, API, 개발 상태, 10개 이슈
type: project
---

# brand-social-crawler — 프로젝트 분석 보고서

**분석 일시**: 2026-03-30
**분석 유형**: 실제 구현 기반 (전체 코드 정밀 분석)

**Why:** Crawler 모듈이 크게 확장됨 (social/service/resource/common/notifier/config 레이어). 이전 분석(03-26)은 초기 스켈레톤 기준이라 갱신 필요.
**How to apply:** 새 기능 추가 시 이 문서의 디렉토리 구조, 레이어 분리, 알려진 이슈를 참조하여 위치와 패턴을 결정한다.

---

## 1. 모듈 구성 (4개 Docker 서비스)

| 서비스 | 컨테이너명 | 포트 | 역할 |
|--------|-----------|------|------|
| db | crawler-db | 3306 | MySQL 8.0 (Aurora 호환) |
| crawler | crawler-python | -- | Python 배치 크롤러 (Instagram Playwright) |
| backend | crawler-backend | 8080 | Spring Boot REST API (읽기 전용) |
| frontend | crawler-frontend | 3000 | React Admin UI (MUI, 일부 샘플데이터) |

## 2. Crawler 아키텍처

```
main.py (엔트리포인트)
  -> CrawlService (오케스트레이터)
       -> BrandRepository (타겟 조회)
       -> InstagramCrawler extends BaseCrawler (Playwright async)
       -> ContentFilter (정크 키워드 필터)
       -> SocialPostRepository (DB 저장, UPSERT)
       -> SummaryService (Top5 요약)
       -> SlackNotifier (웹훅 알림)
       -> CrawlJobRepository (실행 이력)
       -> MonitoringService (로깅)
```

### 핵심 데이터 타입 (common/types.py)
- BrandTarget: id, brand_name, instagram_handle, tiktok_username, twitter_handle, search_keywords, junk_keywords
- SocialPost: brand_id, platform, external_post_id, post_url, content, likes, comments, shares, views, posted_at, crawled_at, matched_keywords

### DB 접근
- PyMySQL raw cursor (config/database.py) — SQLAlchemy는 전체 주석처리

## 3. Backend 아키텍처

PostController -> PostRepository -> Post Entity (post 테이블)
- Service 레이어 없음 (읽기 전용이므로 적절)
- API: GET /api/posts (?platform, pageable), GET /api/posts/{postId}

## 4. Frontend 페이지

| Path | 페이지 | 데이터 소스 |
|------|--------|------------|
| /accounts | DashboardPage (계정 리스트) | 하드코딩 샘플 데이터 |
| /crawling | CrawlingStatusPage (크롤링 현황) | 하드코딩 샘플 데이터 |
| /dummy | PostListPage (게시물 목록) | 실제 API (/api/posts) |

## 5. DB 스키마

- brand: brand_id PK, brand_name, platform, account_handle, is_active, created_at, updated_at
  - UNIQUE: (brand_name, platform, account_handle)
- post: post_id PK, brand_id FK, platform, external_post_id, content, media_urls JSON, hashtags JSON, likes, comments, shares, views, posted_at, crawled_at
  - UNIQUE: (platform, external_post_id)

## 6. 알려진 이슈 (10개)

1. Crawler 테스트 모드 — run_all_test()가 DB 없이 하드코딩 데이터 사용
2. SQLAlchemy vs PyMySQL 이중 구조 — db.py/models.py 전체 주석, 실제는 PyMySQL raw
3. crawl_jobs 테이블 DDL 미정의
4. Repository SQL이 social_posts 참조 vs DDL의 post 테이블명 불일치
5. MUI 버전 혼용 (v5 core + v7 icons/system)
6. DashboardPage/CrawlingStatusPage 샘플 데이터 의존
7. Instagram crawl_search() return None 하드코딩
8. TikTok/Twitter 크롤러 미구현
9. yesterday_range() 10일 전으로 테스트 하드코딩
10. CrawlJobRepository.finish() finished_at SET 절 중복
