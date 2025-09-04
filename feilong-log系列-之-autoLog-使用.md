日志增强方案：

做了个日志上下文增强工具：让每一条日志都会“说话”

大家好，今天分享一个我们刚落地的日志增强工具，解决“日志难追踪”的痛点。


### 1️⃣ 痛点与解决方案

• 问题：我最近又接手了myclub,以及主站app里面的播客频道页, 最近排查问题缺乏上下文（如用户、请求来源），排查问题像“大海捞针”。

• 目标：让日志自动携带请求链路信息（如URL、参数、用户身份），提升排查效率。


### 2️⃣ 核心设计：一键注入上下文

• 简化使用：

1. 依赖 maven

```XML
<dependency>
	<groupId>com.github.ifeilong</groupId>
	<artifactId>feilong</artifactId>
	<version>4.4.0</version>
</dependency>
```

如果你是Gradle 配置:   com.github.ifeilong:feilong:4.4.0

只需用 autoLog() 包装日志内容：

```JAVA
import static com.feilong.context.log.AutoLog.autoLog;

log.info(autoLog("业务操作完成")); 
```
  
• 自动捕获：工具自动获取当前请求的URL、参数。

```JAVA
 // 输出示例：url:[http://...] param:[a=1] user:[张三] 业务操作完成
```

### 3️⃣ 扩展性：基于SPI支持多场景

>>> 哇不错哦
>>> 我是后台系统, 还需要输出登录的用户id  姓名 怎么做


• 支持标准SPI接口：CustomFixedContextLogCreator 允许不同场景自定义日志字段。

• 案例场景：

  • 后台系统：注入用户ID、真实姓名（如 userId:[20093] realName:[金鑫]）。

你是后台管理系统 需要输出登录用户信息等

```JAVA
 public class BackendCustomFixedContextLogCreator implements CustomFixedContextLogCreator{

    /**
     * 自动拼装操作人,操作ip 操作路径ua等信息
     */
    @Override
    public String createContextLog(){
        //业务日志
        HttpServletRequest request = WebSpringUtil.getRequest();
        return formatPattern(
                        "method:[{}] ip:[{}] ua:[{}],登录用户信息:[realName:[{}],userId:[{}]]", //

                        null == request ? null : request.getMethod(),
                        null == request ? null : RequestUtil.getClientIp(request),
                        null == request ? null : RequestUtil.getHeaderUserAgent(request),

                        UserUtils.getRealName(),
                        UserUtils.getUserId());
    }
}

```

  • RPC服务：添加调用方IP、应用名称。

```
import static com.feilong.core.Validator.isNullOrEmpty;
import static com.feilong.core.lang.StringUtil.EMPTY;
import static com.feilong.core.lang.StringUtil.formatPattern;

import java.net.InetSocketAddress;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;

import com.feilong.context.log.CustomFixedContextLogCreator;
import com.feilong.core.Validator;
import com.feilong.servlet.http.RequestUtil;
import com.feilong.spring.web.util.WebSpringUtil;
import com.xxx.RpcContext;

/**
 * SPI 机制 , 参见 src/main/resources/META-INF/services/com.feilong.context.log.CustomFixedContextLogCreator

 */
public class RpcCustomFixedContextLogCreator implements CustomFixedContextLogCreator{

    /**
     * 自动拼装操作人,操作ip 操作路径ua等信息
     */
    @Override
    public String createContextLog(){
        //com.ximalaya.mainstay.common.RpcContext
        //如果没有用rpc 直接返回
        RpcContext rpcContext = RpcContext.getContext();
        if (null == rpcContext){
            return EMPTY;
        }

        //---------------------------------------------------------------
        //看源码, 上面不会是null  会new 一个context
        String callApplicaion = getCallApplicaion(rpcContext);
        String remoteAddress = getRemoteAddress(rpcContext);

        if (Validator.isAllNullOrEmpty(callApplicaion, remoteAddress)){
            return EMPTY;
        }
        return "CallerApp:[" + callApplicaion + " : " + remoteAddress + "],";
    }

    //---------------------------------------------------------------
    private static String getCallApplicaion(RpcContext rpcContext){
        if (null == rpcContext){
            return EMPTY;
        }

        //---------------------------------------------------------------
        Map<String, String> attachment = rpcContext.getAttachment();
        if (isNullOrEmpty(attachment)){
            return EMPTY;
        }
        return attachment.get(com.ximalaya.mainstay.common.Constants.MAINSTAY_HEADER_APPLICAION);
    }

    private static String getRemoteAddress(RpcContext rpcContext){
        if (null == rpcContext){
            return null;
        }
        InetSocketAddress remoteAddress = rpcContext.getRemoteAddress();
        if (null == remoteAddress){
            return EMPTY;
        }
        return "" + remoteAddress;
    }
}

```

  • 然后应用在资源目录 resources下创建特定的配置文件：

​创建目录​：在 resources下创建 META-INF/services文件夹。

​配置文件命名​：创建一个文件，其名称必须是服务接口的全限定名​（包名+接口名），```com.feilong.context.log.CustomFixedContextLogCreator```

​文件内容​：在该文件中，每行写一个实现类的全限定名。如果多个实现，每行一个。

```
src/main/resources/META-INF/services/com.feilong.context.log.CustomFixedContextLogCreator
```

文件里写上实现类 
```
com.xxx.xxx.BackendCustomFixedContextLogCreator
```

具体参见 https://github.com/ifeilong/feilong/issues/789



### 4️⃣ 价值总结

• 提升效率：日志直接关联请求和用户，减少排查时间。

• 解耦设计：业务代码无需硬编码上下文获取逻辑。

• 灵活适配：通过SPI支持各项目按需定制（后台、RPC、任务调度等）。



“这是一个让日志自动携带请求和用户上下文的工具，支持SPI扩展，让日志排查更高效。”

希望这个工具能帮大家减少排查成本！谢谢！