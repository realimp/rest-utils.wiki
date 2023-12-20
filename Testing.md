# @WebMvcTest

Для написания юнит тестов контроллеров и проверки обработки ошибок в конфигурацию тестов надо добавить несколько классов подключаемый аннотацией `@EnableRestExceptionHandler`. Пример конфигурации для тестирования методов класса `RestController`:

```java
// другие импорты
import jakarta.servlet.MultipartConfigElement;
import pro.nikolaev.restutils.components.ExceptionHandlingAdvice;


@Import(value = {RestController.class})
@ImportAutoConfiguration(value = {ExceptionHandlingAdvice.class}) // тут мы добавляем в автоконфигурацию класс, который занимается обработкой ошибок
@MockBean(value = {MultipartConfigElement.class}) // тут добавляем мок конфигурации, которая используется при инициализации ExceptionHandlingAdvice
@WebMvcTest(value = {RestController.class}, useDefaultFilters = false)
public class MeteringPointsControllerTests {
    @Autowired
    private MockMvc mvc;

    // Тут тесты
}
```

Что здесь происходит