````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>margin</title>
    <style>
        .box {
            height: 1000px; width: 1000px; border:1px #F00 solid ;
            margin : 0 auto;
            }
    </style>
</head>
<body>
        <div class="box"> </div>

</body>
</html>
````
* box가 가운데로 정렬 : (margin:0 auto) ; border의 규칙처럼 적용이 된다.(1, 2, 1, 2) : 양옆 = auto
* top과 bottom = margin = 0px
* 1000고정값있으니 유지
* 나머지는 auto로 자동으로 채우기때문에 width값이 구체적으로 있어야함

***

* margin의 종류
1. margin ;
2. margin-top ;
3. margin-left ;
4. margin-right ;
5. margin-bottom ;

