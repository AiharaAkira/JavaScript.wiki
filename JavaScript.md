# 자바스크립트
 = 프로그래밍언어

​

        -인터프리터 방식 언어 : 에러잡기 어려움

        -웹 브라우저에서 동작

​

​

# 변수 선언 및 초기화

​
```
var c;
let aa = 1111;
```


# 타입 


number, string, boolean, null, undefinded, object, function, ...

​



# var문제

## 1.global Scope(Hoisting)

```
var whyDontUse;
whyDontUse = 1111;
console.log("----------------------");

var test;
console.log(test);
console.log("----------------------");
```

## 2. 블락 무시

```
{
    var whyDontUse2;
    whyDontUse2 = 22222222;
    console.log(whyDontUse2);
}
console.log(whyDontUse2);

```


# 연산자

​

​

=-*/%

​

## 문자연산자

```
let hi = 'hi~~~~~~~';
let hi2 = 'hello~~~~~~~';
console.log(hi - hi2);//NaN(Not a Number)
```



## 복합연산자

```
x = x + 1;
console.log(++x);
console.log(x+=1);
x++;
console.log(x);
​
```


## 논리 연산자
: 결과가 boolean 나오는 거

```
let x = 10;
let y = 20;
console.log(x > y);

```


## 결합 연산자

 : &&, ||, ! : 논리연산자 여러개 묶을 때

```
let a = x > 5 && y < 10;
console.log(a);
```


## 삼항 연산자 

조건식? true:false

```
let age = 5;

let result = age>10? 'welcome' : 'gohome';
console.log(typeof result);
```


## 같다 == or ===


```
let stringNum = "10";
let numberNum = 10;

//타입을 안따짐
console.log(stringNum == numberNum);
console.log(stringNum != numberNum);
//타입을 따짐
console.log(stringNum === numberNum);
console.log(stringNum !== numberNum
```


# object

```
let me1 = {name : 'Mr.Lee', age : 20};
let me2 = {name : 'Mr.Lee', age : 20};
let me3 = me1;

console.log(me1 == me2);
console.log(me1 === me2);

console.log(me1 == me3);
console.log(me1 === me3);
console.log("--------");

console.log(0 == false);
console.log(0 === false);
console.log(null == undefined);
console.log(null === undefined);
console.log("" == false);
console.log("" === false);
```



# 조건문

```
let score = 70;

if(score >= 80){
console.log('상');
}else if(score >= 50){
console.log('중');
}else{
    console.log('하');
}

```


# 문자열포맷팅

```
let a = 6;
let b = "헤헤";

console.log(`a는 ${a}, b는 ${b}`);
```



# 반복문(for)

```
for(let i = 2; i <= 9; i++){
    console.log(i + "단");
    for(let j = 1; j <= 9; j++){
        console.log(`${i} * ${j} = ${i*j}`);
    }
}
```


# Fuction

```
function call() {
    console.log('akira');
    console.log('20');
}

```

# html에서 자바스크립트 사용

```
<button onclick="call()">ㅎㅅㅎ 이름, 나이</button>
<h3 ondblclick="twoGugu()">2단 출력</h3>
html(id)선택자

document.getElementById('[원하는 아이디]').style.[css문법];

    document.getElementById('b1').style.backgroundColor='orange';
    document.getElementById('b1').style.color='blue';
    document.getElementById('b1').style.width='220px';
    document.getElementById('b1').style.height='75px';
    document.getElementById('b1').style.fontSize='27pt';
```

# this

```
    this.style.backgroundColor='orange';
    this.style.color='blue';
    this.style.width='220px';
    this.style.height='75px';
    this.style.fontSize='27pt';
```

# 값 사용

.value
​

​

# 값 비우기

```
    myInput.value="";
```

# 커서위치 그대로

```
 myInput.focus();
```
​