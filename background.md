* background의 종류

1. background-image
2. background-color
3. background-position
4. background-repeat
5. background-size
6. background-attachment
   
* backgroud영역은 자동으로 만들어져 있지 않다. background의 영역이 없으면 배경화면은 보이지 않는다.
* 주의점 
1. background 태그 잘 사용했는지, 
2. background 영역이 잘보여지는지 확인할것

````
html,body{height:100%;}
div의 부모는 body, body의 부모는 html이고,
width는 적지않아도 자동으로 width : auto가 되기때문에
height만 100%전체화면으로 지정해준다. 
body {margin:0;}
body에 기본적으로 있는 8px margin을 지워준다. (전체화면)
div {border: 1px #F00 solid;height: 100%;
background-size: cover;
background-position: center;
background-attachment: fixed; }
div에 속해있는 모든 파일들이 적용되는 부분, 100%는 전체사진을 보여준다. 
cover은 사진을 꽉 채워준다. 

````

* background - image 파일 불러오기 
````
<style>
    .box {border:1px #F00 solid; height: 500px ;
        background-image:url(../images/macaron.jpg); }
 </style>
````

* 이미지 반복없애기 

````
<style>
    .box {border:1px #F00 solid; height: 500px ;
        background-image:url(../images/macaron.jpg);
        background-repeat: no-repeat;
        }
</style>
````

````
그라이언트 배경시 : 
ex) background-repeat : repeat-x
        repeat-x - 가로반복
        repeat-y - 세로반복
````
````
통합 예제 : 
<style>
    .box {border:1px #F00 solid; height: 1000px ;
        background-image:url(../images/macaron.jpg);
        background-repeat: no-repeat;
        background-position: -200px -200px }

````

* background-attachment

````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style>
        html,body{height:100%;}
        body {margin:0;}
        div {border: 1px #F00 solid;height: 100%;
        background-size: cover;
        background-position: center;
        background-attachment: fixed; }
        .cafe1{background-image: url(../images/cafe1.jpg)}
        .cafe2{background-image: url(../images/cafe2.jpg)}
        .cafe3{background-image: url(../images/cafe3.jpg)}
        .cafe4{background-image: url(../images/cafe4.jpg)}
        .cafe5{background-image: url(../images/cafe5.jpg)}

    </style>
</head>
<body>
    <div class="cafe1"></div>
    <div class="cafe2"></div>
    <div class="cafe3"></div>
    <div class="cafe4"></div>
    <div class="cafe5"></div>
</body>
</html>
````

````
실제 예제 : 
    html,body{height:100%;}
        body {margin:0;}
        div {border: 1px #F00 solid;height: 100%;
        background-size: cover;
        background-position: center;
        background-attachment: fixed; }
        .cafe1{background-image: url(../images/cafe1.jpg)}
        .cafe2{background-image: url(../images/cafe2.jpg); background-attachment: local; height: 300px}
        .cafe3{background-image: url(../images/cafe3.jpg)}
        .cafe4{background-image: url(../images/cafe4.jpg)}
        .cafe5{background-image: url(../images/cafe5.jpg)}

````

* background - position 
* 사진만 position 사용가능하다.
* 위치 조절 예시

1.  background-position: -200px -200px
2.  background-position: 200px 200px
3.  background-position:right bottom;
4.  background-position:center top;
5.  background-position:50%;
6.  background-position:70% 30%;
7.  background-position:center bottom 20px;


* background-size: cover : 가로길이에 꽉 채워준다.
* background-size: contain : 세로길이에맞춤
	

