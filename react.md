require => 노드에서의 모듈     module.exports<br>
import  =>                    export default


#### 단축키(rfce rcc)
[react_hook](https://github.com/YuSunjo/react_hook)
* import React from 'react' 
* const {memo} = React;       ==> import React ,{memo} from 'react'
* memo 는 state,props가 바뀔 때만 랜더링 -> 성능 최적화에 필요
* const Try = memo( () => {})    => memo 위치