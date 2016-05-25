1. 공중에 떠있는 것 <br>
 박스 2개가 있을때, 첫번째가 뜨기때문에 2번째 박스가 밑에 깔린다.<br>
 (박스 하나가 뜨면 비니까! 뒤로 깔린다!)<br>
 나보다 위에 있는 엘리먼트에는 영향을 주지 못한다? 바로 밑에 있는 것만,<br>

2. 컨텐츠는 float를 피해 자리를 찾아간다 (cf: 한글97 사진삽입) <br>
 레이어 만들기에 활용도가 좋은 float <br>

3. auto와 사용 시 유연성이 생긴다. <br>

4. float 오남용 ; 같이 뜨면 옆에 붙어서 배열된다. 순서대로 먼저 배열이 된다.<br> 
* overflow와 연관이 있다. width height : auto 와 이해를 해야한다. 

* 홈페이지가 깨진다 생각들면 = width overflow hidden 사용하기<br>
그러나 height 값을 직접적으로 주는 것이 좋다.
 
* element의 border(선)를 넣으면서 작업을 해야한다.

##Float 1
````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>float</title>
    <style>
    .a1 {    float: right;
        width: 200px ;
        height :200px ;
        border: 1px #F00 solid;
        overflow: hidden;
        }
    .a2 { background-color: #00F;
        margin-right: 210px;
        width: auto;
        height: auto;}
    </style>
</head>
<body>
    <div class="a1">
        <img src="../images/macaron.jpg" alt="" />
    </div>
    <div class="a2">

        지난해 9월 투자은행 골드만삭스(Goldman Sachs)는 세계 석유시장이 심각한 공급과잉에 처해 있어 국제유가는 최악의 경우 배럴당 20달러까지 추락할 수 있다는 암울한 전망을 내놓아 시장을 충격에 빠뜨렸다.

그리고 석유 공급과잉 현상은 2016년 말까지 해소되지 않을 것이며 그때까지 국제유가는 회복되기 어려울 것으로 내다봤다.

사실 석유 공급과잉 문제는 지난 2년간 꾸준히 제기돼 왔던 이슈여서 갑작스레 문제가 될 게 없었다. 국제유가도 2014년 중반 배럴당 100달러에서 이미 50달러 선까지 떨어진 상태였다.

그러나 골드만삭스의 불길한 전망은 국제유가의 추가 폭락을 촉발했고 급기야 올해 1월 배럴당 30달러 선이 깨졌다. 2월엔 20달러 중반 대까지 하락해 골드만삭스의 저주(?)가 현실화되는 것처럼 보였다.

그러던 골드만삭스가 지난 15일 갑자기 석유 공급과잉 현상이 이달 들어 사라졌으며 심지어 공급부족 상황에 처해 있다고 발표하면서 시장을 어리둥절하게 만들었다. 이어 석유 공급부족 상황이 연말까지 지속될 것으로 내다봤다.

그리고 국제유가는 올 하반기에 배럴당 50달러 선까지 오를 것으로 전망했다.

    </div>


</body>
</html>
````

##Float2
````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>    </title>
    <style media="screen">
    *{margin: 0;padding: 0;}
    ul {list-style: none; overflow: hidden;}
    .menu {border:1px #F00 solid;border-width: 2px; border-color: #00F;}
    .menu li{border: 1px #F00 solid; float: left;}
    </style>
</head>
<body>
    <div class="menu">
        <ul>
            <li><a href="#">menu1 </a></li>
            <li><a href="#">menu2 </a></li>
            <li><a href="#">menu3 </a></li>
            <li><a href="#">menu4 </a></li>
            <li><a href="#">menu5 </a></li>
            <li><a href="#">menu6 </a></li>
        </ul>
    </div>

</body>
</html>
````
##Float3
````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>float3</title>
    <style media="screen">
    .section1 {border: 1px #F00 solid;overflow: hidden; }
    .box1 {width: 49%;  height:300px; border: 1px #F00 solid; float: left;}
    .box2 {width: 49%;  height:300px; border: 1px #F00 solid; float: right;}
    .section2 {border: 5px blue solid; margin-top: 320px; }
    </style>
</head>
<body>
    <div class="section1">
            <div class="box1">
                box1
            </div>
            <div class="box2">
                box2
            </div>
     </div>
     <div class="section2">
        didksjdfiow ejkladsiddddd
     </div>

</body>
</html>
````
##Float4
````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>float3단레이아웃</title>
    <style>
        div{border: 1px #F00 solid;height: 80px;}
        .left {width: 100px;float: left;}
        .right {width :100px; float : right;}
        .center {margin:0 110px;}

    </style>
</head>
<body>
    <div class="left">
    left
    </div>

    <div class="right">
    right
    </div>

    <div class="center">
    center 순서를 바꿔주면 된다.
    </div>



</body>
</html>
````
