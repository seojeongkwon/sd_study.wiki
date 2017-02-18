<pre>background-color: rgb(255,255,255);
                        #FF  00  00
                       0~9 A~F 16*16=256  255가 16진수로 FF  
</pre>

<pre>background-color:rgba(255,255,0,0.3);
                     a는 알파값.    0.3은 opacity수치 -->css3에서만 가능
</pre>

<pre>background-repeat: yes;
                         no-repeat;
                         repeat-x; 가로로
                         repeat-y; 세로로
</pre>

<pre>background-position: 50px 50px; -->절대값, 상대값, 지정값이 들어갈수있다.
                            x값  y값 
                           가로로 세로로 이동.

  -background-position: right-top
                        right-bottom
                        left-top
                        left-bottom
                        center-center
  -background-position: right:10px; bottom:10px;
                        오른쪽에서  10px 밑에서 10px 떨어짐.
</pre>

<pre>background-attchment: scroll;  --> 모바일에서는 작동하지 않는다.
                           fixed;
     아예 안쓰거나 scroll을 넣으면 스크롤을 내릴떄 background image도 함꼐 스크롤된다.
     fixed로 하면 스크롤할때 background image만 고정되고 나머지만 스크롤된다.
    
                                                                    'local'기본값
     background-size: width height; -->(css3부터 생겼기때문에)호환성으로 인해 벤더프리픽스를 해줘야한다.
                                                                      -css3속성이 어떠한 브라우저에서 적용이 안될떄 사용.
                                                                        -ms-      Explorer
                                                                        -webkit-  Chrome/Safari
                                                                        -moz-     Opera   
    
     background-size: cover;   -- 가로값을 기준으로 화면에 맞춰진다.(여백은 안남지만 이미지가 잘릴수있음)
                      contain; -- 이미지가 화면에 다들어가게 해준다.{잘리는 이미지는 없지만 여백이 생길수있음)


     multibackground  -->css3속성
     한 요소에 여러 이미지를 한번에 불러올수 있다.
     백그라운드 갯수는 상관없으며 ,(콤마)로 구분해준다.

     스프라이트 기업
     네이버 뉴스스탠드(개발자모드) - top my news - style #rnb background url() 우클릭 - open in new tap - 이미지저장
     백그라운드 이미지를 활용해 버튼을 만든다.
     다수의 이미지를 같은 페이지에 생성, 활용.
     이미지를 각개로 사용한다면 일일이 찾아서 바꿔줘야한다.
     유지보수에 용이하다.
     리소스가 적게 사용된다.
     이미지 변형에 용이하다.
     이미지만 바꾸면 한번에 바뀐다.
</pre>



