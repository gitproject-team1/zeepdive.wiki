`집다이브`를 개발하며 만든 기능과 느낀점에 대해 정리한 wiki 입니다.

## 기능 설명

### 메인 페이지
###### 라우팅: /
<img src="https://user-images.githubusercontent.com/35508595/209062318-7a20e60c-ec14-484b-8af7-48b75bf572d3.png" width="70%" height="70%"/>

- 사이트에 접속하면 처음으로 볼 수 있는 메인 페이지 입니다. 4가지 카테고리를 정해두고 각각의 container를 `renderMainItems` 함수를 활용하여 렌더링 해주었습니다. 

- `getItem()`함수를 사용하여 api를 호출, 제품 상세정보들을 불러와 각 카테고리에 4개의 상품씩 렌더 해주었습니다.

```javascript
  const filteredItems = await filterCategories();
  const tagsEl = [
    filteredItems[0],
    filteredItems[1],
    filteredItems[2],
    filteredItems[3],
  ];
  const itemTitlesArray = [
    "연말느낌 물씬, 크리스마스🎅",
    "초록을 담은 플랜테리어🌿",
    "쿠쿠하세요 쿠쿠🍚",
    "깔끔한 정리를 위해📦",
  ];
  const itemCommentArray = [
    "집에서 즐기는 홈파티",
    "지친 삶에 활기를 불어넣어요",
    "쿠쿠는 다 잘해요",
    "이것저것 다 넣어드립니다",
  ];
  const categoryArray = [
    "/#/furniture/christmas",
    "/#/furniture/plant",
    "/#/furniture/digital",
    "/#/furniture/drawer",
  ];

```
위와 같이 배열들을 만들어 둔뒤, 각 index에 맞는 링크와 상품 정보들, 문구들을 간편하게 넣어주었습니다.

### 카테고리 페이지
###### 라우팅: #/furniture/:category
<img src="https://user-images.githubusercontent.com/35508595/209063478-fb024502-777c-4992-a0da-3117878eed82.png" width="70%" height="70%"/>

- 메인페이지에서 `전체 상품 보기` 버튼이나, 상단 `nav 드롭다운` 에서 진입할수 있는 각 카테고리 페이지입니다.
- 렌더링 로직자체는 메인페이지에서 사용한 `renderMainItems`들과 비슷하지만, 정렬기능, 검색기능을 추가해야했기에, 별도의 `renderCategoryPages`를 선언하였습니다.

#### 정렬기능
```javascript
// 카테고리창에서 sort option 변경될시 다시 렌더링 해야함.
categorySort.addEventListener("change", async () => {
  const routePath = location.hash;
  const category = routePath.split("/")[2];
  let searchKeyword = routePath.split("/")[3];
  searchKeyword = decodeURIComponent(searchKeyword);
  await renderCategoryPages(category, searchKeyword, categorySort.value);
});
```

- 기본적으로는 최신순으로 렌더링 하되, 카테고리 페이지 우측상단의 정렬방식 `select option`이 변경되면 이벤트리스너를 통해 해당 value를 넘겨 줍니다.

```javascript
if (sort === "low-price") {
  sortedItems.sort((a, b) => {
    if (a.price > b.price) return 1;
    if (a.price < b.price) return -1;
    return 0;
  });
} else if (sort === "high-price") {
  sortedItems.sort((a, b) => {
    if (a.price > b.price) return -1;
    if (a.price < b.price) return 1;
    return 0;
  });
}
```
- 이때 넘겨준 `option` value값으로 위와 같은 sort 로직을 수행하여 정렬을 한후, 다시 렌더링 해주었습니다.

#### 검색 기능 
###### 라우팅: #/furniture/all/:searchKeyword
<img src="https://user-images.githubusercontent.com/35508595/208891380-445a65a3-8982-4ce0-9dee-400ca0b8a245.gif" width="70%" height="70%"/>

- header의 `input`창에 검색어를 입력하면, 해당 검색어를 `uri`로 보낸후, render를 할때 해당 값을 라우터에서 추출하여 `renderCategoryPages`에 넘겨주었습니다.
- **이때 문제는 한글 검색어는 `uri`에서 제대로 동작하지 않는다는 것 입니다. 따라서 한글 검색어는 `searchKeyword = decodeURIComponent(searchKeyword)` 를 통하여 별도의 decode과정이 필요하였습니다.**

### 상품 상세정보 페이지
###### 라우팅: #/detail/:detailId
<img src="https://user-images.githubusercontent.com/35508595/208892536-76c7f49c-1d1f-4961-9e35-4eadd35f19a6.gif" width="70%" height="70%"/>

- 특정 상품을 클릭했을때, 진입하게 되는 상품 상세정보 페이지 입니다. 
- `renderDetailPages` 함수로 렌더링 되게 됩니다.
- 라우터에서 제품 id를 `uri`로부터 추출해 넘겨주고, 앞서 사용한 `getItem` 함수를 이용하여 상품정보를 렌더링해주었습니다.
- 장바구니 담기를 누르면 장바구니에 해당 상품이 담기게 됩니다.

![image](https://user-images.githubusercontent.com/35508595/209067206-785e148b-6602-4f44-b4ba-d5f7e6088bef.png)

- 중간의 이 버튼을 클릭하게 되면 하단의 배송/교환/반품 안내 탭으로 한번에 이동하게 구현하였습니다.
- 하단의 Q&A 작성하기를 클릭하면, Q&A페이지로 이동하게 됩니다.

<img src="https://user-images.githubusercontent.com/35508595/209067436-509bc84d-3879-4b4a-9427-c7ea917af1b8.png" width="70%" height="70%"/>

```javascript
// 제품 품절이면 품절띄워야함
  const buyBtn = document.querySelector(".buying-button");
  if (detailItem.isSoldOut) {
    buyBtn.innerHTML = /* html */ `
        <div>
          <button type="button" class="option-cart option-buynow" style="width:400px"; >상품이 품절되었습니다</button>
        </div>
    `;
    document.querySelector(".option-cart").style.filter = "grayscale(100%)";
    document.querySelector(".option-cart").style.pointerEvents = "none";
  }
```

- 만약 상품이 품절된 상태면(상품의 `isSoldOut` 속성이 `true`) 구매버튼과 장바구니 담기 버튼을 비활성화하고, 품절되었습니다 버튼을 렌더, 회색표시와함께 클릭이 불가능하게 만들어 두었습니다.

### 상품 구매 페이지
###### 라우팅: #/purchase/:detailId

- 상품 상세정보 페이지에서 상품 구매를 누르면 진입할 수 있는 상품 구매 페이지입니다.
- `renderPurchasePages`함수를 활용하여 렌더링 하였습니다.
- 처음에는 단일 상품만 구매, 렌더링하게 구현하였으나, 장바구니 기능을 새로 만들게 되면서 한번에 여러개의 구매에도 대응해야했습니다.
- 따라서 `renderPurchasePages`에 파라미터로 `items`이라는 배열을 넘겨, 장바구니에 있는 모든 상품, 또는 단일상품구매시 해당 배열에 모든 item의 id를 담아주었습니다.
```javascript
let detailItems = [];
for (const item of items) {
  detailItems.push(getDetailItem(item));
}
detailItems = await Promise.all(detailItems);
```
- 여러 item을 for문 안에서 한번씩 `await`를 돌리지않고, `Promise.all`을 활용하여 한번에 비동기 처리를 해주어서 여러개의 item들을 detailItems에 담았습니다.

```javascript
const cartDetailItems = document.querySelector(".product-detail");
for (const item of detailItems) {
  const productTag = document.createElement("div");
  productTag.classList.add("product-tag");
  const productContainer = document.createElement("div");
  productContainer.classList.add("product-container");
  productContainer.innerHTML = /* html */ `
      <img
        src=${item.thumbnail}
        width="100px"
        height="100px"
        alt="썸네일"
      />
      <div class="product-description">
        <div class="product-title">${item.title}</div>
        <div class="product-option">기본/1개</div>
        <div class="product-price">${item.price.toLocaleString()}원</div>
      </div>
    `;
  cartDetailItems.append(productTag, productContainer);
}
```
- 그렇게 얻은 `detailItems`로 여러개의 상품을 렌더링 해주었습니다. 

#### 상품 결제
<img src="https://user-images.githubusercontent.com/35508595/208890904-0a3d4ba9-95fc-449e-8ee9-e8046f3eb97f.gif" width="70%" height="70%"/>

- 구매 페이지의 하단에 있는 상품 결제 기능입니다. 
- `Swiper.js` 라이브러리를 활용하여 스와이퍼 슬라이드로 구현을 하였습니다.
- 


- 예외처리
- 방어코드
- swiper 삽질