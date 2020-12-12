require => 노드에서의 모듈     module.exports<br>
import  =>                    export default


단축키(rfce rcc) <br>
import React from 'react' <br>
const {memo} = React;       ==> import React ,{memo} from 'react'<br>
memo 는 state,props가 바뀔 때만 랜더링 -> 성능 최적화에 필요<br>
const Try = memo( () => {})    => memo 위치