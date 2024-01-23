### React Hook 이란?

- "낚아채다" 의 의미로 클래스 컴포넌트의 기능을 함수 컴포넌트에서도 사용한다는 의미를 나타냅니다.

### React Hook 특징
- 일반 함수에서 호출할 수 없습니다.
- 컴포넌트 내부또는 또 다른 React Hook(Custom Hook포함)에서 호출 가능합니다.

#### Custom Hook 예시
```js
//함수앞에 use가 사용되야 합니다.
export default function useCustom() {
    const isMountRef = useRef(false);
    //...
  }

  //다른 컴포넌트
  import useCustom from //경로
```

### 클래스 컴포넌트, 함수 컴포넌트의 차이
- 전자는 모든 기능을(useState, useRef...) 사용할 수 있지만 후자는 그렇지 않다
- 또한 전자는 문법이 복잡하고 코드양이 많지만 후자는 그렇지 않다.

