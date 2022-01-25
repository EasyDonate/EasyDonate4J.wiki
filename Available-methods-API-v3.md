# Введение
Перед началом работы Вам необходимо создать объект доступа к API - `EasyDonateClient`<br>
Примеры его создания размещены на [[данной|Working-with-API-v3]] странице.

Методы, реализованные клиентом API v3, разделены на две категории:
- [Работа с контентом магазина](https://github.com/EasyDonate/EasyDonate4J/wiki/Available-methods-API-v3#working-with-shop-content)
- [Работа с плагинами в магазине](https://github.com/EasyDonate/EasyDonate4J/wiki/Available-methods-API-v3#working-with-shop-plugins)

# Working with shop content

## Информация о магазине
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getShop())**, 
**[Официальный сайт](https://api.easydonate.ru/shop/shop)**
- Путь API: `/api/v3/shop`
- Возвращаемый объект: [`Shop`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/Shop.html)

_Позволяет получить информацию о магазине, а также часть его настроек._
```java
Shop shop = client.getShop();
boolean usesShopCart = shop.functionalTab().isUsesShopCart();

if(usesShopCart) {
    System.out.println("Магазин использует корзину!");
} else {
    System.out.println("Магазин не использует корзину!");
}
```

## Список товаров
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getProductsList())**, 
**[Официальный сайт](https://api.easydonate.ru/shop/products)**
- Путь API: `/api/v3/shop/products`
- Возвращаемый объект: [`ProductsList`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/product/ProductsList.html)

_Позволяет получить список всех товаров в магазине._
```java
ProductsList productsList = client.getProductsList();
System.out.printf("Доступно %d продукт(ов) в магазине!", productsList.size());
```

## Информация о товаре
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getProduct(int))**, 
**[Официальный сайт](https://api.easydonate.ru/shop/product)**
- Путь API: `/api/v3/shop/product`
- Параметры метода: `<ID товара>`
- Возвращаемый объект: [`Product`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/product/Product.html)

_Позволяет получить информацию о конкретном товаре._
```java
int productId = 22837;
Product product = client.getProduct(productId);
System.out.printf("Цена товара '%s': %s", product.getName(), product.getPrice());
```

## Список серверов
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getServersList())**, 
**[Официальный сайт](https://api.easydonate.ru/shop/servers)**
- Путь API: `/api/v3/shop/servers`
- Возвращаемый объект: [`ServersList`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/server/ServersList.html)

_Позволяет получить список всех серверов в магазине._
```java
ServersList serversList = client.getServersList();
System.out.printf("%d сервер(а) подключено к магазину!", serversList.size());
```

## Информация о сервере
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getServer(int))**, 
**[Официальный сайт](https://api.easydonate.ru/shop/server)**
- Путь API: `/api/v3/shop/server`
- Параметры метода: `<ID сервера>`
- Возвращаемый объект: [`Server`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/server/Server.html)

_Позволяет получить информацию о конкретном сервере._
```java
int serverId = 1337;
Server server = client.getServer(serverId);
System.out.printf("Сервер '%s' доступен по адресу: %s:%d", server.getName(), server.getAddress(), server.getPort());
```

## Массовые акции
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getMassSalesList())**, 
**[Официальный сайт](https://api.easydonate.ru/shop/mass-sales)**
- Путь API: `/api/v3/shop/massSales`
- Параметры метода: `[Флаг активности]`
- Возвращаемый объект: [`MassSalesList`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/mass/sale/MassSalesList.html)

_Позволяет получить список всех массовых акций в магазине._
```java
// Вы можете передать флаг "Активен" в параметры метода,
// чтобы задать фильтр для получения только активных акций
MassSalesList massSalesList = client.getMassSalesList(ActivityFlag.ONLY_ACTIVE);
System.out.printf("Акций активно в данный момент: %d", massSalesList.size());
```

## Список купонов
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getCouponsList())**, 
**[Официальный сайт](https://api.easydonate.ru/shop/coupons)**
- Путь API: `/api/v3/shop/coupons`
- Параметры метода: `[Флаг активности]`
- Возвращаемый объект: [`CouponsList`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/coupon/CouponsList.html)

_Позволяет получить список всех купонов в магазине._
```java
// Вы можете передать флаг "Активен" в параметры метода,
// чтобы задать фильтр для получения только активных купонов
CouponsList couponsList = client.getCouponsList(ActivityFlag.ONLY_ACTIVE);
System.out.printf("Купонов активно в данный момент: %d", couponsList.size());
```

## Список удачных платежей
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getPaymentsList())**, 
**[Официальный сайт](https://api.easydonate.ru/shop/payments)**
- Путь API: `/api/v3/shop/payments`
- Возвращаемый объект: [`PaymentsList`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/payment/PaymentsList.html)

_Позволяет получить список всех удачных платежей в магазине._
```java
PaymentsList paymentsList = client.getPaymentsList();
        System.out.printf("%d платежей было проведено за всё время!", paymentsList.size());
```

## Информация о платеже
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#getPayment(int))**, 
**[Официальный сайт](https://api.easydonate.ru/shop/payment)**
- Путь API: `/api/v3/shop/payment`
- Параметры метода: `<ID платежа>`
- Возвращаемый объект: [`Payment`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/payment/Payment.html)

_Позволяет получить информацию о конкретном платеже._
```java
int paymentId = 1488228;
Payment payment = client.getPayment(paymentId);
System.out.printf("Платеж #%d был произведён игроком %s!", paymentId, payment.getCustomer());
```

## Создание платежа
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/client/EasyDonateClient.html#createPayment())**, 
**[Официальный сайт](https://api.easydonate.ru/shop/payment-create)**
- Путь API: `/api/v3/shop/payment/create`
- Возвращаемый объект: [`PendingPaymentBuilder`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/shop/payment/pending/PendingPaymentBuilder.html)

_Позволяет создать платёж и использовать платформу только в качестве агрегатора платежей._
```java
String redirectUrl = "https://github.com/EasyDonate/EasyDonate4J";
PendingPayment pendingPayment = client.createPayment()
        .addProduct(22837, 2)          // добавим продукт #22837 в кол-ве 2 шт.
        .setServerId(1337)             // назначим выдачу на сервере #1337
        .setCoupon("EASYDONATE4J")     // активируем купон по коду
        .setCustomer("SoKnight")       // установим никнейм покупателя
        .setRedirectUrl(redirectUrl)   // добавим редирект URL
        .create();

String url = pendingPayment.getUrl();
System.out.printf("Оплатить покупку: %s", url);
```

# Working with shop plugins
_В разработке... :(_