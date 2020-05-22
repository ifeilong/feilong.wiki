随机数

![RandomUtil](http://venusdrogon.github.io/feilong-platform/mysource/feilong-core/RandomUtil.png) 

## 1.createRandomFromString(String, int)

随机抽取字符串char,拼接成指定长度length的字符串. 

**示例:**

```JAVA
RandomUtil.createRandomFromString(Alphabet.DECIMAL_AND_LETTERS, 5)
```
 
从 `Alphabet.DECIMAL_AND_LETTERS` 随机抽取字符,组成长度是5的字符串
 生成的结果是可能是`IFSMB`
 
## 2.createRandomWithLength(int)

生成一个指定长度length的 随机正整数. 

**示例:**

```JAVA
RandomUtil.createRandomWithLength(2)
```

生成的结果是可能是 `89`