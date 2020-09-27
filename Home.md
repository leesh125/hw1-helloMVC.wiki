Welcome to the hw1-helloMVC wiki!

첫번째로 registerForm jsp file 을 작성하였다.
제목과 테두리를 loginForm의 양식에 맞게 작성하였다.
추가로 '성별'을 고르는 구간에는 <input type="radio" 를 사용하여 버튼을 삽입하였다.
그리고 <form action="/hw1-helloMVC/doRegister" method="post"> 을 통해 doRegister에 post 메소드로 이동한다.

두번째로 DoRegister servlet 을 작성하였다.
registerForm 에서 입력받은 id, password, 이름, 성별, 이메일을 읽어와서 
sevice.addCustomer(customer); 를 이용해 사용자 정보를 추가한다.
if (customer == null) 이면
로그인이 실패한 loginFail.jsp 로 이동하고
그렇지 않으면(성공하면)
회원가입이 성공한 registerSuccess.jsp 로 이동한다.

마지막으로 registerSuccess 을 작성하였다.
양식에 맞게 <title>과 <body>안에 <h1>에 텍스트를 입력하고 
입력받았던 사용자의 정보들을 보여주게끔 하였다.
추가로 마지막 줄에는 <a href="/hw1-helloMVC/index.jsp"> go to home page </a> 을 작성하여
로그인페이지로 이동하게끔 하였다.