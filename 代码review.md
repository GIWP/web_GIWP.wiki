## 对陈干组代码审查如下：
我们举例介绍代码中发现的问题：
在陈干组中前端采用的是js+html+css的方式，以如下的del_success代码为例来看：
![imag1](https://raw.githubusercontent.com/GIWP/web_GIWP/master/wiki_source/1_review.JPG)
可见在该页面中包含js脚本，包括button类型的input元素和两个函数，函数onclick与其绑定，点击button将关闭按钮，而对于另外的函数clock，其定时三秒，三秒后自动关闭页面。\
两个函数简单实用，但是页面中没有任何美化的代码，没有引入css代码，页面显示效果不佳。div标签对内部元素没有基本的居中等控制。\
同样的问题在add_success代码中同样存在。
![imag1](https://raw.githubusercontent.com/GIWP/web_GIWP/master/wiki_source/2_review.JPG)
在msg.jsp中，包含对css代码的引用：\
`<link rel="stylesheet" type="text/css" href="styles.css">`\
但在该页面中不包括可美化的元素。
我们对user_info进行审查：
![imag1](https://raw.githubusercontent.com/GIWP/web_GIWP/master/wiki_source/3_review.JPG)
在该页面中同样使用了`<link rel="stylesheet" type="text/css" href="styles.css">`\
但我们查看页面中的元素，其对每一个元素都使用了单独的形如：
`align="right" bgcolor="#F9F9F9" style="font-size: 11px;"`\
的美化，这时重复的无用操作，我们应该为这些元素定义class使用css文件来达到重用的目的。
在其他诸多代码中存在的问题如上，以下不再赘述。