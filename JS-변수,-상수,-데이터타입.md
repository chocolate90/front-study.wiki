### Variable = Mutable data type
* let을 사용한다.
* global scope와 block scope
```
let globalname = 'global name';
{
  let name = 'ellie';
  console.log(name); // ellie
  name = 'hello';
  console.log(name); // hello
  console.log(globalname); // global name
}
console.log(name); // 빈공간
console.log(globalname); // global name

globalname은 {}안에서나 밖에서나 출력이 가능하지만 name은 {} 밖에서는 출력 불가
```
* var를 사용하지 말것
```
console.log(age); // undefined
age = 4;
console.log(age); // 4
var age;

var hosting 어디에 선언했냐에 상관없이 선언을 항상 맨 위로 끌어올림

{
  age = 4;
  var age;
}
console.log(age); // 4

var는 block scope를 무시하고 밖에서도 출력 가능
```

### Constants = Immutable data type
* 한번 할당하면 값이 바뀌지 않는다.
```
const daysInWeek = 7;
console.log(daysInWeek); // 7
const maxNumber = 5;
console.log(maxNumber); // 5
maxNumber = 4;
console.log(maxNumber); // error

Note!
Immutable data types: primitive types, frozen object (i.e. object. freeze())
Mutable data types: all objects by default are mutable in JS

Favor immutable data type always for a few reasons:
- security
- thread safety
- reduce human mistakes
```

### Data types
* Primitive, single item
```
Number

const count = 17;
const size = 17.1;
console.log(`value: ${count}, type: ${typeof count}`); // value: 17, type: number
console.log(`value: ${size}, type: ${typeof size}`); // value: 17.1, type: number

const infinity = 1 / 0; 
const negativeInfinity = -1 / 0; 
const nAn = 'string' / 2;
console.log(infinity); // Infinity
console.log(negativeInfinity); // -Infinity
console.log(nAn); // NaN

String

const char = 'c';
const brendan = 'brendan';
const greeting = 'hello' + brendan;
console.log(`value: ${greeting}, type: ${typeof greeting}`); // value: hellobrendan, type: string
const helloBob = `hi ${brendan}!`

Template Literals (String) = `${}`

console.log(`value: ${helloBob}, type: ${typeof helloBob}`); // value: hi brendan!, type: string
console.log('value: ' + helloBob + ', ' + 'type: ' + typeof helloBob); // value: hi brendan!, type: string

`${}`를 사용하면 번거롭게 타이핑 하지 않고 더 편리하게 코드를 작성할 수 있다.

Boolean
False : 0, null, undefined, NaN, ''
true : any other value

const canRead = true;
const test = 3 < 1; // false
console.log(`value: ${canRead}, type: ${typeof canRead}`); // value: true, type: boolean
console.log(`value: ${test}, type: ${typeof test}`); // value: false, type: boolean

Null

let nothing = null;
console.log(`value: ${nothing}, type: ${typeof nothing}`); // value: null, type: object

텅텅 비어있는 아무것도 아닌 값

Undefined

let x;
console.log(`value: ${x}, type: ${typeof x}`); // value: undefined, type: undefined

변수 선언은 되었지만 값이 지정되어 있지 않음

Symbol

고유한 식별자가 필요할 때 사용

const symbol1 = Symbol('id');
const symbol2 = Symbol('id');
console.log(symbol1 === symbol2); // false

동일한 Symbol을 만들고 싶을 땐 .for를 사용

const gsymbol1 = Symbol.for('id');
const gsymbol2 = Symbol.for('id');
console.log(gsymbol1 === gsymbol2); // true

Symbol을 출력할 땐 .description을 사용

console.log(`value: ${symbol1.description}, type: ${typeof symbol1}`); // value: id, type: symbol

Dynamic Typing: Dynamically Typed Language
JS는 역동적으로 변할 수 있는 변수 타입때문에 런타임 오류가 잘 날 수 있음

let text = 'hello';
console.log(text.charAt(0)); // h
console.log(`value: ${text}, type: ${typeof text}`); // value: hello, type: string
text = 1;
console.log(`value: ${text}, type: ${typeof text}`); // value: 1, type: number
text = '7' + 5;
console.log(`value: ${text}, type: ${typeof text}`); // value: 75, type: string
text= '8' / '2';
console.log(`value: ${text}, type: ${typeof text}`); // value: 4, type: number
console.log(text.charAt(0)); // text는 number type이기 때문에 오류
```
* Object
```
const ellie = {name: 'ellie', age: 20}; 
console.log(ellie); // {name: "ellie", age: 20}

Object로 설정한 값(ellie)는 바꿀 수 없지만 그 안의 변수는 변경 가능

ellie.age = 17;
console.log(ellie); // {name: "ellie", age: 17}
```