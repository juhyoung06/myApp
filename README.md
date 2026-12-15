"# myApp"
<!DOCTYPE html>

<html lang="ko">

<head>

&#x20; <meta charset="UTF-8">

&#x20; <meta name="viewport" content="width=device-width, initial-scale=1.0">

&#x20; <title>우리 동네 맛집을 소개합니다</title>



&#x20; <style>

&#x20;   \* {

&#x20;     box-sizing: border-box;

&#x20;   }



&#x20;   body {

&#x20;     margin: 0;

&#x20;     font-family: Arial, "맑은 고딕", sans-serif;

&#x20;     background-color: #f5f7fa;

&#x20;     color: #263238;

&#x20;   }



&#x20;   header {

&#x20;     padding: 45px 20px;

&#x20;     background-color: #164e63;

&#x20;     color: white;

&#x20;     text-align: center;

&#x20;   }



&#x20;   header h1 {

&#x20;     margin: 0 0 10px;

&#x20;   }



&#x20;   main {

&#x20;     width: 90%;

&#x20;     max-width: 1000px;

&#x20;     margin: 30px auto;

&#x20;   }



&#x20;   .controls {

&#x20;     padding: 20px;

&#x20;     margin-bottom: 20px;

&#x20;     background-color: white;

&#x20;     border-radius: 10px;

&#x20;   }



&#x20;   .region-buttons {

&#x20;     display: flex;

&#x20;     flex-wrap: wrap;

&#x20;     gap: 10px;

&#x20;     margin-bottom: 15px;

&#x20;   }



&#x20;   button,

&#x20;   input {

&#x20;     font: inherit;

&#x20;   }



&#x20;   .region-button {

&#x20;     padding: 10px 16px;

&#x20;     border: 1px solid #164e63;

&#x20;     border-radius: 6px;

&#x20;     background-color: white;

&#x20;     color: #164e63;

&#x20;     cursor: pointer;

&#x20;   }



&#x20;   .region-button.active {

&#x20;     background-color: #164e63;

&#x20;     color: white;

&#x20;   }



&#x20;   #searchInput {

&#x20;     width: 100%;

&#x20;     padding: 12px;

&#x20;     border: 1px solid #b0bec5;

&#x20;     border-radius: 6px;

&#x20;   }



&#x20;   #status {

&#x20;     min-height: 24px;

&#x20;     margin: 14px 0 0;

&#x20;     color: #455a64;

&#x20;   }



&#x20;   #restaurantList {

&#x20;     display: grid;

&#x20;     grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));

&#x20;     gap: 18px;

&#x20;   }



&#x20;   .restaurant-card {

&#x20;     padding: 20px;

&#x20;     background-color: white;

&#x20;     border-radius: 10px;

&#x20;     box-shadow: 0 3px 10px #00000012;

&#x20;   }



&#x20;   .restaurant-card h2 {

&#x20;     margin-top: 0;

&#x20;     color: #164e63;

&#x20;   }



&#x20;   .tag {

&#x20;     display: inline-block;

&#x20;     padding: 5px 9px;

&#x20;     margin-bottom: 8px;

&#x20;     border-radius: 20px;

&#x20;     background-color: #e0f2f1;

&#x20;     color: #00695c;

&#x20;     font-size: 14px;

&#x20;   }



&#x20;   .card-buttons {

&#x20;     display: flex;

&#x20;     flex-wrap: wrap;

&#x20;     gap: 8px;

&#x20;     margin-top: 18px;

&#x20;   }



&#x20;   .card-buttons button {

&#x20;     padding: 9px 12px;

&#x20;     border: 0;

&#x20;     border-radius: 6px;

&#x20;     background-color: #164e63;

&#x20;     color: white;

&#x20;     cursor: pointer;

&#x20;   }



&#x20;   .card-buttons .favorite-button {

&#x20;     background-color: #ef6c00;

&#x20;   }



&#x20;   .card-buttons button:hover,

&#x20;   .region-button:hover {

&#x20;     opacity: 0.8;

&#x20;   }



&#x20;   .no-result {

&#x20;     padding: 30px;

&#x20;     background-color: white;

&#x20;     border-radius: 10px;

&#x20;     text-align: center;

&#x20;   }



&#x20;   footer {

&#x20;     padding: 20px;

&#x20;     color: #607d8b;

&#x20;     text-align: center;

&#x20;   }

&#x20; </style>

</head>



<body>

&#x20; <header>

&#x20;   <h1>우리 동네 맛집을 소개합니다</h1>

&#x20;   <p>노원구와 이문동에서 만나는 맛있는 식당</p>

&#x20; </header>



&#x20; <main>

&#x20;   <section class="controls">

&#x20;     <h2>지역 선택</h2>



&#x20;     <div class="region-buttons">

&#x20;       <button class="region-button active" data-region="전체">전체 보기</button>

&#x20;       <button class="region-button" data-region="노원구">노원구</button>

&#x20;       <button class="region-button" data-region="이문동">이문동</button>

&#x20;     </div>



&#x20;     <label for="searchInput">식당 이름 검색</label>

&#x20;     <input id="searchInput" type="text" placeholder="예: 영화장">



&#x20;     <p id="status" aria-live="polite"></p>

&#x20;   </section>



&#x20;   <section id="restaurantList"></section>

&#x20; </main>



&#x20; <footer>

&#x20;   <p>※ 가게 정보와 영업 여부는 방문 전에 다시 확인해 주세요.</p>

&#x20; </footer>



&#x20; 

&#x20; <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>



&#x20; <script>

&#x20;   

&#x20;   const restaurants = \[

&#x20;     {

&#x20;       name: "청계천8가삼성곱창",

&#x20;       region: "노원구",

&#x20;       type: "곱창·막창",

&#x20;       description: "야채곱창과 막창 등을 즐길 수 있는 곱창 전문점입니다."

&#x20;     },

&#x20;     {

&#x20;       name: "호르몬치치",

&#x20;       region: "노원구",

&#x20;       type: "야키니쿠",

&#x20;       description: "일본식 야키니쿠와 여러 고기 메뉴를 즐길 수 있는 곳입니다."

&#x20;     },

&#x20;     {

&#x20;       name: "페페그라노",

&#x20;       region: "노원구",

&#x20;       type: "파스타",

&#x20;       description: "생면 파스타와 뇨끼, 라자냐 등을 맛볼 수 있는 이탈리아 음식점입니다."

&#x20;     },

&#x20;     {

&#x20;       name: "영화장",

&#x20;       region: "이문동",

&#x20;       type: "중식",

&#x20;       description: "오래된 중식당으로 굴짬뽕과 간짜장 등이 알려져 있습니다."

&#x20;     },

&#x20;     {

&#x20;       name: "촨커",

&#x20;       region: "이문동",

&#x20;       type: "중식",

&#x20;       description: "이문동에 있는 중식당입니다. 지도와 후기를 눌러 자세한 정보를 확인해 보세요."

&#x20;     },

&#x20;     {

&#x20;       name: "이문동그집",

&#x20;       region: "이문동",

&#x20;       type: "고기",

&#x20;       description: "고기 메뉴를 즐길 수 있는 이문동 식당입니다."

&#x20;     }

&#x20;   ];



&#x20;   let selectedRegion = "전체";

&#x20;   let searchWord = "";



&#x20;   function goToPlace(type, name, region) {

&#x20;     const searchText = name + " " + region + " 맛집";

&#x20;     const encodedText = encodeURIComponent(searchText);



&#x20;     if (type === "map") {

&#x20;       const mapUrl = "https://map.naver.com/p/search/" + encodedText;

&#x20;       window.open(mapUrl, "\_blank");

&#x20;     } else {

&#x20;       const blogUrl =

&#x20;         "https://search.naver.com/search.naver?where=blog\&query=" + encodedText;

&#x20;       window.open(blogUrl, "\_blank");

&#x20;     }

&#x20;   }



&#x20;   

&#x20;   function showRestaurants() {

&#x20;     let result = restaurants;



&#x20;     if (selectedRegion !== "전체") {

&#x20;       result = result.filter(function(restaurant) {

&#x20;         return restaurant.region === selectedRegion;

&#x20;       });

&#x20;     }



&#x20;     if (searchWord !== "") {

&#x20;       result = result.filter(function(restaurant) {

&#x20;         return restaurant.name.includes(searchWord);

&#x20;       });

&#x20;     }



&#x20;     if (result.length === 0) {

&#x20;       $("#restaurantList").html(

&#x20;         '<p class="no-result">검색 결과가 없습니다. 다른 이름으로 검색해 보세요.</p>'

&#x20;       );

&#x20;       $("#status").text("검색 결과가 없습니다.");

&#x20;       return;

&#x20;     }



&#x20;     let cardHTML = "";



&#x20;     for (let i = 0; i < result.length; i++) {

&#x20;       const restaurant = result\[i];



&#x20;       cardHTML += `

&#x20;         <article class="restaurant-card">

&#x20;           <span class="tag">${restaurant.region} · ${restaurant.type}</span>

&#x20;           <h2>${restaurant.name}</h2>

&#x20;           <p>${restaurant.description}</p>



&#x20;           <div class="card-buttons">

&#x20;             <button onclick="goToPlace('map', '${restaurant.name}', '${restaurant.region}')">

&#x20;               네이버 지도

&#x20;             </button>



&#x20;             <button onclick="goToPlace('blog', '${restaurant.name}', '${restaurant.region}')">

&#x20;               블로그 후기

&#x20;             </button>



&#x20;             <button class="favorite-button" onclick="toggleFavorite(this)">

&#x20;               즐겨찾기

&#x20;             </button>

&#x20;           </div>

&#x20;         </article>

&#x20;       `;

&#x20;     }





&#x20;     $("#restaurantList").html(cardHTML);

&#x20;     $("#status").text(result.length + "개의 맛집을 보여주고 있습니다.");

&#x20;   }



&#x20;  

&#x20;   function toggleFavorite(button) {

&#x20;     if ($(button).text() === "즐겨찾기") {

&#x20;       $(button).text("즐겨찾기 완료");

&#x20;       $("#status").text("즐겨찾기에 추가했습니다.");

&#x20;     } else {

&#x20;       $(button).text("즐겨찾기");

&#x20;       $("#status").text("즐겨찾기를 취소했습니다.");

&#x20;     }

&#x20;   }



&#x20;  

&#x20;   $(".region-button").on("click", function() {

&#x20;     $(".region-button").removeClass("active");

&#x20;     $(this).addClass("active");



&#x20;     selectedRegion = $(this).data("region");

&#x20;     showRestaurants();

&#x20;   });



&#x20;  

&#x20;   $("#searchInput").on("input", function() {

&#x20;     searchWord = $(this).val().trim();

&#x20;     showRestaurants();

&#x20;   });



&#x20;   showRestaurants();

&#x20; </script>

</body>

</html>

