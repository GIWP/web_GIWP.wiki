## 对陈干组代码审查如下：
在陈干组中前端采用的是js+html+css的方式，以如下的del_success代码为例来看：
![imag1](https://raw.githubusercontent.com/GIWP/web_GIWP/master/wiki_source/1_review.JPG)
可见在该页面中包含js脚本，包括button类型的input元素和两个函数，函数onclick与其绑定，点击button将关闭按钮，而对于另外的函数clock，其定时三秒，三秒后自动关闭页面。\
两个函数简单实用，但是页面中没有任何美化的代码，没有引入css代码，页面显示效果不佳。div标签对内部元素没有基本的居中等控制。\
同样的问题在add_success代码中同样存在。
![imag1](https://raw.githubusercontent.com/GIWP/web_GIWP/master/wiki_source/2_review.JPG)
在msg.jsp中，包含对css代码的引用：\
`<link rel="stylesheet" type="text/css" href="styles.css">`
但在该页面中不包括可美化的元素。
`  <body>
                           <table width="98%" border="0" align="center" cellpadding="0" cellspacing="1" bgcolor="#CCCCCC">
								<tr>
									<td width="30%" height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										用户名：
									</td>
									<td width="70%" bgcolor="#FFFFFF">
										&nbsp;
										<input type="text" name="userName" id="userName" readonly="readonly" value="${requestScope.user.userName }"/>
									</td>
								</tr>
								<tr>
									<td height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										密 码：
									</td>
									<td bgcolor="#FFFFFF">
										&nbsp;
										<input type="password" name="userPw" value="${requestScope.user.userPw }"/>
									</td>
								</tr>
								<tr>
									<td height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										真实姓名：
									</td>
									<td bgcolor="#FFFFFF">
										&nbsp;
										<input type="text" name="userRealname" value="${requestScope.user.userRealname }"/>
									</td>
								</tr>
								<tr>
									<td height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										住址：
									</td>
									<td bgcolor="#FFFFFF">
										&nbsp;
										<input type="text" name="userAddress" value="${requestScope.user.userAddress }"/>
									</td>
								</tr>
								<tr>
									<td height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										性别：
									</td>
									<td bgcolor="#FFFFFF">
										&nbsp;
										<input type="radio" name="userSex" value="男" checked="checked"/>男
										&nbsp;&nbsp;&nbsp;&nbsp;
										<input type="radio" name="userSex" value="女"/>女
									</td>
								</tr>
								<tr>
									<td height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										联系方式：
									</td>
									<td bgcolor="#FFFFFF">
										&nbsp;
										<input type="text" name="userTel" value="${requestScope.user.userTel }"/>
									</td>
								</tr>
								<tr>
									<td height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										E-mail：
									</td>
									<td bgcolor="#FFFFFF">
										&nbsp;
										<input type="text" name="userEmail" value="${requestScope.user.userEmail }"/>
									</td>
								</tr>
								<tr>
									<td height="30" align="right" bgcolor="#F9F9F9" style="font-size: 11px;">
										QQ：
									</td>
									<td bgcolor="#FFFFFF">
										&nbsp;
										<input type="text" name="userQq" value="${requestScope.user.userQq }"/>
									</td>
								</tr>
							</table>
  </body>`