### Express 와의 차이

- 미들웨어 체인의 동작 방식(내부 동작? 코드)

    express : 콜백함수 기반의 체인

    koa : promise 기반의 체인

    → express 는 next 로 미들웨어를 넘어갔을 때 이후의 동작은 다음 미들웨어에서 처리해야한다.

    → koa 는 next를 await 으로 기다린 후 다음 로직에 대한 처리를 해당 미들웨어에서 할 수 있다. full control over the middleware flow! 

- Error handling( 주 장점)

    express : error handle 를 항상 middleware 의 마지막 chain 에서 해야함 

    koa : 하나의 request 에 대한 핸들링을 하나의 middleware 에서 할 수 있으며, 모든 middleware 들이 promise 를 기반으로 작성되었기 때문에 동기, 비동기 로직에 상관없이 await 으로 error 처리를 할 수 있다. 

    → . That means any error thrown in middleware added after the error handling will be caught

    다음 미들웨어에서 일어나는 에러에 대해서 이전 미들웨어에서 처리가 가능하다. (express 에서도 가능하지만 callback 을 통해서 해결해야한다 ) 

    ex) Express  

    ```jsx
    app.use((req, res) => {
      if (req.query.greet !== 'world') {
        throw new Error('can only greet "world"')
      }
      res.status(200)
      res.send(`Hello ${req.query.greet} from Express`)
    })

    // Error handler
    app.use((err, req, res, next) => {
      if (!err) {
        next()
        return
      }
      console.log('Error handler:', err.message)
      res.status(400)
      res.send('Uh-oh: ' + err.message)
    })
    ```

    ex) koa

    ```jsx
    app.use(async (ctx, next) => {
      try {
        await next()
      } catch (err) {
        ctx.status = 400
        ctx.body = `Uh-oh: ${err.message}`
        console.log('Error handler:', err.message)
      }
    })
    app.use(async (ctx) => {
      if (ctx.query.greet !== 'world') {
        throw new Error('can only greet "world"')
      }
      
      console.log('Sending response')
      ctx.status = 200
      ctx.body = `Hello ${ctx.query.greet} from Koa`
    })
    ```

→ Error-handling middleware goes at the top

참고자료 : 

[https://medium.com/netscape/mastering-koa-middleware-f0af6d327a69](https://medium.com/netscape/mastering-koa-middleware-f0af6d327a69)

### Koa framework 장점

- 비교적 가벼운 라이브러리 (600줄 정도의 코드로만 이루어짐 )
- 비교적 최근 만들어졌기 때문에 es6 기반으로 되어있어 async-await 오류를 try-catch 없이 잡아낼 수 있습니다. (Express는 불가능) 또한 콜백 지옥에서 벗어날 수 있습니다..

[https://nodesource.com/blog/Express-Koa-Hapi](https://nodesource.com/blog/Express-Koa-Hapi)

### 단점

express 에 적용되는 미들웨어 library 들에 대한 지원이 안됨..

### Error 에 대한 관리

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/28ffd390-f8a2-4617-92ae-18520487ff9e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/28ffd390-f8a2-4617-92ae-18520487ff9e/Untitled.png)

[https://koajs.com/#ctx-throw-status-msg-properties-](https://koajs.com/#ctx-throw-status-msg-properties-)

## 기초  사용법

### koa의 미들웨어 함수는 두가지 파라미터를 받는다.

- express 의 req, res, next 대신 ctx, next 를 받는다!

```jsx
app.use(ctx => {
	ctx.body = 'Hello Koa';
});
```

이때 ctx 에는 웹 요청과 응답에 대한 정보를 지니고 있다. 

### Router 를 자체적으로 지원하지 않는다.

- 3rd party library koa-router를 사용하자!

```jsx
npm install koa-router
```

[https://backend-intro.vlpt.us/1/04.html](https://backend-intro.vlpt.us/1/04.html)

### 참고하면 좋을 것

- koa

[https://koajs.com/#ctx-throw-status-msg-properties-](https://koajs.com/#ctx-throw-status-msg-properties-)

- typescript with koa
    - [https://medium.com/@masnun/typescript-with-koa-part-1-c4843f16a4ad](https://medium.com/@masnun/typescript-with-koa-part-1-c4843f16a4ad)
    - [https://medium.com/@masnun/typescript-with-koa-part-2-428e82ba4ddb](https://medium.com/@masnun/typescript-with-koa-part-2-428e82ba4ddb)