```dart
void main(){
   var five = true;
  List<int> number = [1,2,3, if(five) 5,];  //   number.add(5); 

  print(number); // 1,2,3,5
}
```

Dart에서는 List 원소에 if를 넣어서 값을 추가하거나 추가하지 않고 넘어갈 수 있다.


```dart

void main(){
   String name = "park";

   String name_2 = "$name Sunyong";

   int age = 31;

   print("$name_2 , his age is ${age+3}");  // park Sunyong , his age is 34
}

```

이렇게 String Interpolation 을 지원한다.  문자열 안에 넣거나,  숫자에 값을 더하는 등 가능하고

문자열은 큰따옴표(") 작은따옴표(') 모두 사용 가능하지만

작은따옴표를 출력할 때는 이스케이프 문자 \' 로 적어야 한다.


<br>

```dart
void main()
{
  var oldFriends = ['one', 'two'];
  var newFriedns = [
    'three', 
    'four',  
    for (var name in oldFriends) "hello $name",];

   print(newFriedns);   // [three, four, hello one, hello two]
}
```

이렇게 for문을 넣어주는것도 가능하다.  이게 Collection if,  Collection for 이다.

<br>

```dart

void main()
{
   Map<int, bool> Age = {
      10: false,
      20: true,
      30: false,
   };

   print(Age);  // {10: false, 20: true, 30: false}
}
```

Dictionary 같이 key: value로 이루어진 Map 자료형도 있다.


<br>

```dart

void main()
{
   List<Map<String, Object>> val = [
      {
         'name' : 1,
         'xp' : 1999
      }
   ];

   print(val);  // [{name: 1, xp: 1999}]
}
```

이렇게 다소 복잡하지만 List와 Map을 혼용해 쓸 수 있고  Object로 넣으면 어떤 자료형이든 추가가 가능하다.

단, players, movies 등 key와 value로 이루어진 뭔가를 만들어야 할 때는 class를 쓰는 게 더 좋다.



```dart
void main() {
  Set<int> numbers = {1,2,3,4};
  numbers.add(1);
  print(numbers);  // 1,2,3,4
}
```

Set과 List의 차이점은 Set은 모든 요소가 반드시 유니크하다는 것이다.

List는 일단 중괄호가 아니라 대괄호를 쓰기도 하고,  위 코드처럼 add를 넣어주면 1,2,3,4,1로 추가되지만 Set은 대괄호를 쓰고,  모든 요소가 중복되지 않는다. 

항상 하나씩만 있어야 한다.

>[!Tip]
>num type은 int, double 모든 값을 가질 수 있는 정수형 data type이다.