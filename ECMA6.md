## var, let, const
* ES6를 사용한다면 var 키워드는 사용하지 않는다.
* 재할당이 필요한 변수에는 let을 사용한다.
* 변경이 발생하지 않는(재할당이 필요 없는) 원시 타입과 객체 타입에는 const를 사용한다.
## this 
* [여기가 정리 짱!](https://www.zerocho.com/category/JavaScript/post/5b0645cc7e3e36001bf676eb)
## bind, apply, call 차이
* [여기가 정리 짱!](http://ibrahimovic.tistory.com/29)

## arrow function
* 익명함수로만 사용할 수 있다
* 콜백 함수 정의 시에 this 활용이 쉬워 유용하다. 
* 함수를 구현할때 마다 this를 확인하는 습관이 필요하다
* 사용해선 안될 케이스가 있다 이 부분에 대해 이해관계가 명확하지 않아 아쉽다
  - 메소드
  - 프로토타입
  - 생성자 함수
  - addEventListener 함수의 콜백 함수
