자바(Java)와 코틀린(Kotlin)에 익숙하신 분들이 고(Go)를 처음 접할 때 가장 어색하게 느끼는 부분 중 하나가 바로 이 `import` 방식과 모듈(패키지) 사용법입니다. 

자바/코틀린은 **'내가 사용할 클래스나 함수를 현재 내 파일의 네임스페이스로 끌어오는'** 느낌이라면, Go는 **'도구 상자(패키지) 자체를 가져와서, 쓸 때마다 그 상자 이름을 명시하는'** 느낌에 가깝습니다.

이 차이를 4가지 핵심 포인트로 나누어 비교해 드릴게요.

---

### 1. 무엇을 가져오는가? (클래스 vs 패키지)

* **Java / Kotlin:** 특정 클래스나 인터페이스, 혹은 함수(Kotlin)를 가져옵니다.
* **Go:** 특정 타입이나 함수가 아니라 **'패키지 디렉터리 전체'**를 가져옵니다. 

```java
// Java
import java.util.ArrayList; // ArrayList 클래스를 명시적으로 가져옴
import java.util.List;      // List 인터페이스를 명시적으로 가져옴

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(); // 패키지명 없이 바로 사용
    }
}
```

```go
// Go
import (
    "fmt" // fmt 패키지를 가져옴
)

func main() {
    // Println을 바로 쓸 수 없고, 항상 "패키지명.함수명" 형태로 써야 합니다.
    fmt.Println("Hello, World!") 
}
```
Go에서는 `import "fmt.Println"` 처럼 특정 함수나 구조체만 따로 가져올 수 없습니다. 무조건 패키지 단위로 가져와야 합니다.

### 2. 접근 제어자 (public/private vs 대소문자)

자바와 코틀린에서는 모듈 외부에서 사용하려면 `public` 같은 키워드를 명시해야 하죠. Go는 이 개념을 **이름의 첫 글자**로 해결합니다. (이 부분이 처음엔 아주 낯설게 느껴집니다.)

* **Java / Kotlin:** `public`, `private`, `protected`, `internal` 키워드 사용
* **Go:** **첫 글자가 대문자면 public(Exported), 소문자면 private(Unexported)**

```go
package mathutil

// Add는 첫 글자가 대문자이므로 외부 패키지에서 사용 가능 (public)
func Add(a, b int) int {
    return a + b
}

// multiply는 첫 글자가 소문자이므로 외부에서 접근 불가 (private)
func multiply(a, b int) int {
    return a * b
}
```
따라서 외부 패키지인 `fmt`에서 출력 함수를 쓸 때 `fmt.println()`이 아니라 `fmt.Println()`으로 첫 글자가 대문자인 것입니다.

### 3. 미사용 Import에 대한 태도 (경고 vs 컴파일 에러)

* **Java / Kotlin:** 사용하지 않는 import가 있으면 IDE가 회색으로 표시하고 **경고(Warning)**를 줄 뿐, 컴파일과 실행에는 문제가 없습니다.
* **Go:** 사용하지 않는 패키지를 import 해두면 **컴파일 에러(Strict Error)**가 발생합니다.

Go는 컴파일 속도와 바이너리 크기 최적화에 극도로 집착하는 언어입니다. 불필요한 의존성은 아예 빌드 단계에서 차단해 버립니다.

### 4. Go에만 있는 특이한 Import 방식

Go에서는 자바/코틀린에 없는 두 가지 독특한 import 패턴이 있습니다.

**① 별칭(Alias) 지정하기**
패키지 이름이 너무 길거나 충돌할 때, 패키지명 앞에 별칭을 붙일 수 있습니다.
```go
import (
    myfmt "fmt" // fmt 패키지를 myfmt라는 이름으로 부르겠음
)

func main() {
    myfmt.Println("Hello")
}
```

**② 블랭크 식별자 (`_`)**
"이 패키지의 함수를 직접 호출하진 않겠지만, 이 패키지가 메모리에 로드될 때 실행되는 초기화 코드(`init()` 함수)는 실행하고 싶어!" 할 때 사용합니다. (주로 데이터베이스 드라이버를 로드할 때 많이 씁니다.)
```go
import (
    _ "github.com/lib/pq" // Postgres 드라이버의 init()만 실행하고 컴파일 에러는 회피
)
```

---

### 💡 요약: 마인드셋 바꾸기

자바나 코틀린에서는 코드를 작성할 때 `List`, `Map` 처럼 이름만 툭툭 던지고 IDE의 자동완성(Auto-import)에 의존하는 경우가 많습니다. 

하지만 Go를 작성하실 때는 **"이 함수/구조체가 어느 패키지 소속인가?"**를 항상 문장에 포함한다고 생각하시면 편합니다. `fmt.Println()`, `strings.Split()`, `time.Now()` 처럼 **[소속.이름]** 형태가 Go의 기본 문법이자 철학(명시성, Explicit)입니다.

Go의 이런 패키지 철학은 코드가 길어지더라도 "아, 이 함수는 `strings` 패키지에서 온 거구나" 하고 출처를 명확하게 알 수 있게 해주는 장점이 있습니다.
