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
````