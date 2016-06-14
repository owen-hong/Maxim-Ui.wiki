自动合并多倍图的需求衍生于团队的页面响应式的项目以及iMac上PC用户的增加，也就是说在传统的PC网页开发的基础上，必须得去考虑Retina屏幕下用户的体验增强。基于此，我们在Maxim的功能流程中增加了对该场景的支持。

####流程图：

![](https://cloud.githubusercontent.com/assets/6466628/16037993/90a84d5a-3255-11e6-94d0-8dee5c207414.png)

####场景分类：
完全的单倍图，不需要考虑Retina屏幕的体验提升；
完全的多倍图，暂时以纯移动场景为主要场景；
单倍图有对应的多倍图，即普通场景和Retina场景均支持。

####使用说明：
与设计师沟通，由设计师输出多倍图，且命名时以“XXX@2x.png”这种形式；
使用Maxim的多倍图转单倍图的功能导出相应的单倍图；
样式代码中只需正常书写单倍图引用的代码
将样式拖拽到Maxim面板中处理

以代码实例来讲解，如下为开发代码
```css
.aa{
	display: inline-block;
	width: 24px;
	height: 24px;
	background-image: url(img/slice/icon-haspic.png);
}
.ab{
	display: inline-block;
	width: 24px;
	height: 24px;
	background-image: url(img/slice/icon-message.png);
}
.ac{
	display: inline-block;
	width: 24px;
	height: 24px;
	background-image: url(img/slice/icon-star.png);
}
```
对应的目录结构及文件如下图

![](https://cloud.githubusercontent.com/assets/6466628/16038131/3c64371c-3256-11e6-8fba-50c17916826d.png)

样式文件中引用的待合并图片在对应的目录下有同名的多倍图（2倍图），如icon-haspic.png和icon-haspic@2x.png，因此，Maxim处理时就会判断为用户也希望将对应的多倍图也进行合并，以支持Retina屏幕下图片的体验。处理后的代码如下：
```css
.aa{display:inline-block;width:24px;height:24px;background-image:url(sprite/half.png);background-position:0px 0px;}.ab{display:inline-block;width:24px;height:24px;background-image:url(sprite/half.png);background-position:-25px 0px;}.ac{display:inline-block;width:24px;height:24px;background-image:url(sprite/half.png);background-position:0px -25px;}@media only screen and (-webkit-min-device-pixel-ratio:1.25),only screen and (min-resolution:120dpi),only screen and (min-resolution:1.25dppx){.aa{display:inline-block;width:24px;height:24px;background-image:url(sprite/half@2x.png);background-position:0px 0px;background-size:49px 24px;}.ab{display:inline-block;width:24px;height:24px;background-image:url(sprite/half@2x.png);background-position:-25px 0px;background-size:49px 24px;}}
#MAXIM{content:"cho20160428181814"}
```
