Аннотации для упрощения генерации спецификации OpenAPI или для использования со Swagger UI.
Аннотации можно комбинировать, для того чтобы получить описания всех необходимыйх вариантов ответов.

Пример:

```java
@Operation(summary = "created object")
@Created
@BadRequest
@PostMapping(value = "/api/create", consumes = MediaType.APPLICATION_JSON_VALUE, 
        produces = MediaType.APPLICATION_JSON_VALUE)
public Object create(@RequestBody @Valid Object dto) {
    return new Object();
}
```

### Аннотации для 2xx HTTP статус кодов

 * [`@Ok`](#ok)
 * [`@OkWithResource`](#okwithresource)
 * [`@Created`](#created)
 * [`@Accepted`](#accepted)
 * [`@NoContent`](#nocontent)

#### `@Ok`

Соответствует HTTP статусу [200](https://www.rfc-editor.org/rfc/rfc9110#status.200), с телом ответа в формате JSON.

```http response
HTTP/1.1 200 OK
Content-Type: application/json
 
{"message":"ok"}
```

При этом схема и пример тела ответа будут генерироваться на основе типа объекта возвращаемого методом с аннотацией.
Поэтому метод контроллера должен возвращать объект явно указанного класса `T` или `ResponseEntity<T>` с явным указанием типа, 
но не `ResponseEntity<?>`.

Также можно явно описать собственный пример ответа в аннотации:

```java
@Ok(content = @Content(schema = @Schema(implementation = Something.class),
        examples = @ExampleObject("""
                {
                    "some": "thing"
                }
                """)))
@GetMapping(value = "/api/something", produces = MediaType.APPLICATION_JSON_VALUE)
public ResponseEntity<?> getSomething() {
    // тут реализация
}
```

#### `@OkWithResource`

Соответствует HTTP статусу [200](https://www.rfc-editor.org/rfc/rfc9110#status.200), с телом ответа вида `application/octet-stream`.
При этом ожидается что в ответе будет передан заголовок `Content-Disposition`.

```http response
HTTP/1.1 200 OK
Content-Disposition: attachment; filename="test.txt"
Accept-Ranges: bytes
Content-Type: text/plain
```

#### `@Created`

Соответствует HTTP статусу [201](https://www.rfc-editor.org/rfc/rfc9110#status.201), с телом ответа в формате JSON.

```http response
HTTP/1.1 201 Created
Content-Type: application/json
 
{"message":"ok"}
```

Описание схемы и примера ответа генерируется на основе типа объекта возвращаемого методом.
Поэтому метод должен возвращать `ResponseEntity<T>` с явным указанием типа объекта:

```java
@Created
@PostMapping(value = "/api/create", consumes = MediaType.APPLICATION_JSON_VALUE,
        produces = MediaType.APPLICATION_JSON_VALUE)
public ResponseEntity<ApiResponse> create(@RequestBody @Valid CreateDtoRequest request) {
    return ResponseEntity.status(HttpStatus.CREATED).body(new ApiResponse(request));
}
```

#### `@Accepted`

Соответствует HTTP статусу [202](https://www.rfc-editor.org/rfc/rfc9110#status.202), с телом ответа в формате JSON.

```http response
HTTP/1.1 202 Accepted
Content-Type: application/json
 
{"message":"ok"}
```

Описание схемы и примера ответа генерируется на основе типа объекта возвращаемого методом.
Поэтому метод должен возвращать `ResponseEntity<T>` с явным указанием типа объекта:

```java
@Accepted
@PostMapping(value = "/api/create", consumes = MediaType.APPLICATION_JSON_VALUE,
        produces = MediaType.APPLICATION_JSON_VALUE)
public ResponseEntity<ApiResponse> create(@RequestBody @Valid CreateDtoRequest request) {
    return ResponseEntity.status(HttpStatus.ACCEPTED).body(new ApiResponse(request));
}
```

#### `@NoContent`

Соответствует HTTP статусу [204](https://www.rfc-editor.org/rfc/rfc9110#status.204), тело ответа не предусмотрено.

```http response
HTTP/1.1 204 No Content
```

```java
@NoContent
@DeleteMapping(value = "/api/delete/{id}")
public ResponseEntity<Void> delete(@PathVariable Long id) {
    // Do something
    return ResponseEntity.noContent().build();
}
```

### Аннотации для 4xx HTTP статус кодов

 * [`@BadRequest`](#badrequest)
 * [`@Unauthorized`](#unauthirized)
 * [`@Forbidden`](#forbidden)
 * [`@NotFound`](#notfound)
 * [`@Conflict`](#conflict)
 * [`@Gone`](#gone)
 * [`@PayloadTooLarge`](#payloadtoolarge)
 * [`@UnprocessableContent`](#unprocessablecontent)
 * [`@Locked`](#locked)
 * [`@TooManyRequests`](#toomanyrequests)

#### `@BadRequest`

Соответствует HTTP статусу [400](https://www.rfc-editor.org/rfc/rfc9110#status.400), с телом ответа в формате JSON.

```http response
HTTP/1.1 400 Bad Request
Content-Type: application/json
Connection: close

{
  "message": "Некорректный запрос",
  "details": "password must not be blank"
}
```

#### `@Unauthirized`

Соответствует HTTP статусу [401](https://www.rfc-editor.org/rfc/rfc9110#status.401), с телом ответа в формате JSON.

```http response
HTTP/1.1 401 Unauthorized
Content-Type: application/json
Connection: close

{
  "message": "Не авторизован",
  "details": "Не верный логин или пароль"
}
```

#### `@Forbidden`

Соответствует HTTP статусу [403](https://www.rfc-editor.org/rfc/rfc9110#status.403), с телом ответа в формате JSON.

```http response
HTTP/1.1 403 Forbidden
Content-Type: application/json
Connection: close

{
  "message": "Доступ запрещен",
  "details": "Не достаточно прав для совершения операции"
}
```

#### `@NotFound`

Соответствует HTTP статусу [404](https://www.rfc-editor.org/rfc/rfc9110#status.404), с телом ответа в формате JSON.

```http response
HTTP/1.1 404 Not Found
Content-Type: application/json
Connection: close

{
  "message": "Не найдено",
  "details": "Сущность с id < 123 > не найдена"
}
```

#### `@Conflict`

Соответствует HTTP статусу [409](https://www.rfc-editor.org/rfc/rfc9110#status.409), с телом ответа в формате JSON.

```http response
HTTP/1.1 409 Conflict
Content-Type: application/json
Connection: close

{
  "message": "Конфликт",
  "details": "Другой такой же процесс уже запущен"
}
```

#### `@Gone`

Соответствует HTTP статусу [410](https://www.rfc-editor.org/rfc/rfc9110#status.410), с телом ответа в формате JSON.

```http response
HTTP/1.1 410 Gone
Content-Type: application/json
Connection: close

{
  "message": "Более не доступно",
  "details": "Ресурс был удален"
}
```

#### `@PayloadTooLarge`

Соответствует HTTP статусу [413](https://www.rfc-editor.org/rfc/rfc9110#status.413), с телом ответа в формате JSON.

```http response
HTTP/1.1 413 Request Entity Too Large
Content-Type: application/json
Connection: close

{
  "message": "Превышен максимальный размер запроса",
  "details": "Максимальный размер загружаемого файла: 1 Mb"
}
```

#### `@UnprocessableContent`

Соответствует HTTP статусу [422](https://www.rfc-editor.org/rfc/rfc9110#status.422), с телом ответа в формате JSON.

```http response
HTTP/1.1 422 Unprocessable Entity (WebDAV) (RFC 4918)
Content-Type: application/json
Connection: close

{
  "message": "Невозможно выполнить",
  "details": "Ресурс в данный момент редактируется другим пользователем"
}
```

#### `@Locked`

Соответствует HTTP статусу [422](https://www.rfc-editor.org/rfc/rfc9110#status.422), с телом ответа в формате JSON.

```http response
HTTP/1.1 423 Locked (WebDAV) (RFC 4918)
Content-Type: application/json
Connection: close

{
  "message": "Невозможно выполнить",
  "details": "Ресурс в данный момент редактируется другим пользователем"
}
```

#### `@TooManyRequests`

Соответствует HTTP статусу [429](https://www.rfc-editor.org/rfc/rfc9110#status.429), с телом ответа в формате JSON.

```http response
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Connection: close

{
  "message": "Невозможно выполнить",
  "details": "Ресурс в данный момент редактируется другим пользователем"
}
```

### Аннотации для 5xx HTTP статус кодов

 * [`@InternalServerError`](#internalservererror)
 * [`@NotImplemented`](#notimplemented)

#### `@InternalServerError`

Соответствует HTTP статусу [500](https://www.rfc-editor.org/rfc/rfc9110#status.500), с телом ответа в формате JSON.

```http response
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
Connection: close

{
  "message": "Внутренняя ошибка приложения",
  "details": "Детали ошибки"
}
```

#### `@NotImplemented`

Соответствует HTTP статусу [501](https://www.rfc-editor.org/rfc/rfc9110#status.501), с телом ответа в формате JSON.

```http response
HTTP/1.1 501 Not Implemented
Content-Type: application/json
Connection: close

{
  "message": "Не реализовано"
}
```