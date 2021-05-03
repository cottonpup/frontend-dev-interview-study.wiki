## 문서 형식(Doctype)

HTML Doctype(DTD)은 최상단에 적는 문서 형식 지시 자이다. 간단히 말해 브라우저에게 로드 할 웹문서가 따르고 있는 HTML 버전과 타입을 알려주는 것이다. DTD를 반드시 선언해야 하는 이유는 생략하게 되면, 렌더링 모드가 달라져 웹문서가 제대로 로드되지 않을 수 있기 때문이다. 또한 어떻게 선언하느냐에 따라 타 버전에서 정상적으로 작동해야 할 문법이 다르게 동작하거나 오류로 인식된다. 구버전 같은 경우 W3C 메타 링크를 항상 함께 적어주어야 했지만, HTML5부터 간소화되어 생략된 형태를 쓸 수 있게 되었다.

## XML, HTML의 차이점

HTML5는 XHTML 1.0 이전 버전의 '느슨함'을 지향한다고 말할 수 있다. 클로징 태그를 선택적으로 사용해 더 적은 코드를 사용할 수 있게 되었고, 대소문자 모두 사용이 가능하다. 컨텐트를 보여주고, 인터랙티브한 사용을 위한 기능이 많이 업데이트되었다. W3C에서 개발된 XHTML은 Extensible HyperText Markup Language로, XML 호환을 염두에 두고 만든 HTML 확장 버전이다. 그러다 보니 소문자만 사용해야 하고, 클로징 태그가 반드시 필요하다는 식의 엄격한 룰을 지향한다. 따라서 HTML에서 무시될 에러들을 잡아내고 잘 구조화된 포맷을 사용하므로 웹 브라우저에서 빠르게 파싱 될 수 있다는 장점이 있다.

## 정리 링크

[cottonpup](https://www.notion.so/bluberrie06/HTML-Doctype-HTML-XHTML-2385d772c4e94c3c90eb160c635c6a8c)

[hannah26hannah](https://uiyoji-journal.tistory.com/94)

## 참고할 자료

[WHATWG HTML vs XML syntax](https://html.spec.whatwg.org/#html-vs-xhtml)

[WHATWG DOCTYPE](https://html.spec.whatwg.org/multipage/syntax.html#the-doctype)