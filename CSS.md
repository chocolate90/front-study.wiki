# CSS란
Cascading Style Sheets의 약자로 문서의 스타일을 꾸밀 때 사용하는 스타일 시트 언어이다.

### CSS의 Selectors
* universal  *  모든 태그에 적용
* type  tag  선택한 태그를 사용 ex} div를 쓰면 div를 골라낸다.
* id   #id  #을 사용하여 해당하는 id만 골라낸다.
* class   .class   .를 사용하여 해당하는 class만 골라낸다.
* state   :  태그옆에 : 붙여 사용한다. 상태를 명시할 때 사용
* attribute   Selector[attribute]   지정된 속성을 갖는 요소들을 골라낸다.

### CSS의 박스
* padding : 컨텐츠 안에 들어가는 간격
```
top, right, bottom, left로 사용이 가능하고 위 아래 양 옆으로 구분해서 사용할 수 있다.
padding: 5px 5px 5px 5px;
padding: 5px 0px;
padding: 0px 5px;
``` 
* margin : 컨텐츠 밖에 들어가는 간격 padding이랑 똑같이 사용 가능
* border : 테두리
```
border-width: 3px;
border-style: dashed;
border-color: pink;

border: 3px solid pink;
``` 

### CSS의 Display
* inline : 물건 자체만을 꾸며주며 지정한 값을 무시하고 물건의 크기에 맞춰 크기가 변한다.
* inline-block: 한줄에 여러개 배치가 가능한 특별한 상자.
* block: 한줄에 하나만 배치가 가능한 상자.

### CSS의 Position
* static: 기본값
* relative: 기본값에서 변경
* absolute: 가까이에 있는 상자에서 변경
* fixed: 페이지 상에서 포지션 변경
* sticky: 스크롤링을 해도 그 자리에 고정되어 나타남

### Flexbox의 Container
```
display: flex; flexbox로 만듬
flex-direction: row(왼>오) row-reverse(반대) column(위>아래) column-reverse(반대)

flex-wrap: nowrap(기본값, 한줄에 붙어있음) wrap(한줄에 꽉 차면 다음라인으로 내려감) 
           wrap-reverse(반대)

flex-flow: direction + wrap ex) flex-flow: column wrap;

justify-content(중심축): flex-start(왼), flex-end(오), center(중앙)
                 space-between(중간에만 간격), space-around(테두리 만큼 간격), space-evenly(똑같은 간격)

align-items(반대축): center(중앙), flex-start(위), flex-end(아래), baseline(텍스트가 동일하게 위치)

align-content(반대축): justify-content의 모든 속성값을 사용 가능 justify-content와 다르게 반대축에서 배치
```

### Flexbox의 Item
```
order: 순서변경

flex-grow: 1 페이지 크기에 따라 사이즈 변경

flex-shrink: 1 페이지가 작아질 때 사이즈 변경

flex-basis: 60% container에 따라 지정한 만큼 사이즈 변경

alige-self: item 하나만 지정하여 변경 가능
```