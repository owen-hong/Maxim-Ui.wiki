Maxim拥有一套强大的SVG处理方案，包括优雅降级，这套SVG方案可以兼容所有浏览器，包括IE6/7/8/9+。

##触发SVG处理条件：
1.  引用svg文件样式属性必须是：`background-image`
2.  引用svg文件路径必须包含'slice'这个目录：`url(img/slice/svg/user-logs-btn-cur.svg)`

##处理结果及降级处理后的代码
**before:**

![](https://cloud.githubusercontent.com/assets/6466628/20298168/4d464dfa-ab4f-11e6-9bc9-86c1e011c380.png)

**after:**
![](https://cloud.githubusercontent.com/assets/6466628/20298204/81ec33c6-ab4f-11e6-860d-96ebca5e7e59.png)

**生成sprite png和svg sprite的文件如下：**

![](https://cloud.githubusercontent.com/assets/6466628/20298240/b86c355e-ab4f-11e6-91a7-599768ac6a4c.png)


##SVG处理方案推荐阅读文章：
**[《为什么要用SVG?》](http://520ued.com/article/why-svg.html)**

**[《高清ICON SVG解决方案（下）》](http://520ued.com/article/svg-icon-part-two.html)**

**[《高清ICON SVG解决方案(上)》](http://520ued.com/article/svg-icon-part-one.html)**
