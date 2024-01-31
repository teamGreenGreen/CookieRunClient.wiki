다음의 사이트를 참고하여 코딩 컨벤션을 작성했습니다.😁   
https://learn.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/coding-conventions   
https://docs.popekim.com/ko/coding-standards/pocu-csharp   

### 클래스와 구조체의 이름은 파스칼 표기법   
```c#
class PlayerManager;
struct PlayerData;
```   
### 지역 변수, 함수의 매개 변수 이름은 카멜 표기법   
```c#   
public void SomeMethod(int someParameter)
{
    int someNumber;
    int id;
}
```   
### 문자열 데이터   
- 짧은 문자열을 연결할 때는 문자열 보간($) 사용   
```c#
string displayName = $"{nameList[n].LastName}, {nameList[n].FirstName}";
```   
### 배열   
- 선언 줄에서 배열을 초기화할 때는 간결한 구문 사용   
```c#
string[] vowels1 = { "a", "e", "i", "o", "u" };
```   
- 명시적 인스턴스화를 사용하는 경우 `var` 사용 가능   
```c#
var vowels2 = new string[] { "a", "e", "i", "o", "u" };
```   
### 대리자   
- 대리자 형식을 정의하는 대신 [Func<> 및 Action<>](https://learn.microsoft.com/ko-kr/dotnet/standard/delegates-lambdas)을 사용   
```c#
Action<string> actionExample1 = x => Console.WriteLine($"x is: {x}");   

Action<string, string> actionExample2 = (x, y) =>   

    Console.WriteLine($"x is: {x}, y is {y}");   

Func<string, int> funcExample1 = x => Convert.ToInt32(x);   

Func<int, int, int> funcExample2 = (x, y) => x + y;
```   
### `new` 연산자   
- 간결한 형식의 개체 인스턴스화 중 하나를 사용   
```c#
var firstExample = new ExampleClass();
```   
```c#
ExampleClass instance2 = new();
```   
- 개체 이니셜라이저를 사용하여 간소화
```c#
var thirdExample = new ExampleClass { Name = "Desktop", ID = 37414,
    Location = "Redmond", Age = 2.3 };
```