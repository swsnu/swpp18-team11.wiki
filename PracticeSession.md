1. Diagnose your team project. Identify symptoms (code style, wrong design, low
coverage ...) Discuss on how to mitigate symptoms.

<ul>과 <li> 사이에 element를 넣지 않는다
*ngFor는 li element에 넣기


```javascript
if^()^{  
```
소괄호, 중괄호에 space
```javascript
if () {  
} else {  
}

```

이렇게 쓸 것

Typescript: 뒤에 세미콜론 붙이는 쪽으로 consistancy
```javascript
const id: string = this.location.path().substring(7); 대신
private route: ActivatedRoute
   this.id = parseInt(route.snapshot.params[‘id’], 10);
```

2. Mid-presentation demo plans

ppt를 만들 것인가
demo만 보여줘도 충분하지 않을까?
demo scenario를 준비해가는 걸로
User story를 따라서
+ Manager 화면 띄우기

번호판(display)은 태블릿으로 보여주기
모바일로 접근하는 경우
1. 로그인
2. 프랜차이즈 찾기
3. 매장 찾기(지도) - 301, 302동에 store 위치
4. 메뉴 선택
5. 메뉴 + 옵션 조정
6. 장바구니
7. 결제(mock)
8. 마이 오더 페이지
9. alt tab -> 매니징 오더 (티켓을 미리 몇 개 넣어 놓기)
10-a. 매니징 오더 몇 번 보여주기
10-b. 태블릿을 들고 사운드를 보여준다

키오스크로 접근하는 경우
1. 키오스크 계정으로 로그인
2. 메뉴 선택(으로 바로 넘어간다)
 (반응성 - 화면 다르게)
