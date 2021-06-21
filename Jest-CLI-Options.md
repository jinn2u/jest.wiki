## package.json

```json
  "scripts": {
    "test": "cross-env NODE_ENV=test jest --detectOpenHandles --forceExit",
    "test-watch": "jest --watch"
  },
```
### --detectOpenHandles --forceExit

- 테스트완료 후 비동기 작업의 종료가 안되는 경우가 있다. 이런 경우에는 --detetectOpenHandles 옵션을 통해 현재 동작중인 비동기 작업을 확인할 수 있다.
- --forceExit 옵션을 통해 현재 동작중인 작업을 강제 종료한다.
- 성능 저하가 있으므로 디버깅시에만 사용하도록한다.

<br/>

![image](https://user-images.githubusercontent.com/70435257/122692514-7e2d4c00-d270-11eb-8431-661813406071.png)

### cross-env 

cross-env를 통해 env의 상황을 운영체제에 상관없이 동일하게 주입할 수 있다.

---

## server.js

```js
if(process.env.NODE_ENV !== 'test') {
  mongoose.connect(process.env.MONGO_URI,{
    useNewUrlParser: true,
    useUnifiedTopology: true 
  })
    .then(()=> console.log(`MongoDB Connected...`))
    .catch(e=>console.log(e))
}
...
if(process.env.NODE_ENV !== 'test') {
  app.listen(PORT,()=>console.log(`server is running on http://localhost:${PORT}`))
}

```

## integrationTest file

```js
  beforeAll(async () => {
    await mongoose.connect(process.env.MONGO_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true
    }) 
    .then(()=> console.log(`MongoDB Connected...`))
    .catch((e)=> console.error(e))
   
  }) 
  afterAll(async()=>{
    await mongoose.disconnect()
  })
```



[jest cli docs](https://jestjs.io/docs/cli#detectopenhandles)