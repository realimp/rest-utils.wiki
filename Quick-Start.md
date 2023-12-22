Предназначен для работы с проектами на Spring Boot 3.x.x на java 17+

1. Добавить в проект зависимость:

```xml
<dependency>
    <groupId>pro.nikolaev</groupId>
    <artifactId>rest-utils</artifactId>
    <version>1.0.2</version>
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

Стандартное тело ответа с сообщением об ошибке будет иметь вид:

```json
{
  "message": "Сообщение об ошибке",
  "details": "Детали ошибки, если присутствуют"
}
```

[Список обрабатываемых исключений](https://github.com/realimp/rest-utils/wiki/Обрабатываемые-исключения)
