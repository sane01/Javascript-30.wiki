day1 키보드의 특정 키를 입력 받아서 이벤트를 처리하는 page.
<kbd> : 
* 키보드 입력을 정의하는 HTML태그
* 태그의 용도를 나태낼 뿐, 그 자체의 기능은 없음
* 대부분의 브라우저에는 다음과 같은 기본 CSS가 적용되어 있음
`kbd {font-family:monospace;}`

data-key or data-? 류를 가지고 있는 element 를 찾을때 
`document.querySelector("div[data-key='${key}']")`
와 같은 방법을 사용할 수 있음