## POST 써보기

### 목적:

나중에 쿼리 파라미터로 sidoName을 조건별로 보낼거라서 어떤식으로 작동하나 확인하려고 했다.

### 서버쪽 코드:

```jsx
app.post("/city", (req, res) => {
  console.log(req.body);
});
```

### 클라이언트쪽 코드:

```jsx
const body = {
  sidoName: "서울",
};

fetch("http://localhost:3000/city", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(body),
})
```

### 결과:

![image](https://user-images.githubusercontent.com/71004200/111136931-96326700-85c1-11eb-8bce-ec083555c811.png)


body-parser을 쓰지 않으면 undefined라고 뜬다. 

클라이언트 측에서 API post와 put 메소드로 요청시 body를 포함하여 보낼수있다(위의 코드처럼). 이 값을 서버 측에서 받는다고 그대로 사용할 수 있는 것이 아니고 서버 내에서 해석 가능한 형태로 변형해야 사용할 수 있게 된다. API요청에서 받은 body 값을 파싱하는 역할을 수행하는 것이 bodyParser이라고 하는 미들웨어이다.

### body-parser을 사용하려고 하면서 알게 된 소소한 내용:

항상 파싱? parser은 대체 무엇을 의미하나에 대한 자세한 내용은 알고있지 않았다. 그저 데이터를 다른 형태로 바꿔주는? 해석해주는? 이라는 뜻을 갖고있지않을까? 라고 생각하고 넘겼었다.

`parsing`은 가지고있는 데이터를 내가 원하는 형태의 데이터로 '가공'하는 과정이고, 그 과정을 수행하는 모듈 혹은 메소드를 parser이라고 일컫는다.

즉, 내가 모르는 언어를 내가 원하는 언어의 구조로 바꿔주는 일종의 구문 해석기다.  하지만 번역의 역할은 compiler에서 담당한다.

내가 원하는 형식에 맞춰 해석하는 용도이므로 bodyparser말고도 cookieparser 등등 파서의 종류는 엄청 많다.

`npm install body-parser`

참고한 자료대로 body parser을 사용하려고 했다.

하지만 bodyparser에 밑줄이 그어지면서 deprecated(비추천) 라고 한다.. 

왤까? 싶어서 stackoverflow에 검색해봤다.

보니까 express.js에는 이미 빌트인 body parser을 넣었다.

그래서 딱히 body-parser을 import하지 않아도 된다!

**코드:**

```jsx
app.use(express.urlencoded({ extended: true }));
app.use(express.json());
```
이렇게 쓰면 된다!!!
