# 컨셉

1. **가독성** : 협업 환경에서 서로의 코드를 적극 재사용하기 위해서입니다.
2. **유지보수성** : 프로젝트는 계속 확장될 것이기 때문입니다.
3. **안정성** : 예기치 못한 오류를 방지하기 위해서입니다.
4. **성능**
5. **메모리**
6. **편의성**

# Using

- using 지시자를 적극 활용합니다.
    
    ```cpp
    using namespace std;
    using namespace DirectX;
    ...
    ```
    
    - **이유** : using 지시자가 이름 충돌 가능성을 높일 순 있지만 소규모 토이 프로젝트에서는 오히려 편의성을 강화하기 때문에 사용합니다.

# 네임 스페이스

- **전역함수** : namespace대신 static class로 묶습니다.
    
    ```jsx
    class MyMath
    {
    	static void Func1();
    	static void Func2();
    	...
    };
    ```
    
- 엔진과 클라이언트는 네임 스페이스 범위를 가집니다
    
    ```cpp
    // Engine 프로젝트
    namepsace Engine
    {
    
    }
    
    // Client 프로젝트
    namespace Client
    {
    
    }
    ```
    

# 주석 스타일

```cpp
// 매개변수:
//   record: 주어진 레코드에 데이터베이스 ID가 없다면
//   데이터베이스로부터 할당된 ID를 저장하도록 레코드 객체를 수정한다.
// 예외발생:
//   openDatabase()를 먼저 호출하지 않은 상태에서
//   이 메서드를 호출하면 DatabaseNotOpenedException 예외가 발생한다.
int saveRecord(Record& record);
```

# 중괄호

- 코드의 안정성을 위해서 중괄호는 생략하지 않습니다.

```cpp
void someFunction()
{
	// 1줄짜리 코드 블럭에도 중괄호를 모두 작성합니다.
	if(condition())
	{
		cout << "condition was true" << endl;
	}
	else
	{
		cout << "condition was false" << endl;
	}
}
```

# 증감연산자

- 단항 연산자는 **전위 증감 연산자**를 우선으로 사용합니다. 이유는 성능에 유리하기 때문입니다.
    
    ```jsx
    for(int i = 0; i < 10; ++i) { ... }
    ```
    
- 한 줄로 처리하여 가독성을 향상 시킬 수 있는 경우에는 후위 증감 연산자를 고려할 수 있습니다.
    
    ```jsx
    // 두 줄 짜리 코드
    Objects[i];
    ++i; // 
    -----------------
    // 한 줄 짜리 코드
    Objects[i++];
    ```
    

# 상수

- 코드의 안정성을 위해 상수버전 비상수버전 구분합니다.
- **매직 넘버**(예를들어, $\pi$)같은 숫자는 상수 헤더파일(**Constants.h**)에 모아 놓습니다.
- 비상수 함수와 상수 함수 간에 코드중복은 const_cast를 통해 해결합니다. (아래코드 참고)
    
    ```cpp
    class TextBlock {
    public:
        // ...
    
        const char& operator[](std::size_t position) const  // 상수 버전
        {
            // ...
            return text[position];
        }
    
        char& operator[](std::size_t position)  // 비상수 버전
        {
    				// 상수 멤버 함수를 static_cast캐스팅을 통해 호출하고,
    				// const_cast로 반환형의 const를 제거한 후 반환한다.
            return const_cast<char&>(
                static_cast<const TextBlock&>(*this)[position]
            );
        }
    
        // ...
    
    private:
        std::string text;
        // ...
    };
    ```
    
    - 예외적으로 1~2줄짜리 함수는 편의상 코드 중복을 허용합니다.

# 함수명

- 첫 문자는 대문자로 시작합니다.
- 단어는 대문자로 구분합니다.
    
    ```cpp
    IsNum
    ```
    

# 변수명

1. **멤버 변수** : mObject
2. **전역 변수** : gObject
3. **매개 변수** : _object
4. **지역 변수** : object
- **컨테이너** : 위의 규칙에 -s, -es를 붙입니다.

# 매크로

- 매크로는 **대문자**로 작성합니다.
    
    ```cpp
    #define GAME GameInstance::GetInstance()
    ```
    
- 매크로는 **언더바(_)**를 통해 구분합니다.
    
    ```cpp
    #define TIME_DELTA GameInstance::GetInstance()->GetTimeDelta();
    ```
    

# 자원관리

- **Comptr** : 컴객체에 대해 사용합니다.
- memory 라이브러리
    - **shared_ptr** : 일반적인 객체에서 사용합니다.
    - **unique_ptr** : 매니저 클래스에서 사용합니다.
    - **weak_ptr** : 상호 참조 상황에서 사용합니다.

# 사용자 정의 자료형

- **클래스** : 대문자로 시작하며, 대문자로 구분됩니다.
    
    ```jsx
    class GameObject
    {
    	...
    };
    ```
    
- **구조체** : **tag**로 시작하며 typedef를 통해 이름을 재정의합니다.
    - 접미사로 **Desc**가 붙습니다.
    
    ```cpp
    typedef struct tagObjectDesc
    {
    	...
    } ObjectDesc;
    ```
    
- **열거체 :** enum class를 활용하며, 대문자로 시작하고 대문자로 구분됩니다.
    - 접미사로 **Type**이 붙습니다.
    
    ```jsx
    enum class ItemType
    {
    	Sword,
    	Armor,
    	...
    };
    ```
    

# 클래스 선언 순서

- 위에서부터 아래로.
    1. 생성자
    2. 복사생성자
    3. 복사대입연산
    4. 소멸자
    5. 연산자 오버로딩
    6. public 함수
    7. public 변수
        1. public 변수 일반적으로 허용하지 않는다.
        2. 예외적으로 static 변수는 public을 허용한다.
    8. protected 함수
    9. protected 변수
    10. private 함수
    11. private 변수

```cpp
class Vec3
{
public:
	Vec3();
	Vec3(const Foo& _rhs);
	Vec3& operator=(const Foo& _rhs);
	~Vec3();
	
	friend Vec3 operator+(const Vec3& lhs, const Vec3& rhs);
		
public:
	void Foo() const;
	
public:
	static Vec3 XUnit;	
	
protected:
	virtual void Boo();
	
protected:
	float x, y, z;
	
private:
	void Bar();
	
private:
	float w;	
}
```