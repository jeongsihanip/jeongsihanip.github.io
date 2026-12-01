# 한입 스탯 — 정시한입 · 수시한입 통합 통계 대시보드

정시한입(`jeongsihanip.github.io` · `@jeongsihanip`)과 수시한입(`susihanip.github.io` · `@susihanip`)의
**웹사이트 방문자·페이지뷰·유입 경로·인기 페이지(GA4)**와
**유튜브 구독자·조회수·영상별 좋아요**를 한 화면에서 나란히 보는 정적 대시보드입니다.

- 라이브: `https://jeongsihanip.github.io/stats/`
- 로컬: 이 폴더(`work/hanip-stats-web/`) → 배포본은 `work/jeongsihanip-repo/stats/`

## 파일 구조

```
hanip-stats-web/
├─ index.html        화면 뼈대 (헤더·히어로·KPI·섹션·푸터)
├─ style.css         다크 네이비 + 민트/블루(정시) · 골드/옐로우(수시) 테마, 반응형
├─ app.js            data/stats.json 을 읽어 카드·차트(SVG)·랭킹 렌더링
├─ data/stats.json   모든 수치의 단일 소스
└─ README.md
```

외부 라이브러리·CDN 의존은 폰트(Pretendard)뿐이며, 차트는 JS로 그리는 인라인 SVG입니다.
`data/stats.json`만 바꾸면 화면 전체가 갱신됩니다.

## 데이터 구분 원칙

| 구분 | 상태 | 화면 표기 |
|---|---|---|
| 유튜브 조회수·좋아요·구독자 | **실측** (공개 채널/영상 페이지 직접 확인) | 초록 `실측` 배지 |
| 웹사이트 방문자·페이지뷰·유입·인기 페이지 | **실측** (GA4 속성 직접 확인) | 초록 `GA4 실측` 배지 |
| 대학 카드 클릭(select_content) | **미수집** (사이트에 이벤트 미구현) | 회색 `집계 준비` + 안내문 |
| `sample` 블록 | 레이아웃 확인용 예시 | `site.daily`가 비어 있을 때만 사용, `샘플` 배지 |

- 실제 집계가 없을 때는 값을 `null`로 두고 숫자 대신 `집계 대기`를 표시합니다.
  **추정·가짜 숫자를 실제처럼 넣지 않습니다.**
- `site.daily`에 값이 있으면 화면은 자동으로 `sample` 대신 `site` 값을 쓰고 배지가 `GA4 실측`으로 바뀝니다.

## 현재 들어 있는 실측값 (2026-12-02 08:45 KST 갱신)

### 웹사이트 — GA4 (보고 시간대 GMT+9, 기간 2026-11-21 ~ 12-02 조회 / 실측 11-21~12-01)

| 사이트 | 속성 ID | 활성 사용자 | 조회수 | 일별(사용자/조회) | 주요 유입 |
|---|---|---|---|---|---|
| 정시한입 | `G-MZ5B4J0HXY` (속성 565275345) | 26 | 88 | 11-21 9/22 · 11-22 11/24 · 11-23 2/4 · 11-24 1/2 · 11-25 3/5 · 11-26 5/11 · 11-27 2/5 · 11-28 1/3 · 11-29 3/5 · 11-30 2/3 · 12-01 2/4 | Direct 24(92%) · Organic Video 1 · Organic Social 1 |
| 수시한입 | `G-S9MYLSQM1V` (속성 565301378) | 27 | 59 | 11-21 15/17 · 11-22 10/17 · 11-23 2/2 · 11-24 1/1 · 11-25 0/1 · 11-26 2/6 · 11-27 1/3 · 11-28 1/3 · 11-29 1/2 · 11-30 1/2 · 12-01 1/5 | Direct 25(93%) · Organic Social 1 · Organic Video 1 |

- 인기 페이지 — 정시 `/` 24명/69 · `/jeongsihanip/` 1/1 · `/u/ajou.html` 1/1 · `/u/catholic.html` 1/1 · `/u/dankook.html` 1/1 · `/u/dongguk.html` 1/1 · `/u/duksung.html` 1/1 · `/u/ewha.html` 1/1 · `/u/hongik.html` 1/1 · `/u/inha.html` 1/1 · `/u/kookmin.html` 1/1 · `/u/kw.html` 1/1 · `/u/mju.html` 1/1 · `/u/sejong.html` 1/1 · `/u/smu.html` 1/1 · `/u/snu.html` 1/1 · `/u/sookmyung.html` 1/1 · `/u/ssu.html` 1/1 · `/u/sungshin.html` 1/1 · `/u/swu.html` 1/1 (대학 페이지 18건) / 수시 `/` 27/38 · `/u/ewha.html` 1/3 · `/u/mju.html` 1/3 · `/u/dankook.html` 1/1 · `/u/dongguk.html` 1/1 · `/u/gachon.html` 1/1 · `/u/hongik.html` 1/1 · `/u/inha.html` 1/1 · `/u/inu.html` 1/1 · `/u/kookmin.html` 1/1 · `/u/kw.html` 1/1 · `/u/kyonggi.html` 1/1 · `/u/sejong.html` 1/1 · `/u/smu.html` 1/1 · `/u/sookmyung.html` 1/1 · `/u/ssu.html` 1/1 · `/u/uos.html` 1/1 · `/u/hufs.html` 0/1 (대학 페이지 17건). `/stats/` 자체 방문은 없습니다. 페이지별 조회수 합은 정시 88·수시 59로 표 합계와 일치합니다.
- **12-01 값이 마감치로 채워졌습니다**(정시 2명·4회, 수시 1명·5회 — 전날 08:45 시점에는 두 속성 모두 12-01 행 없음). **12-02(당일)은 08:45 기준 두 속성 모두 행이 없어** `pendingDate`/`pendingNote`로 안내합니다.
- 12-01 업로드(덕성여대·서울여대·성신여대 / 광운대·명지대·상명대) 뒤 이번에 처음 잡힌 페이지는 정시 `/u/duksung.html`·`/u/sungshin.html`·`/u/swu.html`, 수시 `/u/kw.html`·`/u/mju.html`(1명·3회)·`/u/smu.html`입니다(수시 `/u/kyonggi.html`은 0명·1회에서 1명·1회로).
- 일별 사용자 합(정시 41·수시 35)은 기간 전체 활성 사용자(26·27)보다 큽니다. 여러 날 방문한 사용자는 기간 합계에서 한 번만 세기 때문입니다.
- KPI의 "총 웹사이트 방문자"는 **두 사이트 단순 합**(53)이라 같은 사람이 양쪽을 방문하면 두 번 집계됩니다.
- 해외 데이터센터 접속이 일부 섞여 있습니다(1인 1회짜리 무반응 세션 등). 수치 자체는 GA4 실측 그대로 두고 이 사실만 기록합니다. 이번 기간에도 정시의 `Unassigned` 행은 잡히지 않았습니다.
- 수시한입은 11-25 0명·1회, 11-29·11-30 1명·2회처럼 조회수와 활성 사용자가 거의 같은 날이 많아 첫 방문 위주로 1페이지만 본 세션입니다.

### 유튜브 — 공개 페이지 실측 (2026-12-02 08:36~08:38 KST)

| 채널 | 구독자 | 영상 | 조회수 합 | 좋아요 합 |
|---|---|---|---|---|
| 정시한입 `UCUfpBD3chWMgcEVjq2rKpww` | 9명 | 29편 | 30,148 | 63 |
| 수시한입 `UCDD9Zzgw2vDG22iQMIWk3_w` | 7명 | 29편 | 22,719 | 24 |

- 12-01에는 두 채널 모두 3편씩 올라왔습니다(15:00·19:00·22:00 회차 모두). 정시 **성신여대 `FsQU0G62UN8`**(14:56, 47초, 129회·좋아요 0), **서울여대 `UuRY_Y7_DoQ`**(19:17, 48초, 223회·1), **덕성여대 `0GNbwSX9Uls`**(22:10, 48초, 343회·0) / 수시 **광운대 `J3MUwxI3BoU`**(14:59, 48초, 74회·0), **명지대 `6mqjiqUmFWQ`**(18:52, 48초, 160회·0), **상명대 `VBnw3I3TFTE`**(22:00, 47초, 111회·0). 12-02 15:00 회차는 아직 게시 전입니다.
- 구독자는 정시 9명·수시 7명 그대로입니다.
- **채널 RSS는 최근 15편까지만 담깁니다.** 영상이 29편이 된 지금은 채널 `/videos` 페이지의 목록(29개)으로 전체 목록을 받고, 구독자·영상 수는 같은 페이지의 `구독자 9명`/`7명`·`동영상 29개` 표기로 확인했습니다. 게시 시각은 RSS에 남아 있는 15편에서 받고, RSS에서 밀려난 오래된 14편은 직전 갱신값을 그대로 유지합니다.
- 영상별 조회수·좋아요는 Shorts/영상 페이지 `ytInitialPlayerResponse`의 `viewCount`·`likeCount`(정확값)와 `itemprop="duration"`을 그대로 옮겼습니다. 58편 모두 `videoDetails`의 `channelId`가 해당 채널과 일치하는지 확인했고, 조회수·좋아요가 직전 갱신값보다 줄어든 영상은 없었습니다. 좋아요가 없으면 `0`.
- 수시한입 제목 끝에 붙는 초수는 업로드 시 표기값이라 실측 `durationSec`와 1~2초 차이가 나는 영상이 있습니다(예: 아주대 수시 제목 46초·실측 47초, 단국대 수시 제목 46초·실측 47초, 세종대 수시 제목 45초·실측 46초). `durationSec`는 지금까지처럼 Shorts 페이지 `itemprop="duration"` 실측값을 씁니다(정시 인하대는 44초).
- 게시 시각은 채널 RSS(`/feeds/videos.xml?channel_id=...`)의 UTC 시각을 KST로 환산했습니다.
- 구독자는 두 채널 모두 공개 표시됩니다(`subscribersStatus: "public"`).

## 갱신 방법 (매번 같은 절차)

1. **유튜브**: 공개 영상 페이지에서 조회수·좋아요, 채널 페이지에서 구독자 수를 확인합니다.
   채널 RSS로 게시 시각을 받고, 새 영상은 `youtube.videos[]` 맨 위에 추가한 뒤
   `totalViews`·`likes`·`videoCount`와 `summary` 합계를 다시 계산합니다.
2. **GA4**: `analytics.google.com` → 계정 `한입 시리즈`(417087473) → 속성 `정시한입`/`수시한입`.
   `탐색 → 자유 형식`에서 **행=날짜, 값=활성 사용자·조회수**로 일별 표를, **행=세션 기본 채널 그룹**으로 유입,
   **행=페이지 경로 및 화면 클래스**로 인기 페이지를 읽습니다. 기간은 사이트 오픈일(2026-11-21)부터 오늘까지.
3. `data/stats.json`의 `site.daily`·`site.trafficSources`·`site.topPages`·`site.visitors`·`site.pageviews`와
   `summary.websiteVisitors`·`pageviews`·`websitePeriodLabel`(`11/21~11/28` 형식), `updatedAt`/`updatedAtLabel`·`checkedAt`을 갱신합니다.
   화면의 KPI 부제·GA4 섹션 태그·업데이트 시각은 모두 이 파일에서 읽어 붙이므로 HTML·JS를 고칠 필요가 없습니다.
4. `work/hanip-stats-web/`에서 로컬 확인 후 `work/jeongsihanip-repo/stats/`로 복사(로컬·배포본 모두 `robots` meta는 `noindex, nofollow, noarchive`) → `stats/`만 커밋 → `git pull --rebase jeongsihanip main` → `git push jeongsihanip main`.

### 아직 안 된 것

- 대학 카드 클릭(GA4 `select_content`, `item_id=대학명`) 이벤트가 두 요강 사이트에 심어지지 않았습니다.
  심으면 `site.topUniversities`를 채우고 화면의 "인기 페이지" 패널을 "인기 대학 클릭 TOP 5"로 되돌립니다.
- GA4 Data API 자동 수집 스크립트는 없습니다(브라우저로 직접 확인). 자동화하려면 서비스 계정 + `analyticsdata` 호출이 필요합니다.

## 로컬에서 보기

```bash
cd hanip-stats-web
python3 -m http.server 8917
# 브라우저에서 http://127.0.0.1:8917/ 열기
```

`index.html`을 파일로 바로 열면 `fetch('data/stats.json')`이 막히므로 반드시 HTTP 서버로 열어야 합니다.

## 검증 기록

- 2026-12-02: 유튜브는 공개 채널 `/videos` 페이지(구독자 9·7명, 동영상 29개, 29편 목록), 채널 RSS(게시 시각 15편 → 신규 6편 12-01 시각), 영상 페이지 `viewCount`·`likeCount`·`itemprop="duration"`으로 58편을 실측하고, 58편 모두 `videoDetails.channelId`가 채널과 일치하며 조회수·좋아요가 줄어든 영상이 없음을 확인했습니다. GA4는 두 속성 탐색 보고서(기간 11-21~12-02)에서 일별(11-21~12-01)·유입·인기 페이지를 직접 읽어 두 `stats.json`을 동일하게(MD5 일치) 갱신해 `stats/`만 커밋(`06a7a05`)·배포했습니다(첫 푸시는 프록시 403이었고, dry-run 성공 후 재시도해 `c9ad9be..06a7a05` 반영). 배포 후 라이브(`https://jeongsihanip.github.io/stats/`)에서 KPI **53 / 147 / 52,867회 / 16명**, 두 사이트 일별 표(최근 집계일 12-01, 12-02 대기 안내)·유입 경로(정시 3행·수시 3행)·인기 페이지(정시 20행·수시 18행), 유튜브 카드 각 29편·`updatedAt` 2026-12-02 08:45 (KST) 표시를 확인했습니다. 페이지는 푸터까지 렌더링됐고 리소스 4건 모두 200(stats.json 포함), 1920px에서 스크롤폭 1905px로 가로 스크롤·화면 밖 요소가 없었습니다. 라이브의 `data/stats.json`도 직접 열어 배포본 내용을 대조했습니다.
- 2026-12-01: 유튜브는 공개 채널 `/videos` 페이지(구독자·동영상 26개·26편 목록), 채널 RSS(게시 시각 15편), 영상 페이지(`originalViewCount`), Shorts 페이지(`likeCount` factoid·`itemprop="duration"`)로 실측하고, 조회수는 영상 페이지와 Shorts 페이지 두 곳의 값이 일치하는지 대조했습니다. GA4는 두 속성 탐색 보고서(기간 11-21~12-01)에서 일별(11-21~11-30)·유입·인기 페이지를 직접 읽어 두 `stats.json`을 동일하게 갱신해 `stats/`만 커밋(`c998f86`)·배포했습니다. 배포 후 라이브(`https://jeongsihanip.github.io/stats/`)에서 KPI 52 / 138 / 50,629회 / 16명, 두 사이트 일별 표(최근 집계일 11-30, 12-01 대기 안내)·유입 경로(정시 3행·수시 3행)·인기 페이지(정시 17행·수시 15행), 유튜브 카드 각 26편, `updatedAt` 2026-12-01 08:45 (KST) 표시를 확인했고, 빈 섹션 없이 끝까지 렌더링됐습니다(데스크톱 1920px 가로 스크롤 없음, 스크롤폭 1905px). 라이브의 `data/stats.json`(2026-12-01 08:45)도 직접 열어 배포본 내용을 대조했습니다.
- 2026-11-30: 유튜브는 공개 채널 `/videos` 페이지(구독자·동영상 수·24편 목록), 채널 RSS(게시 시각 15편), 영상 페이지(`originalViewCount`·좋아요 factoid), Shorts 페이지(`itemprop="duration"`)로 실측하고, GA4는 두 속성 탐색 보고서(기간 11-21~11-30)에서 일별(11-21~11-29)·유입·인기 페이지를 직접 읽어 두 `stats.json`을 동일하게 갱신해 `stats/`만 커밋(`a3a766f`)·배포했습니다. 배포 후 라이브(`https://jeongsihanip.github.io/stats/`)에서 KPI 51 / 133 / 47,930회 / 16명, 두 사이트 일별 표(11-21~11-29, 최근 집계일 11-29)·유입 경로(정시 4행·수시 3행)·인기 페이지(`/u/*.html` 정시 14건·수시 12건), 유튜브 카드 각 24편, `updatedAt` 2026-11-30 08:45 (KST) 표시를 확인했고, 페이지 전체가 끝까지 렌더링돼 JS 오류로 빈 섹션은 없었습니다(데스크톱 1920px 가로 스크롤 없음). Chromium 실행 라이브러리(libnspr4)가 없어 로컬 렌더링 대신 라이브에서 점검했습니다.
- 2026-11-29: 로컬 `python3 -m http.server` 환경에서는 Chromium 실행 라이브러리(libnspr4)가 없어 이번에는 렌더링 점검을 배포 후 라이브에서 수행했습니다. 라이브(`https://jeongsihanip.github.io/stats/`)에서 KPI 50 / 126 / 41,857회 / 15명, 두 사이트 일별 표(11-21~11-28)·유입·인기 페이지(`/u/*.html` 10건씩), 유튜브 카드 각 21편·`updatedAt` 2026-11-29 08:45 (KST) 표시 확인.
- 2026-11-28: 로컬(Playwright Chromium, `python3 -m http.server` + `/stats/`)에서 KPI 50 / 120 / 35,936회 / 12명, 두 사이트 일별 표(11-21~11-27)·유입·인기 페이지(`/u/*.html` 6건씩), 유튜브 카드 각 18편 표시 확인. 콘솔 오류 0건, 데스크톱 1280px·모바일 390px 가로 스크롤 없음. 배포 후 라이브도 같은 값과 `updatedAt` 2026-11-28 08:41 (KST) 표시 확인.
- 2026-11-27: 로컬(Playwright Chromium, `python3 -m http.server` + `/stats/`)에서 KPI 50 / 112 / 30,617회 / 10명, 두 사이트 일별 표(11-21~11-26)·유입·인기 페이지(`/u/*.html` 5건 포함), 유튜브 카드 각 15편 표시 확인. 콘솔 오류 0건, 데스크톱 1280px·모바일 390px 가로 스크롤 없음. 배포 후 라이브도 같은 값으로 확인.
- 2026-11-26: 로컬(Playwright Chromium, `python3 -m http.server` + `/stats/`)에서 KPI 47 / 96 / 26,792회 / 8명, 정시·수시 각 12편 목록, 두 사이트 일별 표(11-21~11-26)·유입·인기 페이지 표시 확인. 콘솔 오류 0건, 데스크톱 1280px·모바일 390px 가로 스크롤 없음. 배포 후 라이브도 같은 값으로 확인.
- 2026-11-25: 배포 후 라이브(`https://jeongsihanip.github.io/stats/`)에서 KPI 45 / 89 / 22,216회 / 7명, 두 사이트 카드의 `GA4 실측` 배지·일별 표(11-21~11-24)·유입 경로·인기 페이지, 유튜브 카드 각 11편 표시와 콘솔 오류 0건을 확인.
- 2026-11-24: Playwright(Chromium)로 로컬 렌더링 — 콘솔 오류 0건, 데스크톱 1280px·모바일 390px 모두 가로 스크롤 없음.
  KPI 43 / 86 / 18,662회 / 5명, 두 사이트 카드 모두 `GA4 실측` 배지와 실수치 표시 확인.
- 2026-11-21: 최초 렌더링 검증(샘플 데이터), 외부 링크 4개 HTTP 200 확인.

## 배포

`work/jeongsihanip-repo/stats/`가 그대로 GitHub Pages(`/stats/`)로 배포됩니다.
검색 노출 차단을 위해 `robots.txt`의 `Disallow: /stats/`와 `noindex, nofollow, noarchive` 메타를 유지합니다.
