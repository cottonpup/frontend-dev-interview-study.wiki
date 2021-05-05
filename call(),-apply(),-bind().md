## `call()`, `apply()`
`call()`과 `apply()`는 명시적으로 `this` 컨텍스트를 바인딩해주는 메소드이다. 이는 첫 번째 파라미터의 value를 통해 바인딩한다. 두 메서드 모두 두 번째 파라미터의 value로 실제로 전달하고자 하는 인수를 받는데, `apply()`는 값을 배열로 전달하고, `call()`은 일일이 나열해 전달한다는 차이점이 있다. 

## `bind()`
`bind()`는 따로 함수를 호출하지 않으므로, 즉 즉시 실행되지 않으므로 명시적으로 호출을 해주는 과정이 필요하다. 이때에는 바운드 된 함수가 리턴되어 호출된다. `bind()`의 첫 번째 파라미터 역시 `this` 컨텍스트를 부여해주기 위해 사용된다. 

## 정리 링크
- [hannah26hannah](https://uiyoji-journal.tistory.com/97)
- [cottonpup]()

## 참고 자료
- [Practical application of .apply(), .call(), and .bind()](https://forum.freecodecamp.org/t/practical-application-of-apply-call-and-bind/211149/2)
- [arrow function](https://ko.javascript.info/arrow-functions)