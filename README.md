# Oyatmin의 기록

공부와 경험을 기록하는 Jekyll 블로그입니다. [Chirpy starter](https://github.com/cotes2020/chirpy-starter)를 바탕으로 구성했습니다.

- 블로그: https://oyatmin1031.github.io
- 테마: Chirpy 7.6 계열
- 언어·시간대: 한국어, Asia/Seoul
- 댓글·방문 통계: 사용하지 않음

## 로컬에서 보기

Ruby 3.4와 Bundler가 필요합니다. 테마와 GitHub Actions의 Ruby 버전에 맞춘 환경을 권장합니다.

Apple Silicon Mac에서 기본 Ruby가 다른 버전이라면 다음 명령으로 이 터미널에서만 Ruby 3.4를 선택합니다.

```sh
brew install ruby@3.4
export PATH="/opt/homebrew/opt/ruby@3.4/bin:$PATH"
```

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

브라우저에서 http://127.0.0.1:4000 에 접속합니다. `_config.yml`을 바꿨다면 서버를 다시 실행합니다.

## 글 작성하기

`_posts/YYYY-MM-DD-english-slug.md` 파일을 추가합니다. 파일명의 영문 slug가 글 주소에 쓰입니다.

```markdown
---
title: 글 제목
date: 2026-11-28 09:00:00 +0900
categories: [공부]
tags: [학습]
description: 글의 내용을 한 문장으로 설명합니다.
---

## 배운 내용

본문을 작성합니다.
```

이미지는 `assets/img/posts/` 아래에 넣고 `![이미지 설명](/assets/img/posts/example.png)`처럼 참조합니다. 업로드한 이미지가 실제로 있는지 확인합니다.

공개 저장소에 추가한 파일과 Git 변경 이력은 누구나 볼 수 있습니다. 비공개 초안은 저장소 밖에서 작성합니다. 예시로 넣은 첫 글은 발행 전에 원하는 내용으로 수정하거나 삭제합니다.

## 빌드와 링크 확인

```sh
bash tools/test.sh
```

프로덕션 빌드 후 내부 링크와 HTML을 검사합니다. 외부 링크의 접속 가능 여부는 검사하지 않습니다. `docs/`의 조사 자료와 README는 사이트에서 제외합니다.

## GitHub Pages 배포 (최초 설정)

이 저장소는 아래 설정으로 이미 배포되어 있습니다. 새 저장소에 다시 구성할 때만 다음 절차를 따릅니다.

1. GitHub에서 `oyatmin1031.github.io`라는 **공개 저장소**를 만듭니다.
2. 이 프로젝트를 저장소의 `main` 브랜치로 올립니다.
3. 저장소 **Settings → Pages → Build and deployment → Source**를 **GitHub Actions**로 설정합니다.
4. **Actions → Build and Deploy → Run workflow**를 실행합니다.
5. 배포 성공 후 https://oyatmin1031.github.io 에서 확인합니다.

그다음부터 `main`에 글을 push하면 자동으로 빌드·검사·배포합니다. 별도 도메인을 구매할 필요는 없습니다.

블로그 제목과 소개는 `_config.yml`, 소개 페이지는 `_tabs/about.md`에서 수정합니다. 원본 테마의 라이선스는 [LICENSE](LICENSE)에 보존했습니다. 게시글에 테마의 기본 CC BY 4.0 이용 허락 문구가 자동으로 붙지 않도록 한국어 문구를 조정했습니다.

## 참고

- [Chirpy 시작 안내](https://chirpy.cotes.page/posts/getting-started/)
- [Chirpy 글 작성 안내](https://chirpy.cotes.page/posts/write-a-new-post/)
- [GitHub Pages 조사](docs/github-pages-research.md)
