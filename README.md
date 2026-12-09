# Orch term 문서 사이트 (`docs/site/`)

![Orch term — 탐색기 · 탭 패널 · 코드 에디터 · Git 상태바가 한 창에](assets/shots/editor.png)

좌측 사이드바 + 기능별 가이드 페이지로 구성된 **정적 문서 사이트**. 빌드 단계 없음.
로컬 미리보기: `npx serve docs/site` (또는 `docs/site/index.html`을 브라우저로 열기).

## 구성

셸 = 상단바 + 좌측 사이드바(접히는 그룹) + 본문 + 우측 TOC. 다중 페이지(기능별 HTML).

- **공유 자산**
  - `_tokens.css` · `_app.css` — 디자인 토큰 + 앱 컴포넌트 CSS(화면 재현용)
  - `site.css` — 문서 사이트 디자인 시스템(셸 · 히어로 · 스텝 · 스크린샷 프레임 · 콜아웃)
  - `_nav.js` — 공유 사이드바 + 우측 TOC + 모바일 토글 (`<body data-page>`로 활성 표시)
  - `_icons.js` — 앱 UI 아이콘 SVG 세트 (`data-icon`으로 주입)
- **폰트**: 본문·제목 = Pretendard, 코드·단축키 = IBM Plex Mono (CDN, 오프라인 시 시스템 폴백)
- **테마**: 앰버 액센트, 브랜드 아이콘 = `assets/app-icon.png`
- **페이지 그룹**: 시작하기(소개 · 다운로드 · 빠른 시작) / 대형 기능 / 핵심 기능 / 그 외 · 시스템

`index.html` = 홈, 나머지는 기능별 가이드. `stats.html`은 별도 통계 페이지(독립).
스크린샷 자산은 `assets/shots/`(한국어)·`assets/shots/en/`(영어)에 둔다.

## 디자인 (2026-12-09 리뉴얼 「A2 관제탑」)

- 설계: `docs/superpowers/specs/2026-12-09-site-renewal-design.md`, 계획: `docs/superpowers/plans/2026-12-09-site-renewal.md`.
- 홈(`index.html`·`en/index.html`)만 사이드바 없는 전체 폭 랜딩(`body.lp`, `site.css`의 `.lp-*`). 구획 id는 ko/en 공통 `#hero #agents #features #daily #basics #install`.
- 가이드 페이지는 공통 틀(상단바 64px·바탕 `--page-bg`·앰버 위 글자 `--accent-ink`)만 바뀌었고 본문 HTML은 그대로다.
- 점검: `node scripts/site-check.mjs` — ko/en 같은 페이지의 앵커 id가 같은지(영어판 구조 동일 규칙).

## 스크린샷

- **사용자 화면을 찍지 않는다.** 데모 dev 앱으로 찍는다: `scripts/site-shots/README.md`(데모 프로젝트·이름만 에이전트인 대기 프로그램·OSC 7501 상태·금지어 검사·캡처). 창은 1280×800(캡처 2560×1600, 기존 이미지와 같은 비율).
- 2026-12-09에 토큰·사용자 이름·실제 프로젝트가 보이던 이미지(ko/en 각 15장)를 교체했고, 실제 MCP 토큰이 찍힌 미사용 `set-orch.png`는 지웠다. 공개 저장소 git 기록에는 옛 이미지가 남으므로 토큰은 따로 바꿔야 한다.
- 원격 화면(`remote-setup-9/10`, `agents-panel-remote.png`, ko+en)은 dev 앱 두 개(base를 다르게)를 이 Mac의 Tailscale 주소로 짝지어 찍었다(`shoot.mjs … scene remote`가 호스트 장면). 짝짓기·연결은 Touch ID가 필요해 사람이 있어야 한다. 받는 쪽에 보이는 접속 기기 이름은 실제 호스트 이름이라 촬영 전에 바꾼다(`remote_device_rename`). `remote-setup-1~8`(ko)은 예전 연출 사진 그대로이고, 영어판 1~8은 2026-12-09에 같은 방법으로 새로 찍었다(대기 주소는 화면 글자를 `100.101.102.103:9620`으로 바꿔 찍고, 승인창의 기기 이름은 `home-mac`으로 바꿨다). 개발판 앱을 다시 빌드한 뒤 「받기」가 `keystore_get` 오류로 실패하면, 그 base의 데모 키체인 항목(`orchterm-remote-dev<base>`)을 지우고 다시 켠다.
- ⚠️ 루트 체크아웃에서 띄운 dev 앱이 있을 때 저장소 안에 워크트리를 만들면, Vite가 새 파일을 보고 앱 화면을 새로 불러와 장면이 사라진다. 촬영이 끝난 뒤에 만든다.

## 다국어 (i18n)

- **`en/`** = 영어판 페이지(한국어판과 1:1). 공유 자산(`_tokens.css`·`_app.css`·`site.css`·`_icons.js`·`_nav.js`·`assets/`)은 복제하지 않고 `../`로 참조한다.
- **`_lang.js`** (모든 페이지 `<head>`에 로드) — ① 한국어판에서 브라우저 언어가 비한국어면 `en/`으로 **페인트 전 리다이렉트**(localStorage `orchterm-lang`의 수동 선택은 존중, 영어판은 자동 리다이렉트 안 함) ② 상단바에 **반대 언어 글자 하나**(한국어→`EN`, 영어→`KO`)를 토글로 주입.
- **`_nav.js`** — `<html lang="en">`이면 사이드바/TOC를 영어 라벨로 렌더(한국어가 기본).
- **NEW 뱃지** — `_nav.js`의 `LATEST`(최신 릴리즈 버전)와 x.y 버전대가 같은 `updated: "<버전>"`을 가진 항목은 좌측 목록에 NEW가 붙는다. 정식 릴리즈 때 `LATEST`를 올리고 그 릴리즈로 내용이 바뀐 페이지에 `updated`를 적는다 — 비교는 x.y 버전대 단위라 패치 릴리즈(0.17.1)가 나와도 0.17.0의 NEW는 남고, 다음 x.y(0.18.0)에서 저절로 사라진다(ko·en 공용, `en/`은 같은 `_nav.js`).
- ⚠️ **한국어판 페이지를 추가·수정하면 `en/` 대응본도 같이 갱신**한다(구조는 동일하게, 텍스트만 영어). `stats.html`은 i18n 제외.

## 가이드 투어 (제거됨)

2026-12-09 리뉴얼 때 사용자 요청으로 Manuscript 투어(우하단 「투어/Tour」 버튼, `_tour.js`·`player/`·`tours/`)를 뺐다. 다시 넣으려면 그 커밋 이전 기록에서 세 경로와 각 페이지 끝의 `<script src="…/_tour.js">` 줄을 되살린다.

## 공개 배포 (GitHub Pages, 소스 repo는 private 유지)

`.github/workflows/pages.yml`이 `docs/site/` 변경 push 시 **public repo `zendy00/orch-term-pages`**로
미러하고, GitHub Pages가 서빙한다. **최초 1회 수동 준비:**

1. **public repo 생성**: `zendy00/orch-term-pages` (빈 repo, public).
2. **배포 토큰**: fine-grained PAT 발급 →
   - Resource owner `zendy00`, Repository access = only `orch-term-pages`,
   - Permissions: Contents = Read/write, Metadata = Read-only.
   - `orch-term` repo → Settings → Secrets → Actions → 새 시크릿 `PAGES_DEPLOY_TOKEN`.
3. **Pages 켜기**: `orch-term-pages` → Settings → Pages → Source = `Deploy from a branch`, Branch = `main` / root.
4. **첫 배포**: `orch-term`에서 `docs/site/` 변경을 push 하거나 Actions 탭에서 `Deploy site` 수동 실행.

배포 후: `https://zendy00.github.io/orch-term-pages/`.

## 검색/AI 크롤러 노출

`docs/site/` 루트에 검색·AI 발견용 파일을 둔다.

- `robots.txt` — OpenAI(`OAI-SearchBot`, `ChatGPT-User`, `GPTBot`), Google(`Googlebot`, `Google-Extended`), Anthropic/Claude(`Claude-SearchBot`, `Claude-User`, `ClaudeBot`) 허용.
- `sitemap.xml` — 한국어·영어 HTML 전체 URL.
- `llms.txt` / `llms-full.txt` — Codex, Claude, Antigravity 같은 AI 코딩 도구가 문서 구조를 빠르게 읽도록 하는 진입 인덱스.
- 각 HTML `<head>` — `meta robots`, `canonical`, `hreflang`을 포함한다.

주의: 현재 배포 URL은 GitHub Project Pages 경로(`https://zendy00.github.io/orch-term-pages/`)다. 표준 `robots.txt`는 호스트 루트(`/robots.txt`) 기준이라, `https://zendy00.github.io/orch-term-pages/robots.txt`는 파일로 접근 가능해도 모든 크롤러의 정책 파일로 보장되지는 않는다. 크롤러 제어를 확실히 하려면 커스텀 도메인을 Pages에 연결하거나 `zendy00.github.io` 사용자 사이트 루트에도 동일한 `robots.txt`를 둔다. `sitemap.xml`, HTML 메타, `llms.txt`는 현재 Project Pages 경로에서도 그대로 유효하다.

## 앱 빌드 + 다운로드 릴리스 (`.github/workflows/release.yml`)

버전 태그(`vX.Y.Z`) 푸시 시(또는 Actions에서 수동 실행) **Windows·macOS 두 잡이 앱을 빌드**해
**`orch-term-pages`의 GitHub Release**에 설치파일 + 인앱 자동 업데이트용 아티팩트를 올린다. 가이드의
"다운로드" 페이지(`download.html`)는 그 Release의 OS별 고정 링크(Windows `orchterm-setup.exe` / macOS `orchterm-aarch64.dmg`)를 나열한다.

- **트리거**: `git tag vX.Y.Z && git push origin vX.Y.Z` (또는 Actions 탭 → `Release → orch-term-pages` → Run workflow).
- **러너**: Windows = `windows-latest`, macOS = `macos-latest`(Apple Silicon/aarch64). Tauri 데스크톱 앱은 크로스컴파일 불가라 OS별 네이티브 러너가 필요하다. 빌드 ~5–15분.
- **토큰**: 위 `PAGES_DEPLOY_TOKEN`을 그대로 사용(Release 생성/업로드는 Contents 범주).
- **에셋**: Windows = NSIS `orchterm-setup.exe`(고정 이름) — MSI는 배포하지 않는다(NSIS와 공존 불가 + 업데이터가 설치 출처를 구분하지 않아 MSI 사용자가 자동으로 이중 설치된다; `release.yml`의 `--bundles nsis` 주석 참고); macOS = `orchterm-aarch64.dmg` + 업데이터용 `orchterm-aarch64.app.tar.gz`(+`.sig`). Intel(x86_64) macOS는 추후 `macos-13` 잡으로 추가 예정.
- **자동 업데이트**: 각 잡이 업데이터 서명(`.sig`)과 `latest.json`을 만들어 Release에 올린다(macOS 잡이 Windows 항목을 보존한 채 `darwin-aarch64`를 병합). 앱은 이 `latest.json`으로 인앱 업데이트한다 → 사이트 [자동 업데이트](auto-update.html) 페이지 참조.
- ⚠️ **미서명(두 OS 모두)** — Windows는 SmartScreen "알 수 없는 게시자" 경고, macOS는 Apple 공증이 없어 Gatekeeper가 다운로드를 격리한다(Release 본문에 `xattr` 우회 안내를 자동 prepend). 공개 배포 시 코드서명/공증 도입 권장(후속 과제).

> 빌드 버전은 `src-tauri/tauri.conf.json`의 `version`을 따른다(태그는 정확히 `v<version>`,
> CI가 불일치 시 빌드 실패 — [release-tagging](../rules/release-tagging.md)).
