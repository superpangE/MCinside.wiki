- 자료의 집합
- 대량의 데이터를 효율적으로 관리할 수 있는 데이터의 구조를 의미
- 자료의 집합을 의미하며, 각 원소들 사이의 관계가 논리적으로 **정의된 일정한 규칙에 의하여 나열**되며 자료에 대한 처리를 효율적으로 수행할 수 있도록 자료를 조직적, 체계적으로 구분하여 표현한 것

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2c397cce-43cd-44a6-9b2a-4d66769027fb/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2c397cce-43cd-44a6-9b2a-4d66769027fb/Untitled.png)

## 자료구조의 분류

- 단순 구조
- 선형 구조
- 비선형 구조
- 파일 구조

## 순차 리스트

- 논리적은 순서와 물리적인 순서가 같은 구조
- **메모리에 연속적으로 저장**된다
- 배열의 크기가 고정되어 있어 미리 요소의 수에 대해 할당받아야 함
- 구현이 간단하지만, 논리적인 순서와 물리적인 순서가 동일하기에 삽입, 삭제가 되는 경우 물리적인 순서를 논리적인 순서에 맞출때 비용이 많이 발생

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0bffe3b3-23ac-48b4-8faa-d74a0c608945/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0bffe3b3-23ac-48b4-8faa-d74a0c608945/Untitled.png)

## 연결 리스트(Linked List)

- 연속적인 메모리 위치에 저장되지 않는 선형 데이터 구조이며, **포인터를 사용하여 연결**
- 주소로 연결되기 때문에 삽입, 삭제가 용이
- 순차 리스트에 비해 길이가 가변적
    - 단일 연결 리스트

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1a0009fa-c7c3-4125-a191-2d19dd8904c5/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1a0009fa-c7c3-4125-a191-2d19dd8904c5/Untitled.png)

    - 원형 연결 리스트

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/59b6e237-2767-495c-a4e7-69e322c97acd/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/59b6e237-2767-495c-a4e7-69e322c97acd/Untitled.png)

    - 이중 연결 리스트

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e1a619a4-8ea2-469c-83f1-11623bfffeca/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e1a619a4-8ea2-469c-83f1-11623bfffeca/Untitled.png)

## 스택(Stack) & 큐(Queue)

- Stack
    - 마지막에 들어온 것이 먼저 나가는 **LIFO(Last In First Out)**의 구조
    - 재귀 알고리즘
        - 재귀적으로 함수를 호출해야 하는 경우 임시 데이터를 스택에 삽입
        - 재귀함수를 빠져나와 퇴각 검색(backtrack)을 할 때는 스택에 넣어 두었던 임시 데이터를 빼줌
        - 재귀 알고리즘을 반복적 형태를 통해 구현할 수 있게 함
    - 웹 브라우저 방문기록
    - 실행 취소
    - 역순 문자열 만들기
    - 수식의 괄호 검사
    - 후위 표기법 계산
- Queue
    - 먼저 들어온 것이 먼저 나가는 **FIFO(First In First Out)**의 구조
    - 한쪽 끝(rear)에서는 **삽입** 연산만, 한쪽 끝(front)에서는 **삭제**연산만 이루어지는 **유한 순서 리스트**

## 트리(Tree)

- 노드(node)와 노드들을 연결하는 간선(edge)들로 이루어진 자료 구조
- 그래프의 한 종류이며, **최소 연결 트리** 라고도 불리며 **계층 모델**임
- 트리는 DAG(방향성이 있는 비순환 그래프)의 한 종류

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cee9de76-a899-4a22-a630-269fdc6927dd/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cee9de76-a899-4a22-a630-269fdc6927dd/Untitled.png)

- 트리의 종류
    - 완전 이진 트리
        - 트리의 모든 높이에서 노드가 꽉 차있는 이진 트리
        - 마지막 레벨은 꽉 차 있지 않아도 되지만 노드가 왼쪽에서 오른쪽으로 채워져 있어야 함

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7b308141-2792-4548-8d9c-417e3e1011f6/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7b308141-2792-4548-8d9c-417e3e1011f6/Untitled.png)

    - 전 이진 트리
        - 모든 노드가 0개 또는 2개의 자식 노드를 갖는 트리

            ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/737adb7d-27d4-4770-ab56-975f02a3ff3b/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/737adb7d-27d4-4770-ab56-975f02a3ff3b/Untitled.png)

    - 포화 이진 트리
        - 전 이진 트리이면서 완전 이진 트리인 경우
        - 모든 내부 노드가 두 개의 자식 노드를 가짐

            ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/27d53069-f83e-4535-b5b4-e156b096e0ce/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/27d53069-f83e-4535-b5b4-e156b096e0ce/Untitled.png)

## 힙(Heap)

- **완전 이진 트리**의 일종, **우선순위 큐**를 위해 만들어진 자료구조
- 여러 개의 값들 중에 **최댓값**이나 **최솟값**을 빠르게 찾아내도록 만들어짐
- 이진 탐색 트리에서는 중복된 값을 허용하지 않지만, 힙 트리에서는 중복된 값을 허용
- O(n)
- 최대 힙(max heap)
    - 부모 노드 키 값이 자식 노드 키 값보다 크거나 같은 완전 이진 트리
    - key(부모 노드) ≥ key(자식 노드)

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ad6ef462-5bcc-4f27-afff-8ed9321c44a3/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ad6ef462-5bcc-4f27-afff-8ed9321c44a3/Untitled.png)

- 최소 힙(min heap)
    - 부모 노드 키 값이 자식 노드 키 값보다 크거나 같은  완전 이진 트리
    - key(부모 노드) ≤ key(자식 노드)

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b106761b-7829-42ca-889a-d21564e53ba9/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b106761b-7829-42ca-889a-d21564e53ba9/Untitled.png)

## 해시 (Hash)

- 해시는 데이터를 다루는 기법 중 하나이며, 해시함수(Hash Function)는 데이터를 효율적으로 관리하기 위해서 임의의 길이의 데이터를 고정된 길이의 데이터로 매핑하는 함수
- 매핑 전 원래 데이터의 값을 키(key), 매핑 후 데이터 값을 해시값(Hash Value) 또는 해시코드 라고 하며, 키(key)와 값(value)으로 매핑되는 과정 자체를 해싱(Hashing)이라 함
    - 매핑이란 해당 값이 다른 값을 가리키도록 하는 것
    - 예를들어 https://minpang.com/database.js 이라는 페이지를 만들었을때 이 url을 그대로 노출시킨다면 보안상 취약할 수 있기에, database.js와 da.js가 똑같다는 식으로 설정하여 da.js로 갔을때도 database.js로 가게하여 보안성을 높일 수 있음
- 해시 테이블은 연관배열 구조를 이용하여 키(key)에 결과 값(value)을 저장하는 자료구조
- 데이터를 담을 테이블을 미리 크게 확보한 후, 입력받은 데이터를 해시하여 테이블 내의 주소를 계산하고 이 주소에 데이터를 담는 것

### Hash Collision(해시 충돌)

- 무한한 값(key)을 유한한 값(hash)으로 표현하면서 서로 다른 두 개 이상의 유한한 값이 동일한 출력 값을 가지게 되는 문제

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7373c8e1-a3e4-40bf-99a1-66383a494b9e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7373c8e1-a3e4-40bf-99a1-66383a494b9e/Untitled.png)

- 해결법
1. Separate Chaining(분리주소법)
    - 자료 저장 시, 저장소(bucket)에서 충돌이 일어나면 해당 값을 기존 값과 연결시키는 기법
    - 장점
        - 한정된 저장소를 효율적으로 사용가능
        - 상대적으로 적은 메모리를 사용, 미리 공간을 잡아 놓을 필요가 없음
    - 단점
        - 한 Hash에 자료들이 계속 연결되면(쏠림 현상) 검색 효율을 낮춤
        - 외부 저장 공간을 사용
        - 외부 저장 공간 작업이 추가로 필요
2. Open Addressing(개방주소법)
    - 해시가 변경되지 않았던 chaning과 달리 비어있는 해시(hash)를 찾아 데이터를 저장하는 기법
    - 비어있는 해시(Hash)를 찾는 과정은 동일해야 하며, 다음 세가지가 존재
        - 선형 탐색(Linear Probing)
        - 제곱 탐색(Quadratic Probing)
        - 이중 해시(Double Hashing)
    - 장점
        - 또 다른 저장공간 없이 해시테이블 내에서 데이터 저장 및 처리가 가능
        - 또 다른 저장공간에서의 추가적인 작업이 없다
    - 단점
        - 해시 함수의 성능에 전체 해시테이블의 성능이 좌지우지됨
        - 데이터의 길이가 늘어나면 그에 해당하는 저장소를 마련해 두어야 함

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/034fa418-4107-44b7-9df9-6355e0481f60/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/034fa418-4107-44b7-9df9-6355e0481f60/Untitled.png)

## 트라이(Trie)

- 트라이란 문자열을 저장하고 효율적으로 탐색하기 위한 트리 형태의 자료구조

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2f42f6f5-0f7d-40ff-9665-d307ca17b7d8/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2f42f6f5-0f7d-40ff-9665-d307ca17b7d8/Untitled.png)

- 단순하게 하나씩 비교하면서 탐색을 하는 것보다 훨씬 효율적
- 빠르게 탐색이 가능하지만 각 노드에서 자식들에 대한 포인터들을 배열로 모두 저장하고 있다는 점 때문에 저장 공간의 크기가 크다는 단점

## B Tree & B+ Tree

- B-Tree는 자식 노드의 개수가 항상 2개 이상인 트리를 의미
- 노드의 자료수가 K이라면, 자식의 수는 K+1 개어야 한다
- 자료는 항상 정렬된 상태로 저장
- 입력 자료는 중복될 수 없음