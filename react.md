require => 노드에서의 모듈     module.exports<br>
import  =>                    export default


#### 단축키(rfce rcc)
#### useRef, useState, useEffect, useMemo, useCallback, useReducer - createContext 
* [react_hook](https://github.com/YuSunjo/react_hook)
* [React TodoList](https://www.youtube.com/playlist?list=PLyjjOwsFAe8J9tqYqO_y7Fr6FTSncZQZI)
* import React from 'react' 
* const {memo} = React;       ==> import React ,{memo} from 'react'
* memo 는 state,props가 바뀔 때만 랜더링 -> 성능 최적화에 필요
* const Try = memo( () => {})    => memo 위치