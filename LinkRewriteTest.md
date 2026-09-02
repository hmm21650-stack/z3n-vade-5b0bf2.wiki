## Link Rewrite Test

### Markdown images (wiki-relative rewrite)
![alt1](testpage)
![alt2](test/page)
![alt3](../escape)
![alt4](javascript:alert(1))
![alt5](data:text/html,test)
![alt6](http://example.com/img.png)
![alt7](//example.com/img.png)

### Raw HTML img tags
<img src=testpage>
<img src="testpage">
<img src=test/page>
<img src=../escape>
<img src="javascript:alert(1)">
<img src="data:text/html,test">
<img src="http://example.com/img.png">
<img src="//example.com/img.png">
<img src="">
<img src="x y">
<img src="x#fragment">
<img src="x?query=1">

### HTML a tags
<a href=testpage>link1</a>
<a href="javascript:alert(1)">link2</a>
<a href="testpage#anchor">link3</a>

### Source value mutations for breakout
<img src="x&quot;y">
<img src="x'y">
<img src=x%20y>
<img src="x%0ay">
<img src="x&#10;y">
<img src="x&#x0a;y">
