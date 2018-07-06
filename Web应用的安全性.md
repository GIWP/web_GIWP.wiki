# Web应用的安全性
## 1 为web应用添加安全性防护策略
### 1.1 认证与授权
采用认证技术来核实使用者的真实身份，是防止主动攻击的重要技术之一，是一种可靠的正式被认证对象是否名副其实或是否有效的过程。对于私人医生系统，主要采用身份认证的方式，对于消息认证不太看重。因为医生和患者需要相互了解对方的信息，因此用户并不要求信息保密，只需要确认web服务器上的用户不是假冒的，网上通信安全即可。此外，认证技术也包括访问授权，主要用来确认用户对某资源的访问权限。

为了对软件的安装和使用进行统一的管理，“私人医生系统”需要得到管理人员的授权才能使用。软件采用注册-允许登录的方式达到这一要求。启动并使用软件时，应对软件的授权信息进行检查，缺少授权信息情况软件将自动关闭。
### 1.2 访问控制技术
采用访问控制技术，在身份认证的基础上，根据身份规定了主体对客体的访问限制，是一种针对越权使用资源的防范措施。采用该技术，对资源访问的请求加以控制，防止网络资源被非法使用，非法访问和因不慎操作而造成破坏。

在私人医生系统中，所有资料（业务资料和工作资料）统一管理，不同用户具备不同权限，不同权限的用户访问不同的资料，对敏感资料只有经过授权才能访问，并且对非特权用户只能只读访问，特权用户才能修改其中的内容。
### 1.3 数据备份与恢复技术
对于资料的防灾难恢复，采取数据库备份的方法，将数据库备份在不同的计算机上，这一操作由系统管理员来完成。同时，还应该从制度上作规定，要求管理员严格按照备份周期来备份，并严格控制操作员的工作，将所有的信息记录下来，内容包括：操作员姓名、备份日期、备份内容、备份文件所在的位置等信息。

所有的数据库操作都有操作日志，包括打开某个数据库、进行的所有操作都记录在案已备参阅。
## 2 XSS和SQL注入测试用例
### 2.1 xss注入测试
对Stored XSS测试时，对所有表单提交页面进行xss注入，注入的脚本未运行：\
在注册界面注入脚本，注册无异常：\
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/tzhregister.JPG)
在登陆界面注入脚本，登陆无异常，可成功登陆：\
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/tzhlogin.JPG)
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/tzhhome.JPG)
在病人主页界面搜索框注入脚本，搜索无异常：\
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/search.JPG)
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/search%20(2).JPG)
医生编辑医嘱时注入脚本，提交无异常：\
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/advice.JPG)
医生修改个人信息时注入脚本，提交无异常：\
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/editdoctor.JPG)
病人编辑个人信息时注入脚本，提交无异常：\
![](https://github.com/GIWP/web_GIWP/blob/master/wiki_source/deit.JPG)\
对Dom-Base XSS测试时，由于客户端脚本并不依赖于url参数等，未出现错误。
### 2.2 sql注入测试
在项目中，对数据库的操作并不通过sql语句来完成，因此客户端的输入不会导致以外的数据库操作。
