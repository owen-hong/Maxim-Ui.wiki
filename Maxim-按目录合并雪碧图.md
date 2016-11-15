鉴于项目中需求的需要，有时候出于加载性能的考虑需要分步骤去加载雪碧图，Maxim在2.0中实现该功能。

在使用按目录合并多张雪碧图时，需要注意以下几点

* 图片的目录必须是在slice的下一级子目录
* 图片的目录名必须以Maxim默认的特征值（one-或one_）开头，后续会考虑将特征值暴露给用户自己去定义
* 在slice目录下，但未放到特征目录及其子目录下的图片会以样式名作为雪碧图的名称

处理前的目录结构和样式代码
![](https://cloud.githubusercontent.com/assets/6466628/20296241/b1d1b184-ab44-11e6-8f58-f967de3878aa.png)
```css
.icon1{
	display: inline-block;
	width: 16px;
	height: 16px;
	background-image: url(img/slice/icon-set.png);
}
.icon2{
	display: inline-block;
	width: 16px;
	height: 16px;
	background-image: url(img/slice/icon-what.png);
}
.icon3{
	display: inline-block;
	width: 13px;
	height: 15px;
	background-image: url(img/slice/one-aa/icon-down.png);
}
.icon4{
	display: inline-block;
	width: 16px;
	height: 16px;
	background-image: url(img/slice/one-aa/icon-error.png);
}
.icon5{
	display: inline-block;
	width: 13px;
	height: 15px;
	background-image: url(img/slice/one-bb/icon-info.png);
}
.icon6{
	display: inline-block;
	width: 16px;
	height: 16px;
	background-image: url(img/slice/one-bb/icon-sech.png);
}
.icon7{
	display: block;
	width: 68px;
	height: 73px;
	background: url(img/alert.png);
}
.icon8{
	display: inline-block;
	width: 135px;
	height: 135px;
	background-image: url(img/health-loading.gif);
}
```
处理后的目录及样式代码结果
![](https://cloud.githubusercontent.com/assets/6466628/20296270/e719b6fc-ab44-11e6-87f4-aee9c3780009.png)

```css
.icon1{display:inline-block;width:16px;height:16px;background-image:url(sprite/test.png);background-size:33px 16px;background-position:0px 0px;}.icon2{display:inline-block;width:16px;height:16px;background-image:url(sprite/test.png);background-size:33px 16px;background-position:-17px 0px;}.icon3{display:inline-block;width:13px;height:15px;background-image:url(sprite/aa.png);background-size:30px 16px;background-position:-17px 0px;}.icon4{display:inline-block;width:16px;height:16px;background-image:url(sprite/aa.png);background-size:30px 16px;background-position:0px 0px;}.icon5{display:inline-block;width:13px;height:15px;background-image:url(sprite/bb.png);background-size:31px 16px;background-position:0px 0px;}.icon6{display:inline-block;width:16px;height:16px;background-image:url(sprite/bb.png);background-size:31px 16px;background-position:-17px 0px;}.icon7{display:block;width:68px;height:73px;background:url(img/alert.png)}.icon8{display:inline-block;width:135px;height:135px;background-image:url(img/health-loading.gif)}
#MAXIM{content:"cho201602316422"}
```

