# 저장소 개선 작업 목록

2026년 12월 12일에 저장소를 점검한 결과입니다. 고칠 항목은 11개이며, 당장 악용될 수 있는 보안 문제는 없습니다. 번호가 권장 작업 순서이므로 위에서부터 하나씩 처리하고, 끝난 항목은 표의 상태를 `완료`로 바꿉니다.

이 파일은 `_`로 시작하는 폴더에 있으므로 Jekyll 빌드 결과물에 포함되지 않습니다. 모든 항목을 끝내면 이 파일을 지웁니다.

| 번호 | 항목 | 분류 | 우선순위 | 예상 시간(분) | 상태 |
| --- | --- | --- | --- | --- | --- |
| 1 | 낡은 테스트 파일 삭제 | 유지보수 | 높음 | 5 | 완료 |
| 2 | 쓰지 않는 gem 3개 제거 | 보안 | 높음 | 10 | 완료 |
| 3 | 원본 테마에서 남은 파일 삭제 | 유지보수 | 높음 | 20 | 완료 |
| 4 | 배포 대상에서 불필요한 파일 제외 | 보안 | 높음 | 10 | 완료 |
| 5 | remote_theme 설정 제거 | 유지보수 | 보통 | 10 | 완료 |
| 6 | Ruby 버전 표기와 .gitignore 정리 | 유지보수 | 보통 | 10 | 완료 |
| 7 | 외부 CSS를 SRI와 함께 불러오기 | 보안 | 보통 | 30 | 완료 |
| 8 | 외부 링크에 noopener 추가 | 보안 | 낮음 | 15 | 대기 |
| 9 | darkmode 조건식 정리 | 가독성 | 낮음 | 5 | 대기 |
| 10 | _config.yml 오타와 주석 정리 | 가독성 | 낮음 | 20 | 대기 |
| 11 | 중복된 favicon 정리 | 가독성 | 낮음 | 5 | 대기 |

순서를 지켜야 하는 항목은 다음과 같습니다.

- 1번을 2번보다 먼저 합니다. 2번에서 `activesupport`를 빼면 테스트가 쓰는 `minitest`도 함께 빠지기 때문입니다.
- 3번을 4번보다 먼저 하면, 이미 지운 파일은 `exclude` 목록에 넣지 않아도 됩니다.
- 7번의 `v4-shims.css`는 3번에서 `_includes/v1/`을 지운 뒤에 뺄 수 있습니다.

모든 항목은 고친 뒤 `bundle exec jekyll build`로 빌드하고, `_site/`의 파일 목록과 `bundle exec jekyll serve` 화면을 확인합니다.

## 우선순위 높음: 1–4번

네 항목은 모두 파일을 지우거나 설정 몇 줄을 바꾸는 작업이며, 합쳐서 45분 정도 걸립니다.

### 1. 낡은 테스트 파일 삭제

**문제:** `test/`의 테스트 3개는 Gemfile에 특정 버전 문자열(`~> 2.8.7`, `~> 8.0.4.1`)이 있는지 검사합니다. 그래서 gem 버전을 올릴 때마다 실패하며, 2026년 12월 12일에 실행했을 때 실패가 6건 나왔습니다. CI에서 실행되지도 않습니다.

**수정:** `git rm -r test/`로 폴더를 삭제합니다. 빌드 확인은 `bundle exec jekyll build` 한 번으로 충분합니다.

### 2. 쓰지 않는 gem 3개 제거

**문제:** Gemfile의 `activesupport`, `commonmarker`, `uri`는 Gemfile.lock 안의 어떤 gem도 필요로 하지 않습니다. 취약점 알림에 대응하려고 추가한 선언이 오히려 이 gem들을 설치하게 만들고, 새 알림을 받게 만듭니다. activesupport 업데이트 PR(#6)도 이 선언 때문에 생겼습니다.

**수정:**

1. Gemfile에서 `gem "activesupport"`, `gem "commonmarker"`, `gem "uri"` 3줄을 지웁니다.
2. `bundle install`을 실행합니다.

`concurrent-ruby`는 jekyll → i18n 경로에서 실제로 쓰이므로 남깁니다.

**확인:** 임시 사본으로 계산해 보니 Gemfile.lock에서 gem 15개가 빠지고, 빌드는 정상적으로 끝났습니다. 빠지는 gem은 activesupport, base64, benchmark, bigdecimal, commonmarker, connection_pool, drb, logger, minitest, prism, rake-compiler-dock, rb_sys, securerandom, tzinfo, uri입니다.

### 3. 원본 테마에서 남은 파일 삭제

이 저장소는 modern-resume-theme을 복제해서 시작했기 때문에, 테마 저장소에만 필요한 파일이 남아 있습니다.

| 파일 | 현재 상태 | 처리 |
| --- | --- | --- |
| `app.json` | Heroku 데모 배포 설정. 지정한 스택 heroku-20은 2025년 4월 30일에 지원이 끝남 | 삭제 |
| `Procfile` | Heroku에서 이력서가 아닌 `_test/`의 데모 설정으로 서버를 실행함 | 삭제 |
| `_test/` | 테마 데모용 설정과 데이터 | 삭제 |
| `docker-compose.yml` | `jekyll/jekyll:3.8` 이미지의 Ruby가 gemspec의 Ruby 3.2.0 이상 조건을 충족하지 못해 실행되지 않음 | 삭제 |
| `_includes/v1/` | `version: 1` 설정용 템플릿. 현재 설정은 `version: 2`라서 쓰이지 않음 | 삭제 후 `_layouts/default.html`의 `site.version == 2` 분기와 `_config.yml`의 `version` 설정 정리 |
| `_includes/google-analytics.html` | Universal Analytics용 코드. 표준 UA 속성은 2023년 7월 1일에 데이터 수집이 끝남 | 삭제 후 `_includes/head.html`의 `site.google_analytics` 분기 삭제 |
| `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` | 원본 테마 저장소의 기여 안내 | 삭제 |
| `screenshot.png` | 원본 테마 README용 이미지. 어디에서도 참조하지 않음 | 삭제 |
| `LICENSE` | 원본 테마의 MIT 라이선스 | 유지(고지 의무) |

`modern-resume-theme.gemspec`과 `lib/`는 지우면 안 됩니다. Gemfile의 `gemspec` 줄이 이 파일을 읽어서 jekyll, jekyll-seo-tag, kramdown 의존성을 가져오기 때문입니다. 지우려면 이 의존성을 먼저 Gemfile로 옮겨야 합니다.

### 4. 배포 대상에서 불필요한 파일 제외

**문제:** Jekyll은 front matter가 없는 파일을 결과물에 그대로 복사합니다. 그래서 지금은 이력서와 관계없는 파일 13개가 공개 URL로 열립니다. `test/*.rb` 3개, `Procfile`, `app.json`, `docker-compose.yml`, `modern-resume-theme.gemspec`, `lib/modern-resume-theme/version.rb`, `README.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`, `screenshot.png`가 해당하며, 비밀 정보는 없습니다.

**수정:** `_config.yml`에 `exclude`를 추가합니다. Jekyll 3.10은 `exclude`를 지정하면 기본 제외 목록을 덮어쓰므로, `Gemfile`과 `vendor/`도 직접 넣어야 합니다. `README.md` 하나만 넣고 빌드했더니 `vendor/bundle` 안의 파일을 처리하다가 빌드가 실패했습니다.

```yaml
exclude:
  - Gemfile
  - Gemfile.lock
  - vendor/
  - README.md
  - LICENSE
  - modern-resume-theme.gemspec
  - lib/
```

1번과 3번을 건너뛰었다면 아직 남아 있는 파일도 이 목록에 추가합니다.

**확인:** 위 목록에 1번과 3번의 파일까지 넣어 임시로 빌드했을 때, 결과물에는 `index.html`, `assets/main.css`, `assets/js/index.js`, favicon 2개, `images/profile.jpeg`만 남았습니다.

## 우선순위 보통: 5–7번

세 항목은 빌드 방식이나 화면에 영향을 줄 수 있으므로, 고친 뒤 배포된 화면을 직접 확인해야 합니다.

### 5. remote_theme 설정 제거

**문제:** `_config.yml`의 `remote_theme: sproogen/resume-theme`는 빌드할 때 원격 테마 저장소를 받아 옵니다. 그런데 레이아웃, include, sass 파일이 모두 이 저장소 안에 있어서 원격 테마의 같은 파일을 덮어쓰므로, 받아 온 테마는 쓰이지 않습니다. 이 원격 저장소는 이름이 [sproogen/modern-resume-theme](https://github.com/sproogen/modern-resume-theme)로 바뀌어 리다이렉트로만 연결되고, 마지막 push는 2024년 6월 15일입니다.

**수정:** `remote_theme` 줄을 `theme: null`로 바꿉니다. 줄만 지우면 GitHub Pages가 `theme`이 없는 사이트에 기본 테마 `jekyll-theme-primer`를 적용하므로, 결과물에 쓰이지 않는 `assets/css/style.css`가 추가됩니다. `theme: null`은 GitHub Pages가 기본 테마를 끄는 값으로 정해 둔 설정입니다([pages-gem의 configuration.rb](https://github.com/github/pages-gem/blob/master/lib/github-pages/configuration.rb)).

**확인:** 로컬 빌드는 jekyll-remote-theme 플러그인을 쓰지 않아서 이 설정을 이미 무시하므로, 로컬에서는 차이를 확인할 수 없습니다. push한 뒤 배포된 사이트의 레이아웃과 아이콘이 그대로인지 확인합니다.

### 6. Ruby 버전 표기와 .gitignore 정리

**문제:**

- `README.md`는 `rbenv install 3.2.2`를 안내하지만, `.ruby-version`에 적힌 버전은 3.3.1입니다.
- `.gitignore`의 `.bundle/`과 `.ruby-version` 줄은 이미 커밋된 파일을 무시 대상으로 지정합니다. 커밋된 파일에는 `.gitignore`가 적용되지 않으므로, 설정이 실제 상태와 다릅니다.

**수정:**

1. `README.md`의 Ruby 설치 안내를 3.3.1로 고칩니다.
2. `.gitignore`에서 `.ruby-version` 줄을 지웁니다. 이 파일은 Ruby 버전을 고정하려고 커밋해 두는 파일입니다.
3. `git rm --cached .bundle/config`로 `.bundle/config`의 추적을 멈춥니다. 이 파일은 `BUNDLE_PATH: "vendor/bundle"` 한 줄짜리 개인 환경 설정이고, GitHub Pages 빌드에는 쓰이지 않습니다. 로컬 파일은 그대로 남으므로 지금처럼 `vendor/bundle`에 gem이 설치됩니다.
4. 저장소를 새로 받은 환경에서도 같은 경로에 설치하도록, `README.md`의 의존성 설치 안내를 아래처럼 바꿉니다.

```bash
gem install bundler
bundle config set --local path vendor/bundle
bundle install
```

### 7. 외부 CSS를 SRI와 함께 불러오기

**문제:** `_sass/base.scss` 맨 위의 4줄이 Google Fonts, Bootstrap 3.3.5, Font Awesome 5.11.2의 CSS를 CSS `@import`로 불러옵니다. `@import`에는 무결성 검증(SRI)을 붙일 수 없어서, CDN의 파일이 바뀌어도 브라우저가 알아채지 못합니다. 또 브라우저가 `main.css`를 받은 뒤에야 이 파일들을 요청하므로 첫 화면이 늦게 그려집니다. Bootstrap은 CSS만 쓰고 JS는 불러오지 않으므로, Bootstrap 3 JS의 알려진 XSS 취약점은 해당하지 않습니다.

**수정:**

1. `_sass/base.scss`에서 Bootstrap과 Font Awesome을 불러오는 `@import` 3줄을 지웁니다.
2. `_includes/head.html`에서 `main.css` 링크 바로 앞에 아래 코드를 넣습니다. `main.css`보다 먼저 불러와야 지금처럼 테마 스타일이 Bootstrap 스타일을 덮어씁니다.

```html
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css" integrity="sha384-pdapHxIh7EYuwy6K7iE41uXVxGCXY0sAjBzaElYGJUrzwodck3Lx6IE2lA0rFREo" crossorigin="anonymous">
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.11.2/css/all.css" integrity="sha384-KA6wR/X5RY4zFAHpv/CnoG2UW1uogYfdnP67Uv7eULvTveboZJg0qUpmJZb5VqzN" crossorigin="anonymous">
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.11.2/css/v4-shims.css" integrity="sha384-/EdpJd7d6gGFiQ/vhh7iOjiZdf4+6K4al/XrX6FxxZwDSrAdWxAynr4p/EA/vyPQ" crossorigin="anonymous">
```

해시는 2026년 12월 12일에 CDN 파일을 내려받아 계산했고, 두 CDN 모두 CORS 응답 헤더(`access-control-allow-origin: *`)를 보내는 것을 확인했습니다. Google Fonts는 브라우저마다 다른 CSS를 보내서 SRI를 붙일 수 없으므로, Google Fonts의 `@import` 줄은 그대로 둡니다. 3번에서 `_includes/v1/`을 지웠다면 Font Awesome 4 문법을 쓰는 곳이 남지 않으므로 `v4-shims.css` 줄은 빼도 됩니다.

**확인:** 화면의 레이아웃과 아이콘이 바뀌지 않았는지, 브라우저 개발자 도구 콘솔에 integrity 오류가 없는지 확인합니다. Bootstrap과 Font Awesome의 버전을 올리는 작업은 화면이 바뀔 수 있으므로 이 항목과 따로 진행합니다.

## 우선순위 낮음: 8–11번

네 항목은 동작에 거의 영향이 없는 정리 작업이므로, 시간이 날 때 처리하면 됩니다.

### 8. 외부 링크에 noopener 추가

**문제:** 새 탭으로 여는 외부 링크(`_includes/header.html` 13곳, `_includes/a.html` 1곳)가 `rel="noopener noreferrer"` 없이 `target="_blank"`만 씁니다. 최신 브라우저는 이런 링크에 noopener를 기본으로 적용하므로 위험은 낮습니다. 또 `_includes/header.html`과 `_includes/footer.html`의 `mailto:` 링크에도 `target="_blank"`가 붙어 있어서, 누르면 빈 탭이 함께 열립니다.

**수정:**

1. `_includes/a.html`과 `_includes/header.html`의 외부 링크에 `rel="noopener noreferrer"`를 추가합니다.
2. `mailto:` 링크 2곳에서 `target="_blank"`를 지웁니다.

### 9. darkmode 조건식 정리

**문제:** `_layouts/default.html`의 `<body>` 태그에 있는 조건 `site.darkmode == true and site.darkmode != 'never'`에서 뒤쪽 조건은 의미가 없습니다. 값이 `true`이면 `'never'`일 수 없기 때문입니다.

**수정:** 조건을 `site.darkmode == true`로 줄입니다. 그리고 `_config.yml`의 `# Dark Mode (true/false/never)` 주석에 값마다 의미를 적어 둡니다. `true`는 항상 다크 모드, `false`는 운영체제 설정을 따름, `never`는 항상 라이트 모드입니다.

### 10. _config.yml 오타와 주석 정리

- LFTM 항목의 `Managament`는 `Management`의 오타입니다.
- 코인링크 경력 항목은 목록 기호 `-` 뒤에 공백 대신 탭 문자가 들어가 있습니다.
- 인터패스 항목만 제목 끝에 `<br><br>`가 붙어 있어서, 제목과 목록 사이 간격이 다른 항목보다 넓습니다. 다른 항목은 `<br>` 하나입니다.
- 원본 테마의 예시 주석(`twitter_username: jekyllrb` 같은 소셜 계정 예시, `additional_links` 예시)이 남아 있습니다. 쓸 계획이 없는 예시는 지웁니다.
- `github_username: kwon-hm`이 주석 처리되어 있어서 헤더에 GitHub 아이콘이 표시되지 않습니다. 의도한 것이 아니라면 주석을 풉니다.

### 11. 중복된 favicon 정리

**문제:** `assets/favicon.ico`와 `images/favicon.ico`는 내용이 다른 파일입니다. `_config.yml`이 `images/favicon.ico`를 지정하므로, `assets/favicon.ico`는 `favicon` 설정이 없을 때만 쓰이는 기본 아이콘입니다.

**수정:** `assets/favicon.ico`를 지웁니다. `_includes/head.html`의 기본값 `/assets/favicon.ico`는 `favicon` 설정이 있는 한 쓰이지 않으므로 그대로 둬도 됩니다.

## 참고

### GitHub Pages 빌드와 Gemfile.lock의 관계

Gemfile.lock에 대한 Dependabot 알림은 로컬 빌드 환경에만 해당하고, 배포되는 사이트에는 영향이 없는 것으로 보입니다. 저장소에 `.github/workflows`가 없으므로 사이트는 GitHub Pages 기본 빌드로 배포되며, 이 빌드는 GitHub이 [고정한 버전](https://pages.github.com/versions/)(jekyll 3.10.0, kramdown 2.4.0 등)을 씁니다. 결과물은 정적 HTML이므로, 빌드에 쓰인 gem의 취약점이 방문자에게 전달되지 않습니다.

- [ ] 저장소의 Settings → Pages에서 Source가 "Deploy from a branch"인지 확인합니다. 2026년 12월 12일에는 `gh`에 로그인되어 있지 않아 확인하지 못했습니다.

### 확인했지만 문제가 아닌 것

- 템플릿 곳곳에서 `escape` 필터가 빠져 있지만, 입력값이 모두 직접 작성하는 `_config.yml`에서 오므로 악용할 수 있는 경로가 없습니다.
- Bootstrap 3의 알려진 XSS 취약점은 Bootstrap JS에 있는 문제이며, 이 사이트는 Bootstrap CSS만 씁니다.
- 경력 기간의 `~` 표기(예: `2020.10 ~ 현재`)는 취소선으로 바뀌지 않습니다. 빌드 결과물에 `<del>` 태그가 없는 것을 확인했습니다.

### 출처

- [GitHub Pages Dependency versions](https://pages.github.com/versions/): GitHub Pages 빌드에 쓰이는 gem 버전
- [Heroku-20 Stack](https://devcenter.heroku.com/articles/heroku-20-stack): heroku-20 스택은 2025년 4월 30일에 지원이 끝남
- [Universal Analytics 지원 종료 안내](https://support.google.com/analytics/answer/11583528): 표준 UA 속성은 2023년 7월 1일에 데이터 수집이 끝남
- [sproogen/modern-resume-theme](https://github.com/sproogen/modern-resume-theme): `remote_theme`이 가리키는 원격 테마 저장소
