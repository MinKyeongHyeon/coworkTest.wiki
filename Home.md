# 커밋 컨벤션 가이드

> Angular/Conventional Commits을 기반으로 한 커밋 및 브랜치 전략입니다.

## 브랜치 전략 (GitHub Flow 기반)

### 브랜치 구조
```
main (production)
├── feature/blog-post-component
├── feature/user-authentication  
├── bugfix/header-navigation-issue
├── hotfix/critical-security-patch
└── release/v1.2.0
```

### 브랜치 명명 규칙
- **feature/**: 새로운 기능 개발
- **bugfix/**: 버그 수정
- **hotfix/**: 긴급 수정사항
- **release/**: 릴리즈 준비
- **docs/**: 문서 작업
- **refactor/**: 코드 리팩토링

```bash
# ✅ Good
feature/blog-card-component
feature/responsive-navigation
bugfix/mobile-menu-overflow
hotfix/security-vulnerability
docs/api-documentation-update
refactor/sass-file-structure

# ❌ Bad
new-feature
fix
john-dev-branch
temp
```

### 브랜치 작업 플로우

#### 1. 새 기능 개발
```bash
# 1. main 브랜치에서 최신 코드 가져오기
git checkout main
git pull origin main

# 2. 새 기능 브랜치 생성
git checkout -b feature/blog-search-functionality

# 3. 작업 후 커밋
git add .
git commit -m "feat: add search input component for blog posts"

# 4. 원격 저장소에 푸시
git push origin feature/blog-search-functionality

# 5. Pull Request 생성 (GitHub에서)
```

#### 2. 버그 수정
```bash
# 1. 버그 수정 브랜치 생성
git checkout -b bugfix/mobile-navigation-overflow

# 2. 수정 후 커밋
git commit -m "fix: resolve navigation menu overflow on mobile devices"

# 3. 푸시 및 PR 생성
git push origin bugfix/mobile-navigation-overflow
```

---

## 커밋 메시지 형식 (Conventional Commits)

### 기본 구조
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### 커밋 타입 (Type)

| 타입 | 설명 | 예시 |
|------|------|------|
| `feat` | 새로운 기능 추가 | `feat: add blog search functionality` |
| `fix` | 버그 수정 | `fix: resolve mobile navigation issue` |
| `docs` | 문서 변경 | `docs: update README with setup instructions` |
| `style` | 코드 스타일 변경 (기능 변경 없음) | `style: format CSS according to style guide` |
| `refactor` | 코드 리팩토링 | `refactor: extract blog card component` |
| `perf` | 성능 개선 | `perf: optimize image loading for blog posts` |
| `test` | 테스트 추가/수정 | `test: add unit tests for blog service` |
| `chore` | 빌드/설정 변경 | `chore: update package.json dependencies` |
| `ci` | CI/CD 설정 변경 | `ci: add GitHub Actions workflow` |
| `build` | 빌드 시스템 변경 | `build: configure Sass compilation` |

### 스코프 (Scope) - 선택사항
컴포넌트나 기능 영역을 명시합니다.

```bash
feat(header): add responsive navigation menu
fix(blog): resolve post pagination issue
docs(api): update endpoint documentation
style(button): apply new design system colors
```

### 실제 커밋 메시지 예시

#### ✅ Good Examples
```bash
# 새 기능 추가
feat: add blog post search functionality

# 버그 수정 (상세 설명 포함)
fix: resolve mobile navigation menu overflow

The navigation menu was overflowing on devices smaller than 768px.
Fixed by adjusting the CSS media queries and implementing a hamburger menu.

Closes #123

# 스코프가 있는 커밋
feat(auth): implement user login form
fix(blog): resolve image loading issue in blog cards
docs(readme): add contribution guidelines

# Breaking Change
feat!: migrate to new CSS Grid layout

BREAKING CHANGE: The old flexbox layout is no longer supported.
All components now use CSS Grid for layout positioning.

# 여러 이슈 해결
fix: resolve multiple UI issues

- Fix button alignment on mobile devices
- Correct font size inconsistencies
- Resolve z-index conflicts in navigation

Fixes #456, #789, #101
```

#### ❌ Bad Examples
```bash
# 너무 모호함
fix: bug fix
feat: new feature
update: stuff

# 대문자 사용
Fix: Navigation Bug
FEAT: Add Search

# 과거형 사용
fixed: navigation bug
added: search feature

# 마침표 사용
feat: add search functionality.
fix: mobile bug.
```

---

## 자주 사용되는 커밋 타입별 예시

### 1. Feature (새 기능) 예시
```bash
feat: add blog post creation form
feat: implement user profile page
feat: add dark mode toggle
feat(search): add auto-complete functionality
feat(blog): implement infinite scroll for posts
feat(ui): add loading spinner component
```

### 2. Fix (버그 수정) 예시
```bash
fix: resolve mobile navigation menu collapse
fix: correct blog post date formatting
fix: handle API error responses properly
fix(css): resolve flexbox alignment issues
fix(js): prevent memory leak in event listeners
fix(responsive): adjust layout for tablet devices
```

### 3. Style (스타일링) 예시
```bash
style: format JavaScript files with Prettier
style: apply consistent indentation to SCSS files
style: update button colors to match design system
style(css): organize properties in alphabetical order
style(sass): refactor variables for better organization
```

### 4. Docs (문서) 예시
```bash
docs: add API documentation
docs: update README with local setup instructions
docs: create code review guidelines
docs(wiki): add troubleshooting guide
docs(readme): fix typos and improve clarity
```

### 5. Refactor (리팩토링) 예시
```bash
refactor: extract blog card into reusable component
refactor: simplify user authentication logic
refactor: reorganize SCSS file structure
refactor(api): consolidate HTTP request functions
refactor(utils): optimize date formatting helpers
```

---

## 이슈 연결 방법

### 1. 커밋에서 이슈 참조
```bash
# 이슈 참조 (이슈는 열려있음)
git commit -m "feat: add search functionality

Implements the search feature requested in #42"

# 이슈 완전 해결 (이슈가 자동으로 닫힘)
git commit -m "fix: resolve mobile navigation bug

Closes #123"

# 여러 이슈 관련
git commit -m "feat: improve blog post layout

Related to #45, #67
Closes #78"
```

### 2. 이슈 연결 키워드

#### 이슈를 닫는 키워드:
- `Closes #123`
- `Fixes #123`
- `Resolves #123`
- `Fix #123`
- `Close #123`
- `Resolve #123`

#### 이슈를 참조만 하는 키워드:
- `Related to #123`
- `See #123`
- `Ref #123`
- `References #123`

### 3. Pull Request에서 이슈 연결
```markdown
## 관련 이슈
- Closes #123
- Related to #456

## 변경사항
- 블로그 검색 기능 추가
- 반응형 디자인 적용
- 성능 최적화

## 테스트
- [x] 데스크톱에서 검색 기능 테스트
- [x] 모바일에서 UI 확인
- [x] 크로스 브라우저 테스트 완료
```

---

## Git 커밋 팁과 베스트 프랙티스

### 1. 커밋 단위
```bash
# ✅ Good: 논리적으로 관련된 변경사항을 하나의 커밋으로
git commit -m "feat: add blog post search with filtering options"

# ❌ Bad: 관련없는 변경사항을 한 커밋에
git commit -m "feat: add search, fix navbar, update readme, refactor css"
```

### 2. 커밋 전 체크리스트
- [ ] 코드가 제대로 작동하는가?
- [ ] 코드 스타일 가이드를 따랐는가?
- [ ] 테스트를 했는가?
- [ ] 커밋 메시지가 명확한가?
- [ ] 관련 이슈를 참조했는가?

### 3. 유용한 Git 명령어
```bash
# 마지막 커밋 메시지 수정
git commit --amend -m "fix: correct typo in navigation component"

# 변경사항을 확인한 후 커밋
git diff
git add .
git commit -m "feat: add responsive navigation menu"

# 커밋 히스토리 확인
git log --oneline --graph

# 특정 파일의 변경사항만 커밋
git add src/js/navigation.js
git commit -m "fix: resolve navigation menu toggle issue"
```

### 4. 커밋 메시지 템플릿 설정
```bash
# .gitmessage 파일 생성
# <type>[optional scope]: <description>
# 
# [optional body]
# 
# [optional footer(s)]

# Git 설정에 템플릿 추가
git config commit.template .gitmessage
```

---

## 브랜치 관리 규칙

### 1. 브랜치 수명 관리
- **Feature 브랜치**: PR 머지 후 삭제
- **Bugfix 브랜치**: 수정 완료 후 삭제  
- **Main 브랜치**: 절대 삭제하지 않음

### 2. 브랜치 보호 규칙 (GitHub 설정)
- Main 브랜치 직접 push 금지
- PR 리뷰 필수 (최소 1명)
- 상태 체크 통과 후 머지 허용

### 3. 머지 전략
- **Squash and merge**: Feature 브랜치의 여러 커밋을 하나로 합쳐서 머지
- **Create a merge commit**: 브랜치 히스토리를 보존하고 싶을 때

이 가이드를 따라 일관된 커밋 히스토리를 유지해주세요! 주니어 개발자분들은 처음에는 커밋 메시지 작성이 어려울 수 있지만, 계속 연습하시면 금방 익숙해질 거예요! 🎯

# 코드 컨벤션 가이드

> Google Style Guide를 기반으로 한 프론트엔드 코드 컨벤션입니다.

## HTML 컨벤션

### 1. 문서 구조
```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>페이지 제목</title>
</head>
<body>
    <!-- 컨텐츠 -->
</body>
</html>
```

### 2. 들여쓰기 및 포맷팅
- **들여쓰기**: 2칸 공백 사용
- **소문자 사용**: 모든 HTML 요소와 속성은 소문자로 작성
- **속성 인용부호**: 속성값은 항상 쌍따옴표(`"`) 사용

```html
<!-- ✅ Good -->
<div class="header">
    <h1 id="main-title">블로그 제목</h1>
    <nav class="navigation">
        <ul>
            <li><a href="#home">홈</a></li>
            <li><a href="#about">소개</a></li>
        </ul>
    </nav>
</div>

<!-- ❌ Bad -->
<DIV CLASS='header'>
<H1 ID=main-title>블로그 제목</H1>
<NAV CLASS=navigation>
<UL>
<LI><A HREF=#home>홈</A></LI>
</UL>
</NAV>
</DIV>
```

### 3. 시맨틱 HTML 사용
```html
<!-- ✅ Good: 시맨틱 태그 사용 -->
<header>
    <nav>
        <ul>
            <li><a href="#home">홈</a></li>
        </ul>
    </nav>
</header>

<main>
    <article>
        <h1>글 제목</h1>
        <p>글 내용...</p>
    </article>
</main>

<footer>
    <p>&copy; 2025 블로그</p>
</footer>

<!-- ❌ Bad: div 남용 -->
<div class="header">
    <div class="nav">
        <div class="nav-list">
            <div class="nav-item">홈</div>
        </div>
    </div>
</div>
```

### 4. 클래스명 규칙
- **BEM 방법론** 사용: Block__Element--Modifier
- **케밥케이스(kebab-case)** 사용

```html
<!-- ✅ Good: BEM 방법론 -->
<div class="blog-card">
    <div class="blog-card__header">
        <h2 class="blog-card__title">제목</h2>
    </div>
    <div class="blog-card__content">
        <p class="blog-card__description">설명</p>
    </div>
    <div class="blog-card__footer">
        <button class="blog-card__button blog-card__button--primary">읽기</button>
    </div>
</div>
```

---

## CSS 컨벤션

### 1. 포맷팅
```css
/* ✅ Good */
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    background-color: #ffffff;
}

.header__title {
    font-size: 24px;
    font-weight: bold;
    color: #333333;
}

/* ❌ Bad */
.header{display:flex;justify-content:space-between;background-color:#fff;}
```

### 2. 속성 순서
1. Position 관련 (position, top, right, bottom, left, z-index)
2. Display 관련 (display, flex, grid)
3. Box model (width, height, margin, padding, border)
4. Typography (font, line-height, text-align)
5. Visual (background, color, opacity)
6. Other (transition, transform)

```css
.element {
    /* Position */
    position: relative;
    top: 0;
    left: 0;
    z-index: 10;
    
    /* Display */
    display: flex;
    justify-content: center;
    align-items: center;
    
    /* Box model */
    width: 100%;
    height: 200px;
    margin: 20px 0;
    padding: 15px;
    border: 1px solid #ddd;
    
    /* Typography */
    font-size: 16px;
    line-height: 1.5;
    text-align: center;
    
    /* Visual */
    background-color: #f5f5f5;
    color: #333;
    opacity: 1;
    
    /* Other */
    transition: all 0.3s ease;
    transform: translateX(0);
}
```

### 3. 명명 규칙
- **케밥케이스(kebab-case)** 사용
- **의미있는 이름** 사용

```css
/* ✅ Good */
.main-navigation { }
.blog-post-title { }
.user-profile-image { }

/* ❌ Bad */
.mainNavigation { }
.blogPostTitle { }
.div1 { }
.red-text { } /* 색상보다는 의미를 담은 이름 사용 */
```

---

## JavaScript 컨벤션

### 1. 변수 및 함수 명명
```javascript
// ✅ Good: camelCase 사용
const blogTitle = 'My Blog';
const userProfileData = {};

function getUserData() {
    // 함수 내용
}

const renderBlogPost = (post) => {
    // 함수 내용
};

// ❌ Bad
const blog_title = 'My Blog';
const BlogTitle = 'My Blog';
function get_user_data() { }
```

### 2. 상수 및 클래스
```javascript
// ✅ Good: 상수는 UPPER_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com';
const MAX_RETRY_COUNT = 3;

// ✅ Good: 클래스는 PascalCase
class BlogPost {
    constructor(title, content) {
        this.title = title;
        this.content = content;
    }
    
    render() {
        // 렌더링 로직
    }
}
```

### 3. 함수 작성 규칙
```javascript
// ✅ Good: 순수 함수 지향
function calculateReadingTime(content) {
    const wordsPerMinute = 200;
    const wordCount = content.split(' ').length;
    return Math.ceil(wordCount / wordsPerMinute);
}

// ✅ Good: 명확한 함수명
function isValidEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
}

// ✅ Good: 에러 처리
async function fetchBlogPosts() {
    try {
        const response = await fetch(`${API_BASE_URL}/posts`);
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return await response.json();
    } catch (error) {
        console.error('Failed to fetch blog posts:', error);
        throw error;
    }
}
```

### 4. 코멘트 작성
```javascript
/**
 * 블로그 포스트를 렌더링합니다.
 * @param {Object} post - 블로그 포스트 데이터
 * @param {string} post.title - 포스트 제목
 * @param {string} post.content - 포스트 내용
 * @param {string} post.author - 작성자
 * @returns {HTMLElement} 렌더링된 포스트 엘리먼트
 */
function renderBlogPost(post) {
    // 포스트 컨테이너 생성
    const postElement = document.createElement('article');
    postElement.className = 'blog-post';
    
    // 제목 추가
    const titleElement = document.createElement('h2');
    titleElement.textContent = post.title;
    postElement.appendChild(titleElement);
    
    return postElement;
}
```

---

## Sass/SCSS 컨벤션

### 1. 파일 구조
```
styles/
├── abstracts/
│   ├── _variables.scss    # 색상, 폰트, 브레이크포인트 등
│   ├── _mixins.scss      # 재사용 가능한 믹스인
│   └── _functions.scss   # 커스텀 함수
├── base/
│   ├── _reset.scss       # CSS 리셋
│   ├── _typography.scss  # 타이포그래피 스타일
│   └── _base.scss        # 기본 HTML 요소 스타일
├── components/
│   ├── _buttons.scss     # 버튼 컴포넌트
│   ├── _cards.scss       # 카드 컴포넌트
│   └── _navigation.scss  # 네비게이션 컴포넌트
├── layout/
│   ├── _header.scss      # 헤더 레이아웃
│   ├── _footer.scss      # 푸터 레이아웃
│   └── _grid.scss        # 그리드 시스템
├── pages/
│   ├── _home.scss        # 홈페이지 스타일
│   └── _blog.scss        # 블로그 페이지 스타일
└── main.scss            # 모든 파일을 import하는 메인 파일
```

### 2. 변수 정의
```scss
// _variables.scss

// Colors
$color-primary: #3498db;
$color-secondary: #2ecc71;
$color-accent: #e74c3c;
$color-text: #333333;
$color-text-light: #666666;
$color-background: #ffffff;
$color-background-light: #f8f9fa;

// Typography
$font-family-primary: 'Noto Sans KR', sans-serif;
$font-family-secondary: 'Roboto', sans-serif;
$font-size-base: 16px;
$font-size-large: 20px;
$font-size-small: 14px;
$line-height-base: 1.6;

// Spacing
$spacing-xs: 4px;
$spacing-sm: 8px;
$spacing-md: 16px;
$spacing-lg: 24px;
$spacing-xl: 32px;

// Breakpoints
$breakpoint-mobile: 480px;
$breakpoint-tablet: 768px;
$breakpoint-desktop: 1024px;
$breakpoint-large: 1200px;
```

### 3. 믹스인 사용
```scss
// _mixins.scss

// 반응형 디자인 믹스인
@mixin respond-to($breakpoint) {
    @if $breakpoint == mobile {
        @media (max-width: $breakpoint-mobile) { @content; }
    }
    @if $breakpoint == tablet {
        @media (max-width: $breakpoint-tablet) { @content; }
    }
    @if $breakpoint == desktop {
        @media (min-width: $breakpoint-desktop) { @content; }
    }
}

// 버튼 스타일 믹스인
@mixin button-style($bg-color: $color-primary, $text-color: white) {
    display: inline-block;
    padding: $spacing-sm $spacing-md;
    background-color: $bg-color;
    color: $text-color;
    text-decoration: none;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.3s ease;
    
    &:hover {
        background-color: darken($bg-color, 10%);
    }
}

// 사용 예시
.btn-primary {
    @include button-style($color-primary, white);
}

.btn-secondary {
    @include button-style($color-secondary, white);
}
```

### 4. 네스팅 규칙
```scss
// ✅ Good: 3단계 이하로 네스팅 제한
.blog-post {
    padding: $spacing-lg;
    background-color: $color-background;
    
    &__header {
        margin-bottom: $spacing-md;
        
        &--featured {
            border-left: 4px solid $color-primary;
        }
    }
    
    &__title {
        font-size: $font-size-large;
        color: $color-text;
        margin-bottom: $spacing-sm;
    }
    
    // 반응형 스타일
    @include respond-to(mobile) {
        padding: $spacing-md;
    }
}

// ❌ Bad: 너무 깊은 네스팅
.blog-post {
    .header {
        .title {
            .link {
                .icon {
                    // 너무 깊음
                }
            }
        }
    }
}
```

---

## 파일/폴더 구조 컨벤션

### 프로젝트 구조
```
blog-project/
├── index.html                    # 메인 페이지
├── about.html                    # 소개 페이지
├── blog.html                     # 블로그 목록 페이지
├── post.html                     # 개별 포스트 페이지
├── assets/
│   ├── css/
│   │   ├── main.css              # 컴파일된 CSS
│   │   └── main.css.map          # 소스맵
│   ├── scss/                     # Sass 소스 파일
│   │   ├── abstracts/
│   │   ├── base/
│   │   ├── components/
│   │   ├── layout/
│   │   ├── pages/
│   │   └── main.scss
│   ├── js/
│   │   ├── components/           # 재사용 가능한 컴포넌트
│   │   │   ├── header.js
│   │   │   ├── navigation.js
│   │   │   └── blog-card.js
│   │   ├── pages/                # 페이지별 스크립트
│   │   │   ├── home.js
│   │   │   ├── blog.js
│   │   │   └── post.js
│   │   ├── utils/                # 유틸리티 함수
│   │   │   ├── api.js
│   │   │   ├── helpers.js
│   │   │   └── constants.js
│   │   └── main.js               # 메인 스크립트
│   ├── images/
│   │   ├── icons/                # 아이콘 파일
│   │   ├── blog/                 # 블로그 이미지
│   │   └── ui/                   # UI 관련 이미지
│   └── fonts/                    # 웹폰트 파일
├── data/                         # JSON 데이터 파일
│   ├── posts.json
│   └── config.json
├── docs/                         # 문서
├── .gitignore
├── package.json                  # npm 설정 (필요시)
├── README.md
└── CONTRIBUTING.md
```

### 파일 명명 규칙

#### HTML 파일
- **케밥케이스(kebab-case)** 사용
- 페이지 목적을 명확히 표현

```
✅ Good:
- index.html
- about.html
- blog-list.html
- blog-post.html
- contact-us.html

❌ Bad:
- blogList.html
- BlogPost.html
- page1.html
```

#### CSS/SCSS 파일
- **언더스코어(_)로 시작하는 partial 파일**
- **케밥케이스** 사용

```
✅ Good:
- _variables.scss
- _blog-card.scss
- _navigation-menu.scss
- main.scss

❌ Bad:
- variables.scss (partial이라면 _를 붙여야 함)
- blogCard.scss
- NavigationMenu.scss
```

#### JavaScript 파일
- **케밥케이스** 사용
- 기능을 명확히 표현

```
✅ Good:
- blog-card.js
- navigation-menu.js
- api-client.js
- user-authentication.js

❌ Bad:
- blogCard.js
- navMenu.js
- script1.js
```

#### 이미지 파일
- **케밥케이스** 사용
- 파일 목적과 크기 정보 포함

```
✅ Good:
- blog-hero-image-1920x1080.jpg
- user-avatar-placeholder-150x150.png
- icon-search-24x24.svg
- logo-main-dark-theme.svg

❌ Bad:
- IMG_001.jpg
- userAvatar.png
- search.svg
```

### 코드 구성 규칙

#### 1. 한 파일당 하나의 주요 기능
```javascript
// ✅ Good: blog-card.js - 블로그 카드 컴포넌트만 담당
class BlogCard {
    constructor(data) {
        this.data = data;
    }
    
    render() {
        // 렌더링 로직
    }
}

export default BlogCard;

// ❌ Bad: utils.js - 너무 많은 기능이 한 파일에
function formatDate() { }
function validateEmail() { }
function renderBlogCard() { }
function handleUserLogin() { }
// ... 너무 많은 기능
```

#### 2. 의존성 관리
```javascript
// ✅ Good: 명확한 import/export
// api-client.js
export class ApiClient {
    // API 클라이언트 로직
}

// blog-service.js
import { ApiClient } from './api-client.js';

export class BlogService {
    constructor() {
        this.apiClient = new ApiClient();
    }
}

// main.js
import { BlogService } from './blog-service.js';
```

이 컨벤션을 팀 전체가 따라주세요. 주니어 개발자분들은 특히 BEM 방법론과 파일 명명 규칙을 꼼꼼히 확인해 주시기 바랍니다! 🚀

# Pull Request 템플릿과 사용법

> 효율적인 코드 리뷰와 협업을 위한 PR 템플릿과 가이드라인입니다.

## 기능 개발용 PR 템플릿

### 템플릿 생성 방법
GitHub에서 `.github/pull_request_template.md` 파일을 생성하면 자동으로 적용됩니다.

```markdown
## 📝 개요
<!-- 이 PR에서 구현한 기능이나 변경사항을 간단히 설명해주세요 -->

## 🔗 관련 이슈
<!-- 관련된 이슈 번호를 적어주세요 -->
- Closes #이슈번호
- Related to #이슈번호

## ✨ 변경사항
<!-- 구체적인 변경사항을 체크리스트로 작성해주세요 -->
- [ ] 새로운 기능 추가
- [ ] UI/UX 개선
- [ ] 성능 최적화
- [ ] 코드 리팩토링
- [ ] 문서 업데이트

### 📋 상세 변경사항
<!-- 변경사항을 자세히 설명해주세요 -->
1. **기능 A 추가**
   - 설명...
   
2. **컴포넌트 B 수정**
   - 설명...

## 🧪 테스트
<!-- 테스트한 내용을 체크해주세요 -->
- [ ] 데스크톱 브라우저 테스트 (Chrome, Firefox, Safari)
- [ ] 모바일 브라우저 테스트
- [ ] 반응형 디자인 확인
- [ ] 접근성 확인
- [ ] 성능 테스트

### 테스트 시나리오
<!-- 구체적인 테스트 시나리오를 작성해주세요 -->
1. **테스트 케이스 1**
   - 단계: ...
   - 예상 결과: ...
   
2. **테스트 케이스 2**
   - 단계: ...
   - 예상 결과: ...

## 📱 스크린샷/GIF
<!-- 변경사항을 시각적으로 보여주는 스크린샷이나 GIF를 첨부해주세요 -->

### Before (변경 전)
![Before](링크)

### After (변경 후)
![After](링크)

## 🎯 리뷰 포인트
<!-- 리뷰어가 특별히 확인해야 할 부분이 있다면 명시해주세요 -->
- [ ] 코드 구조 및 설계
- [ ] 성능 영향도
- [ ] 보안 고려사항
- [ ] 브라우저 호환성
- [ ] 접근성 준수

## 🔄 배포 고려사항
<!-- 배포 시 고려해야 할 사항이 있다면 적어주세요 -->
- [ ] 데이터베이스 마이그레이션 필요
- [ ] 환경 변수 추가/수정 필요
- [ ] 캐시 초기화 필요
- [ ] 특별한 배포 순서 필요

## 📚 참고 자료
<!-- 참고한 문서, 디자인, API 문서 등의 링크를 첨부해주세요 -->
- [디자인 시안](링크)
- [API 문서](링크)
- [참고 문서](링크)

---

## 체크리스트
- [ ] 코드 컨벤션을 준수했습니다
- [ ] 커밋 메시지를 규칙에 맞게 작성했습니다
- [ ] 관련 문서를 업데이트했습니다
- [ ] 충분한 테스트를 완료했습니다
- [ ] 리뷰어를 지정했습니다
```

---

## 버그 수정용 PR 템플릿

```markdown
## 🐛 버그 수정 개요
<!-- 수정한 버그에 대해 간단히 설명해주세요 -->

## 🔗 관련 이슈
- Fixes #이슈번호

## 🎯 버그 상황
### 문제 상황
<!-- 버그가 발생한 상황을 구체적으로 설명해주세요 -->

### 재현 방법
1. 단계 1
2. 단계 2  
3. 단계 3

### 예상 동작
<!-- 정상적으로 동작해야 하는 방식을 설명해주세요 -->

### 실제 동작
<!-- 실제로 발생한 문제를 설명해주세요 -->

## 🔧 해결 방법
<!-- 어떻게 문제를 해결했는지 설명해주세요 -->

### 근본 원인
<!-- 버그의 근본 원인을 분석해주세요 -->

### 수정 내용
1. **파일 A 수정**
   - 수정 내용...
   
2. **파일 B 수정**
   - 수정 내용...

## 🧪 테스트 및 검증
- [ ] 원본 버그 재현 불가능 확인
- [ ] 관련 기능 정상 동작 확인
- [ ] 회귀 테스트 완료
- [ ] 다양한 브라우저에서 테스트 완료

### 테스트 케이스
1. **정상 케이스 테스트**
   - 단계: ...
   - 결과: ✅ 성공
   
2. **경계 케이스 테스트**
   - 단계: ...
   - 결과: ✅ 성공

## 📊 영향 범위
<!-- 이 수정이 다른 기능에 미칠 수 있는 영향을 분석해주세요 -->
- [ ] 영향 없음
- [ ] 제한적 영향 (상세 설명 필요)
- [ ] 광범위한 영향 (상세 설명 필요)

## 🔄 추가 고려사항
- [ ] 유사한 버그가 다른 곳에도 있는지 확인
- [ ] 모니터링 추가 필요
- [ ] 사용자 알림 필요

---

## 체크리스트
- [ ] 버그 수정을 완료했습니다
- [ ] 관련 테스트를 모두 통과했습니다  
- [ ] 코드 리뷰를 요청했습니다
- [ ] 문서를 업데이트했습니다 (필요시)
```

---

## PR 리뷰 가이드라인

### 리뷰어 가이드

#### 1. 리뷰 시 확인 사항
```markdown
## 📋 코드 리뷰 체크리스트

### 기능성
- [ ] 요구사항을 제대로 구현했는가?
- [ ] 예외 상황을 적절히 처리했는가?
- [ ] 성능에 문제가 없는가?

### 코드 품질
- [ ] 코드 컨벤션을 따르고 있는가?
- [ ] 함수/변수명이 명확한가?
- [ ] 중복 코드가 없는가?
- [ ] 주석이 적절한가?

### 보안성
- [ ] 보안 취약점이 없는가?
- [ ] 입력값 검증을 하고 있는가?
- [ ] 민감한 정보가 노출되지 않는가?

### 호환성
- [ ] 브라우저 호환성을 고려했는가?
- [ ] 모바일에서 정상 동작하는가?
- [ ] 접근성을 고려했는가?
```

#### 2. 리뷰 댓글 작성 방법

##### ✅ 좋은 리뷰 댓글 예시
```markdown
# 🎯 개선 제안
이 부분에서 성능 개선이 가능할 것 같습니다.

**현재 코드:**
```javascript
const filteredPosts = posts.filter(post => post.category === category);
```

**제안:**
```javascript
// 카테고리별 인덱싱을 통한 성능 최적화
const filteredPosts = categoryIndex[category] || [];
```

**이유:** 매번 전체 배열을 순회하는 대신 미리 인덱싱된 데이터를 사용하면 성능이 향상됩니다.

# ✨ 칭찬
반응형 디자인 구현이 정말 깔끔하네요! 브레이크포인트 관리도 체계적으로 잘 하셨습니다.

# ❓ 질문
이 부분에서 `setTimeout`을 사용한 특별한 이유가 있나요? `requestAnimationFrame`을 사용하는 것이 더 적절할 것 같은데 어떻게 생각하시나요?

# 🐛 버그 발견
mobile 환경에서 이 버튼이 클릭되지 않을 수 있습니다.

**문제:** `touch-action` 속성이 누락되어 터치 이벤트가 제대로 처리되지 않을 수 있습니다.
**해결방법:** CSS에 `touch-action: manipulation;` 추가
```

##### ❌ 피해야 할 리뷰 댓글
```markdown
# 너무 모호한 피드백
이 코드는 별로다.
좀 더 좋게 해주세요.

# 너무 공격적인 표현  
이런 식으로 코딩하면 안 됩니다.
왜 이렇게 복잡하게 했나요?

# 구체적인 대안 없는 비판
이 방법은 좋지 않습니다.
성능이 안 좋을 것 같습니다.
```

#### 3. 리뷰 승인 기준
```markdown
## ✅ 승인 (Approve)
- 모든 요구사항이 구현됨
- 코드 품질이 팀 기준을 만족
- 테스트가 충분히 완료됨
- 문서가 적절히 업데이트됨

## 🔄 변경 요청 (Request Changes)
- 기능상 문제가 있음
- 보안/성능에 심각한 문제가 있음
- 코드 컨벤션을 현저히 위반함

## 💬 의견 (Comment)  
- 사소한 개선사항 제안
- 질문이나 토론거리 제공
- 칭찬이나 학습 포인트 공유
```

### PR 작성자 가이드

#### 1. PR 작성 전 준비사항
```bash
# 1. 최신 main 브랜치와 동기화
git checkout main
git pull origin main
git checkout feature/your-feature
git rebase main

# 2. 코드 스타일 검사
npm run lint  # 또는 해당 프로젝트의 린팅 도구

# 3. 테스트 실행
npm test  # 또는 해당 프로젝트의 테스트 명령어

# 4. 변경사항 재확인
git diff main...HEAD
```

#### 2. PR 설명 작성 팁
```markdown
# ✅ 좋은 PR 설명
## 배경
사용자들이 블로그 포스트를 빠르게 찾을 수 있도록 검색 기능이 필요했습니다.

## 구현 방법
1. 검색 입력 컴포넌트 구현
2. 실시간 검색 필터링 로직 추가
3. 검색 결과 하이라이팅 기능 구현

## 주요 변경사항
- `SearchComponent.js`: 검색 입력 및 UI 컴포넌트
- `searchUtils.js`: 검색 알고리즘 및 필터링 로직
- `blog.css`: 검색 결과 스타일링

# ❌ 나쁜 PR 설명
검색 기능 추가했습니다.
```

#### 3. 코드 리뷰 대응 방법
```markdown
# ✅ 좋은 대응
감사합니다! 말씀해주신 부분 수정했습니다.

**변경사항:**
- `debounce` 함수를 사용해서 성능 최적화
- 에러 핸들링 로직 추가
- 접근성을 위한 ARIA 라벨 추가

새로운 커밋: abc1234

# ❌ 나쁜 대응
네, 수정했습니다.
(구체적인 설명 없음)
```

---

## PR 크기 제한 가이드

### 1. 적정 PR 크기 기준
```markdown
## 🟢 이상적인 크기 (추천)
- **변경된 파일**: 5개 이하
- **변경된 라인**: 200라인 이하  
- **리뷰 시간**: 30분 이하
- **커밋 개수**: 3개 이하

## 🟡 보통 크기 (허용)
- **변경된 파일**: 10개 이하
- **변경된 라인**: 500라인 이하
- **리뷰 시간**: 1시간 이하
- **커밋 개수**: 5개 이하

## 🔴 큰 크기 (분할 고려)
- **변경된 파일**: 10개 초과
- **변경된 라인**: 500라인 초과
- **리뷰 시간**: 1시간 초과
- **커밋 개수**: 5개 초과
```

### 2. 큰 PR을 나누는 방법

#### 예시: 블로그 검색 기능 구현
```markdown
# ❌ 큰 PR (나쁜 예)
feat: implement complete blog search functionality

- Add search input component
- Add search result component  
- Add search API integration
- Add search result highlighting
- Add search history
- Add search analytics
- Update navigation to include search
- Add responsive design for search
- Add search performance optimization
- Update documentation

# ✅ 작은 PR들로 분할 (좋은 예)

## PR 1: feat: add basic search input component
- Search input UI component
- Basic validation logic
- CSS styling

## PR 2: feat: implement search filtering logic  
- Search algorithm implementation
- Filter functions
- Unit tests

## PR 3: feat: add search result display
- Search result component
- Result highlighting
- Pagination

## PR 4: feat: integrate search with navigation
- Navigation menu updates
- Responsive design
- User experience improvements
```

### 3. PR 분할 전략

#### 기능별 분할
```markdown
1. **UI 컴포넌트** → 별도 PR
2. **비즈니스 로직** → 별도 PR  
3. **API 연동** → 별도 PR
4. **스타일링** → 별도 PR
5. **테스트** → 별도 PR
```

#### 레이어별 분할
```markdown
1. **데이터 레이어** → 별도 PR
2. **서비스 레이어** → 별도 PR
3. **UI 레이어** → 별도 PR
4. **통합** → 별도 PR
```

### 4. 예외적으로 큰 PR이 허용되는 경우
```markdown
## 🎯 허용되는 큰 PR
- **자동 생성 코드** (코드 생성기, 컴파일러 출력)
- **라이브러리 업데이트** (package-lock.json 등)
- **파일 이동/이름 변경** (리팩토링)
- **데이터 마이그레이션**
- **긴급 핫픽스** (여러 파일에 걸친 긴급 수정)

이런 경우에도 가능하면 논리적으로 분할을 시도해주세요.
```

---

## PR 체크리스트 템플릿

### 작성자용 체크리스트
```markdown
## 📝 PR 작성 전 체크리스트

### 코드 품질
- [ ] 코딩 컨벤션을 준수했습니다
- [ ] 의미있는 함수/변수명을 사용했습니다
- [ ] 주석을 적절히 작성했습니다
- [ ] 불필요한 코드를 제거했습니다

### 기능성
- [ ] 요구사항을 모두 구현했습니다
- [ ] 예외 상황을 고려했습니다
- [ ] 입력 검증을 구현했습니다

### 테스트
- [ ] 데스크톱에서 테스트했습니다
- [ ] 모바일에서 테스트했습니다  
- [ ] 여러 브라우저에서 테스트했습니다
- [ ] 접근성을 확인했습니다

### 문서화
- [ ] README를 업데이트했습니다 (필요시)
- [ ] 코멘트를 업데이트했습니다
- [ ] 관련 이슈를 연결했습니다

### 리뷰
- [ ] 적절한 리뷰어를 지정했습니다
- [ ] PR 설명을 상세히 작성했습니다
- [ ] 스크린샷을 첨부했습니다 (UI 변경시)
```

### 리뷰어용 체크리스트
```markdown
## 🔍 리뷰어 체크리스트

### 기능 검토
- [ ] 요구사항이 제대로 구현되었나요?
- [ ] 예외 처리가 적절한가요?
- [ ] 사용자 경험이 향상되었나요?

### 코드 품질
- [ ] 코드가 읽기 쉬운가요?
- [ ] 중복 코드가 없나요?
- [ ] 함수가 단일 책임을 가지고 있나요?

### 성능 및 보안
- [ ] 성능에 부정적인 영향이 없나요?
- [ ] 보안 취약점이 없나요?
- [ ] 메모리 누수 가능성이 없나요?

### 호환성
- [ ] 브라우저 호환성이 고려되었나요?
- [ ] 반응형 디자인이 적용되었나요?
- [ ] 접근성이 고려되었나요?

### 리뷰 완료
- [ ] 건설적인 피드백을 제공했습니다
- [ ] 개선점을 구체적으로 제시했습니다
- [ ] 좋은 점도 언급했습니다
```

이 가이드를 통해 효율적이고 협력적인 코드 리뷰 문화를 만들어가세요! 처음에는 복잡해 보일 수 있지만, 익숙해지면 코드 품질과 팀워크가 크게 향상될 거예요! 🚀
