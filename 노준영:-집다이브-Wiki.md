`집다이브`를 개발하며 만든 기능과 느낀점에 대해 정리한 wiki 입니다.

**아래의 모든 기능은 제가 주도적으로 개발한 부분만 적어두었습니다.**

## 기능 설명

### 메인 페이지
**라우팅: /**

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
**라우팅: #/furniture/:category**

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
**라우팅: #/furniture/all/:searchKeyword**

<img src="https://user-images.githubusercontent.com/35508595/208891380-445a65a3-8982-4ce0-9dee-400ca0b8a245.gif" width="70%" height="70%"/>

- header의 `input`창에 검색어를 입력하면, 해당 검색어를 `uri`로 보낸후, render를 할때 해당 값을 라우터에서 추출하여 `renderCategoryPages`에 넘겨주었습니다.
- **이때 문제는 한글 검색어는 `uri`에서 제대로 동작하지 않는다는 것 입니다. 따라서 한글 검색어는 `searchKeyword = decodeURIComponent(searchKeyword)` 를 통하여 별도의 decode과정이 필요하였습니다.**

### 상품 상세정보 페이지
**라우팅: #/detail/:detailId**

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
**라우팅: #/purchase/:detailId**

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
- 선택가능한(연결된) 계좌는 색깔을 입히고, 존재하지 않는 계좌는 흑백처리를 해주어 사용자 경험을 향상시켰습니다.
- 마찬가지로 상단에 `가능, 불가능` 표시와 결제 버튼까지 막아주는 처리를 해주어 발생할 수 있는 api오류(없는 계좌로 결제)를 미연에 방지하였습니다.
```javascript
on: {
      slideChange: function () {
        const currentPayment = document.querySelector(".payment-selected");
        const available = availableIndex.includes(this.realIndex)
          ? "가능"
          : "불가능";
        currentPayment.textContent = `선택된 계좌: ${
          bankMatch[this.realIndex]
        } (${available})`;
        if (available === "가능") {
          purchaseBtn.style.filter = "grayscale(0%)";
          purchaseBtn.style.pointerEvents = "auto";
        } else {
          purchaseBtn.style.filter = "grayscale(100%)";
          purchaseBtn.style.pointerEvents = "none";
        }
      },
    },
```
- 슬라이드가 넘어갈때 `Swiper`의 `on slideChange`를 활용하여 현재 index값과 available한 계좌를 비교하며 버튼을 넘어갈때마다 지속적으로 업데이트해주었습니다.
- 그러나 문제는, `on slideChange`는 슬라이드가 넘어가야만 작동을 한다는 것이었습니다. 즉, 슬라이드가 활성화되지 않은, 첫번째 index의 경우(저같은 경우 케이뱅크로 설정해두었습니다) 에는 별도의 처리가 필요했습니다.
```javascript
// 첫번째 카드 가능한지 아닌지 -> swiper에서는 onslide에서만 감지하므로..
  let availableFirst = "불가능";
  availableAccounts.forEach((account) => {
    if (account.bankName === "케이뱅크") availableFirst = "가능";
  });
```
- 따라서 위와 같이 첫번째 카드의 유무를 판단하는 코드를 추가하여 사용하였습니다.


```javascript
// 구매버튼 로직
purchaseBtn.addEventListener("click", async () => {
  // 지금 현재 어떤 계좌에서 눌렀는지 확인해야함.
  // 또한 여러개 구매도 대응해야함.
  const currAccount = document.querySelector(
    ".account-swiper .swiper-slide-active"
  );
  const curBankName = bankMatch[currAccount.getAttribute("aria-label")[0] - 1];
  let bankId = "";
  let curAccountBal = 0;
  for (const account of availableAccounts) {
    if (account.bankName === curBankName) {
      bankId = account.id;
      curAccountBal = account.balance;
      break;
    }
  }
  // 여러개 구매를 위해 promise.all사용
  // promise.all이 잘 안먹는다... 왜 이럴까 ㅜㅜ....
  // 자 여기서. 구매를 할때 계좌잔액이 더 남아있는지 확인해야함.
  if (curAccountBal >= totalPrice) {
    for (const item of detailItems) {
      await purchaseItems(bankId, item.id);
      await editItemStatus(item.id, true);
    }
    if (location.hash === "#/purchase/cart") {
      const email = await authLogin();
      localStorage.removeItem(`cartId-${email}`);
    }
    localStorage.setItem("purchase", "true");
    alertModal(`거래가 정상적으로 이루어졌습니다.`);
  } else {
    localStorage.setItem("purchase", "false");
    alertModal("계좌에 잔액이 부족합니다.");
  }
});
```
- 제품 구매버튼을 눌렀을때의 로직입니다.
- 현재 어떤계좌를 고른 상태에서 구매버튼이 트리거 되었는지 알기위해 `swiper-slide-active` 클래스를 찾아주어 `aria-label`이라는 속성을 꺼내어 사용하였습니다.
- 현재 계좌의 잔액보다 결제금액이 더 높은 상태에서 api를 호출하면 에러가 발생되는것이 명확하기 때문에 이런경우엔 api 호출 이전의 방어코드를 추가하였습니다.
- 이때는 api 호출을 하지않고 사용자에게 잔액이 부족하다는 `modal`을 띄워주는것으로 대체를 하였습니다.
- 현재 api의 구조상 여러개의 item을 한번에 구매하는 법은 없었습니다. 따라서 각 item을 매번 `purchaseItems`를 사용하여 구매를하고 `editItemStatus`를 사용하여 품절 처리를 해주었습니다.
- **이때, 당연하게 Promise.all을 활용하여 `await`을 한번에 시켜보았으나 서버에서 응답은 `true`가 반환되지만, 막상 계좌에서 빠져나간 돈을 확인해보면 여러개가 누락이 되어있는경우가 있었습니다 ex) 3개를 Promise.all로 구매를 했을때, 3번의 `true`가 응답되지만 실제로 결제된것은 3개중 1개만 결제됨.**
- 원인을 찾지못해 우선 각 for문에서 매번 await처리를 해주는 코드로 변경을 해둔 상태입니다. 

### 구매내역 페이지
**라우팅: #/receipt**

<img src="https://user-images.githubusercontent.com/35508595/208896518-534307b5-a488-42b6-8d0a-71b74ec532ca.gif" width="70%" height="70%"/>

- 헤더의 `구매내역` 버튼을 통해 진입할수있는 구매내역 페이지입니다.
- `renderReceiptPage` 함수를 사용하여 렌더링 해주었습니다.
- `getAllPurchase`함수로 api호출을 하여, 해당 사용자의 전체 거래내역을 불러왔습니다.
- 구매확정과 구매취소의 두가지 액션을 각 상품에 취할수있으며, 구매취소를 누를시, 결제금액이 해당 계좌로 환불되게 됩니다. 또한, 구매취소가 되게 된다면 품절됐던 상품이 다시 판매가능으로 변경이 됩니다.
- 두개의 액션을 초록색과 빨강색으로 상반되게 구성하였습니다. 마찬가지로, 구매확정이나 구매취소가 되면 해당 구매내역은 거래완료로 업데이트 되게 됩니다.

```javascript
confirmPurchaseBtn.addEventListener("click", async () => {
  await confirmPurchase(receipt.detailId);
  localStorage.setItem("receipt", "true");
});
cancelPurchaseBtn.addEventListener("click", async () => {
  await cancelPurchase(receipt.detailId);
  await editItemStatus(receipt.product.productId, false);
  localStorage.setItem("receipt", "true");
});
```

- 두개의 버튼은 다음과같이 직접 버튼에 이벤트리스너를 달아주었습니다.
- 사실 원래의 계획은 이벤트 위임과 `event.target` , `closest`와 같은 특성을 활용하여 이벤트리스너의 양을 줄이려고 했으나 마지막에 급하게 개발한 기능이다 보니 원래 익숙했던 방법으로 개발을 해 아쉬움이 남는 기능입니다.

### 관리자 페이지
**라우팅: #/admin**

(기획 단계에서부터, 저희팀은 관리자쪽이 아닌 사용자 쪽에 중심을 맞추자고 정하였고, 따라서 관리자 페이지에는 필수적인 기능들만 구현해두었습니다.)

<img src="https://user-images.githubusercontent.com/35508595/208891943-424ea8a3-5ebc-45a6-9df0-9c9011f93d2a.png" width="70%" height="70%"/>

- `renderAdminItems`를 이용하여 렌더링 하였습니다.
- 4개의 text input창과 2개의 file `base64`변환 input을 활용하여 제품추가를 받았습니다.
- 하단에는 쇼핑몰에 입점한 모든 제품을 렌더링하고, 각 제품들을 삭제만 할 수 있게 구성하였습니다.

- 관리자페이지인 만큼, 진입버튼을 따로 만들어두지 않고 `url`에 `#/admin`으로 라우팅을해야 접근 가능하도록 구현하였습니다.

```javascript
    const email = await authLogin();
    //만약 관리자라면,
    if (email === ADMIN_EMAIL) {
      routerInit();
      await renderAdminItems();
      pageEl.adminPgEl.style.display = "block";
    } else {
      // 허가되지 않은 사용자면 -> alert띄운다
      alert("허용되지 않은 접근입니다.");
    }
```
- 이때, 관리자 계정만 접근이 가능해야하므로 하나의 관리자 계정을 개설하고 라우팅될때 해당 사용자의 `id`를 활용하는 작업을 해놨습니다.
- 관리자 계정은 `apikey`와 더불어 `.env`에 따로 구성을 해놨습니다.
- 관리자 이외의 사용자가 접근을 하면 `alert`창을 띄워줍니다.

### 라우터 코드

- 제가 치명적인 실수를 저지른 곳입니다....
- main.js의 176번째줄 부터 등장하는 `router`함수가 라우팅을 했습니다.
- 간략한 방식은, 각 `page`의 뼈대 `container`만 `index.html`에 남겨두고, 각 `page`로 라우팅이 되면 해당 `container`의 내부를 채우는 방식입니다.
- 문제는, 페이지 이동을 하여 렌더링이 변경되면, 다른 페이지들을 `display: none`처리를하고(routerInit함수), 띄워야하는 페이지는 `display:block`으로 처리를 한것입니다.
- 이러면 결국 모든 페이지가 쌓이고, 숨겨져만 있는것인데 이것은 분명한 성능저하를 불러올것입니다.
- 이러한 문제점을 멘토님께 지적당했었으나 남은 시간이 얼마 없었기에 라우팅 코드는 변경을 하지 못했습니다.
- 제가 생각한 해결방법은 두가지 입니다

1. 라우터의 개념에 초점을 맞춰 하나의 `div`만 선언해두고 해당 `div`내부를 라우팅될때마다 변경하는것(멘토님이 제시).
2. 다른 페이지로 이동할때, `display:none` 처리가 아닌 앞서 말한 뼈대 `container`의 내부를 비워버리는 것. 이 방법이면 내부에 어떠한 엘리먼트들도 없으므로 성능에 큰 문제가 없을것 같다는 생각.

혹시 2번의 방법도 가능한방법인지 궁금합니다!

리팩토링 진행(v1.0)
- 기존 라우터 코드는 모든 page들을 하나의 html에 넣어놓고, 라우팅 될때마다 display: none, 그리고 display: block 처리를 해주었으나, 이 방법으로는 페이지들이 쌓여 성능에 치명적이라는 피드백을 받고, 하나의 app div만을 사용하여 해당 엘리먼트의 내용물만 갈아끼는 방식으로 리팩토링하였습니다.

### 피드백 받고 싶은 부분
- 상술한 라우터 코드.
- 나름의 모듈화를 시도해봤는데 js와 scss 모듈화는 잘 됐는지.
- 상품 여러개 구매에서 상술한 `Promise.all`의 문제. 분명 response는 잘 오는데 왜 돈은 안빠져나갔을까요?.... 😥😥
- `store.js`와 같은곳에 변수를 몰아넣는 법을 사용해봤는데 부족함이 많은것 같습니다. 적절히 사용을 했을까요?
- 결과물에서 UX/UI가 부족한 부분이 있는지.
- 놓친 예외처리가 있을지.
- 전반적인 프로젝트의 구성과 구조는 괜찮은지.
- 어떠한 피드백도 좋습니다 😀