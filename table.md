## table의 기본구조

````
<table>  
   <tr>
     <th = 진한 제목> or <td = 본문 >
     </th> or </td> 
     X n개 가능
   </tr>
</table>

````
 
* tr = table row 한줄
* td = table data 한칸

* **<thead></thead> <tfoot></tfoot> <tbody></tbody> 접근성의 순서지키기 **

***

````
thead / tfoot = 필수요소 x
tbody = 필수요소 o
summary = 필수요소 x
colgroup = 색을 넣을 때 필요, 표의 크기 조정

````

***

* 셀 합치기 
````
ex : th colspan = "2" / td colspan = "3"`
   : th rowspan = "2" 가로
````

** tbody / tfoot 각각의 범위 내에서만 합칠 수 있다. **


***

* 읽는 방향 (접근성) 설정하기

````
th scope = "col"
th scope = "row"

금융권사에서 표를 이용할 때에 복잡할 경우
th나 td에게 고유 아이디를 부여해 
(ex: td headers = "f1 f24 c44 g11") 강제적으로 읽어주는 아이디를 잡아준다.

````
* 참고 사이트 : http://e-rooms.tistory.com/entry/scope-of-Table%ED%85%8C%EC%9D%B4%EB%B8%94%EC%97%90-%EC%8A%A4%EC%BD%94%ED%94%84-%EC%A7%80%EC%A0%95%ED%95%98%EA%B8%B0


***

