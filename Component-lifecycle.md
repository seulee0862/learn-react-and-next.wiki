### Component lifecycle
- Mount: 컴포넌트가 화면에 렌더링 되는 단계이다.
- Update: 컴포넌트가 리렌더 되는 단계이다.
- Unmount: 컴포넌트가 화면에서 제거 되는 단계이다.

### Lifecycle control
- Component lifecycle의 단계별로 제어 하는 것을 말한다.
- useEffect를 사용하여 제어합니다.

mount ex)
```js
  useEffect(() => {
      //제어
  }, []) //아무것도 검사하지 않기 때문에 최초의 mount할때만 실행된다.
```

update ex)
```js
  const isMountRef = useRef(false)

  useEffect(() => {
    if (!isMountRef.current) {
      isMountRef.current = true;
      return;
    }
    //제어
  });
```

unmount ex)
```js
import { useEffect } from "react";

export default function Even() {

    //useEffect의 재호출 또는 Component언마운트시 콜백함수가 실행됩니다.
    useEffect(() => {
        return () => {
            console.log("언마운트")
        }
    }, []); //콜백함수의 재호출기능을 없애기 위해 [] 사용합니다.

    return <div>짝수입니다</div>;
}
```