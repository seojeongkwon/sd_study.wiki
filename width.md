width값을 넣지않으면 width:auto
width: auto는 나의 부모만큼.

`#box{width:100%; height:100px; border:1px red solid; margin-left:200px;}
--> 100%+200px(스크롤생김) 왼쪽에 바깥여백200px + width값 100%`

`#box{width:auto; height:100px; border:1px red solid; margin-left:200px;}
--> 200px+auto 왼쪽에 바깥여백 200px + width값 auto`

`<style>

     .menu{width:400px; height:200px, border:1px #f00 solid;}

     .inner{border:1px f00 solid; width:auto; margin:10px;}

</style>`

`<body>`

`<div class="menu">`

`<div class="inner">메뉴리스트</div>`

`</div>`

`</body>`

menu에 width값은 절대값이고 값이 바뀔때마다 

inner의 width값을 auto로 하면 inner에서 margin10px로 width가 자동으로 맞춰진다.


* max width 1024px;  
1024px 이상으로 안커지고 이하로는 자유롭게 줄어든다.

* min width 1024px; 
최소 1024px부터 크기가 자유롭게 늘어난다. 1024px 이하로 줄이면 먹혀들어간다.



