다음의 사이트를 참고하여 코딩 컨벤션을 작성했습니다.😁   
https://learn.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/coding-conventions   
https://docs.popekim.com/ko/coding-standards/pocu-csharp   

### 배열   
- 선언 줄에서 배열을 초기화할 때는 간결한 구문 사용   
```cs
string[] vowels1 = { "a", "e", "i", "o", "u" };
```   
- 명시적 인스턴스화를 사용하는 경우 `var` 사용 가능   
```cs
var vowels2 = new string[] { "a", "e", "i", "o", "u" };
```   
