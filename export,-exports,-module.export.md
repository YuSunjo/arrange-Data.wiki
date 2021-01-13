[import, export 관련 자료](https://devhyun.com/blog/post/4)


* exports.a = 'abc';
* exports.b = 'abcd';
* => 다른 파일에서 const a = require('/경로')  해서 a.a, a.b 쓰던가  const {a,b} = require('/경로')로 구조분해한다. 

* module.exports = {
 a: 'abc'
 b: 'abcd'
} 
*로 module.exports로 한번에 export해도 된다. 
* => 다른파일에서 const a = require('/path')

------------------------------------------------------------------------------------------------------

* export const a = 'abc' 
* export const b = 'abcd'
* ==> 다른 파일에서 import {a,b} from '/path'

* export default {} 
* ==> 원래는 export 와 module.exports를 같이쓰면 module.exports가 export를 덮어씀 export defalt 쓰면 덮지 않는다. 
* ==> 다른파일에서 import App from '/path'


* ===> 이런것을 commonJs 라고 한다. 

------------------------------------------------------------------

typescript 경우는 특이함   

* module.exports 일 경우 export App 이 아니라 export = App 이런식으로 되어있음...
* ==> import hi = require('/path')    require을 아래처럼 바꿀 수 있다. 
* ==> import * as hi from '/path'     * as  이거 안붙이면 안됨
* import hi from '/path' 로 하고 싶으면 esModuleInterop: true  (안하는게 좋음)

* export default App  => import App from '/path'
* export App => import {App} from '/path'

