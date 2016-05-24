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
h1 { color:blue; font-size:12px; }
기본 css style 구조
****


*****

external 방식을 많이 쓴다.

<link rel="stylesheet" href="불러올파일경로">
    <link rel="stylesheet" href="external.css">