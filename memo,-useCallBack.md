## memo
- Higher Order Component입니다. [HOC란?](https://ko.legacy.reactjs.org/docs/higher-order-components.html)
- props의 변경이 있을 때만 컴포넌트를 리렌더링하도록 합니다.
- 주로 성능 최적화를 위해 사용되며, props가 변경되지 않으면 이전 렌더링 결과를 재사용합니다.

## useMemo
- momo와 동일한 기능을 갖고있지만 React Hook 기이게 함수형 Component에서만 사용가능합니다.

## useCallback
- 함수를 메모이제이션하는 React Hook입니다. 
- 자식 컴포넌트에 함수를 props로 전달할 때 함수의 로직이 변하지 않더라도 주소의 값이 새롭게 부여되기때문에 <br/>컴포넌트가 리렌더링될 때마다 함수가 새로 생성되는 것을 방지하기 위해 사용됩니다.  
