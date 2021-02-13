프론트 개발시
* css파일은 하나로 통합해서 공통으로 사용합니다
* 되도록이면 css파일보다 styled-components를 사용해주세요
* 현재 js파일 하나에 css가 각각 따로 있는데 styled-components로 js파일 하나에 합쳐서 옮겨주세요
* 보여지는부분이나 컴포넌트관련 파일의 경우 파일명을 jsx로 변경해주세요
* 노드버전은 12.14.0버전으로 맞춰주세요
* 인라인스타일은 특수한 상황이 아닌 이상은 사용을 자제해주세요 
* (자체 렌더링시 한번 더 스타일 객체를 생성해서 성능이 저하됩니다)
* Ex) <div style={{marginLeft: ‘80px’}} /> <- 이거가 인라인스타일임
* prettier은 되도록이면 건드리지마세요
* vscode 단축키에 익숙해지면 개발속도가 빨라집니다
* 함수 구현하실 때는 arrow function으로 통합합시다

디자인 툴 - 피그마, 제플린

[이모지](https://fontawesome.com/icons?d=gallery&c=emoji)

require => 노드에서의 모듈     module.exports<br>
import  =>                    export default


#### 단축키(rfce rcc)
#### useRef, useState, useEffect, useMemo, useCallback, useReducer - createContext 
* [react_hook](https://github.com/YuSunjo/react_hook)
* [React TodoList](https://www.youtube.com/playlist?list=PLyjjOwsFAe8J9tqYqO_y7Fr6FTSncZQZI)
* [React- useReducer의 기본구조](https://github.com/YuSunjo/react_hook/tree/645e6732e0f559b863b369b9b5bc17da72bd5932/src/components/useReducerPractice)
* import React from 'react' 
* const {memo} = React;       ==> import React ,{memo} from 'react'
* memo 는 state,props가 바뀔 때만 랜더링 -> 성능 최적화에 필요
* const Try = memo( () => {})    => memo 위치


#### 개발의 일관성 
[자바스크립트 스타일](http://cmlatte.com/cmlatte/blog/2014/12/29/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%8A%A4%ED%83%80%EC%9D%BC-%EA%B0%80%EC%9D%B4%EB%93%9Cnode-js/)
* eslint
* eslint-plugin-import
* eslint-plugin-react
* eslint-plugin-react-hooks


#### redux  --유용한 라이브러리 (immer, faker, shortid, redux-toolkit)
![image](https://user-images.githubusercontent.com/67853463/102707316-38052900-42dd-11eb-860a-57d1036b7feb.png)
