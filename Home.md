# feilong-core Package介绍:

Package | Description
:---- | :---------
com.feilong.core  | 常用工具类, [TimeInterval](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/TimeInterval.java),[Validator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Validator.java)
com.feilong.core.`bean`  | 封装了`commons-beanutils`,最大的特点是使用了`BeanUtilException`(RuntimeException),常见的类有[BeanUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/BeanUtil.java),[PropertyUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/PropertyUtil.java),[ConvertUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/ConvertUtil.java)
com.feilong.core.`date`  | 提供了常用的日期操作,常见的类有[DateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateUtil.java),[DateExtensionUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateExtensionUtil.java)
com.feilong.core.`lang`  | 提供了`java.lang`包下常用的类的操作
com.feilong.core.`lang.reflect`  | 提供了常用的`java.lang.reflect`包下类的操作,以及封装了 `org.apache.commons.lang3.reflect`包
com.feilong.core.`net`  | 提供了`java.net`包下常用的类的操作
com.feilong.core.`text`  | 提供了`java.text`包下常用的类的操作
com.feilong.core.`util`  | 提供了`java.util`包下常用的类的操作 ,比如[CollectionsUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/CollectionsUtil.java),[MapUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/MapUtil.java),...etc.
com.feilong.core.`util.comparator`  | 提供了常用的`Comparator`,最常用的是[PropertyComparator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/comparator/PropertyComparator.java)
com.feilong.`tools.slf4j`  | 调用了`slf4j-api`包下类,来进行字符串的格式化输出,参见 [Slf4jUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/tools/slf4j/Slf4jUtil.java)


# 类和方法介绍:

## com.feilong.core包,常见工具类,包含以下 class

Class | Description
:---- | :---------
[Alphabet](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Alphabet.java)  | 常用字母表
[CharsetType](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/CharsetType.java)  | 常用字符编码
[DatePattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/DatePattern.java)  | 常用的日期模式
[NumberPattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/NumberPattern.java)  | 常用的数字模式
[TimeInterval](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/TimeInterval.java)  | 常用时间间隔
[URIComponents](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/URIComponents.java)  | uri中使用的字符常量
[UncheckedIOException](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/UncheckedIOException.java)  | IO runtime exception
[Validator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Validator.java)  | 判断对象是否为null或者Empty

## com.feilong.core.date包,时间日期操作核心类,提供了常见的日期操作,包含以下`2`个class

Class | Description
:---- | :---------
[DateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateUtil.java)  | 封装了常见的Date操作
[DateExtensionUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateExtensionUtil.java)  | 日期扩展工具类,重在个性化输出结果,针对业务个性化显示


## com.feilong.core.util包,提供了常见的日期操作,包含以下`8`个class

Class | Description
:---- | :---------
[AggregateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/AggregateUtil.java)  | 专门用来统计数据的工具类
[CollectionsUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/CollectionsUtil.java)  | Collection 工具类
[EnumerationUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/EnumerationUtil.java)  | Enumeration工具类
[MapUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/MapUtil.java)  |  Map工具类
[RandomUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/RandomUtil.java)  | 随机数工具类.
[RegexUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/RegexUtil.java)  | 正则表达式工具类
[ResourceBundleUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/ResourceBundleUtil.java)  | ResourceBundle 工具类
[SortUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/SortUtil.java)  | 专注于排序的工具类,对数组,list以及map有很好的支持

## 文档

file 
:---- 
[字符串拼接汇总.asciidoc](字符串拼接汇总) 
[字符串格式化汇总.md](字符串格式化汇总)  
[字符串格式化汇总.asciidoc](字符串格式化汇总)  
[MYSQL- function 传参 concat 中文乱码.md](MYSQL--function-传参-concat-中文乱码.md)  
[one-jdk7-bug-thinking.md](one-jdk7-bug-thinking.md)  
[Calendar-DAY_OF_WEEK.md](Calendar-DAY_OF_WEEK.md)  


feilong-taglib 自定义标签 

主要由两部分组成

## :rat: Common

包含所有`自定义标签的base类`,以及`常用的自定义标签` 和`el function`

taglib	|说明	
:---- | :---------
[isContains](https://github.com/venusdrogon/feilong-taglib/wiki/feilong-isContains "isContains") 	|判断一个值,是否在一个集合(或者可以被转成Iterator)当中
[isInTime](https://github.com/venusdrogon/feilong-taglib/wiki/feilong-isInTime "isInTime") 	|判断一个日期(date),是否在一个时间区间内(beginDate,endDate)


## :dromedary_camel: Display

包含页面`渲染显示`的标签

taglib	|说明	
:---- | :---------
[pager](https://github.com/venusdrogon/feilong-taglib/wiki/feilongDisplay-pager "J2EE分页解决方案") 	|J2EE分页解决方案
[concat](https://github.com/venusdrogon/feilong-taglib/wiki/feilongDisplay-concat "feilongDisplay concat")  	| jsp版本的 "css/js合并以及版本控制"的标签 
[option](https://github.com/venusdrogon/feilong-taglib/wiki/feilongDisplay-option "feilongDisplay-option")  	|用来基于 i18n配置文件,渲染select option选项,实现国际化功能,简化开发
[loadBundle](https://github.com/venusdrogon/feilong-taglib/wiki/feilongDisplay-loadBundle "feilongDisplay-loadBundle")  	|将i18n配置文件,转成map,加载到request 作用域, 实现国际化功能,简化开发
[sensitive](https://github.com/venusdrogon/feilong-taglib/wiki/feilongDisplay-sensitive "feilongDisplay sensitive")  	|敏感数据mask标签
[barcode](https://github.com/venusdrogon/feilong-taglib/wiki/feilongDisplay-barcode "feilongDisplay barcode") `@Deprecated` 	|用来在页面生成二维码
