# 개인 브랜딩 모바일 랜딩 페이지

AI 활용 코치 이병화의 개인 브랜딩 모바일 랜딩 페이지입니다. 심플하고 모던한 디자인으로 제작되었습니다.

## ✨ 주요 기능

- **반응형 디자인**: 모바일 최적화 (430px 중심)
- **스크롤 애니메이션**: IntersectionObserver를 활용한 카드 Fade-in 효과
- **Sticky CTA**: 스크롤 시 하단에 자동으로 나타나는 액션 버튼
- **밝은 톤 디자인**: 인디고/퍼플 포인트 컬러로 깔끔한 UI 구성
- **구글 폼 연동**: 커피챗 신청 버튼과 구글 폼 연결

## 🏗️ 페이지 구조

```
1. Hero 섹션
   - 프로필 아바타
   - 이름: 이병화
   - 한 줄 포지셔닝: 변화가 필요한 개발자

2. Overview 섹션
   - 핵심 가치 설명
   - 혜택 3가지 (체크마크 포함)

3. 주요 콘텐츠 섹션
   - 🤖 AI 워크 스마트: 실전 AI 활용법 & 성공 사례
   - 🔄 AI 동료 만들기: No-code/Low-code 업무 자동화
   - 📊 AI로 데이터 인사이트 발견: 데이터 분석 & 시각화

4. CTA 섹션
   - 상단 인라인 버튼
   - 하단 고정 Sticky 버튼

5. Footer
   - 저작권 정보
```

## 🎨 디자인 특징

| 항목 | 설명 |
|------|------|
| **색상 스킴** | 흰색 배경 + 인디고/퍼플 (#6366f1) |
| **폰트** | Google Fonts - Noto Sans KR |
| **카드 스타일** | 둥근 모서리 (12px) + 가벼운 그림자 |
| **버튼** | 그라데이션 배경 + Hover 효과 |
| **최대 너비** | 430px (모바일 최적화) |

## 💻 기술 스택

- **HTML5**: 마크업 구조
- **CSS3**: 스타일링 (변수 활용)
- **Vanilla JavaScript**: 애니메이션 및 인터랙션
  - IntersectionObserver API
  - Scroll Event Listener

## 🚀 사용 방법

1. 브라우저에서 `index.html` 파일을 엽니다
2. 모바일 화면 또는 개발자 도구에서 반응형 미리보기 확인

```bash
# Windows에서 기본 브라우저로 열기
start index.html

# 또는 직접 브라우저에서 파일 열기
# Ctrl+O (Windows) 또는 Cmd+O (Mac)
```

## ✏️ 커스터마이징 가이드

### 1. 이름 및 직함 변경

HTML 파일에서 `line 304-307`을 수정하세요:

```html
<h1>이병화</h1>                          <!-- 이름 -->
<p class="tagline">AI 활용 코치</p>      <!-- 직함 -->
<p class="positioning">변화가 필요한 개발자</p>  <!-- 한 줄 문구 -->
```

### 2. 아바타 변경

HTML `line 303`에서 이모지를 변경하거나 이미지로 교체:

```html
<!-- 이모지 사용 (현재) -->
<div class="avatar">👨‍💼</div>

<!-- 또는 이미지 사용 -->
<div class="avatar">
  <img src="profile.jpg" alt="프로필">
</div>
```

이미지 사용 시 CSS도 수정:

```css
.avatar img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
}
```

### 3. 콘텐츠 주제 수정

HTML `line 329-350`에서 카드 내용 수정:

```html
<div class="topic-card" data-index="0">
  <div class="topic-icon">🤖</div>
  <h3>제목</h3>
  <p class="subtitle">부제목</p>
  <p>설명 텍크</p>
</div>
```

### 4. 색상 커스터마이징

CSS `line 10-17`의 CSS 변수를 수정하세요:

```css
:root {
  --primary: #6366f1;              /* 메인 컬러 */
  --primary-light: #e0e7ff;        /* 라이트 컬러 */
  --bg: #ffffff;                   /* 배경색 */
  --text-dark: #1f2937;            /* 진한 글자 */
  --text-light: #6b7280;           /* 밝은 글자 */
  --border-light: #f3f4f6;         /* 테두리 */
}
```

### 5. 커피챗 링크 변경

HTML `line 359`, `line 367`의 링크를 수정하세요:

```html
<!-- 현재 -->
<a href="https://forms.gle/ve5MGttvzWZkqUQw8" id="coffee-link">☕ 커피챗 신청하기</a>

<!-- 새로운 링크로 변경 -->
<a href="https://your-new-form-url" id="coffee-link">☕ 커피챗 신청하기</a>
```

## 📱 반응형 디자인

페이지는 다음 화면 크기에 최적화되어 있습니다:

- **모바일**: 320px ~ 480px
- **태블릿**: 481px ~ 768px
- **데스크탑**: 769px 이상

모바일을 우선으로 설계되었으며, 더 큰 화면에서는 중앙 정렬로 표시됩니다.

## 🔧 JavaScript 주요 기능

### 1. Fade-in 애니메이션

```javascript
// IntersectionObserver로 스크롤 시 카드 나타남
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
    }
  });
});
```

### 2. Sticky CTA 관리

```javascript
// 스크롤 위치에 따라 하단 버튼 표시/숨김
window.addEventListener('scroll', () => {
  if (ctaSectionRect.top > window.innerHeight) {
    ctaStickySection.classList.add('visible');
  }
});
```

### 3. 커피챗 링크 동기화

```javascript
// 두 버튼의 링크를 동시에 변경
function setCoffeeLink(url) {
  coffeeLink.href = url;
  coffeeLinkSticky.href = url;
}
```

## 📋 파일 구조

```
pr/
├── index.html          # 메인 파일 (HTML + CSS + JS 통합)
└── README.md          # 이 파일
```

## 🌐 브라우저 지원

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 📞 연락처

커피챗 신청: https://forms.gle/ve5MGttvzWZkqUQw8

## 📝 라이선스

© 2026 이병화. 모든 권리 보유.

---

**마지막 수정**: 2026년 3월 29일
