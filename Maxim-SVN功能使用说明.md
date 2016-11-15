Maxim2.3.0开始支持SVN提交功能，用法其实与FTP是一样的，完成以下一些配置即可使用：
![](https://cloud.githubusercontent.com/assets/6466628/20296482/0c308ef6-ab46-11e6-8688-b56062c6bb41.png)

重点强调，上面设置完成后，我们还需要设置Dest目录：

![](https://cloud.githubusercontent.com/assets/6466628/20296496/2995e450-ab46-11e6-9e98-17992fe46c6c.png)

输出目录必须与你的SVN本地目录保持一直，这样你输出目录下的文件才能正常提交SVN.

##常见问题：SVN无法使用解决
一般情况下，我们安装svn gui的时候默认是没有安装svn command line，我们通过cmd输入svn命令的时候就会出现以下：

![](https://cloud.githubusercontent.com/assets/6466628/20296560/87f2a196-ab46-11e6-93dd-d0ba92658e01.png)

直接到https://tortoisesvn.net/downloads.html下载相应的svn版本，安装的过程中只要勾选command line选项

![](https://cloud.githubusercontent.com/assets/6466628/20296588/be6c7f6c-ab46-11e6-9708-221fb4abdf81.png)

##请大胆更新SVN，不需要重启电脑，不用害怕，按照上面启动成功SVN后，即可飞快般使用Maxim svn功能了




