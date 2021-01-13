[import, export 관련 자료](https://devhyun.com/blog/post/4)


* exports.a = 'abc';
* exports.b = 'abcd';
* => 다른 파일에서 const a = require('/경로')  해서 a.a, a.b 쓰던가  const {a,b} = require('/경로')로 구조분해한다. 
* export const a = 'abc' 도 마찬가지

* module.exports = {
 a: 'abc'
 b: 'abcd'
} 
*로 module.exports로 한번에 export해도 된다. 
* => 다른파일에서 const a = require('/path')

* ===> 이런것을 commonJs 라고 한다. 