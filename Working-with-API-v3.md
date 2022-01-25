Перед началом работы убедитесь, что Вы имеете ключ доступа от Вашего магазина.<br>
Как его получить, описано [[здесь|Working-with-SDK]].

## Client instance initialization
**Важно:** Ключ, используемый в примерах, является демонстративным!<br>
В реальных условиях он не будет таковым, но будет состоять из 32 HEX-символов.

### Создание объекта напрямую
Методы для создания клиента можно посмотреть в [Javadoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#create(java.lang.String)).
```java
// Создадим клиент для доступа к API v3
// В параметрах метода #create передадим ключ доступа и кастомный
// заголовок User-Agent с названием нашего плагина
String accessKey = "abcdefghabcdefghabcdefghabcdefgh";
String userAgent = "MyAwesomePlugin/1.0.0";

// Обратите внимание на остальные перегрузки метода с другими параметрами
// Вы также можете изменить таймауты исходящих запросов к API
EasyDonateClient client = EasyDonateClient.create(accessKey, userAgent);
```

### Использование конструктора
Методы для изменения параметров клиента можно посмотреть в [Javadoc](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.Builder.html).
```java
// Так же объявим переменные для ключа доступа и кастомного User-Agent
String accessKey = "abcdefghabcdefghabcdefghabcdefgh";
String userAgent = "MyAwesomePlugin/1.0.0";

// Для создания клиента теперь используем #builder,
// где Вы можете изменить любые параметры будущего
// клиента включая таймауты исходящих запросов
EasyDonateClient client = EasyDonateClient.builder()
        .setAccessKey(accessKey)
        .setUserAgent(userAgent)
        .create();
```

## Available methods
Реализованные методы API v3:
- Работа с контентом магазина. [[(Посмотреть)|Available-methods-API-v3#working-with-shop-content]]
- Работа с плагинами в магазине. [[(Посмотреть)|Available-methods-API-v3#working-with-shop-plugins]]