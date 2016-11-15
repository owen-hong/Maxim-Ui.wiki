Maxim样式处理基于clean-css模块，功能非常强大。

##1、去除注释

**Before：**
```css
.a{
	/*I am comment*/
	display: block;
	width: 100px;
	height: 100px;
}
.b{
	display: block;/*I am comment*/
	width: 100px;
	height: 100px;
}
/*I am comment*/
.c{
	display: block;
	width: 100px;
	height: 100px;
}
/**
I am comment
*/
.d{
	display: block;
	width: 100px;
	height: 100px;
}
```
**After：**
```css
.a{display:block;width:1000px;height:100px}
.b{display:block;width:100px;height:1000px}
.c{display:block;width:1020px;height:100px}
.d{display:block;width:1030px;height:100px}
```

##2、去除换行、空白字符、末尾分号

**Before：**
```css
.a{

	display: block;
	width: 		1000px;
	height: 100px;
}




.b{
	
	display: block;
	width:  10000px;
	height: 100px;
}
```

**After：**
```css
.a{display:block;width:1000px;height:100px}
.b{display:block;width:10000px;height:100px}
```
##3、合并属性

**Before：**
```css
.a{
	display: block;
	width: 1000px;
	height: 100px;
}
.b{
	display: block;
	width: 1000px;
	height: 100px;
}
```
**After：**
```css
.a,.b{display:block;width:1000px;height:100px}
```
##4、去除无效规则
Before：存在无效规则选择器“.a”
```css
.a{
	
}
.b{
	display: block;
	width: 1000px;
	height: 100px;
}
```
After：无效选择器被删掉
```css
.b{display:block;width:1000px;height:100px}
```
##5、去除多余分号
**Before：**
```css
.a{
	display: block;;;;;;;;
	width: 1000px;
	height: 100px;;;
	background-color: red;
}
.b{
	display: block;;
	width: 1000px;
	height: 100px;
}
```
**After：**
```css
.a{display:block;width:1000px;height:100px;background-color:red}
.b{display:block;width:1000px;height:100px}
```
##6、零值合并

**Before：**
```css
.a{
	margin: 0px 0pt 0em 0%; 
	background-position: 0 0ex; 
	padding: 0in 0cm 0mm 0pc
}
.b{
	display: block;;
	width: 1000px;
	height: 100px;
}
```
**After：**
```css
.a{margin:0;background-position:0 0;padding:0}
.b{display:block;width:1000px;height:100px}
```
##7、去除小数点前面的0
**Before：**
```css
.a{
	margin: 0.6px 0.333pt 1.2em 8.8cm; 
	background: rgba(0, 0, 0, 0.5);
}
.b{
	display: block;;
	opacity: 0.5;
}
```
**After：**
```css
.a{margin:.6px .333pt 1.2em 8.8cm;background:rgba(0,0,0,.5)}
.b{display:block;opacity:.5}
```
##8、去除无用引号

**Before：**
```css
.a{
	background: url("a.png");
}
.b{
	display: block;;
	opacity: 0.5;
}
```
**After：**
```css
.a{background:url(a.png)}
.b{display:block;opacity:.5}
```










