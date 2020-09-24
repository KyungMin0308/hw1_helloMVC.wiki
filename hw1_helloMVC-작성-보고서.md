학과 : 컴퓨터공학부
학번 : 1692127
이름 : 이경민

1)registerForm.jsp
style은 loginForm.jsp의 것을 그대로 가져왔고, <body></body>에서 id, password, name, gender, email을 입력받을 수 있도록 했습니다.

2)DoRegister.java
doPost() 메소드 내부에 id, password, name, gender, email 변수를 만들어 request.getParameter() 메소드를 통해 각각의 변수에 알맞은 값을 불러와 저장하고, Customer 클래스의 생성자를 통해 새로운 customer 객체를 만들었습니다.
새로 만들어진 customer 객체는 CustomerService 클래스의 addCustomer() 메소드를 통해 Map에 추가해주었고, customer가 null이 아니라면 registerSuccess.jsp 페이지를 동적 생성하도록 하였습니다.

3)registerSuccess.jsp
페이지가 동적으로 생성될때 넘어온 customer 객체를 통해 <body></body> 부분에 <ul></ul>을 사용해서 새로 가입된 customer의 정보를 보여주도록 했습니다.