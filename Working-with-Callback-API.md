Перед началом работы убедитесь, что Вы имеете ключ доступа от Вашего магазина.<br>
Он здесь тоже нужен, как и при работе с [[API v3|Working-with-API-v3]].<br>
Как его получить, описано [[здесь|Working-with-SDK]].

## Client instance initialization
**Важно:** Ключ, используемый в примерах, является демонстративным!<br>
В реальных условиях он не будет таковым, но будет состоять из 32 HEX-символов.

### Создание объекта напрямую
Методы для создания клиента можно посмотреть в [Javadoc](https://javadoc.io/static/ru.easydonate.easydonate4j/callback-api/latest/ru/easydonate/easydonate4j/callback/client/CallbackApiClient.html#create(java.lang.String)).
```java
// Создадим клиент для работы с Callback API
// В параметрах метода #create передадим ключ доступа
String accessKey = "abcdefghabcdefghabcdefghabcdefgh";

// Обратите внимание на остальные перегрузки метода с другими параметрами
// Вы также можете изменить ещё несколько важных настроек
CallbackApiClient callbackApiClient = CallbackApiClient.create(accessKey);
```

### Использование конструктора
Методы для изменения параметров клиента можно посмотреть в [Javadoc](https://javadoc.io/doc/ru.easydonate.easydonate4j/callback-api/latest/ru/easydonate/easydonate4j/callback/client/CallbackApiClient.Builder.html).
```java
// Так же объявим переменную для ключа доступа
String accessKey = "abcdefghabcdefghabcdefghabcdefgh";

// Для создания клиента теперь используем #builder,
// где Вы можете изменить любые параметры будущего
// клиента, включая другие важные настройки
CallbackApiClient client = CallbackApiClient.builder()
        .setAccessKey(accessKey)
        .setSignatureVerificationEnabled(true)
        .create();
```

## HTTP requests handling
Поскольку сервер обработки Callback API событий по сути является веб-сервером, то и сами события обрабатываются как входящие HTTP запросы.<br>
Для обработки запросов здесь используется контроллер веб-приложения на основе [Spring](https://spring.io).

```java
@RestController
public final class CallbackApiController {

    private CallbackApiClient callbackApiClient;

    // обработка тела запроса как события Callback API
    @PostMapping("/callback/handler")
    public String hash(@RequestBody String body) throws JsonSerializationException {
        callbackApiClient.processIncomingPayment(body);
        return "OK";
    }
    
    // --- обработка исключений
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(JsonSerializationException.class)
    public String handleException(JsonSerializationException exception) {
        return "Invalid JSON structure.";
    }

    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    @ExceptionHandler(SignatureGenerationException.class)
    public String handleException(SignatureGenerationException exception) {
        return "Try again later.";
    }

    @ResponseStatus(HttpStatus.UNAUTHORIZED)
    @ExceptionHandler(SignatureVerificationException.class)
    public String handleException(SignatureVerificationException exception) {
        return "Signature verification fail.";
    }

}
```

## Что дальше?
Далее Вам необходимо зарегистрировать слушатели событий Callback API, как описано [[здесь|Callback-events-listening]].<br>
И на этом обучение по работе с Callback API завершено :)