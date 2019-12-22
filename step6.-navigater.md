### 1. Web Semantic
- 웹 개발시 표준형식을 잡아주는 태그들
- header → main → footer
- header : Nav
- main : Web Contents
- footer : 부가 정보 삽입

### 2. nav
- Code : `nav.navbar.navbar-expand-md.navbar-dark.bg-black`
    → black은 Bootstrap에서 지원하지 않는 컬러임으로 css로 설정

### 3. Mobile에 적합한 Nav 설정
- Code
```
    <button class="navbar-toggler" data-toggle="collapse" data-target="#myNavbar">
        <span class="navbar-toggler-icon"></span>
    </button> 
```