- jest는 jsdom을 기본으로 사용한다. 
- 하지만 mongoose의 경우 jsdom 대신 node환경에서의 테스트를 추천한다.
- 따라서 jest.config.js 파일에서 설정을 한다. 
```js
module.exports = {
  testEnvironment: 'node'
}
```
--- 

[mongoose docs](https://mongoosejs.com/docs/jest.html)