### useContext
- React의 Context API를 사용하여 Component Tree에서 전역적으로 데이터를 공유하는 데에 쓰이는 기능입니다.
- 주로 상태 관리를 위해 사용되며, 부모 컴포넌트로부터 데이터를 전달받는 과정에서 중간 단계의 컴포넌트들을 거치지 않고, 특정 컴포넌트 트리에서 필요한 데이터를 직접적으로 접근할 수 있도록 합니다.
- Props 전달 과정에서 중간 노드에게 Props가 전달되는 것을 방지하고, 코드를 간결하게 작성할 수 있도록 도와줍니다.
- Context.Provicer의 자식 컴포넌트만 사용가능 합니다.
- [Props Drilling 방지] (https://www.freecodecamp.org/news/avoid-prop-drilling-in-react/)

### 특징
- Provider를 통해 전달되는 객체는 새롭게 생성되기때문에 memo, useCallback으로 렌더링 최적화가 풀릴 수 있다는점을 주의해야합니다.  
해결 방법으로는 reRendering시에 업데이트 되지 않도록 하는 객체와 그렇지 않은 객체로 분리하여 저장합니다.
ex)
```js

import { createContext } from "react";

export const TodoStateContext = createContext();
export const TodoDispatchContext = createContext();


--- 

 const memoizedDispatches = useMemo(() => {
    return {
      onCreate,
      onUpdate,
      onDelete,
    };
  }, []);

  return (
    <div className="App">
      <Header />
      <TodoStateContext.Provider value={todos}>
        <TodoDispatchContext.Provider value={memoizedDispatches}>
          <TodoEditor />
          <TodoList />
        </TodoDispatchContext.Provider>
      </TodoStateContext.Provider>
    </div>
  );
}
```


<img width="1308" alt="Screenshot 2024-01-25 at 11 59 17 AM" src="https://github.com/seulee0862/learn-react-and-next/assets/84488007/30312cd6-f5b2-42e1-b6d1-15e76dc59ab1">
