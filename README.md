# 박상희 · 숏폼 포트폴리오 (우리집 조이씨 @mr.joyssi)

GitHub Pages에 그대로 올릴 수 있는 정적 사이트입니다. 빌드 과정 없음. 모든 경로는 상대경로입니다.

## 구성

```
index.html            한 페이지 전체 (HTML + CSS + JS 인라인)
assets/img/           썸네일·포스터 이미지 (인스타 릴스, 쇼핑 숏폼 프레임)
assets/video/         쇼핑 숏폼 23편의 6초 미리보기 클립 (480×854, 무음, 합계 약 6.7MB)
shop_map.json         숏폼 파일명 ↔ 슬러그 매핑 (유지용)
```

## 섹션

1. 히어로 — 최고 조회수 200만 뷰 / 월간 조회수 580만 / 팔로워 1.8만 / 브랜드 협업 44건 (2026-12-07 대표 릴스 6편 슬라이더 제거)
2. 제가 하는 일 — 후킹, 대본, 소스 수집, CapCut 편집 + 작업 순서 + 툴(CapCut, Fish Audio)
3. 쇼핑·제품 숏폼 23편 — 카드마다 6초 미리보기 재생, 원본은 Google Drive 링크
4. 광고·제휴 숏폼 4편 — 한일전기, 퓨리나×펫프렌즈, 젠틀베이크, 메디킹덤약국 (인스타 릴스로 연결)
5. 바이럴 릴스 6편 — 좋아요 순 (10.3만 ~ 1.6만)
6. 연락 — 이메일, 인스타그램, Drive

## 배포

```bash
# 저장소를 만든 뒤 이 폴더 내용을 그대로 올리면 됩니다.
git init
git add .
git commit -m "숏폼 포트폴리오"
git branch -M main
git remote add origin https://github.com/<계정>/<저장소>.git
git push -u origin main
```

GitHub 저장소 Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)`.

용량: 전체 약 8.6MB (이미지 1.9MB + 미리보기 영상 6.7MB). GitHub Pages 단일 파일 100MB, 저장소 1GB 제한 안에 여유 있게 들어갑니다.
원본 영상 23편(1.13GB)은 저장소에 넣지 않고 Google Drive로 연결했습니다.

## 수정할 때

- 쇼핑 숏폼 카드 목록: `index.html`의 `const items = [...]` 배열 (id = `assets/video/<id>.mp4`, `assets/img/shop_<id>.jpg`)
- 인스타 카드: `#ads`, `#viral` 섹션의 `<article class="post">` 블록
- 배포 후 `og:image`는 절대 주소(`https://<도메인>/assets/img/shop_bread.jpg`)로 바꾸면 링크 미리보기가 확실합니다.

## 숫자 출처

- 200만 뷰 / 월간 580만 / 팔로워 1.8만: 사용자(박상희) 제공 값
- 게시물 304개, 릴스별 좋아요·댓글 수: 2026-12-05 인스타그램 공개 화면에서 확인
