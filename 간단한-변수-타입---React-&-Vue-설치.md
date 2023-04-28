# 간단한 변수 타입지정

```
let 이름: string = "kim";
let 이름2: string[] = ["kim", "park"];
let 이름3: { name?: string } = { name: "kim" }; // name 속성은 옵션이에요
```

# 다양한 타입 | 타입을 변수에 담아서 쓰는? |

- Union type

```
let 나이: string | number = "20";
문자 혹은 나이 들어갈수있어요
```

- Type alias

```
type MyType = string | number;
let 테스트: MyType = 123;

function 함수(x: number): number {
  return x * 2;
}
// 본 함수는 파라미터로 number, return 값으로 number
```

# array에 쓸 수 있는 tuple 타입

```
type Member = [number,boolean];
let john:Member = [123,true];
```

# object에 타입지정 속성이 너무많아요? | class 타입

```
type Member2 = {
  [key: string]: String; // 글자로 된 모든 object 속성의 타입은 : string
};
let add: Member2 = { name: "kim" };
```

```
class User {
  name: String;
  constructor(name: String) {
    this.name = name;
  }
}
```

# React 에서 TypeScript?

### 이미 있는 React 프로젝트에 설치

```
npm install --save typescript @types/node @types/react @types/react-dom @types/jest

단...
뭔가 많아서 불안정하고 에러도 많이날 것 같음

yarn 1버전이 설치되어있으면 yarn add라는 명령어 혹은

그냥 애초에 처음부터 Typescript 적용된 React 프로젝트를 생성할 수도 있습니다.
```

### 그냥 React 프로젝트를 새로 만들거면

```
npx create-react-app my-app --template typescript
```

## Vue 에서 TypeScript?

```
vue add typescript

<script lang="ts">

</script>
```
