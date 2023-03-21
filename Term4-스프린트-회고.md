## Term4 (23/03/19 ~ 23/03/21) 회고

### Term4 스프린트 달성한 목표

- MessageCustomPage 및 WriteMessagePage UI 완성
- messageList, messageDetail 컴포넌트 가상 데이터를 통한 UI 및 모달창 기능 구현
- MakeTreePage에서 ShareTreePage로 data 가져와 무한 리렌더링 없이 업데이트 렌더링

### Term4 스프린트 달성하지 못한 목표

- Pagination 완성
- Message Custom  & Message Write 페이지 기능 완성

### 생겼던 이슈와 해결 방안

- ShareTreePage에서 상태 관리에 따른 무한 리렌더링 이슈
- 해결 방안 : 의존성 배열 수정 및 클릭 이벤트가 일어날 때 리렌더링 한 번 적용

### 배운점

- 김세원
    - 컴포넌트를 세분화할 필요성을 배움.
- 신선영
    - DB 구조로는 collection > document > field 뿐일 줄 알았으나, field에 새로운 collection> document > field를 줄 수 있다는 것을 새로이 배움
- 이승언
    - 페이지 라우팅과 컴포넌트를 조합하는 방법을 배우게 됨
- 정용우
    - messageList, messageDetail, messageItem 컴포넌트 모달창 기능을 구현하면서
        - useRef 사용 경험
        - Context API 사용 경험
        - dialog 태그 사용법
        - 텍스트 말 줄임 기능(ellipsis, -webkit-line-clamp 등)
        - 스크롤 커스터마이징 방법
        - picture 태그 & figure 태그 & img 태그 & background-image 속성 선택에 대한 개인적인 기준을 세움
        - 리액트 이벤트 핸들링과 자바스크립트 이벤트 핸들링의 동작 방식에 차이가 있다는 것을 알게됨

### 아쉬웠던 점

- 김세원
    - 구현이 뜻대로 되지 않아서, 계속 진도가 나가지 못하고 있는 것이 아쉬움.
- 신선영
    - 공식 문서에 다 나와있음에도 읽고 해석해 적용하지 못하는 것이 아쉬움에 크게 남음
- 이승언
    - 컴포넌트에 대해 제대로 이해하지 못 하고 있어 한 컴포넌트에 모든 기능을 넣으려고 한 것이 아쉽다
- 정용우
    - 시간이 더 있다면 같은 기능을 새롭게 알게된 더 좋은 방법으로 구현해보고 싶음