link
hyper link
<a>
### `<a href="http://www.naver.com" target="_blank">네이버</a> `
네이버를 누르면 사이트가 열림. blank 새탭으로 열림.(self는 해당탭에 열림. 안써도 무방)

### `<a href="../readme.txt" target="_blank">네이버</a>`
현재위치의 폴더로부터 나가서 readme.txt를 연다.

###`<img src="../image/5.jpg" alt="대체텍스트" width=""/>`
현재위치의 폴더로부터 나가서 이미지폴더로 들어가 5.jpg를 연다.
width만 넣거나 height만 넣으면 알아서 비례해서 맞춰짐.->하지만 이미지에 관한건 css에서 조절

### `<a href="사이트" target="_blank"><img src="../image/5.jpg" alt="대체텍스트" width=""/></a>`
img태그를 a태그로 감싸면  이미지를 누르면 사이트링크연결됨

width, height및 속성style은 유효하나
style을 쓰는것을 추천한다.(http://www.w3schools.com/html/html_images.asp)
`<img src="html5.gif" alt="HTML5 Icon" style="width:128px;height:128px;">`
`<img src="html5.gif" alt="HTML5 Icon" width="128" height="128">`
alt는 문법적으로도 필요하지만 이미지를 볼수 없는 환경에서도 충분히 그 이미지에 대한 정보를 제공해 주어야 하기 때문.

### usemap
`<img src="../image/5.jpg" alt="3병" usemap="#linkarea" />

<map name="linkarea">
   <area shape="rect" coords="0,100,100,0" href="" alt="">
   <area shape="circle" coords="0,100,100,0" href="" alt="">
   <area shape="rect" coords="0,100,100,0" href="" alt="">
</map>`
 
