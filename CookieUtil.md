Cookie 工具类. 

注意:该类创建Cookie仅支持`Servlet3`以上的版本 

使用说明:

## 1:创建Cookie 

###### 1.1.创建一个name名字是`shopName`,value是`feilong`的 Cookie 

(通常出于安全起见,存放到Cookie的值需要加密或者混淆,此处为了举例方便使用原码)

```JAVA

	CookieUtil.addCookie("shopName","feilong",response) 
```

注意:该方法创建的cookie,为`会话Cookie`,有效期是默认值 `-1`,即浏览器退出就删除 

###### 1.2.如果想给该cookie加个`过期时间`,有效期一天

如: 
```JAVA

	CookieUtil.addCookie("shopName","feilong", TimeInterval.SECONDS_PER_DAY,response) 
```

###### 1.3.如果还想给该cookie加上`httpOnly`等标识

```JAVA

	CookieEntity cookieEntity = new CookieEntity("shopName", "feilong", TimeInterval.SECONDS_PER_DAY);
	cookieEntity.setHttpOnly(true);
	CookieUtil.addCookie(cookieEntity, response);
```
 
此外,如果有特殊需求,还可以对cookieEntity设置 `path`,`domain`等属性 

------------------------------------------------------------

## 2:获取Cookie 

###### 2.1.获得 Cookie `对象` 

```JAVA

	CookieUtil.getCookie(request, "shopName") 
```


###### 2.2.获得Cookie对象的`字符串值`

```JAVA

	CookieUtil.getCookieValue(request, "shopName") 
```

返回 `feilong` 字符串 


###### 3.获得所有的Cookie `name`和`value`组成的`map` 

```JAVA

	CookieUtil.getCookieMap(request) 
```

------------------------------------------------------------

## 3:删除Cookie 

###### 3.1.删除名字是 `shopName` 的Cookie 

```JAVA

	CookieUtil.deleteCookie(request, "shopName") 
```

###### 3.2.删除有`path`路径的cookie

特殊时候,由于Cookie原先保存时候设置了`path`属性,那么我们需要如此这般

```JAVA

	CookieEntity cookieEntity = new CookieEntity("shopName", "feilong");
	cookieEntity.setPath("/member/account");
	CookieUtil.deleteCookie(request, "shopName");
```
