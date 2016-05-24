***
* div - 하나의 속성에 대해 : 설명하고 ;로 끝내줘야한다.
`<div style="border:1px red solid; width:100px; height:100px;"> </div>`

***

* inline 방식의 스타일링 
````
<body>
<p style="border:1px red solid; background-color:blue"></p>
</body>
````
* external 방식의 스타일링
````
<head>
  <title></title>
   <style> 
     p{border: 1px red solid}
   </style>
</head>
````
* style 태그로 적용하면 일일히 적용할 필요가 없다. 

````
예시 : 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>css</title>
    <style>
        span { border:1px #F00 solid }
    </style>
</head>
<body>
    <span>예시</span>
    <div style="border:1px red solid; "> text </div>
</body>
</html>

````

***

* class = class로 적용해서 따로 네임을 주고 클래스 이름을 가진 것들만 태그가 적용된다.

````
<head>
<title> </title>
<style>
 .상자 {css 구조}
</style>
</head>
<body>
<div class="상자">
</body>
````

***

* external 방식을 많이 쓰지만, inline 방식 또한 필요하다. 

***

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