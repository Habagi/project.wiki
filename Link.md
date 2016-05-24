
````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>css</title>
    <link rel="stylesheet" href="external.css">
      <style>
        p {border: 1px blue solid; }
        .blue {background-color: blue; }
        span { border:1px #F00 solid }
        .box{border: 1px red solid; width:100px; height: 100px;}
        {w100+h100+over+bg}
      </style>
</head>
<body>
    <h2>인라인형식</h2>
    <hr>
    <span>djfiowenfddddd</span>
    <div class="box"> text </div>
    <div style="border: ;:1px red solid; "> text </div>
    <p style="border:1 px red solid; background-color:blue"></p>

    <h2>external형식</h2>
    <hr>
    <p>hello world</p>
    <p>hello world</p>
    <p class="blue">hello world</p>
</body>
</html>
````

* `<link rel="stylesheet" href="불러올파일경로">`
* `<link rel="stylesheet" href="external.css">`
* 스타일안에 {w100+h100+over+bg } + tap 하면 자동생성