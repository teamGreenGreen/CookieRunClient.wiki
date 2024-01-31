다음의 사이트를 참고하여 코딩 컨벤션을 작성했습니다.😁   
https://learn.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/coding-conventions   
https://docs.popekim.com/ko/coding-standards/pocu-csharp   

### 클래스, 구조체 이름   
- 파스칼 표기법   
```c#
class PlayerManager;
struct PlayerData;
```   
### 지역 변수, 함수의 매개 변수 이름   
- 카멜 표기법   
```c#   
public void SomeMethod(int someParameter)
{
    int someNumber;
    int id;
}
```   
### 대부분의 메서드   
- 파스칼 표기법   
```c#
public uint GetAge()
{
    // 함수 구현부...
}
```   
### public 메서드가 아닌 경우   
- 카멜 표기법   
```c#
private uint getAge()
{
    // 함수 구현부...
}
```   
### 상수   
- 상수의 이름은 대문자로, 밑줄로 단어 분리   
```c#
const int SOME_CONSTANT = 1;
```   
### 상수로 사용하는 개체형 변수   
- `static readonly` 사용   
```c#
public static readonly MyConstClass MY_CONST_OBJECT = new MyConstClass();
```   
### 초기화 후 값이 변하지 않는 변수   
- `readonly` 선언   
```c#
 public class Account
 {
     private readonly string mPassword;
    
     public Account(string password)
     {
         mPassword = password;
     }
 }
```   
### 부울 변수   
- `b`를 붙인다.   
```c#
 bool bFired;			    // 지역변수
 private bool mbFired;		// private 멤버변수
```   
### 부울 프로퍼티
- `Is`,`Has`,`Can`,`Sould` 중 하나를 붙인다.   
```c#
 public bool IsFired { get; private set; }
 public bool HasChild { get; private set; }
 public bool CanModal { get; private set; }
 public bool ShouldRedirect { get; private set; }
```   
### 인터페이스   
- `I`를 붙인다.   
```c#
 interface ISomeInterface;
```   
### 열거형   
- `E`를 붙인다.   
```c#
 public enum EDirection
 {
     North,
     South
 }
```   
### 구조체
- `S`를 붙인다.   
```c#
 public struct SUserID;
```
### `private` 멤버 변수   
- `m`을 붙인다.   
```c#   
 public class Employee
 {
     public int DepartmentID { get; set; }
     private int mAge;
 }
```   
### getter, setter   
- getter와 setter대신 프로퍼티 사용   
+ 틀린 방식:   
```c#
 public class Employee
 {
     private string mName;
     public string GetName();
     public string SetName(string name);
 }
```   
+ 올바른 방식:
```c#
 public class Employee
 {
     public string Name { get; set; }
 }
```   
### float   
- double이 반드시 `f`를 붙여준다.   
```c#
float f = 0.5F;
```   
### switch   
- 언제나 `default:` 케이스 넣는다.   
```c#
 switch (number)
 {
     case 0:
         ... 
         break;
     default:
         break;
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