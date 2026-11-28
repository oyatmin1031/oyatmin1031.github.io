# GitHub Pages로 무료 학습·경험 블로그 운영하기

확인일: 2026-11-28. GitHub와 각 생성기·테마의 공식 문서를 기준으로 조사했다. 아래의 **확인 사실**과 **추천 판단**을 구분한다. 이 문서는 조사 결과이며 사이트 생성이나 배포는 수행하지 않았다.

## 먼저 내릴 수 있는 판단

**추천 판단:** 공개해도 되는 학습 기록을 Markdown으로 쓰고 Git으로 관리하려면 GitHub Pages가 적합하다. `github.io` 주소를 쓰면 별도 도메인 구매 없이 시작할 수 있다. 처음부터 블로그 UI를 개발하기보다 Jekyll의 기존 블로그 테마로 시작하고, 사이트 자체의 프런트엔드 개발도 목적이면 Astro를 고르는 편이 합리적이다.

## 무료 범위와 주소

**확인 사실:** GitHub Free에서 Pages를 사용하려면 저장소가 **public**이어야 한다. Pro 이상은 private 저장소에서 Pages를 만들 수 있지만, 저장소 비공개와 웹사이트 접근 제한은 다른 기능이다. 개인 Free 블로그를 비공개 초안 보관소로 생각하면 안 된다. [GitHub Pages 생성 안내](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

| 선택 | 기본 주소와 조건 |
| --- | --- |
| 사용자 사이트 | 저장소 이름을 `<username>.github.io`로 만들면 `https://<username>.github.io`에서 제공. 계정당 사용자 사이트는 하나 |
| 프로젝트 사이트 | 일반 저장소는 보통 `https://<username>.github.io/<repositoryname>/`에서 제공. 저장소마다 하나 가능 |
| 커스텀 도메인 | 자신이 소유한 도메인을 연결 가능. Pages 사용을 위해 필수로 구매할 필요는 없음 |

주소와 사이트 종류는 [What is GitHub Pages?](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)에 따른다. 커스텀 도메인 연결은 [공식 도메인 안내](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages)를 참고한다. GitHub가 도메인을 무료 등록해 주는 기능은 아니다. 새 도메인을 등록한다면 등록·갱신 비용은 선택한 등록업체의 별도 비용이며, 이미 가진 도메인의 하위 도메인을 쓰는 경우 새 등록이 필요하지 않을 수도 있다. 이 조사에서는 업체별 가격은 비교하지 않았다.

## 글이 사이트가 되는 과정

**확인 사실:** Pages는 HTML·CSS·JavaScript 같은 정적 파일을 제공하는 호스팅이다. Markdown 자체가 완성된 블로그가 되는 것은 아니며, 보통 정적 사이트 생성기가 글과 테마를 HTML로 변환한다. [Pages 설명](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

1. 로컬에서 Markdown 글과 이미지 작성, 생성기로 미리보기.
2. 저장소에 commit·push.
3. GitHub Actions가 생성기를 실행하여 정적 파일을 빌드하고 배포용 artifact를 업로드.
4. Pages 배포 작업이 결과물을 공개하고 독자는 웹페이지를 읽음.

Actions는 빌드·배포 자동화이고 Pages는 결과물을 제공하는 호스팅이다. GitHub의 커스텀 워크플로는 생성기 종류와 무관하게 배포할 수 있다. [커스텀 Actions 워크플로](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

| 방식 | 확인 사실 | 추천 판단 |
| --- | --- | --- |
| Jekyll | Pages에 기본 지원. Markdown·Liquid·테마로 정적 사이트 생성. 브랜치 발행 시 기본 빌드는 Jekyll이며 지원 플러그인 제약이 있음. 현재 GitHub 문서는 Actions를 배포 자동화의 권장 방식으로 명시 | 글쓰기가 우선이면 기존 테마의 starter와 배포 workflow를 활용 |
| Astro | 공식 GitHub Action으로 정적 사전 생성 사이트를 Pages에 배포 가능. 프로젝트 사이트는 `base` 경로 설정이 필요할 수 있음 | JS/TS 환경에 익숙하고 레이아웃·컴포넌트를 직접 다듬고 싶을 때 |
| Hugo | 공식 문서에 GitHub Actions 연속 배포 절차 제공. 빌드 결과 `public`은 재생성하므로 원본과 함께 commit하지 않도록 안내 | Hugo 테마와 Go 템플릿 방식이 마음에 들 때 대안 |

공식 근거: [Jekyll과 Pages](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll), [Astro 배포](https://docs.astro.build/en/guides/deploy/github/), [Hugo 배포](https://gohugo.io/host-and-deploy/deploy-to-github-pages/).

Jekyll 후보 하나로는 기술 글용 [Chirpy](https://chirpy.cotes.page/about/)가 있다. [공식 시작 안내](https://chirpy.cotes.page/posts/getting-started/)는 글쓰기에 집중하는 사용자를 위해 fork보다 starter를 권장하고, GitHub Actions 배포를 설명한다. 안내는 2026-03-14 업데이트로 표시되어 있다. 테마를 고를 때는 최근 문서·릴리스와 자신이 원하는 UI를 한 번 더 확인하면 된다.

## 제공하지 않는 기능

**확인 사실:** Pages에서는 PHP·Ruby·Python 같은 서버 측 언어를 실행하지 않는다. 따라서 게시글 DB나 로그인 서버를 Pages 안에서 운영하는 구조는 아니다. [사이트 생성 안내의 서버 측 언어 제한](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

**구조상 판단:** 자체 댓글 저장·관리 백엔드도 기본 제공되지 않는다. 댓글을 원하면 외부 댓글 서비스를 연결하거나 별도 백엔드가 필요하고, 그 서비스의 로그인·개인정보·무료 범위를 따로 검토해야 한다. 테마에 댓글 옵션이 있다는 사실이 Pages에 댓글 DB가 있다는 뜻은 아니다. Chirpy도 댓글 provider를 별도로 선택한다. [Chirpy 글 작성·댓글 설정](https://chirpy.cotes.page/posts/write-a-new-post/)

## 용량·빌드·트래픽 한도

**확인 사실:** 다음은 [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)에 명시된 수치다.

| 항목 | 문서상 한도 |
| --- | --- |
| 원본 저장소 | 1GB 권장 한도 |
| 게시된 사이트 | 최대 1GB |
| Pages 배포 | 10분 초과 시 timeout |
| 대역폭 | 월 100GB soft limit |
| 빌드 | 시간당 10회 soft limit. 커스텀 GitHub Actions로 빌드·발행하면 이 항목은 적용되지 않음 |

Soft limit은 무제한 보장이 아니다. 초과 시 사이트 제공이 어려워지거나 GitHub가 자원 사용량 축소·호스팅 변경 등을 안내할 수 있고, 별도 rate limit도 적용될 수 있다. Actions가 예외인 것은 시간당 빌드 횟수 항목이며, 사이트 크기·대역폭·Pages 배포 제한 전체가 사라지는 것은 아니다.

**확인 사실:** 공개 저장소의 **standard GitHub-hosted runner** 사용은 무료다. 이를 비공개 저장소의 월 포함 사용량과 혼동하지 말아야 한다. **Larger runner는 공개 저장소에서도 과금**되며 artifact·cache 저장 공간은 별도 사용량 항목이다. 무료 runner라고 모든 Actions 관련 자원이 무제한 무료인 것은 아니다. [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [Actions billing and usage](https://docs.github.com/en/actions/concepts/billing-and-usage)

**추천 판단:** 텍스트와 압축한 스크린샷 위주의 개인 블로그부터 시작하고 동영상·거대한 다운로드 파일은 저장소에 쌓지 않는 편이 관리하기 쉽다. 실제 운영 트래픽이나 빌드 시간을 측정한 결과는 아니다.

## 공개 초안과 검색·유지보수

**확인 사실:** 공개 저장소는 인터넷의 누구나 접근할 수 있고 파일 변경 이력도 저장한다. Jekyll의 `_drafts`는 기본 사이트 빌드에서 제외하는 기능이며, 공개 저장소에 올린 초안을 숨기는 접근 제어가 아니다. [저장소 공개 범위](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories), [Jekyll drafts](https://jekyllrb.com/docs/drafts/)

**추천 판단:** 비공개 메모·정리 전 초안은 공개 저장소 밖에 두고, 공개해도 되는 글만 추가한다. 블로그에 링크하지 않았거나 `draft` 표시를 했다는 이유만으로 비공개라고 간주하지 않는다.

**확인 사실:** Astro에는 빌드 시 sitemap을 생성하는 공식 integration이 있다. sitemap은 검색 엔진이 사이트를 크롤링하는 데 도움을 준다. [Astro sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/)

**추천 판단:** Pages를 사용한다고 검색 노출이나 독자가 자동으로 생기지는 않는다. 제목·설명·고정 URL·내부 링크·sitemap·RSS를 갖춘 테마를 선택하고, 공개한 글을 필요한 커뮤니티에 직접 공유하는 방식이 현실적이다. URL 변경은 기존 공유 링크에 영향을 주므로 초기에 경로를 단순하게 정한다. HTML을 호스팅하는 관리 부담은 줄지만 생성기·테마·Actions 의존성 업데이트, 빌드 실패와 링크·이미지 오류는 운영자가 관리해야 한다.

## 실행 가능한 최소 선택

**추천 판단:** 무료 공개 학습 블로그가 목적이면 `<username>.github.io` 공개 저장소 + Jekyll의 기존 블로그 starter + 제공되는 GitHub Actions workflow를 첫 선택으로 삼는다. 커스텀 도메인·댓글·별도 CMS는 실제 필요가 생기면 추가한다. 블로그 UI 구현 자체를 학습하고 싶은 경우에만 Astro로 바꿔 시작한다. 먼저 글 1개를 로컬에서 미리보고, 공개 저장소에 올려도 되는 내용인지 확인한 뒤 배포하는 범위면 충분하다.
