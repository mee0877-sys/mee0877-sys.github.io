# 알리 제휴 블로그 (GitHub Pages)

스페인어 알리익스프레스 리뷰 블로그. **호스팅 0원**, `git push` 한 번이면 라이브.
콘텐츠는 blog-automation 파이프라인이 마크다운으로 뽑아 `_posts/`에 넣으면 끝.

## 처음 1회 배포 (5분)

1. **GitHub 레포 만들기**
   - github.com → New repository
   - 이름: `YOUR-USERNAME.github.io` (정확히 본인 아이디 + `.github.io`) → 주소가 `https://YOUR-USERNAME.github.io` 가 됨
   - Public 선택, 나머지 빈 채로 Create

2. **이 폴더를 올리기** (터미널에서 `blog/` 안)
   ```bash
   git init
   git add -A
   git commit -m "first blog"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
   git push -u origin main
   ```

3. **GitHub Pages 켜기**
   - 레포 → Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/(root)` → Save
   - 1~2분 뒤 `https://YOUR-USERNAME.github.io` 접속 → 블로그 라이브 ✅

4. **`_config.yml` 4줄 본인 값으로 수정** (title, author, url, lang) 후 다시 push

## 글 추가
`_posts/` 에 `YYYY-MM-DD-제목.md` 파일 추가 → `git add -A && git commit -m "post" && git push`.
1~2분 뒤 자동 반영. (← 이 단계를 파이프라인이 자동화함)

## 글 형식
```markdown
---
layout: post
title: "제목"
date: 2026-06-21
image: https://이미지URL (세로 2:3 권장, Pinterest용)
excerpt: "한 줄 요약"
tags: [태그]
---
본문 (마크다운). 제휴 버튼: [텍스트](제휴링크){:.btn}
```
`{% include disclosure.html %}` 대가성 문구는 모든 글에 자동 삽입됨.

## 언어 바꾸기 / 늘리기
`_config.yml` 의 `lang` 만 바꾸면 됨 (es/pt/fr/ko/en). 언어별로 별도 레포 = 별도 사이트.
