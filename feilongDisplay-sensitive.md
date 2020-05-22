用来敏感数据mask标签,简化开发

## 1.背景

<h3><a href="http://www.owasp.org.cn/owasp-project/download/mobile-top-10-2013-2">OWASP Top 10 – 2013</a></h3>
 <blockquote>
 <ol>
 <li>A1 － 注入</li>
 <li>A2 －失效的身份认证和会话管理</li>
 <li>A3 －跨站脚本(XSS)</li>
 <li>A4 － 不安全的直接对象引用</li>
 <li>A5 －安全配置错误</li>
 <li>A6 －敏感信息泄漏</li>
 <li>A7 － 功能级访问控制缺失</li>
 <li>A8 －跨站请求伪造(CSRF)</li>
 <li>A9 － 使用含有已知漏洞的组件</li>
 <li>A10 － 未验证的重定向和转发</li>
 </ol>
 </blockquote>
 
 <h3><a href="https://www.owasp.org/index.php/Top_10_2013-A6-Sensitive_Data_Exposure">A6 －敏感信息泄漏</a></h3>
 
 <blockquote>
 <p>
 许多Web应用程序没有正确保护敏感数据,如信用卡,税务ID和身份验证凭据。攻击者可能会窃取或篡改这些弱保护的数据以进行信用卡诈骗、身份窃取,或其他犯罪。敏感数据值需额外的保护,比如在存放或在传输过程中的加密,以及在与浏览器交换时进行特殊的预防措施。
 </p>
 
 <h4>业务影响:</h4>
 
 <blockquote>
 <p>
 考虑丢失数据和声誉影响造成的商业损失。如果这些数据被泄露,那你要承担的法律责任是什么？另外考虑到对企业造成的声誉影响。
 </p>
 </blockquote>
 
 <h4>防范措施:</h4>
 
 <blockquote>
 <ol>
 <li>保存到存储介质(database等)的时候,敏感数据需要加密处理,并且需要有严格的访问权限控制</li>
 <li>不要轻易的在日志中输出敏感数据</li>
 <li>浏览器交互数据的时候,需要特殊的处理(传到后端需要加密;现实在前端需要mask,也即使用当前类 {@link SensitiveTag})</li>
 </ol>
 </blockquote>
 
 <p>
 当然,其他的敏感数据还有 <b>SSL证书</b>,<b>密钥</b>,<b>服务器信息</b>,<b>软件版本</b>,<b>数据库类型</b>等
 </p>
 
 </blockquote> 


## 2.自定义标签参数说明:

参数	|说明	|是否必须required	|默认	|是否支持动态参数
:---- | :---------|:---- | :---------| :---------
value	|待mask字符串|true	|无	|true
maskChar |mask的字符,比如*,#等	|false	 |*	|true
type	|类型,可以有 mobile,chineseName,address,email(忽视大小写)|true	|无	|true	

**示例:**

## 3.jsp 顶端申明引用

```XML

<%@ taglib prefix="feilongDisplay" uri="http://java.feilong.com/tags-display"%>
```

## 4.代码编写  

**场景描述:**

假设用户手机号码 是 `15001231318`, 通常在页面不可以直接显示此号码,需要进行mask操作

### 4.1 使用标签 :

```HTML
<feilongDisplay:sensitive value="15001231318" type="mobile" />
```

此时页面渲染结果为:

```HTML
150****1318
```

### 4.2 关于 type:

可用值(`忽视大小写`):

- mobile
- chineseName
- address
- email

#### 4.3 逻辑原理

1. 如果value是null 或者 empty,直接返回 value

1. 优先读取 `config/sensitive.properties` 中的配置 

1. 如果type是 `mobile`
	1. 前三后四明文显示,其余mask显示
	
1. 如果type是 `chineseName`
	1. 如果长度`=`1,直接显示
	2. 如果长度`>`1,第一个字符明文,其余均mask显示
	
1. 如果type是 `address`
	1. 如果长度`<=`6,直接显示
	2. 如果长度`>`6,前6个字符明文,其余均mask显示
	
1. 如果type是 `email`
	1. 如果找不到 `@` 或者`@`前面没有字符,那么直接输出 value
	2. 如果`@`前面有`2-4`个字符,那么第1个字符显示,其余均mask显示
	3. 如果`@`前面有`5-6`个字符,那么第1个字符以及`@`前面一个字符显示,其余均mask显示
	4. 如果`@`前面有`>6`个字符,那么第1个字符,第2个字符,`@`前面1个字符,`@`前面2个字符显示,其余均mask显示


## 5.示例

![](http://i.imgur.com/4w4N9NB.png)

## 6.前后端分离

现在有很多项目已经是前后端分离的了(不使用jsp),对于这种mask操作也必须在服务端处理并返回,不可以使用js加工处理

此时,你可以在服务器端直接调用

```JAVA
com.feilong.taglib.display.sensitive.SensitiveUtil.parse(String, SensitiveConfig)
```
方法

## 7.Q&A

### 7.1 我想要 手机号码 前 3 后 3 怎么做?

目前 com.feilong.taglib.display.sensitive.SensitiveType 中的 手机号码是  前 3 后 4 , 也就是说 

13800001234 会被掩码 为 138*****1234

如果 你需要 前3 后3 , 你需要在 `config/sensitive.properties` 中配置 

`sensitive.mobile=3,3`

优先级会高于 `com.feilong.taglib.display.sensitive.SensitiveType.MOBILE`

注意:此功能 `since 1.14.0`

![sensitive config](http://venusdrogon.github.io/feilong-platform/mysource/feilong-taglib/sensitive1.jpg)


--完