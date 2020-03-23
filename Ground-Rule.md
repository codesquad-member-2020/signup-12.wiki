# 정규 시간

1. 페어 작업 시간 : 클래스별로 시간을 정해서 진행한다.
2. 데일리 스크럼 시간 : 
    - 오전 (11:00) 오후 (18:00)
    - 행아웃으로 진행사항 문제 등 공유

# 커밋 컨벤션 가이드

### [**Header] Commit Type**

- feat : 새로운 기능 추가
- refactor : 코드 리팩토링

### [**Header] Subject**

변경된 내용 요약

### [**Body]**

- 변경된 파일명 : 메소드명
    - 변경된 내용 상세

### [**Footer]**

- associate with #이슈번호
```
    Commit Type : Subject
    
    Body
    
    Footer
```
```
    feat : index page 구현
    
    - index.java : returnIndex()
        - return 값으로 /resource/index.html 전달
    
    associate with #1
```
# 브랜치 관리규칙

1. master 브랜치는 완성된 기능만 있어야 한다.
2. dev 브랜치는 개발 시 완성된 기능만 있어야 한다.
3. 작업은 dev 브랜치에서 브랜치를 생성하여 진행한다.
    - FORM : feature/class-myfeature
    - 예시) feature/be-login, feature/fe-logout, feature/iOS-logout
    - [https://gmlwjd9405.github.io/2018/05/12/how-to-collaborate-on-GitHub-3.html](https://gmlwjd9405.github.io/2018/05/12/how-to-collaborate-on-GitHub-3.html)
4. 작업 브랜치로 push 하면서 작업을 진행한다. 
    - 작업 브랜치에서 기능 구현이 마무리되면 dev에 PR을 보낸다.
    - dev PR merge는 각 클래스별로 진행한다.