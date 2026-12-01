---
title: "블로그를 시작합니다"
date: 2026-12-01T09:00:00+09:00
description: "Hugo와 GitHub Pages로 개발 블로그를 만든 이유와 구성."
tags: ["hugo", "blog"]
---

Hugo와 GitHub Pages로 개발 블로그를 시작합니다.

## 구성

- **Hugo**로 정적 사이트를 생성합니다.
- `main` 브랜치에 push하면 **GitHub Actions**가 빌드하고 배포합니다.
- 메인 화면은 **수정일(git 마지막 커밋) 기준**으로 최신글을 보여줍니다.

## 코드 예시

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, blog!")
}
```
