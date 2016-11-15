Maxim在2.0的版本中添加资源同步的功能，即把样式文件中引用的资源文件同步到临时目录或者体验服务器上，具体同步到的文件位置根据用户的配置决定。

同步资源的策略

* 同步样式文件中引用的资源文件
* 被同步的资源文件在本地磁盘，暂不支持远程资源文件的同步
* 资源文件不在slice目录及其子目录下
* 支持.png、.jpg、.gif、.svg、.oft、.eot、.woff资源文件，后续版本将开放资源文件格式编辑接口

支持的资源引用示例代码
```CSS
.alert{
	display: block;
	width: 68px;
	height: 73px;
	background: url(img/alert.png);
}
.health-loading{
	display: inline-block;
	width: 135px;
	height: 135px;
	background-image: url(img/health-loading.gif);
}
```
