# Blog project for React practice


### useState
* useState는 상태를 관리하는 react 내장 함수  
\- useState를 사용 시 "**데이터가 들어있는 변수**", "**데이터를 변경할 수 있는 함수**"를 가지는 배열이 return 된다.  
\- useState에서 제공되는 데이터 변경 함수를 통해 데이터를 변경 시 **재 렌더링**이 일어나서 변경된 데이터가 반영된다.  
\- useState 함수로 부터 반환되는 값과 함수를 받기위해 `let [data, setData] = useState(0);`처럼 `let [data, setData]`를 사용하는데 이것은 ES6의 Distructuring에 의해 분해된 것이다.  

**예제**  
```JavaScript
let [titles, setTitles] = useState(["서울시 맛집 정보", "경기도 맛집 정보", "대구 맛집 정보"]);  
let firstTitle = titles[0];  
let newTitles = [...titles];  // ... spread operator를 이용 deepcopy state데이터는 immutable 해야하기 때문
newTitles[0] = "부산 맛집 정보";  
setTitles(newTitles);
```