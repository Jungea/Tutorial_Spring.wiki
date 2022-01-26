[Spring’s form tag library](https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/view.html#view-jsp-formtaglib)

## HTTP Request

- URL
- Request Parameter
    - Form
    - Query String
- Method
    - GET / POST
- Cookie
- Body
- Header

## Form 데이터 처리

- EL(Expression Language)

```java
${ message }
👆
<%= mesage %>
<% out.println(message) %>
```

### 변수

```java
@RequestMapping(value = "/edit1", method = RequestMethod.GET)
public String edit1(Model model) {
	return "edit1";
}

@RequestMapping(value = "/edit1", method = RequestMethod.POST)
public String edit1(Model model, **@RequestParam("name")** String name, @RequestParam("grade") int grade) {
	model.addAttribute("name", name);
	model.addAttribute("grade", grade);
	return "edit1";
}
```

- 맨 처음 페이지 로딩은 GET방식
- Request Parameter를 @RequestParma(”param_name”)으로 받음
    
    <aside>
    💥 해당 이름이 없을 경우 400 ERROR
    
    </aside>
    

```html
<form method="post">
	<div class="form-group">
		<label>이름:</label> 
		<input type="text" name="name" **value="${ name }"** class="form-control" />
	</div>
	<div class="form-group">
		<label>학년:</label> 
		<select name="grade" class="form-control">
			<option value="1" **${grade == 1 ? "selected" : ""}**>1학년</option>
			<option value="2" ${grade == 2 ? "selected" : ""}>2학년</option>
			<option value="3" ${grade == 3 ? "selected" : ""}>3학년</option>
			<option value="4" ${grade == 3 ? "selected" : ""}>4학년</option>
		</select>
	</div>
	<hr />
	
	<button type="submit" class="btn btn-primary">Submit</button>
</form>
```

- 처음 페이지 로딩 시 name, grade 값이 null이지만 빈 문자열로 출력 됨
    - 단, ${ name.length() } 는 에러
- name값을 넣을 때 더블쿼드(” “)가 꼭 필요함

### 객체

- src/main/java/[패키지]/model/Student.java
    
    ```java
    package kr.co.mytutorial.model;
    
    public class Student {
    	String name;
    	int grade;
    
    	public String getName() {
    		return name;
    	}
    
    	public void setName(String name) {
    		this.name = name;
    	}
    
    	public int getGrade() {
    		return grade;
    	}
    
    	public void setGrade(int grade) {
    		this.grade = grade;
    	}
    
    }
    ```
    
- get 메소드와 set 메소드 필요

```java
@RequestMapping(value = "/edit2", method = RequestMethod.GET)
public String edit2(Model model) {
	model.addAttribute("student", new Student());
	return "edit2";
}

@RequestMapping(value = "/edit2", method = RequestMethod.POST)
public String edit2(Model model, **Student student**) {
	return "edit2";
}
```

- 파라미터 객체를 사용할 경우 이름(setter)이 같아야 한다.
- 자동으로 실행된다. model.addAttribute(”student”, student)

```html
<form method="post">
	<div class="form-group">
		<label>이름:</label> 
		<input type="text" name="name" **value="${ student.name }"** class="form-control" />
	</div>
	
	<div class="form-group">
		<label>학년:</label> 
		<select name="grade" class="form-control">
			<option value="1" **${student.grade == 1 ? "selected" : ""}**>1학년</option>
			<option value="2" ${student.grade == 2 ? "selected" : ""}>2학년</option>
			<option value="3" ${student.grade == 3 ? "selected" : ""}>3학년</option>
			<option value="4" ${student.grade == 3 ? "selected" : ""}>4학년</option>
		</select>
	</div>
	<hr />

	<button type="submit" class="btn btn-primary">Submit</button>
</form>
```

- ${ 객체.속성 }

### 확장 태그(spring form)

```html
<%@ taglib uri="http://www.springframework.org/tags/form" prefix="form"%>

<form:form method="post" **modelAttribute="student"**>
	<div class="form-group">
		<label>이름:</label>
		<form:input path="name" class="form-control" />
	</div>

	<div class="form-group">
		<label>학년:</label>
		<form:select **path="grade"** class="form-control">
			<form:option value="1" label="1학년" />
			<form:option value="2" label="2학년" />
			<form:option value="3" label="3학년" />
			<form:option value="4" label="4학년" />
		</form:select>
	</div>
	<hr />

	<button type="submit" class="btn btn-primary">Submit</button>
</form:form>
```

- [Spring’s form tag library](https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/view.html#view-jsp-formtaglib)
    - modelAttribute
    - select path의 값 == option value 값  → selected
    - select path → HTML : name=”grade” id=”grade”