height는 auto로 맞추면 컨텐츠만큼.(글씨를 넣거나하면 그만큼 늘어남)

height는 값을 주지않으면 (없음)

`<head>
<style>
 html{height:100%;}
body{height:100%;}
.box{border:1px #f00 solid; height:; height:100%;}
</style>
</head>
<body>
  <div class="box"></div>
</body>`

auto를 모르면 
유지보수성이 떨어지고 깨짐.


* max height 200px;
text에 맞춰서 최대 200px까지 늘어난다. 

* min height 200px;
text가 없어도 최소 200px까지 맞춰져 있고 text가 그 이상으로 늘어나면 height도 늘어난다.