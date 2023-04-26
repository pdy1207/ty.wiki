Welcome to the Ty wiki 🤝

## static 웹 페이지 기준 설치

1. node.js설치

2. 터미널 `npm install -g typescript`

3. ts파일 생성 후 코드작성

4. tsconfig.json 생성 후 내용 작성 ( 내용은 하단에 정리 )

5. 터미널 켜서 `tsc -w` 입력해두면 자동변환

6. 파일 사용시 당연히 변환된 js파일쓰기


## React 프로젝트에서 Typescript 사용할 경우

 - 이미 있는 React 프로젝트에 설치
      - 단, 불안정하고 에러 많이날것 같으면 yarn 1버전 설치 되어있음 yarn add 혹은 검색을..

        npm install --save typescript @types/node @types/react @types/react-dom @types/jest

 - 그냥 React 프로젝트를 새로 만들거면 

       npx create-react-app my-app --template typescript
       
## Vue 프로젝트에서 Typescript 사용할 경우

      vue add typescript
      
  - 쓰려면?

      <script lang="ts">
  
      </script>
      
 - Vue 프로젝트 내에서도 tsconfig.json 파일 만들어서 설정도 자유롭게 가능함.     
 