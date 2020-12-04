- Express란 Node.js 웹 애플리케이션 프레임워크로, 자유롭게 HTTP 유틸리티 메소드 및 미들웨어를 쉽고 빠르게 사용할 수 있다. 즉, 서버를 만들어주는 프레임워크이다.

# 라우팅

- 라우팅은 어떤 경로(URI) 및 특정한 HTTP 요청 메소드(GET, POST)인 특정 엔드포인트에 대한 클라이언트 요청에 애플리케이션이 응답하는 방법을 결정하는 과정을 말한다.
- 정의 → app.METHOD(PATH, HANDLER)
- PATH : 서버에서의 경로, HANDLER : 라우트가 일치할 경우, 실행되는 함수

```jsx
app.get('/', (req, res) => {
	res.send('Hello World!');
});

app.post('/', (req, res) => {
  res.send('Got a POST request');
});

// 위 두개의 라우트는 서로 다른 경로이다.
```

# 정적 파일

- 이미지, CSS, JS 파일과 같은 정적 파일을 제공하려면 express.static 함수를 사용하면 쉽게 제공할 수 있다.

# 미들웨어

- 미들웨어는 클라이언트에서 요청을 하면, 그 요청을 보내기 위해 응답하려는 중간 함수들을 말한다. 즉, 거쳐가는 함수들

```jsx
const midlleWareFunction(req, res, next) => {
  console.log('A함수');
  next();
}
app.get('/join', midlleWareFunction, (req, res) => {
 // console.log('B함수');
});

// GET 요청, '/' 경로로 왔을 경우, midlleWareFunction(A함수)을 먼저 거치고 난 다음, 
// B함수가 실행된다.
```

- next : 그 다음의 미들웨어 함수를 나타낸다.
- **app.use('/') 과 app.get('/')의 차이** → app.use('/')는 모든 요청에 대해 동작(get, post 등)하지만, app.get('/')은 get 요청에 대해서만 동작한다.

## 미들웨어 종류

- **애플리케이션 미들웨어**

```jsx
var app = express();

**// 서버에 요청을 할 때마다 무조건 실행** 
app.use(function (req, res, next) {
  console.log('Time:', Date.now());
  next();
});

**// /user/:id 경로에 마운트되는 미들웨어 함수.**
app.use('/user/:id', function (req, res, next) {
  console.log('Request Type:', req.method);
  next();
});
```

```jsx
app.get('/user/:id', function (req, res, next) {
  console.log('ID:', req.params.id);
  next();
}, function (req, res, next) {
		next();
});

**// 얘는 실행안된다. 왜냐하면 위에서 실행됐기 때문에
// 실행되게 하기 위해서는 위 소스를 수정해야 한다!**
app.get('/user/:id', function (req, res, next) {
  res.end(req.params.id);
});
```

- **라우터 레벨 미들웨어 → 기능별로 나눌 수 있다는 장점!**

```jsx
// app.js
const app = express();
app.get("/user/a", (res, req) => {...});
app.get("/user/b", (res, req) => {...});
app.get("/user/c", (res, req) => {...});
app.get("/user/d", (res, req) => {...});
```

```jsx
// user.js
const router = express.Router();

router.get('/a', (res, req) => {...});
router.get('/b', (res, req) => {...});
router.get('/c', (res, req) => {...});
router.get('/d', (res, req) => {...});

module.exports = router;

// app.js
const userRouter = require('/user.js');

const app = express();

app.get('/user', userRouter);
```

→ app.js에서 4줄로 작성한 라우트들을 따로 파일로 만들어서 관리한 뒤, 1줄로 요약해서 사용

→ 장점 : 기능별로 역할을 나눌 수 있어서 보기 편함

# 템플릿 엔진

- express는 HTML보다 더 좋은 성능을 가지만 템플릿 엔진을 제공한다.

```html
<html>
	<head></head>
	<body>
		<h1> 안녕 </h1>
  </body>
</html>
```

```html
html
  head
  body
    h1= '안녕'

// pug 템플릿 엔진
```