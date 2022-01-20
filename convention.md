# Convention

# Naming

### 1. Directory

폴더 이름은 소문자로 된 **한 개의 단어**

그 외 util은 util 폴더에

ex) ./app/src/main/ui

 ./app/src/main/network

 ./app/src/main/data

- 적용 사례
    
    ![스크린샷 2021-12-22 오전 10.37.14.png](Convention%202ac9deba14db435fb83ccde0dd53b307/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-22_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_10.37.14.png)
    

### 2. Class/File

`UpperCamelCase`

ex) *SignInActivity, SignInFragment, ImageUploaderService,ChangePasswordDialog*

3. 약어 사전에 있는 단어는 되도록 약어를 사용합니다.

ex) UserInterface -> UI or Ui

### 3. Resource

`snake_case`

![Untitled](Convention%202ac9deba14db435fb83ccde0dd53b307/Untitled.png)

- Example
    
    ![스크린샷 2021-12-22 오전 10.50.31.png](Convention%202ac9deba14db435fb83ccde0dd53b307/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-22_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_10.50.31.png)
    

### 4. function

`lowerCamelCase`

- 함수 이름은 "동사"로 시작하는 "동사구" 형태를 사용하되, 동사 원형만을 사용
    
    ex) showList, updateContacts
    
- 자주 사용하는 동사는 용법에 맞게 사용
    
    show: Invisible한 것을 Visible하게 바꾸는 동작
    
    check: 어떤 것을 확인한 후 boolean 또는 값으로 반환하는 동작
    
    is: 어떤 것인지 확인한 후 boolean으로 반환하는 동작
    
    has: 어떤것을가지고 있는 확인 후 boolean으로 반환하는 동작
    

### 5. variable

2. 한 단어 내에서는 대소문자 변경 없이 사용합니다.

ex) InVisible -> Invisible, UnSelect  -> Unselect

# 주석 (Comment)

```jsx
class MainActivity : AppCompatActivity() {
	/*
		
	*/
	...
	// 로그인
	private fun signIn(){}
	//
	// 로그인 -> 회원가입 이동
	private fun signInToSignUp(){}
	// 상단 시스템바를 투명하게
  private fun initTransparentSystemBar() {}
}
```

# 코드 문법

(default)Reformatter

# Git Convention (리드미에 복붙 예정)

## Git Flow (조사)

[👀  우아한 형제들 Git Flow](https://techblog.woowahan.com/2553/)

브랜치 전략

- image
    
    ![Untitled](Convention%202ac9deba14db435fb83ccde0dd53b307/Untitled%201.png)
    

[Untitled](https://www.notion.so/7ac4042141214760acf62fabd2a2442c)

## **✅ Commit Message Convention**

- 커밋 메시지 작성법은 [AngularJS Git Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153) 을 기본으로 한다.
- [작성시 참고하면 좋은 글](https://chris.beams.io/posts/git-commit/)

### Type

![스크린샷 2021-12-24 오전 11.28.55.png](Convention%202ac9deba14db435fb83ccde0dd53b307/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-24_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.28.55.png)

- 커밋 메시지 양식

```jsx
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

- `<subject>`의 예시: MainActivity를 만듬)
    
    feat(MainActivity.kt): MainActivity를 만듬.
    
- 커밋은 파일 단위

Example

```jsx
fix: OAuth 통신 버그 수정

OAuth 연결 시 token 만료 문제 해결
viewModel에서 postValue 대신 setValue를 사용

Resolves: #123
See also: #456, #789
```

## Code Review

선택적 리뷰를 진행한다

리뷰가 필요한 코드는 PR을 날린 후 Reviewer를 태그한다

## Pull Request - Angular Commit Convention

1. Pull Request (v)
작업한 브랜치에서 커밋 > 푸시 >
작업한 브랜치 > 마스터 풀리퀘 생성 → 풀리퀘가 올라가고 머지할지말지 확인 후 머지
- PR Title ⇒ 작업한 내용 한문장 요약
- PR Contents ⇒ 작업 내용 설명

![스크린샷 2021-12-28 오전 9.49.38.png](Convention%202ac9deba14db435fb83ccde0dd53b307/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-28_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_9.49.38.png)

---

---

참고

[[안드로이드 / android] 안드로이드 작명법 Naming Conventions](https://tadomstudio.tistory.com/24)