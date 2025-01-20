25 01 21 화요일 Study

## bfs에서 visited 처리 방식
 
1. queue에 넣을 때 visited;
2. 꺼낼 때마다 visited 
전자가 훨씬 빠름

-> 꺼낼때 Visited를 처리하면 queue에 넣는 동작 + 불필요한 작업들이 계속 반복될 수 있음 <br>
-> 때문에 1번방식이 더 효율적임



---
다잌스트라에서는 
꺼내고 visited