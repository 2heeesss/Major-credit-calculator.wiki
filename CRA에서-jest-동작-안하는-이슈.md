# 1️⃣ 어쩌다 버그를 마주했는가

<img width="716" alt="스크린샷 2022-05-06 오후 1 40 37" src="https://user-images.githubusercontent.com/65802921/167128819-ed6f17a0-6bd4-4710-bd79-69e2fd8eee01.png">

```json
"scripts": {
		...
    "test": "jest",
		...
  },
```

- GitHub Actions 에 CI를 구축하기 전 `npm run test` 에서 오류 발생

# 2️⃣ 원인은 무엇인가

- Jest는 Babel을 통해 TypeScript를 지원한다.
- 이에 맞는 Babel 설정 안해서 생긴 오류. 즉, Jest가 TypeScript를 해석하지 못해서 발생한 오류라고 판단

# 3️⃣ 어떤 시도를 해보았나

### 1. Babel 통해서

```bash
npm install --save-dev @babel/preset-typescript
```

babel.config.js 파일 생성

```jsx
module.exports = {
  presets: [
    ['@babel/preset-env', {targets: {node: 'current'}}],
    '@babel/preset-typescript',
  ],
};
```

공식문서 그대로 작업했지만 동작하지 않음

### 2. `ts-jest` 를 통해서

```bash
npm install --save-dev ts-jest
```

### 3. `"test": "react-scripts"` 그대로 사용하기

CRA는 jest를 테스트 러너로 사용하므로 `“test: “jest””` 로 바꾸지 않아도 jest환경에서 테스트가 가능하다. 

# 4️⃣ 최종 해결방법

`“test”: “reasct-scripts”` 를 그대로 사용하기로 결정했다.

공식문서에 나와있는 1, 2번 방법 모두 제대로 동작하지 않는다. 

24일 전 release된 `create-react-app` 버전때문인지, 7일 전 release된 `jest` 28버전때문인지 오류가 발생하는 이유는 모르겠다.

---

### refrence

[https://jestjs.io/docs/getting-started#using-typescript](https://jestjs.io/docs/getting-started#using-typescript)