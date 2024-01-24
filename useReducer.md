### useReducer
- useReducer는 useState와 유사하게 상태(state)를 관리하는 React Hook입니다.  
 하지만, useReducer는 복잡한 상태 로직을 컴포넌트 외부로 분리할 수 있게 해주는 특징이 있습니다.  
이는 주로 상태 업데이트 로직이 복잡하거나, 같은 로직을 여러 컴포넌트에서 재사용할 필요가 있을 때 유용합니다.

사용예시
```js
import { useReducer } from 'react';

// 상태 업데이트 로직을 외부 함수로 분리
function reducer(state, action) {
    switch (action.type) {
        case "DECREASE":
            return state - action.data;
        case "INCREASE":
            return state + action.data;
        default:
            return state;
    }
}

export default function Counter() {
    // useReducer 사용하여 상태 관리
    const [count, dispatch] = useReducer(reducer, 0);

    return (
        <div>
            <h4>{count}</h4>
            <div>
                <button onClick={() => dispatch({ type: "DECREASE", data: 1 })}>-</button>
                <button onClick={() => dispatch({ type: "INCREASE", data: 1 })}>+</button>
            </div>
        </div>
    );
}

```