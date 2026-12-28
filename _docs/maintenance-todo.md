# 저장소 개선 작업 목록

2026년 12월 20일에 저장소를 점검한 결과입니다. 고칠 항목은 8개이며, 당장 악용될 수 있는 보안 문제는 없습니다. 번호가 권장 작업 순서이므로 위에서부터 하나씩 처리하고, 끝난 항목은 표의 상태를 `완료`로 바꿉니다.

이 파일은 `_`로 시작하는 폴더에 있으므로 Jekyll 빌드 결과물에 포함되지 않습니다. 모든 항목을 끝내면 이 파일을 지웁니다.

| 번호 | 항목 | 분류 | 우선순위 | 예상 시간(분) | 상태 |
| --- | --- | --- | --- | --- | --- |
| 1 | Bootstrap 3 최신 버전으로 올리기 | 보안 | 높음 | 30 | 대기 |
| 2 | Font Awesome 최신 버전으로 올리기 | 유지보수 | 높음 | 20 | 대기 |
| 3 | Content-Security-Policy 헤더 추가 | 보안 | 높음 | 30 | 대기 |
| 4 | Gemfile 불필요한 빈 줄 정리 | 가독성 | 낮음 | 5 | 대기 |
| 5 | html-proofer를 CI에서 실행하도록 GitHub Actions 추가 | 유지보수 | 보통 | 30 | 대기 |
| 6 | Google Fonts를 self-hosted로 교체 | 보안 | 보통 | 60 | 대기 |
| 7 | 프로필 이미지 WebP 변환 | 성능 | 낮음 | 10 | 대기 |
| 8 | lang 속성을 한국어로 변경 | 가독성 | 낮음 | 5 | 완료 |

## 우선순위 높음: 1–3번

### 1. Bootstrap 3 최신 버전으로 올리기

**문제:** `head.html`에서 Bootstrap 3.3.5를 불러오고 있습니다. 현재 Bootstrap 3 최신 버전은 3.4.1이며, 3.3.5에는 XSS 관련 패치가 포함되어 있지 않습니다. 이 프로젝트는 Bootstrap JS를 쓰지 않으므로 CSS만 교체하면 됩니다.

**수정:**

1. `_includes/head.html`의 Bootstrap 링크를 3.4.1로 교체합니다.
2. SRI 해시도 함께 갱신합니다.

**확인:** 화면 레이아웃이 바뀌지 않았는지 확인합니다. 3.3.5 → 3.4.1은 마이너 변경이라 레이아웃 깨짐 가능성은 낮습니다.

### 2. Font Awesome 최신 버전으로 올리기

**문제:** `head.html`에서 Font Awesome 5.11.2를 불러오고 있습니다. 현재 Font Awesome 5 최신 버전은 5.15.4입니다. 아이콘 추가 및 버그 수정이 포함되어 있습니다.

**수정:**

1. `_includes/head.html`의 Font Awesome 링크를 5.15.4로 교체합니다.
2. SRI 해시도 함께 갱신합니다.

**확인:** 헤더 아이콘이 모두 정상적으로 표시되는지 확인합니다.

### 3. Content-Security-Policy 헤더 추가

**문제:** `head.html`에 CSP 메타 태그가 없어서 XSS 공격에 대한 브라우저 측 방어가 없습니다. GitHub Pages는 서버 응답 헤더를 직접 설정할 수 없으므로 `<meta>` 태그로 대신합니다.

**수정:** `_includes/head.html`의 `<head>` 안에 아래를 추가합니다.

```html
<meta http-equiv="Content-Security-Policy" content="
  default-src 'none';
  style-src 'self' https://maxcdn.bootstrapcdn.com https://use.fontawesome.com https://fonts.googleapis.com;
  font-src https://use.fontawesome.com https://fonts.gstatic.com;
  img-src 'self' data:;
  script-src 'self';
">
```

`default-src 'none'`을 기본으로 하고 실제로 쓰는 출처만 허용합니다.

**확인:** 브라우저 개발자 도구 콘솔에 CSP 위반 오류가 없는지 확인합니다.

## 우선순위 보통: 4–5번

### 4. Gemfile 불필요한 빈 줄 정리

**문제:** `Gemfile` 하단에 빈 줄이 4개 연속으로 있습니다.

**수정:** 빈 줄을 1개로 줄입니다.

### 5. html-proofer를 CI에서 실행하도록 GitHub Actions 추가

**문제:** `Gemfile.lock`에 `html-proofer 3.19.4`가 있지만 실행하는 CI가 없습니다. 깨진 링크나 누락된 이미지가 배포 전에 감지되지 않습니다.

**수정:** `.github/workflows/ci.yml`을 만들어 push할 때마다 `bundle exec jekyll build && bundle exec htmlproofer ./_site`를 실행합니다.

**확인:** GitHub Actions 탭에서 워크플로가 정상 통과하는지 확인합니다.

## 우선순위 낮음: 6–8번

### 6. Google Fonts를 self-hosted로 교체

**문제:** `base.scss`에서 Google Fonts를 `@import`로 불러옵니다. SRI를 붙일 수 없고, Google 서버에 방문자 IP가 전달됩니다. GDPR 관점에서도 외부 폰트 서버 요청은 개인정보 이슈가 될 수 있습니다.

**수정:**

1. [google-webfonts-helper](https://gwfh.mranftl.com)에서 Roboto 폰트 파일을 내려받아 `assets/fonts/`에 저장합니다.
2. `base.scss`의 `@import url(...)` 줄을 `@font-face` 선언으로 교체합니다.

**확인:** 폰트가 정상적으로 표시되는지 확인합니다.

### 7. 프로필 이미지 WebP 변환

**문제:** `images/profile.jpeg`를 JPEG로 제공하고 있습니다. WebP는 같은 화질에서 JPEG보다 25~35% 용량이 작습니다.

**수정:**

1. `cwebp images/profile.jpeg -o images/profile.webp`로 변환합니다.
2. `about.html`의 `background-image` 스타일을 `<picture>` 태그로 교체하거나, `_config.yml`의 `about_profile_image`를 `images/profile.webp`로 변경합니다.

**확인:** 프로필 이미지가 정상적으로 표시되는지 확인합니다.

### 8. lang 속성을 한국어로 변경

**문제:** `_layouts/default.html`의 `<html>` 태그가 `lang="en"`을 기본값으로 사용합니다. 이 사이트는 한국어로 작성되어 있으므로 `ko`가 맞습니다. 스크린리더와 검색엔진 모두 lang 속성을 참고합니다.

**수정:** `_config.yml`에 `lang: ko`를 추가합니다. `default.html`은 이미 `site.lang`을 참조하므로 별도 수정이 필요 없습니다.

**확인:** 빌드 후 `<html lang="ko">`가 출력되는지 확인합니다.

## 참고

### 현재 외부 의존성 현황

| 리소스 | 버전 | 출처 | SRI |
| --- | --- | --- | --- |
| Bootstrap CSS | 3.3.5 | maxcdn.bootstrapcdn.com | ✔ |
| Font Awesome CSS | 5.11.2 | use.fontawesome.com | ✔ |
| Google Fonts (Roboto) | - | fonts.googleapis.com | ✘ (불가) |

### 확인했지만 문제가 아닌 것

- `index.js`의 `prefers-color-scheme` 감지는 `darkmode: false`일 때만 로드되므로 `darkmode: true`인 경우 JS 없이도 정상 동작합니다.
- `section-list.html`의 `aditional-links` 오타는 CSS 클래스명과 짝을 이루므로 고치면 스타일이 깨집니다. 건드리지 않습니다.
