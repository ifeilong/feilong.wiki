[TimeInterval](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/TimeInterval.java) 定义了常用的时间间隔

## 1.简介

当需要使用`时间间隔`的时候,

原先你可能写作:

```JAVA

	HttpURLConnection con = (HttpURLConnection) url.openConnection();
	con.setConnectTimeout(100000);//这是啥东东?

```

现在你可以写作:

```JAVA

	HttpURLConnection con = (HttpURLConnection) url.openConnection();
	con.setConnectTimeout(100*TimeInterval.MILLISECOND_PER_SECONDS);//哦,以毫秒计量的 100秒
	
```

### 1.1**优点**

1.  代码可读性更高
1.  可以有效的避免由于手误带来的不必要的错误