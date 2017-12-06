Mysql에 데이터를 생성하였습니다.
Spring Security filter를 이용하여 웹페이지 접속시 인증 유무를 체크하여 인증이 된 경우만 접근 할 수 있도록 만들었습니다.
DAO를 이용하여 빈을 등록하고 의존성 주입과 set메소드를 통한 객체 생성을 하였습니다.
Model과 View, Controller가 Servlet을 통해 정보를 주고 받았습니다.
jsp페이지에는 jstl을 사용 하였고 Spring form tag library애서 잘못된 입력을 알려주는 sf을 사용 하였습니다.

Model은 Subject.jsp에서 틀을 만들어 주고 SubjectDAO.java에서 DB에 있는 데이터를 가지고 온다. SubjectService.jsp에서 SubjectController.jsp와 연결 시켜 주며 사용자의 요청에 따라 View들을 사용자에게 보여 주게 된다. 
View에는 메뉴가 보이는 home.jsp, 학기별 이수 학점 리스트를 보여 주는 subjects.jsp, 수강 신청을 하는 applysubjects.jsp , 수강
 신청 조회를 할 수 있는 checkapplysubjects.jsp, 구분별 이수 학점을 보여 주는 dividesubjects.jsp, subjects.jsp에 있는 링크들을 무르면 해당하는 학기의 이수 과목을 보여주는 detail1,2,3,4,5,6.jsp과 수강신청이 정상적으로 이루어 지면 뜨게 되는 페이지 subjectcreated.jsp 입니다.
