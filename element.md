요소 100%중 95%가 javascript로 쓸수있다.

canvas

geolocation

local storage

media(video, audio)

이를 제외한 element 5% -->  

div header footer article aside section nav(div로 감싸는게 아니라 nav로 감싸게 되어있다.)

-->element 태그들이 IE9 이하에선 작동이 안되기 때문에 아래를 스크립트하면 작동.

`<!--[if lt IE 9]>
<script src="//html5shiv.googlecode.com/svn/trunk/html5.js"></scpript>
<![endif]-->`

lt가 <부등호
ie 9보다 버전이 낮으면 참

`<!--[if IE 8]>
익스플로러 버전 낮음. 업뎃.
<![endif]-->`

`    <!--[if lt IE 9]>
     <script src="//html5shiv.googlecode.com/svn/trunk/html5.js"></script>
     <![endif]-->
 
     조건주석문
     ! : 아니다(not) - 예) [if !ie] ie가 아니라면
     lt : 작다(less than) - 예) [if lt ie 9] ie9 보다 작다면
     lte : 작거나 같다(less than equal) - 예) [if lte ie 8] ie8 보다 작거나 같다면
     gt : 크다(greater than) - 예) [if gt ie 6] ie6 보다 크다면
     gte : 크거나 같다(greater than equal) - 예) [if gte ie 7] ie7 보다 크거나 같다
     () : 우선처리
     & : 그리고(and) - 예) [if (gte ie 7)&(lt ie 9)] ie7 이상이고 ie9 미만이라면
     | : 또는(or) - 예) [if (ie 7)|(ie 8)] ie7 이거나 ie8 이라면
 
 출처: http://webdir.tistory.com/451 [WEBDIR]`

header
footer
article
aside
nav
section   -->이름이 붙은 div 


html5
반응형웹 (유지보수힘듬)
->IE678 지원X, IE9,10,11씀


xhtml
(유지보수 
그라데이션,섀도우)

# video
`
<video width="400" controls>
 <source src="mov_bb.mp4" type="video/mp4">
 <source src="mov_bb.ogg" type="video/ogg">
</video>`

호환되기위해 똑같은 비디오를 여러개  태그

`<video autoplay="yes" loop width="100%">
 <source src="../video/Clouds - 7001.mp4" type="video/mp4">
</video>`

 autoplay=들어가자마자 시작    loop= 무한루프

# picture
`<picture>
<source media="(min-width: 650px)" secret="사진.jpg">
<source media="(min-width: 465px)" secret="사진2.jpg"
<img src="사진3.jpg" alt="flowers" style="width:auto;"
</picture>`

창넓이 최소 650부터 사진
최소465부터 사진2가 뜬다 기본사진은 사진3

progress