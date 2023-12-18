Предназначен для работы с проектами на Spring Boot 3.x.x на java 17+

1. Добавить в проект зависимость:

```xml
<dependency>
    <groupId>pro.nikolaev</groupId>
    <artifactId>rest-utils</artifactId>
    <version>1.0.0</version>
</dependency>
```

2. Подключить обработку исключений с помощью аннотации `@EnableRestExceptionHandler` в любом классе конфигурации:

```java
@EnableRestExceptionHandler
@SpringBootApplication
public class RestUtilsApplication {
    public static void main(String[] args) {
        SpringApplication.run(RestUtilsApplication.class, args);
    }
}
```