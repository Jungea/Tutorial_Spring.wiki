File > New > Spring Starter Project

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/01ef6fc4-63c0-46f9-994f-cb3a0824f1c5/Untitled.png)

- Name
- Packaging : War
- Java Version : 8/ 11
- Group, Package

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4e8e0f33-de94-45d6-b96d-0e37f3784583/Untitled.png)

## Dependencies (pom.xml)

---

- Spring Web
    - Spring Web MVC
- Spring Boot DevTools
    - 프로젝트를 재시작 하지 않아도 수정된 소스 코드 즉시 반영
- JSTL
    - JSTL 확장 태그를 사용하기 위해 필요한 라이브러리
    
    ```xml
    <dependency>
    	<groupId>jstl</groupId>
    	<artifactId>jstl</artifactId>
    	<version>1.2</version>
    </dependency>
    ```
    
- tomcat-embed-jasper
    - JSP 파일을 servlet으로 변환하는 컴파일러
    - Spring Boot App에는 톰캣 서버가 내장 되어 있는데 톰캣 서버는 servlet을 실행하는 서버(Servlet Container) 이기 때문에 JSP 파일을 실행 할 수 없다.(다운로드 됨)
    
    ```xml
    <dependency>
    	<groupId>org.apache.tomcat.embed</groupId>
    	<artifactId>tomcat-embed-jasper</artifactId>
    </dependency>
    ```
    
- 

## application.properties

---

src/main/resources/application.properties

```verilog
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp
server.port = 8088
```

- 뷰 파일
    - 뷰 파일 위치 : spring.mvc.view.prefix=/WEB-INF/views/
    - 뷰 파일 확장자 : spring.mvc.view.suffix=.jsp
- 포트
    - server.port = 8088
    - 디폴트 포트는 8080 (다른 서버와 충돌 가능성 높음)
- 

<aside>
💥 공백이 있을 경우 오류 발생

</aside>

## Controller

---

src/main/java/[패키지]/controller/HomeController.java

```java
package [패키지].controller;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class HomeController {

    @RequestMapping("/")
    public String index(Model model) {
        model.addAttribute("message", "좋은 아침");
        return "index";
    }
}
```

- 컨트롤러 클래스
    - Annotation : @Controller
- 액션 메소드
    - Annotation : @RequestMapping
    - 액션 매소드에 붙은 어노테이션의 URL과 요청된 URL이 같을 경우 액션 메소드 호출 실행
    - Return : 문자열(View 파일 이름)
- Model 객체
    - 뷰 파일에 전달할 데이터를 모델 객체에 넣어서 전달
    - model.addAttribute(”name”, data);
    - ${ name }

## View

---

src/main/webapp/**WEB-INF/views**/index.jsp

```html
<%@ page language="java" contentType="text/html; charset=utf-8" pageEncoding="utf-8"%>
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
</head>
<body>
	<h1>안녕하세요</h1>
	<h3>${ message }</h3>
</body>
</html>
```

## 실행순서

---

웹브라우저에서 웹서버에 요청(Http Request) 

→ 요청받은 URL과 RequestMapping URL과 같은 액션메소드 호출

→ 액션메소드에서 뷰이름 리턴

→ 뷰 실행 결과 HTML로 웹브라우저에 전송

## WAR 파일 생성

---

Run > Run As > Maven build

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/31a50355-7e02-4f61-b787-eaa98b7992ed/Untitled.png)

### 명령 프롬프트에서 실행

tomcat이 내장되어 있기 때문에 실행 가능

```bash
java -jar [파일이름].war
```

### tomcat 서버에서 실행

- [http://tomcat.apache.org/](http://tomcat.apache.org/)
- Download 버전 선택
- Core - Windows Service Installer 설치
- tomcat설치 폴더/webapp/[파일이름].war

<aside>
💡 서버 애플리케이션을 여러개 설치하는 경우
http://localhost:8080/Tutorial_Spring
http://localhost:8080/Todolist_Spring
URL에 프로젝트 이름인 Context Path(Context Name)가 있다.

</aside>

## 정적파일

---

src/main/resources/static

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/22710a9e-0446-4e15-820e-4ea16dfa75e4/Untitled.png)

```html
...
<script src="https://code.jquery.com/jquery-3.3.1.min.js"></script>
<link href="common.css" rel="stylesheet">
<script src="common.js"></script>
...
```