# TypeScript?

- JavaScript + Type문법 => JavaScript Superset

# 쓰는 이유

ex )

```
5 - '3'
원래는 숫자 - 숫자만 가능하지만
JS는 알아서 숫자로 바꿔줌
(프로젝트 크면 단점임)

코드 길게 짤땐 자유도 & 유연성은 오히려 쓰레기

=== 이러한 현상이 Dynamic Typing 기능
```

- TypeScript는 타입 **엄격히 검사**

- TypeScript는 에러 퀄리티가 좋다. ex) 오타교정, 타입 등

- 코드 에디터 부가기능 역할로 봐도 무방.

# 설치는?

```
현재는 static 웹 페이지 개발 가정입니다.
React / Vue 설치는 👇 하단 명시
```

1. node.js 설치
2. **npm install -g typescript**
3. 어쩌구.ts 파일 생성 후 코드작성
4. **tsconfig.json** 생성 후 내용 작성

```
{
    "compilerOptions": {
        "target" : "es5",
        "module" : "commonjs",
    }
}

- 'target'은 타입스크립트파일을 어떤 버전의 자바스크립트로 바꿔줄지 정하는 부분
    - 신버전을 원하면 es2016, esnext 이런 것도 입력 가능


- 'module'은 자바스크립트 파일간 import 문법을 구현할 때 어떤 문법을 쓸지 정하는 곳
    - commonjs는 require 문법
    - es2015, esnext는 import 문법

- 어느정도 IE 호환성을 원하시면 es5, commonjs가 국룰

```

- 추가로 넣을만한 것들

```
{
    "compilerOptions": {
        "target": "es5",
        "module": "commonjs",
        "noImplicitAny": true,
        "strictNullChecks": true
    }
}

- noImplicitAny는 any라는 타입이 의도치않게 발생할 경우 에러를 띄워주는 설정

- strictNullChecks는 null, undefined 타입에 이상한 조작하면 에러를 띄우는 설정
```

# tsconfig에 들어갈 기타 항목들

### [전체링크](https://www.typescriptlang.org/tsconfig)

```
{
 "compilerOptions": {

  "target": "es5", // 'es3', 'es5', 'es2015', 'es2016', 'es2017','es2018', 'esnext' 가능
  "module": "commonjs", //무슨 import 문법 쓸건지 'commonjs', 'amd', 'es2015', 'esnext'
  "allowJs": true, // js 파일들 ts에서 import해서 쓸 수 있는지
  "checkJs": true, // 일반 js 파일에서도 에러체크 여부
  "jsx": "preserve", // tsx 파일을 jsx로 어떻게 컴파일할 것인지 'preserve', 'react-native', 'react'
  "declaration": true, //컴파일시 .d.ts 파일도 자동으로 함께생성 (현재쓰는 모든 타입이 정의된 파일)
  "outFile": "./", //모든 ts파일을 js파일 하나로 컴파일해줌 (module이 none, amd, system일 때만 가능)
  "outDir": "./", //js파일 아웃풋 경로바꾸기
  "rootDir": "./", //루트경로 바꾸기 (js 파일 아웃풋 경로에 영향줌)
  "removeComments": true, //컴파일시 주석제거

  "strict": true, //strict 관련, noimplicit 어쩌구 관련 모드 전부 켜기
  "noImplicitAny": true, //any타입 금지 여부
  "strictNullChecks": true, //null, undefined 타입에 이상한 짓 할시 에러내기
  "strictFunctionTypes": true, //함수파라미터 타입체크 강하게
  "strictPropertyInitialization": true, //class constructor 작성시 타입체크 강하게
  "noImplicitThis": true, //this 키워드가 any 타입일 경우 에러내기
  "alwaysStrict": true, //자바스크립트 "use strict" 모드 켜기

  "noUnusedLocals": true, //쓰지않는 지역변수 있으면 에러내기
  "noUnusedParameters": true, //쓰지않는 파라미터 있으면 에러내기
  "noImplicitReturns": true, //함수에서 return 빼먹으면 에러내기
  "noFallthroughCasesInSwitch": true, //switch문 이상하면 에러내기
 }
}
```

# 당연히 ts 파일을 js로 변환해야함

**_터미널 -> tsc -w 입력하면 자동변환_**

```
요런걸 컴파일한다 -> tsconfig.json
컴파일시 옵션설정 가능!
```