参考地址
[短链生成方案初级入门(二)](https://blog.csdn.net/wnn654321/article/details/122022277)


* pom.xml
```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.16.20</version>
</dependency>

<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>23.0</version>
</dependency>
```





* CommonUtil.java
```java
package com.coderdream.interfaces.util;

import com.google.common.hash.Hashing;

/**
 * 功能描述
 *
 * @since 2022-04-22
 */
public class CommonUtil {
    /**
     * murmurhash算法
     *
     * @param param
     * @return
     */
    public static long murmurHash32(String param) {
        long murmurHash32 = Hashing.murmur3_32().hashUnencodedChars(param).padToLong();
        return murmurHash32;
    }
}
```

* ShortLinkComponent.java
```java
package com.coderdream.interfaces.util;

/**
 * 功能描述
 *
 * @since 2022-04-22
 */

import org.springframework.stereotype.Component;

@Component
public class ShortLinkComponent {
    /**
     * 62个字符
     */
    private static final String CHARS = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

    /**
     * 生成短链码
     *
     * @param param
     * @return
     */
    public String createShortLinkCode(String param) {
        long murmurhash = CommonUtil.murmurHash32(param);
        //进制转换
        String code = encodeToBase62(murmurhash);
        return code;
    }

    /**
     * 10进制转62进制
     *
     * @param num
     * @return
     */
    private String encodeToBase62(long num) {
        // StringBuffer线程安全，StringBuilder线程不安全
        StringBuffer sb = new StringBuffer();
        do {
            int i = (int) (num % 62);
            sb.append(CHARS.charAt(i));
            num = num / 62;
        } while (num > 0);
        String value = sb.reverse().toString();
        return value;
    }
}
```

* ShortLinkApplicationTests.java
```java
package com.coderdream;

import com.coderdream.interfaces.util.ShortLinkComponent;
import com.google.common.hash.HashCode;
import com.google.common.hash.Hashing;

import lombok.extern.slf4j.Slf4j;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

import java.nio.charset.StandardCharsets;
import java.util.Random;
import java.util.UUID;

import javax.annotation.Resource;

@SpringBootTest
@Slf4j
class ShortLinkApplicationTests {

    @Resource
    private ShortLinkComponent shortLinkComponent;

    final static String LONG_LINK = "https://github.com/wangzheng0822/ratelimiter4j";

    @Test
    void testMurmur3_128() {
        HashCode hashCode = Hashing.murmur3_128().hashString(LONG_LINK, StandardCharsets.UTF_8);
        System.out.println("128: " + hashCode.toString());
    }

    @Test
    void testMurmur3_32() {
        HashCode hashCode = Hashing.murmur3_32().hashString(LONG_LINK, StandardCharsets.UTF_8);
        System.out.println("32: " + hashCode.toString());
    }

    @Test
    void testMurmurHash() {
        Random random = new Random();
        for (int i = 0; i < 10; i++) {
            //String originalUrl = "https://vnn.net?id=" + CommonUtil.generateUUID();
            int num1 = random.nextInt(10);
            int num2 = random.nextInt(10000000);
            int num3 = random.nextInt(10000000);
            String originalUrl = num1 + "wnn" + num2 + ".net" + num3;
            String shortLinkCode = shortLinkComponent.createShortLinkCode(originalUrl);
            log.info("originalUrl:" + originalUrl + ", shortLinkCode: " + shortLinkCode);

        }

    }

}
```


* console
```shell
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:5wnn1864241.net5838423, shortLinkCode: 32nAlN
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:2wnn1322328.net7225481, shortLinkCode: 3KZhnP
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:4wnn9242086.net4457304, shortLinkCode: 3XKScS
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:1wnn4014312.net2785519, shortLinkCode: rUM9c
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:4wnn2322993.net7829762, shortLinkCode: 2kzCms
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:7wnn7949099.net259399, shortLinkCode: 2s86QC
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:9wnn8004146.net8011068, shortLinkCode: 1Yh3Sa
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:3wnn5193536.net3264024, shortLinkCode: 3PWuTG
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:8wnn7042053.net208463, shortLinkCode: 1qm0D7
2022-04-22 16:50:02.819  INFO 50956 --- [           main] c.coderdream.ShortLinkApplicationTests   : originalUrl:4wnn5769328.net4013458, shortLinkCode: 2gyJWp

```