다음의 사이트를 참고하여 코딩 컨벤션을 작성했습니다.😁   
https://learn.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/coding-conventions   
https://docs.popekim.com/ko/coding-standards/pocu-csharp   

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
