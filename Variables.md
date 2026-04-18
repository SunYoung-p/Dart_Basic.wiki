```dart
void main()
{
   var name = 'yong';
   string name_2 = 'park';

   name.length;
   name_2.length;
}
```

var 선언 시 입력되는 값의 Data Type을 자동으로 인식하여,  name_2와 마찬가지로 name도 String이 되어 String 관련 속성을 사용할 수 있다.


<br>

```dart
void main()
{
   var name;
   name = 'park';
  // name = 1;

   dynamic name_2;
   name_2 = 'park';
   name_2 = 1;
   print(name_2);
}
```

var name에 String을 넣고 나면 DataType이 String으로 저장되므로 정수형인 1을 넣을 수 없다.

그러나 dynamic 자료형은 string 넣었다가 int 넣었다가 할 수 있고

나중에 아래와 같이 어떤 자료형이 들어갔는지에 따라 구분해 줄 수도 있다.

```dart

void main()
{
   dynamic name_2;
   name_2 = 'park';
   name_2 = 1;
   print(name_2);

   if(name_2 is String)
   {
      print("name_2 is string");
   }

   if(name_2 is int)
   {
      print("name_2 is int");
   }
}
```

null safety는,  null값이 들어간 변수를 사용하다가 런타임 에러가 발생하는 걸 막아주기 위해 Dart가 설정해 둔 것으로서

기본적으로 모든 변수는 null을 허용하지 않는다

```dart

string name = null;  // 에러 발생

```

그러나, string? name으로  ?를 붙여주면 null이 들어갈 수도 있는 변수라는 걸 알려주게 된다.

그래서 name=null; 명령이 가능하다.

단, name.IsEmpty 를 쓰려면 컴파일러가 null.IsEmpty가 될 수 있으니 경고 혹은 에러를 출력한다.

따라서 이걸 코드에서 활용하려면

name?.isEmpty

혹은

if(name != null)
{
  name?.IsEmpty
}
와 같이 null 이 아닐때 쓴다라는 걸 명시해줘야 한다.  이렇게 안정감을 높일 수 있다.


final은 const와 유사한데,  한 번 값을 넣어주면 변수의 값을 변경할 수 없다는 거고

```dart

final name = 'park';
name = 'sun';  // 에러

```

late final string name으로 명시하면,   선언과 값의 입력을 동시에 하지 않는 대신에

그 다음에 반드시 입력을 해주겠다라는 의미로 late를 붙인다.

```dart

late final name;  // 에러 안 남
name = 'park';  // 이후 final과 동일함,  수정 불가
print(name);   // 반드시 값을 넣어야지만 사용 가능하다.  flutter로 API 쓸 때 요긴하다.
```

const는 compile-time에 알고 있는 값이 들어가 있어야 한다.
final과 유사하지만,  컴파일이 될 때 컴파일러가 그 값을 알고 있어야만 한다.
따라서 어플을 실행할 때 실행되는 fetchApi(); 를 사용할 때는 API에서 받아와야 하므로
const가 아니라 final이 들어가야 한다.


```dart
 const max_allowed_price = 120;  // ok
 const name = fetchApi();  // error
```


>[!Tip]
>메소드나 작은 함수 안에서는 var를 쓰고
>class의 Property를 정할 때는 String 같이 명시해주는 게 좋다.
>dynamic은 어떤 data가 들어올지 모른다는 거로, 가능한 안 쓰는 게 좋고 반드시 써야 한다면 if(var is string) 같이 조건을 넣는 게 좋다.