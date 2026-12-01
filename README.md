# 개발 블로그

[Hugo](https://gohugo.io/)로 만들고 GitHub Pages로 배포하는 블로그입니다.
배포 주소: https://maitracle.github.io/blog/

## 글 쓰기

`content/posts/` 아래에 마크다운 파일을 추가합니다.

```markdown
---
title: "글 제목"
date: 2026-12-01T09:00:00+09:00
description: "검색 결과와 목록에 보일 한두 문장 요약"
tags: ["태그1", "태그2"]
toc: true   # 목차 표시 (선택)
---

본문...
```

- **수정일**은 직접 적지 않아도 됩니다. 해당 파일의 git 마지막 커밋 시각이 자동으로 쓰입니다.
- 메인 화면은 수정일 기준 최신순으로 정렬됩니다.
- `main`에 push하면 GitHub Actions가 자동으로 빌드하고 배포합니다.

## 로컬 미리보기

```bash
hugo server -D
```

## SEO / AI 친화 기능

| 경로 | 내용 |
|---|---|
| `/sitemap.xml` | 글별 `lastmod`가 포함된 사이트맵 |
| `/robots.txt` | 검색엔진과 AI 크롤러(GPTBot, ClaudeBot, PerplexityBot 등) 허용 |
| `/index.xml` | 전체 본문이 담긴 RSS |
| `/llms.txt` | AI용 사이트 안내와 글 목록 |
| `/llms-full.txt` | 모든 글 본문을 마크다운으로 합친 파일 |
| `/posts/<글>/index.md` | 글별 원문 마크다운 |

글 페이지에는 canonical, Open Graph, JSON-LD(`BlogPosting`, `datePublished`/`dateModified`) 메타데이터가 들어갑니다.
