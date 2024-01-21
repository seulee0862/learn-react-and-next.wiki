# React 컴포넌트

React의 UI는 컴포넌트로 구성되어 있으며, 이들은 웹 애플리케이션의 재사용 가능한 구성 요소입니다.

## 컴포넌트의 특징
- **독립성**: 각 컴포넌트는 독립적이며 재사용이 가능합니다.
- **캡슐화**: 컴포넌트는 자체 로직과 렌더링을 갖고 있습니다.
- **조합성**: 복잡한 UI를 간단한 컴포넌트로 나누어 구성할 수 있습니다.

## 컴포넌트의 종류
1. **클래스 컴포넌트**
   - JavaScript 클래스로 정의됩니다.
   - 상태 관리와 생명주기 메소드를 포함할 수 있습니다.
   - 예:
     ```javascript
     class Welcome extends React.Component {
       render() {
         return <h1>Hello, {this.props.name}</h1>;
       }
     }
     ```

2. **함수 컴포넌트**
   - JavaScript 함수로 정의됩니다.
   - Hooks를 사용하여 상태 관리가 가능합니다.
   - 예:
     ```javascript
     function Welcome(props) {
       return <h1>Hello, {props.name}</h1>;
     }
     ```

## 컴포넌트의 사용
- 컴포넌트를 통해 UI를 구성하고, Props를 사용하여 데이터를 전달할 수 있습니다.
- 상태(State)를 사용하여 동적인 데이터를 관리할 수 있습니다.

## 주의사항
- 컴포넌트의 이름은 항상 대문자로 시작해야 합니다.
- JSX를 사용하여 컴포넌트를 렌더링할 수 있습니다.
