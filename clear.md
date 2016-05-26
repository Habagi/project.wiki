* float를 적용한 div의 길이나 높이가 가장 긴 부분에 박스가 붙는다.
* left는 왼쪽 도형에 right는 오른쪽 도형에 옮겨진다.
* both = 두 상자 중 값이 가장 긴 박스 밑에 붙겠다는 태그
* margin-top을 적용하면 html부터 시작하기 때문에 붙는 상자에 margin을 적용해줄때에는 상단의 상자의 길이도 포함한다.
* span = 문장단위로 영역지정
* em은 중요 / st는 강조




````
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style type="text/css">
        .h-left{ border:1px #F00 solid; float:left;}
        .h-right{width:300px; height:80px; border:1px #F00 solid; float:right; margin-bottom:10px;}
        .h-content{width:350px; height:30px; border:1px #F00 solid; clear:left;}
    </style>
</head>
<body>
    <div class="h-left"><img src="http://static.naver.net/newsstand/up/2013/0813/nsd114420405.gif" alt=""></div>
    <div class="h-right"><img src="" alt=""></div>
    <div class="h-content">
        <button>구독하기</button>
        <button>이용자한마디</button>
        <button>소셜보내기</button>
        <span>2016-5-26</span>
    </div>
    
    
    
</body>
</html>
````