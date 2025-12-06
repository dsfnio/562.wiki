1. 실습 결과 스크린샷


<img width="1088" height="960" alt="Gemini_Generated_Image_8auzcf8auzcf8auz (2)" src="https://github.com/user-attachments/assets/ccc3b0e0-0528-4cc2-81ac-f6a6e0594356" />




2. 실습 소감


테이블 만들기 (CREATE TABLE):

department라는 표를 만들 때, 각 칸에 어떤 종류의 데이터(숫자, 글자)가 들어가야 하는지 정하는 과정이 신기했습니다. 이게 데이터베이스의 기본 뼈대라는 것을 알았습니다.



데이터 넣어보기 (INSERT):

INSERT INTO 명령어로 학과 정보를 넣었는데, 넣자마자 SELECT * FROM 명령어로 바로 확인되는 게 정말 편리했습니다

오류 경험이 큰 도움:

특히, departid (학과 번호)를 똑같이 1로 두 번 넣으려고 했더니 "이미 있다"고 오류가 떴습니다. 이게 **'중복 불가(PRIMARY KEY)'**라는 데이터베이스 규칙이 실제로 작동하는 것을 보여줘서, 규칙의 중요성을 확실히 이해할 수 있었습니다.

저장하고 다시 열어보기:

작업한 내용을 .save로 저장하고 다시 .open으로 여는 과정을 통해, 데이터가 일회성이 아니라 컴퓨터에 영구적으로 저장된다는 것을 직접 확인했습니다.




