<details>
<summary>1. 소스코드에서 테스트코드구현의 주요 대상은 무엇일까?</summary>

> 참고
> - [[Testing] 1. 프론트엔드, 무엇을 테스트 할 것인가](https://jbee.io/react/testing-1-react-testing/)
> - [TDD로 프론트엔드 개발 날로 먹기
](https://medium.com/pplink/tdd%EB%A1%9C-%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C-%EA%B0%9C%EB%B0%9C-%EB%82%A0%EB%A1%9C-%EB%A8%B9%EA%B8%B0-a95e428d929)
> - [실용적인 리액트 테스트 전략](https://velog.io/@sdong001/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%EB%A6%AC%EC%95%A1%ED%8A%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%84%EB%9E%B5)
> - [테스트에 대한 고민-테스트 코드 작성 1](https://velog.io/@city7310/%EB%B0%B1%EC%97%94%EB%93%9C%EA%B0%80-%EC%9D%B4%EC%A0%95%EB%8F%84%EB%8A%94-%ED%95%B4%EC%A4%98%EC%95%BC-%ED%95%A8-16.-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EB%AF%BC-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%9E%91%EC%84%B1-1)


#### 테스트코드의 대상으로 여겨지기 쉬운 것들
- 컴포넌트
- props
- 이벤트

#### 이상적인 테스트코드의 대상
- 비즈니스 로직

#### 왜 테스트 코드는 비즈니스 로직에 집중해야 하는가?

- UI를 테스트 하는 경우, UI의 외부 함수(들) 의존도로 인해 테스트 실패(fail, error) 시 추론되는 버그 요인을 명료하게 알 수 없다. 반면 비즈니스 로직을 구성하는 함수 자체를 테스트하면 외부 요인이라는 선택지가 하나 제거되고, 빠르게 버그의 요인을 찾아내고 수정할 수 있다.

- 세부적인 구현 사항까지 테스트를 하는 경우 비용은 높아지고 생산성은 낮아지며, 코드에 대한 유지보수 뿐만 아니라 테스트에 대한 유지보수까지 신경써야 하는 상황이 발생한다. 한편, 소프트웨어 아키텍처 관점에서 UI는 부차적이다. 반면에 데이터와 논리는 필수적이다. 이들은 소프트웨어의 실질적인 고유성과 기능을 결정한다.

- 그러므로 테스트 코드의 대상은 UI보다 비즈니스 로직이 우선 되어야 경제적이다.  


#### 그렇다면, 실용적인 리액트 테스트 전략은 뭘까?

1. 상태관리 로직에 대한 테스트 (Custom Hooks or Redux, Action, Reducer...)
2. Storybook과 Cypress를 이용한 컴포넌트 테스트
3. Cypress를 이용한 사용자 시나리오 기반의 E2E 테스트

</details>

<details> 
<summary>2. Redux </summary>

## Redux 개념
- facebook 에서 만든 JavaScript 상태 관리 라이브러리
- 컴포넌트의 상태 관련 로직을 분리하여 효율적으로 관리할 수 있다.
- 스토어를 통해 컴포넌트에 원하는 상태값과 함수를 직접 주입할 수 있다.
- 스토어에서 모든 상태 관리가 일어난다.
- 상태에 어떤 변화를 발생시킬 때 액션을 스토어에 전달 (액션을 전달하는 과정: 디스패치)
- 스토어가 액션을 받으면 리듀서가 전달받은 액션 기반으로 상태를 어떻게 변경시킬지 정한다.
- 액션을 처리하면 새 상태를 스토어에 저장한다.

### keyword

1. **`액션`**
    - 상태에 변화가 필요할 때 액션을 발생
    - type 필드를 필수로 가져야 한다.
    - 객체 형태
    - 액션이 실행되고 끝나면 type을 반환하고 리듀서로 전달된다.

    ```jsx
    {
      type: "ADD_TODO",
      data: {
        id: 0,
        text: "리덕스 배우기"
      }
    }
    {
      type: "CHANGE_INPUT",
      text: "안ㄴ"
    }
    ```

2. **`액션 생성함수`** (Action Creator)
    - 액션을 만드는 함수
    - 파라미터를 받아와 액션 객체 형태로 만들어준다.

    ```jsx
    function addTodo(data) {
      return {
        type: "ADD_TODO",
        data
      };
    }
    const changeInput = text => ({ 
      type: "CHANGE_INPUT",
      text
    });
    ```

3. **`Reducer`**
    - 변화를 일으키는 함수
    - 현재 상태와 전달 받은 액션을 참고해 새로운 상태를 만들어서 반환한다.
    - 순수함수이어야 한다.
    - 언제나 같은 결과를 출력해야한다.
    - 값의 갱신은 반드시 reducer에서 해야한다.

    ```jsx
    function reducer(state, action) {
      // 상태 업데이트 로직
      return alteredState;
    }
    ```

4. **`store`**
    - 현재의 앱 상태와, 리듀서, 내장 함수가 들어있다.
    - 리듀서에 의해서만 상태 값이 변경된다.
5. **`dispatch`**
    - 스토어의 내장 함수 중 하나
    - 액션을 발생시키는 것
    - 액션을 파라미터로 전달 → dispatch(action)
6. **`구독`**
    - 스토어의 내장 함수 중 하나
    - 스토어 값이 필요한 컴포넌트는 스토어를 구독한다.
    - 함수 형태의 값을 파라미터로 받아온다.
    - 구독 함수에 특정 함수를 전달해주면, 액션이 디스패치 될 때마다 전달해 준 함수가 호출된다.
    - 리덕스의 내장 함수 subscribe, unsubscribe 함수를 사용할 수 있다.

</details>

<details> 
<summary>2.1 Redux + a </summary>

[Notion](https://www.notion.so/Redux-bd2547d8316c4e27888bbe01da693b71)
</details>