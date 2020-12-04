2020-12-04

## Node.js 개념😦

- 자바스크립트를 브라우저외에서도 실행하는데 사용되는 자바스크립트 플랫폼
- 노드 이전에는 하나의 애플리케이션을 만들기 위해 두 가지 서로 다른 기술과 패러다임, 라이브러리를 배워야 했었지만, 노드를 사용하면 FE 개발자와 BE 개발자의 경계가 얕아짐
- 노드로 이뤄진 자바스크립트 웹 애플리케이션 스택인 MEAN Stack을 만듬
- MEAN Stack 특징
    - Mongo DB, Express JS, Angular, Node JS로 구성
    - 네가지 모두 오픈소스로 무료로 사용가능
    - JavaScript를 기반
- 자바스크립트 엔진이 빠르며, 비동기 작업을 할 수 있다는 장점
    - 동기작업 : 요청을 보낸 후 응답을 받아야지 다음 동작이 이루어지는 방식
    - 비동기작업 : 요청을 보낸 후 응답과는 상관없이 다음 동작을 할 수 있음

## Express 개념😳

- Node.js 애플리케이션을 위한 빠르고 개방적인 간결한 웹 프레임워크
- Express.js는 Node.js의 핵심 모듈인 http와 Connect 컴포넌트를 기반으로 하는 웹 프레임워크이며, 이러한 컴포넌트를 미들웨어(middleware)라고 하며, 설정보다는 관례(convention over configuration)와 같은 프레임워크의 철학을 지탱하는 주춧돌에 해당한다.

# **미들웨어 다시 좀더 추가**

- Middleware
    - 최종 요청 핸들러 이전의 Express 라우팅 계층에 의해 호출되는 함수이며, 원시 요청과 의도된 최종 라우트 사이의 미들웨어에 위치
    - 양 쪽을 연결하여 데이터를 주고받을 수 있도록 중간에서 매개 역할을 하는 소프트웨어
    - 네트워크를 통해서 연결된 여러 개의 컴퓨터에 있는 많은 프로세스들에게 어떤 서비스를 사용할 수 있도록 하는 소프트웨어
    - 장점
    1. 표준화된 인터페이스 제공 가능
    2. 다양한 환경 지원, 체계가 다른 업무와 상호 연동이 가능
    3. 분산된 업무를 동시에 처리 가능하여 자료의 일관성이 유지
    4. 부하의 분산이 가능

## Express 시작😲

- Node.js가 이미 설치되어있다고 가정하고, 애플리케이션을 보관할 디렉토리를 생성 및 이동

```powershell
# "app"이라는 디렉토리를 생성
$ mkdir app
# "app"디렉토리로 이동
$ cd app

# package.json 파일을 작성
$ npm init

# package.json에 존재하는 패키지들을 install 하기위한 다음과 같은 명령어
$ npm install express --save
# 또는 임시로 install하기 위한 다음과 같은 명령어
$ npm install express
```

- "app" 디렉토리에 app.js라는 파일을 작성한 후 다음의 코드를 추가할 수 있다

```jsx
const express = require('express');
const app = express();

//get 방식으로 접속을 받았을때, 동작하는 방식.
//req는 Request로써 요청객체, res는 Response로써 응답객체
app.get('/', (req, res) =>{
	res.send('Hello World!')
});

//3000번대 포트로 접속하였을때 console.log로 출력할 수 있도록 함
app.listen(3000, () => {
	console.log(`Example app listening at http://localhost:3000`);
});
```

- 상기 app.js를 다음과 같은 코드로 간단하게 만들 수 있다

```powershell
$ npm install express-generator -g

# "app"이라는 이름의 Express 앱을 현재 작업 디렉토리에 생성
$ express --view=pug app # html언어 태그를 다른 언어로 작성할 수 있게 해줌 pug 템플릿 엔진
$ express app # app

# 지정되어있는 port번호로 localhost의 서버를 동작시키는 명령어
$ npm run start
```