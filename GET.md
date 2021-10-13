
# GET

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="test.js"></script>
</head>
<body>
    이름 <input id="i1" type="text">
    <p></p>
    아이디 <input id="i2" type="text">
    <p></p>
    비밀번호 <input id="i3" type="text">
    <p></p>
    <button onclick="call()">버튼</button>

    <hr>

    <a href="test3.html?aa=1&bb=2">1+2 계산하기</a>
</body>
</html>


```

> **﻿location.href='test3.html?a='+i1.value+'&b='+i2.value+'&c='+i3.value;**<br>
> 자바스크립트에서 다음 페이지에서 원하는 값을 가져올 수 있도록 코딩


```
function getParameterByName(name) { name = name.replace(/[\[]/, "\\[").replace(/[\]]/, "\\]");
 var regex = new RegExp("[\\?&]" + name + "=([^&#]*)"), results = regex.exec(location.search); 
 return results == null ? "" : decodeURIComponent(results[1].replace(/\+/g, " ")); 
}

let name = getParameterByName('a');

let id = getParameterByName('b');

let pw = getParameterByName('c');

let aa = getParameterByName('aa');
let bb = getParameterByName('bb');

let hab = parseInt(aa) + Number(bb);



document.write(

    '<h1>이름 : ' + name + '<h1>'+
    '<h1>id : ' + id + '</h1>'+
    '<h1>pw : ' + pw + '</h1>'+
    '<h1>pw : ' + hab + '</h1>'
  



);
```


> 기본적으로 자바스크립트 내장 함수인
> location.search를 이용하여 URL 물음표 뒤에 있는 파라미터들을 가져올 수 있다.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="test3.js"></script>
</head>
<body>
    내가입력한 그값 받기(url에서 값을 추출) 

</body>
</html>
```

```
function getParameterByName(name) { name = name.replace(/[\[]/, "\\[").replace(/[\]]/, "\\]");
 var regex = new RegExp("[\\?&]" + name + "=([^&#]*)"), results = regex.exec(location.search); 
 return results == null ? "" : decodeURIComponent(results[1].replace(/\+/g, " ")); 
}

let name = getParameterByName('a');

let id = getParameterByName('b');

let pw = getParameterByName('c');

let aa = getParameterByName('aa');
let bb = getParameterByName('bb');

let hab = parseInt(aa) + Number(bb);



document.write(

    '<h1>이름 : ' + name + '<h1>'+
    '<h1>id : ' + id + '</h1>'+
    '<h1>pw : ' + pw + '</h1>'+
    '<h1>pw : ' + hab + '</h1>'
  



);
```


## 정규식 표현을 이용한 함수.

```

function getParameterByName(name) { name = name.replace(/[\[]/, "\\[").replace(/[\]]/, "\\]"); var regex = new RegExp("[\\?&]" + name + "=([^&#]*)"), results = regex.exec(location.search); return results == null ? "" : decodeURIComponent(results[1].replace(/\+/g, " ")); }
```




## 모든 파라미터를 객체 형식으로 가져오는 함수



```
function get_query(){ var url = document.location.href; var qs = url.substring(url.indexOf('?') + 1).split('&'); for(var i = 0, result = {}; i < qs.length; i++){ qs[i] = qs[i].split('='); result[qs[i][0]] = decodeURIComponent(qs[i][1]); } return result; }


var result = get_query(); //result { category: "1060192", }
```










https://mine-it-record.tistory.com/278

﻿