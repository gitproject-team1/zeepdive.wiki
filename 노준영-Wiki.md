`집다이브`를 개발하며 만든 기능과 느낀점에 대해 정리한 wiki 입니다.

## 기능 설명

### 메인 페이지
<img src="https://user-images.githubusercontent.com/35508595/209062318-7a20e60c-ec14-484b-8af7-48b75bf572d3.png" width="70%" height="70%"/>

- 사이트에 접속하면 처음으로 볼 수 있는 메인 페이지 입니다. 4가지 카테고리를 정해두고 각각의 container를 `renderMainItems()` 함수를 활용하여 렌더링 해주었습니다. 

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


![image](https://user-images.githubusercontent.com/35508595/209063478-fb024502-777c-4992-a0da-3117878eed82.png)
