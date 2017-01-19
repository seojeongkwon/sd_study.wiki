바깥여백.  위치이동X

margin:10px 20px 30px 40px; 시계방향으로 값이 들어감

      :10px 20px-->2진수.  10 20 10 20 시계방향으로.

      :10px 20px 30px-->마지막 left는 20px 

왼쪽에 여백주고싶을때 margin-left10px 또는 margin:0 0 0 10

패딩과 규칙이 똑같음.

`.box{border:1px #f00 solid; width:600px; height:100px; margin:0 auto;}
width값 절대값600px 에 margin 0 auto 0 auto -> 알아서 가운데 정렬.(브라우저 줄일때 margin이 변함)
`

`.box{border:1px #f00 solid; width:auto; height:100px; margin:10px;}
width값 오토에 margin 10px -> 가운데 정렬.(브라우저 줄일때 margin10px은 안변하고 width값이 변함)
`