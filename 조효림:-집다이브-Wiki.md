### 퍼블리싱
![](https://velog.velcdn.com/images/hyorimm/post/036332ad-2017-44f5-ae13-3595bb6af2f7/image.png) 

- 먼저 html로 작성하고 스크립트 파일에 innerText로 옮겨 넣어주어 동적으로 관리가 가능하게 하였다.

### 제품 상세 페이지
![](https://velog.velcdn.com/images/hyorimm/post/b1ddc60b-2fc3-4492-91bc-f1c15f5d74c8/image.png)
- 상품 가격의 1%는 적립 포인트로 계산되게
- 교환/반품을 누르면 화면 최하단의 교환/반품 안내 이미지로 이동하게 했다.
  - `addEventListner`를 붙여서 클릭 시 이동하게 했다. 
  - 제품 상세 이미지의 길이가 상품마다 달라서 `scrollY`의 위치를 구해야 하나라고 생각했는데 `scrollIntoView` 를 사용하면 특정 위치로 가게 구현할 수 있었다.


### 제품 구매 페이지
#### 우편번호 API 사용
![](https://velog.velcdn.com/images/hyorimm/post/82f15173-cfe6-4443-af90-cf988b1e812d/image.png)
- daum에서 API를 제공해줘서 가져다 쓸 수 있었다!

#### 배송비 부과
![](https://velog.velcdn.com/images/hyorimm/post/90d8c3b4-f48c-4946-ace4-50ae57502bcc/image.png)
- 상품이 10만원 이하일 경우 배송비 칸에 3,500원이 부과되게 했다.

### QnA 게시판
![](https://velog.velcdn.com/images/hyorimm/post/4cc7ea74-4ba2-43a7-8f46-911c4575da68/image.gif) 
- todoList 를 만들었던 3차과제 API를 사용했다.(발상의 전환👀) 




