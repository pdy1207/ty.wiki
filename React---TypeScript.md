## React + TypeScript

### 요약

1. 변수 , 함수 만들 때 타입지정하면 끝
2. 이상한 타입도 몇개알아야 끝

```
npx create-react-app 프로젝트명 --template typescript
```

- 기존프로젝트에 추가 (별로 추천안함)
- 새로 만드는게 더 안전하기 때문에...

```
npm install --save typescript @types/node @types/react @types/react-dom @types/jest
```

JSX 문법을 쓰는 파일은 .tsx

일반 파일은 .ts

1. 일반변수,함수 만들때 타입지정 잘하면됨

2. jsx 표현하는 타입있음

3. component 만들 때 타입지정

- 함수타입지정은 파라미터 & return 값

4. component props 타입지정

function Profile(props: { name: string }): JSX.Element { 너무 길면 type alias

5. react에서는 props잘못 전달해서 에러가 잦다.

6. useState 타입지정 <- 자동으로 됭당 (알아서해준당)

7. 근데 string | number 타입을? 굳이...

```
let [user, setUser] = useState<string | number>("park");
```

8. 나머지는 나도 모르겠다 검색하자!

### 갑분싸 React Redux 정리하자면

1. 모든 컴포넌트가 state공유 가능

2. 수정방법을 파일 한곳에 정의해둠


```
사실 이 부분에 관해서는 내가 했던 commit log 라던지 비교하면서 보는걸 추천..!! 
```