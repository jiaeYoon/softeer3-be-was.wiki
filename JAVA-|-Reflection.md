## Java Reflection이란
- 구체적인 Class Type을 알지 못하더라도 해당 Class의 method, type, variable들에 접근할 수 있도록 해주는 자바 API
- **Runtime에 동적으로 특정 Class의 정보를 추출**할 수 있는 프로그램 기법

## Java Reflection in Spring
1. **컨트롤러 및 핸들러 메서드 찾기**   
Reflection을 사용하여 애플리케이션을 시작할 때 런타임에 클래스들을 스캔  
->  @RequestMapping 등의 어노테이션을 분석하여 핸들러 메서드를 찾는다

2. **의존성 주입**   
Reflection을 사용하여 런타임에 클래스의 필드 및 메서드를 분석하고, 필요한 의존성을 찾아서 주입한다

3. **빈(Bean) 객체 생성**   
Reflection을 사용하여 런타임에 빈 객체를 생성하고 초기화한다

4. **AOP (Aspect-Oriented Programming)**   
Reflection을 사용하여 프록시 객체를 생성하고, 해당 프록시를 통해 원본 메서드를 호출하면서 AOP 기능을 수행한다

5. **스프링 MVC의 데이터 바인딩 및 검증**   
@ModelAttribute 등의 어노테이션을 통해 데이터를 객체에 바인딩하고, @Valid 어노테이션을 통해 검증을 수행한다

6. **스프링의 프로퍼티 설정과 환경 변수 처리**   
@Value 어노테이션 등을 사용하여 프로퍼티 값을 필드에 주입하고, Environment 인터페이스를 통해 환경 변수를 읽어온다

## Reflection의 장점

## Reflection의 단점