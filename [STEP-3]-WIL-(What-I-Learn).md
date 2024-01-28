# 학습 내용

[실습 내용 gist](https://gist.github.com/99winnmin/d478a1efc04ffca0128af86144df3a67)

## 리플렉션

리플렉션이란 Java에서 Class에 대한 정보를 동적으로 가져와 읽고, 조작할 수 있도록 하는 Java의 API이다. 런타임시 클래스, 메소드, 필드의 정보를 동적으로 접근할 수 있으며, 인스턴스를 생성하고 메소드를 호출하고 필드의 값까지 변경할 수 있게 해준다.

IntelliJ에서 자동 완성이나 Spring의 Bean 등에서 사용하고 있다.

### 사용 방법

```java
Class<?> clazz = ClassName.class
```

위와 같은 코드를 통해 class 객체를 가질 수 있고, 이 객체를 통해 클래스의 생성자, 필드, 메소드 등의 다양한 정보를 접근하고, 조작할 수 있다.

```java
// 클래스의 생성자들 가져오기
Constructor<?>[] constructors1 = clazz.getConstructors();
Constructor<?>[] constructors2 = clazz.getDeclaredConstructors();

// 클래스의 필드들 가져오기
Field[] fields1 = clazz.getFields();
Field[] fields2 = clazz.getDeclaredFields();

// 클래스의 메소드들 가져오기
Method[] methods1 = clazz.getMethods();
Method[] methods2 = clazz.getDeclaredMethods();
```

위에 코드처럼 clazz 변수로 생성자, 필드, 메소드를 가져올 수 있다.

Decleared가 붙은 것과 안붙은 것이 있는데 둘의 차이는 Decleared가 붙어있으면 모든 항목들을 가져오고, 붙어있지 않다면 접근 가능한 항목들만 가져온다. 만약, private로 인해 접근이 불가능해도, Decleared…을 통해 해당 항목을 가져올 수 있다.

```java
// 클래스 객체를 통해 인스턴스 생성
Object instance1 = clazz.newInstance();

// 파라미터가 있는 생성자에서 인스턴스 생성
Parameter[] params = constructor.getParameters();
Object[] initArgs = new Object[params.length];

...(initArgs에 값 넣어주기)

Object instance2 = constructor.newInstance(initArgs);
ClassName className = (ClassName) instance2;
```

위 코드는 clazz 변수를 통해 새로운 인스턴스를 생성하는 코드이다. 생성된 인스턴스는 Object 타입으로 반환되며 필요시 타입 캐스팅을 해주어야 한다. 만약, 파라미터가 있는 생성자를 통해 인스턴스를 생성하려면 파라미터의 값을 Object[] 타입의 객체에 넣어줘야 한다. 당연히 length는 파라미터 개수와 같아야 한다. 

```java
Object instance = clazz.newInstance();

// 클래스 객체를 통해 메소드 실행
method1.invoke(instance);

// 파라미터가 있는 메소드 실행
Parameter[] params = constructor.getParameters();
Object[] initArgs = new Object[params.length];

...(initArgs에 값 넣어주기)

method2.invoke(instance, initArgs);
```

위 코드는 clazz 변수를 통해 메소드를 실행할 수 있는 코드이다. 생성자를 통해 인스턴스를 생성하는 것과 비슷하다. `method.invoke(instance)` 를 통해 실행하고 파라미터가 있으면 역시 파라미터 객체를 만들어주고 값을 넣어준 후 `invoke` 함수에 넣어줘야 한다.

```java
// 클래스 객체를 통해 필드의 값 변경
Field field = clazz.getDeclaredField("name");

// 접근 불가능한 필드도 접근 가능하도록 설정
field.setAccessible(true); 
field.set(instance, value);
```

마지막으로 위 코드는 instance의 name필드 값을 변경하고 있다. `field.setAccessible(true);` 를 통해 접근이 가능하도록 설정하고, `field.set(instance, value);` 로 내가 원하는 값으로 설정해줄 수 있다.

### 단점

리플렉션의 단점은 성능적으로 좋지 않다고 한다. 왜냐하면 컴파일러는 리플렉션을 통해 동적을 생성되기 때문에 컴파일시에 컴파일러는 해당 객체의 타입을 알지 못하여 매번 클래스 타입, 생성자 등 런타임에서 타입 체크를 하는 검증 과정을 거쳐야 하는 오버헤드가 발생하기 때문이다. 

다른 문제로 보안상에 문제가 있다. 리플렉션을 사용하면 접근 제어자가 private일지라도 `getDecleared...` 으로 모든 항목들이 가져와지고, `setAccessible(true);` 를 통해 private field에 접근 가능하도록 해주기 때문이다.