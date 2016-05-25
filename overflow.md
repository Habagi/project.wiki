
* 주어진 영역에서 벗어난 박스를 보여지게 하게 해주는 태그
* 모든 디자인을 표현할 수 있다.
* 오남용되는 경우가 있다.
* space를 사용하지 않는 경우, 박스를 뚫고나간다. 

* 종류 2가지

1. visible : 내용이 넘어간 박스밖도 보여준다
2. hidden : 내용이 넘어간 박스밖을 숨겨준다.

* ` .box img{width: 100% }` 을 주면 넓이에 맞춰져서 높이가 안맞는다.<br>
그래서  over flow: hidden을 스타일에 적용 (width 100%만 적용)
* margin-top:-30px -함께써서 적용가능



````

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>overflow</title>
    <style>
    .box{ width: 200px; height: 200px; border: 1px #F00 solid; overflow: hidden;}
    .box img{width: 100%; margin-top:-30px }
    .visible {border: 1px #F00 solid; height: 300px;}
    .visible ul{margin: 0;padding: 0;}
    .visible li {border: 1px #F00 solid; }
    .visible li.first {width: 300px; height: 300px; overflow :hidden; float: left;margin-top: -20px;}
    .visible li.first img {width:100%; }
    .visible li.first +li {margin-top: -20px;}
    </style>
</head>
<body>

    <div class="box">
    <img src="../images/macaron.jpg" alt="" />
    </div>
    <div class="visible">

        <ul>
            <li class="first"><img src="../images/macaron.jpg" alt="" /></li>
            <li>마카롱</li>
            <li></li>
        </ul>
    </div>







</body>
</html>
````