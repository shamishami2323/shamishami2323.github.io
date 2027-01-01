---
title: "블로그 글 작성 가이드"
date: 2027-01-02 00:00:00 +0900
categories: [블로그]
tags: [markdown, 시작하기]
math: true
---

이 글은 블로그의 글 작성 방법을 보여주는 예시 게시물입니다. 필요할 때 삭제하거나 수정해도 됩니다.

## 새 글 작성하기

1. GitHub 저장소의 `_posts` 폴더를 엽니다.
2. Add file → Create new file을 선택합니다.
3. 파일 이름을 `2027-01-02-my-post.md` 형식으로 지정합니다.
4. 아래 예시를 복사해 제목, 날짜, 카테고리, 태그와 본문을 바꿉니다.
5. Commit changes를 누르면 GitHub Actions가 자동으로 블로그에 배포합니다.

```yaml
---
title: "글 제목"
categories: [공부]
tags: [예시]
math: true
---
```

## Markdown 사용법

- **굵은 글씨**, *기울임*, 목록, 표 등을 사용할 수 있습니다.
- 제목은 `## 소제목` 형식으로 작성하면 목차에 표시됩니다.

```python
print("Hello, world!")
```

수학 수식은 `math: true`를 설정한 뒤 LaTeX 문법으로 작성할 수 있습니다.

$$\int x^2\,dx = \frac{x^3}{3}+C$$

## 블로그 꾸미기

- `_config.yml` : 이름, 설명, 프로필 이미지, 테마 모드
- `_tabs/about.md` : 소개 페이지
- `assets/img/` : 이미지 보관
- `_posts/` : 게시물

글을 작성한 후 [GitHub Actions](https://github.com/shamishami2323/shamishami2323.github.io/actions)에서 배포 상태를 확인할 수 있습니다.
