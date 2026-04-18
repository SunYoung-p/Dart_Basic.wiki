```dart
String sayHello(String name) => "Hello $name";

void main(){
  print(sayHello('Park'));  // Hello Park
}
```
fat arrow syntax 를 사용하면 (=>) 이건 곧바로 return 하라는 의미가 된다. return "Hello $name" 과 같다.

```dart
num plus(num a, num b) => a+b;  
```

이것도 동일함

<br>

Dart는 named parameter를 지원한다.

```dart
sayHello({name, country, age})
{
   return "Hello $name, your country is $country, your age is $age";
}

void main()
{
   print(sayHello(
      name: 'Park',
      country: "kor",
      age : 12,
   ));   // Hello Park, your country is kor, your age is 12
}
```

sayHello 함수를 호출할때  sayHello('Park', 'Kor', 12) 라고 하면

반드시 이 순서를 지켜야 하고,  첫 번째 원소는 이름, 두 번째는 나라, 세 번째는 나이라는 걸 기억해야만 한다.

그러나 위와 같이 named parameter를 쓰면,  순서를 기억하지 않아도 될 뿐만 아니라

이 함수에 어떤 인자가 무슨 의미인지를 명확히 알 수 있다.  (name, country, age를 명시함으로써)

함수 선언부에는 중괄호 {} 로 감싸주면 named parameter를 쓰겠다는 의미가 된다.

그리고 String sayHello({name="anon", age=99, country="kor})  과 같이 default value를 지정해주면

name이 없더라도 name이 부여되기 떄문에,  Null Safety에 의한 컴파일러의 경고를 무시할 수 있다.

<br>

그런데 만약 사용자가 sayHello() 라고 아무 것도 없이 호출할 수도 있는데

위 내용 처럼 default value를 넣을 수도 있고 아니면  required type을 추가해줄 수 있다.

```dart
String sayHello({
  required name,
  required age,
  required country,
})
```

이렇게 해 주면,  해당 함수를 호출할 때 반드시 3개의 인자를 넘겨줘야만 한다.

그렇지 않으면 컴파일 에러가 발생하여 오류를 줄여준다.

>[!Tip]
>함수의 매개변수가 2개 이하는 Posional Parameters,  3개 이상부터는 Named Parameters 를 쓴다
>로그인처럼 default value를 셋팅할 수 없는 함수 호출은 required를 써 주고, 아니면 defalut value 쓴다.

<br>

<br>

```dart
String sayHello(String name, int age,
 [String? country="Kor"])
  => "Hello $name !, your age is $age, you come from $country";

void main()
{
   var text = sayHello("Park", 31);  // Hello Park !, your age is 31, you come from Kor

   print(text);
}
```

만약 Positional Parameter 를 쓰고 싶은데  country 만은 넣어도 되고 안 넣어도 되는 변수로 만들고 싶다면 위와 같이 대괄호로 감싸고,  null 일 수도 있다는 ? 표시 해주고,  default value를 넣어주면 정상 작동한다.

단, named parameter가 더 자주 쓰인다.

<br>

```dart
String capitalizeName(String? name) =>
 name?.toUpperCase() ?? "Anon";

 void main()
 {
    print(capitalizeName('Park'));  // Park
    print(capitalizeName(null));   // Anon
 }
```

위 함수는 User가 보낸 name을 대문자로 변환해 준다.
단, User가 Null을 보낼 수도 있는 경우를 대비하는데
기본적으로 함수의 매개변수를 String? name으로 처리하면 일단 null을 받을 수는 있다.
그러나 name.toUpperCase() 부분에서 에러가 발생한다. null인데 메소드를 쓸 수는 없기 때문인데

```dart
if( name!= null) { return name.toUpperCase(); }   return "Anon";

name != null ? return name.toUpperCase();  :  "Anon";

name?.toUpperCase() ?? "Anon;
```

모두 같은 동작을 한다.  3번째에 쓰인 ?? 는 QQ (Question Question) 연산자인데
좌항이 null이면 우항을 사용하겠다는 의미이다.
단, 좌항이 null일 경우를 대비해 일단 문법적으로는 맞도록 name? 로 물음표를 추가한다.

또 null aware parameter도 있다.

```dart
name ??= "Park";
```

name이 null이라면 name에 Park을 집어넣는다.