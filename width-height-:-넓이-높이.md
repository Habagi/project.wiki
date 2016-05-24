* width 값을 넣지않으면 화면에 꽉차게 박스가 생성된다. 
* 디스플레이 속성이 div는 block에 속한다. 
* 블록은 기본적으로 width auto라고 적용되어져있다.
* auto = 나의 부모만큼 커지란 이야기?
* div의 부모 = body의 부모 = html

* html과 바디를 선택 
````
1. html {border: 1px #F00 solid; }
웹브라우저 크기가 부모라고 생각하면 된다.
부모만큼 늘어난다. 
2. body {border: 1px #F00 solid; }
바디는 기본적으로 8px 여백을 가지고 있음

````
````
div{ border: 1px #F00 solid;
         width: 100% ;
         margin: 100px; }

★ 100%는 가로값 100%에 + margin 100px 이 더해지는 것이다. 
★ width : auto는 양쪽에서 100px 여백이 생긴다.
* auto는 수정하는 것에 있어서 편하다.
width에 px처럼 수치를 주고 margin/padding을 적용하면
수치준 것에서 margin/padding을 적용한 수치만큼 더 커진다.
width에 수치를 걸었을 때. px을 개개별로 수치를 조정해야하는 불편함이 따른다. 

````

***

````
height는 html {height : 100%}주면
.class 이름 {50%} 50만큼 높이가 작아진다. 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>연습</title>
    <style>
    html,body{height:100%;}
    body {margin: 0;}
     div {height: 100%;
         background-size: cover;
         background-position: center;
         background-attachment: fixed;}

         .spring {background-image: url(../images/spring.jpg)}
        >  .blank {background-color: grey; background-attachment: local; height: 50%;}
         .summer2 {background-image: url(../images/summer2.jpg)}
         .fall {background-image: url(../images/fall.jpg)}
         .winter {background-image: url(../images/winter.jpg)}


    </style>
</head>
<body>
    <div class="spring">  </div>
    <div class="blank">  </div>
    <div class="summer2">  </div>
    <div class="fall">  </div>
    <div class="winter">  </div>

</body>
</html>

````

***


* height도 auto가 존재한다. 그러나 width와는 조금 다른 개념이다.
* > `width는 부모만큼`
* > `height는 컨텐츠만큼`


***

* 이 태그들을 사용하지않으면 반응형 사이트를 만들 수 없다.

* min-width = 늘어났다줄었다. 최소?px 이하로는 줄어들지 않도록 하는 태그
* max-width = 최대 ?px 이상은 커지지않겠다 이하는 줄어드는거 가능
* min-height = 컨텐츠가 없어도 ?px 이하는 유지 / 컨텐츠가 많으면 컨텐츠만큼 늘어난다.
* max-height = 컨텐츠가 많아도 정한 px 이상은 늘어나지않는다. 