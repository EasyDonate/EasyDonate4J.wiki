# Введение
Перед началом работы Вам необходимо создать объект доступа к API - `EasyDonateClient`<br>
Примеры его создания размещены на [[данной|Working-with-API-v3]] странице.

Методы, реализованные клиентом API v3, разделены на две категории:
- [Работа с контентом магазина](https://github.com/EasyDonate/EasyDonate4J/wiki/Available-methods-API-v3#working-with-shop-content)
- [Работа с плагинами в магазине](https://github.com/EasyDonate/EasyDonate4J/wiki/Available-methods-API-v3#working-with-shop-plugins)

# Working with Shop Content

## Get Shop Info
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

## Get Products List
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

## Get Product Info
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

## Get Servers List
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

## Get Server Info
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

## Get Mass Sales List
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

## Get Coupons List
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

## Get Payments List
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

## Get Payment Info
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

## Create Payment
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
System.out.printf("Оплатите покупку по ссылке: %s", url);
```

# Working with Shop Plugins
Работа с плагинами доступна из специального интерфейса - `PluginManager`.<br>
Вы можете получить его из API клиента таким образом:
```java
PluginManager pluginManager = client.getPluginManager();
```

## Surcharge (EasyDonate)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getSurchargePlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/easydonate.surcharge)**
- Поставщик: `EasyDonate`
- Интерфейс настроек: [`SurchargePluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/easydonate/surcharge/SurchargePluginSettings.html)
- Возвращаемый объект: [`SurchargePlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/easydonate/surcharge/SurchargePlugin.html)

_Добавляет механизм доплаты в Ваш магазин._
```java
SurchargePlugin plugin = pluginManager.getSurchargePlugin();

SurchargePluginSettings settings = plugin.getSettings();
String value = settings.isDisallowedWithPromocodes() ? "Нет" : "Да";
System.out.printf("Доплата работает с промокодами: %s", value);

SurchargeDiscountsList discountsList = plugin.getDiscountsList("SoKnight");
System.out.printf("Для покупателя SoKnight доступно скидок: %d", discountsList.size());
```

## Last Payments (EasyDonate)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getLastPaymentsPlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/easydonate.lastpayments)**
- Поставщик: `EasyDonate`
- Интерфейс настроек: [`LastPaymentsPluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/easydonate/last/purchases/LastPaymentsPluginSettings.html)
- Возвращаемый объект: [`LastPaymentsPlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/easydonate/last/purchases/LastPaymentsPlugin.html)

_Добавляет рулетку с последними покупками на страницу Вашего магазина._
```java
LastPaymentsPlugin plugin = pluginManager.getLastPaymentsPlugin();

LastPaymentsPluginSettings settings = plugin.getSettings();
int visibleItemsAmount = settings.getVisibleItemsAmount();
System.out.printf("На странице магазина будут показываться %d последних покупок!", visibleItemsAmount);

PaymentsList paymentsList = plugin.getLastPaymentsList();
System.out.printf("На данный момент показываются: %d / %d", paymentsList.size(), visibleItemsAmount);
```

## Custom Messages (EasyDonate)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getCustomMessagesPlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/easydonate.custommessages)**
- Поставщик: `EasyDonate`
- Интерфейс настроек: [`CustomMessagesPluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/easydonate/custom/messages/CustomMessagesPluginSettings.html)
- Возвращаемый объект: [`CustomMessagesPlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/easydonate/custom/messages/CustomMessagesPlugin.html)

_Добавляет всплывающее приветствующее сообщение на страницу Вашего магазина._
```java
CustomMessagesPlugin plugin = pluginManager.getCustomMessagesPlugin();

CustomMessagesPluginSettings settings = plugin.getSettings();
System.out.printf("Пользователи видят сообщение '%s' при входе!", settings.getMessageText());
```

## Community Widget (Discord)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getDiscordWidgetPlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/discord.widget)**
- Поставщик: `Discord`
- Интерфейс настроек: [`DiscordWidgetPluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/discord/widget/DiscordWidgetPluginSettings.html)
- Возвращаемый объект: [`DiscordWidgetPlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/discord/widget/DiscordWidgetPlugin.html)

_Добавляет виджет сообщества Discord на страницу Вашего магазина._
```java
DiscordWidgetPlugin plugin = pluginManager.getDiscordWidgetPlugin();

DiscordWidgetPluginSettings settings = plugin.getSettings();
String channelId = settings.getChannelId().orElse("???");
System.out.printf("На странице магазина отображается виджет Discord канала #%s!", channelId);
```

## Community Widget (VKontakte)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getVKCommunityWidgetPlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/vkontakte.widget)**
- Поставщик: `ВКонтакте`
- Интерфейс настроек: [`VKCommunityWidgetPluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/vkontakte/community/widget/VKCommunityWidgetPluginSettings.html)
- Возвращаемый объект: [`VKCommunityWidgetPlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/vkontakte/community/widget/VKCommunityWidgetPlugin.html)

_Добавляет виджет сообщества ВКонтакте на страницу Вашего магазина._
```java
VKCommunityWidgetPlugin plugin = pluginManager.getVKCommunityWidgetPlugin();

VKCommunityWidgetPluginSettings settings = plugin.getSettings();
int communityId = settings.getCommunityId().orElse(0);
System.out.printf("На странице магазина отображается виджет сообщества ВК #%d!", communityId);
```

## News (VKontakte)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getVKNewsPlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/vkontakte.news)**
- Поставщик: `ВКонтакте`
- Интерфейс настроек: [`VKNewsPluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/vkontakte/news/VKNewsPluginSettings.html)
- Возвращаемый объект: [`VKNewsPlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/vkontakte/news/VKNewsPlugin.html)

_Добавляет блок новостей из сообщества ВКонтакте на страницу Вашего магазина._
```java
VKNewsPlugin plugin = pluginManager.getVKNewsPlugin();

VKNewsPluginSettings settings = plugin.getSettings();
String communityUrl = settings.getCommunityUrl().orElse(null);
System.out.printf("На странице магазина отображаются новости из сообщества ВК: %s", communityUrl);
```

## Messages Widget (VKontakte)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getVKMessagesWidgetPlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/vkontakte.messageswidget)**
- Поставщик: `ВКонтакте`
- Интерфейс настроек: [`VKMessagesWidgetPluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/vkontakte/messages/widget/VKMessagesWidgetPluginSettings.html)
- Возвращаемый объект: [`VKMessagesWidgetPlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/vkontakte/messages/widget/VKMessagesWidgetPlugin.html)

_Добавляет виджет сообщений сообщества ВКонтакте на страницу Вашего магазина._
```java
VKMessagesWidgetPlugin plugin = pluginManager.getVKMessagesWidgetPlugin();

VKMessagesWidgetPluginSettings settings = plugin.getSettings();
int expandDelay = settings.getExpandDelay().orElse(0);
System.out.printf("Подсказка с диалогом ВК появляется через %d сек.", expandDelay);
```

## Metrika (Yandex)
- Документация: 
**[JavaDoc](https://javadoc.io/static/ru.easydonate.easydonate4j/api-v3/2.0.6/ru/easydonate/easydonate4j/api/v3/data/model/plugin/PluginManager.html#getYandexMetrikaPlugin())**, 
**[Официальный сайт](https://api.easydonate.ru/plugin/yandex.metrika)**
- Поставщик: `Яндекс`
- Интерфейс настроек: [`YandexMetrikaPluginSettings`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/yandex/metrika/YandexMetrikaPluginSettings.html)
- Возвращаемый объект: [`YandexMetrikaPlugin`](https://javadoc.io/doc/ru.easydonate.easydonate4j/api-v3/latest/ru/easydonate/easydonate4j/api/v3/data/model/plugin/yandex/metrika/YandexMetrikaPlugin.html)

_Подключает Ваш магазин к сервису Яндекс.Метрика._
```java
YandexMetrikaPlugin plugin = pluginManager.getYandexMetrikaPlugin();

YandexMetrikaPluginSettings settings = plugin.getSettings();
System.out.printf("Магазин подключен к сервису Яндекс.Метрика! (#%d)", settings.getId());
```