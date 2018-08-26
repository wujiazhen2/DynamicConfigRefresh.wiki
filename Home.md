通过自定义的config注解来将一个配置文件映射到一个类上。目前仅支持properties文件。可以通过实现Reader来扩展。

使用步骤
1. 配置默认的文件夹（路径相对classes）和后缀名
```xml
    <bean id="configFormat" class="com.qworldr.reader.config.ConfigFormat">
        <property name="path" value="/properties"></property>
        <property name="suffix" value="properties"></property>
    </bean>
```

2.Config类,配置文件的数据在程序运行时不应该更改，所以不需要set方法。
```java
@Component
//reload默认为false，设置为true会热更新，默认10秒一次检查文件变化
@Config(value = "test",reload = true)
public class TestConfig {
    private Date time;
    private Integer code;
    private String test;
    public Date getTime() {
        return time;
    }

    public Integer getCode() {
        return code;
    }

    public String getTest() {
        return test;
    }
}
``` 
3.properties/test.properties配置
```
time=1996-05-21
code=1
test=test
``` 
4. 通过@Autowired标签注入使用
```java
  @Autowired
   private TestConfig testConfig;

```

为学习写的，考虑不周，敬请指教。
