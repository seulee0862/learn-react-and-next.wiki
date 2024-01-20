### Virtual DOM 이해를 위한 선행 개념

1. **웹 브라우저 렌더링 과정**
   - HTML, CSS 입력
   - DOM, CSSOM 생성
   - 렌더 트리 형성
   - 레이아웃(Reflow) 처리
   - 페인팅(Painting)

2. **웹 브라우저 화면 업데이트 과정**
   - 자바스크립트에 의한 DOM, CSSOM 수정
   - 렌더링 과정 반복

### 성능 저하 문제
- Reflow 및 Repainting 과정에 높은 연산 비용
- 연속적인 수정 시 성능 저하 발생

### Virtual DOM 해결 방안
- 변경 사항 모아두기
- 최종 상태만 실제 DOM에 반영
- Reflow, Repainting 최소화

---

## 참고자료 
<img width="1358" alt="Screenshot 2024-01-20 at 8 09 53 PM" src="https://github.com/seulee0862/learn-react-and-next/assets/84488007/836451ee-5e06-40e8-aa77-3e06eca0043d">
<img width="1364" alt="Screenshot 2024-01-20 at 8 12 12 PM" src="https://github.com/seulee0862/learn-react-and-next/assets/84488007/55c3827e-07ba-4ee9-ac3b-7a3b49a9885e">
<img width="891" alt="Screenshot 2024-01-20 at 8 15 24 PM" src="https://github.com/seulee0862/learn-react-and-next/assets/84488007/95fecbbf-de52-4978-b2a8-1a296996ccfc">
