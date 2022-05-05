## react, TypeScript

```bash
npx create-react-app --template=typescript Major-credit-calculator
```

## eslint

```bash
npm init @eslint/config
```

<img width="850" alt="ㅎㅇ" src="https://user-images.githubusercontent.com/65802921/166914948-ff893032-56b9-4d03-84c0-adf009c12ea1.png">


## eslint + TypeScript

```bash
npm install eslint-config-airbnb-typescript --save-dev
```

## eslintrc.json 변경

```json
{
  "env": {
    "browser": true,
    "es2021": true,
    "jest": true // new
  },
  // "extends": ["plugin:react/recommended", "airbnb"], remove
	"extends": [
		"react-app",
		"react-app/jest",
		"airbnb",
		"airbnb-typescript",
		"plugin:import/typescript"
	] // new
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": "latest",
    "sourceType": "module",
		"project": "./tsconfig.json" // new
  },
  "plugins": ["react", "@typescript-eslint"],
  "rules": {}
}
```

## prettier

```bash
npm install prettier eslint-config-prettier eslint-plugin-prettier --save-dev
```

## eslintrc.json 변경

```json
{
  "env": {
    "browser": true,
    "es2021": true,
    "jest": true
  },
  "extends": [
    "react-app",
    "react-app/jest",
    "airbnb",
    "airbnb-typescript",
    "plugin:import/typescript",
    "plugin:prettier/recommended" // new
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": "latest",
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["react", "@typescript-eslint", "prettier"], // new
  "rules": {
    "prettier/prettier": "error" // new
  }
}
```