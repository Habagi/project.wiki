````
-----------
background
background-image
background-color
background-position
background-repeat
background-size
background-attachment
    
backgroud영역은 없으므로 
만들어줘야한다.
영역이 없으면 배경화면은 보이지 않는다.


1. background 태그 잘 사용했는지, 
2. background 영역이 잘보여지는지 확인할것

<style>
    .box {border:1px #F00 solid; height: 500px ;
        background-image:url(../images/macaron.jpg);
        }


    </style>
------------------------

이미지 반복없애기 

<style>
    .box {border:1px #F00 solid; height: 500px ;
        background-image:url(../images/macaron.jpg);
        background-repeat: no-repeat;
        }


    </style>

---------------------------
ex) background-repeat : repeat-x
        repeat-x - 가로반복
        repeat-y - 세로반복
--------------------------
<style>
    .box {border:1px #F00 solid; height: 1000px ;
        background-image:url(../images/macaron.jpg);
        background-repeat: no-repeat;
        background-position: -200px -200px


        }


attachment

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
------------------------------

    html,body{height:100%;}
        body {margin:0;}
        div {border: 1px #F00 solid;height: 100%;
        background-size: cover;
        background-position: center;
        background-attachment: fixed; }
        .cafe1{background-image: url(../images/cafe1.jpg)}
        .cafe2{background-image: url(../images/cafe2.jpg); background-attachment: 

local; height: 300px}
        .cafe3{background-image: url(../images/cafe3.jpg)}
        .cafe4{background-image: url(../images/cafe4.jpg)}
        .cafe5{background-image: url(../images/cafe5.jpg)}


------------------------------------





바디 마진 8px를 없앤다


    </style>

사진만  position 사용가능
위치조절
background-position: -200px -200px
background-position: 200px 200px
background-position:right bottom;
background-position:center top;
background-position:50%;
background-position:70% 30%;
background-position:center bottom 20px;

-----------------------------
background-size: cover
가로길이에 꽉 채워준다.
background-size: contain
세로길이에맞춤
	

````