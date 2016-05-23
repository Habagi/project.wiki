***
확장자 (.io) => input과 output으로 보면된다.
입력과 출력의 기능적인 일을 하는 컨텐츠다. 
***
### input이란? 
* <input/> : 엘리먼트 
* type : 속성  
* type의 종류

1. text = 텍스트를 입력받을 때 사용한다.
2. password = 비밀번호 형식으로 텍스트가 비공개로 적혀진다.
3. radio = 단일 선택법 툴
4. checkbox = 다중 선택법 툴
5. button(자주X) = 범용 버튼 (용도가 정해지지 않다.)
6. submit = 전송할 때 쓰는 버튼
7. reset(자주X)  = 폼의 내용을 초기화할 때 사용
8. file = 파일을 업로드할 수 있는 공간

***

````
1. <input type="text"/> = 입력칸이 생긴다.
2. <input type="password"/> = 비밀번호형식
3. <input type="button" value="확인"/>
4. <input type="submit" /> = 익스플로러, 크롬, 파이어 폭스에 따라
<br> /제출/쿼리 전송/ 질의 보내기/ 다르기때문에 내가 값을 정해주어야 한다.
<br> <input type="submit" value="전송" /> 
5. <input type="file" /> = 익스플로러에 따라 디자인이 다른 형태를 가지고 있다. (기능은 동일)
6. 찾아보기는 디자인을 바꿀 수 없다. ( 디자인을 바꾸려면 내가 개발해서 만들어야 한다. )

````

***

````
<fieldset></fieldset> + <Legend></Legend> 늘 함께 따라다닌다.
<fieldset>
<legend> </legend>
<ul>
<li>
<label for="userid"> <input type="text" name="userid" placeholder="아이디"> </label>
label for = 호환용 / label = 이름용
</li>
</ul>
</fieldset>
````

* input이 사용되는 케이스에는 무조건 ** <fieldset></fieldset> + <Legend></Legend> ** 로 감싸주어야 한다. 
* 입력 창이 있을 때는 감싸주는 것 (fieldset+legend) 이 좋다

** label은 안 써도 괜찮지만, 접근성, 프로젝트에서 꼭 써야하는 경우가 있으며, 되도록 쓰는 것이 좋다.**

***

### label 주의점

````
<fieldset></fieldset> + <Legend></Legend> 늘 함께 따라다닌다.
<fieldset>
<legend> </legend>
<ul>
<li>
<label for="userid"> <input type="text" name="userid" placeholder="아이디"> </label>
label for = 호환용 / label = 이름용
</li>
</ul>
</fieldset>
````
 
* label for man과 id man과 같아야한다
*  `< label for " 라벨 고유이름 " > 보여지는 부분 </label >`
*  `<input type = "종류"  id = " 고유이름" >`
*  `input 속성에 따라 < label for=""><input type ="" name="" id="">  label  for과 name 같은 고유이름 붙여주기`
*  name은 실무 시 빈 공간으로 둔다
*  radio는 name으로 같은 그룹으로 잡아 단일 선택을 하도록 해야한다.
* 아이디 창의 입력하면 아이디라고 인식할 수 있도록 label을 적어준다
* 라벨을 만들어주고 고유번호를 발급해줘야한다.
* `<label for="userid">아이디 <input type="text" id="userid"/> </label>`
* 라벨을 넣는 이유 : 아이디라는 한글 위를 클릭해도 해당상자 안 커서가 찍힌다.

***

## 주요 총정리

* input이 있으면 type속성이 늘 따라간다.
* 중요 속성 : text password radio checkbox submit과 범용버튼구분
* label은 잇풋을 이어줄수있는것/고유번호를 등록/ for가 붙어야 연결
* 코딩시 라벨을 꼭 넣기(소수의 사람들이 불편함을 겪는다.)
* input이 들어가면 fieldset으로 감싸줘야한다. input이 있을때, fieldset이용
* fieldset을 사용할때 legend는 필수, 
* input이 나오면? label / fieldset / legend 가 자동으로 따라와야한다.
* name = 에 대해서는 j-query를 배울 때, 더 쉽게 이해할 수 있다.

