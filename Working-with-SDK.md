[apiV3Docs]: https://api.easydonate.ru/v/v3/start
[callbackApiDocs]: https://api.easydonate.ru/v/v3/callback-api/about
[projectModules]: https://github.com/EasyDonate/EasyDonate4J/wiki/Project-modules
[workingWithApiV3]: https://github.com/EasyDonate/EasyDonate4J/wiki/Working-with-API-v3
[workingWithCallbackApi]: https://github.com/EasyDonate/EasyDonate4J/wiki/Working-with-Callback-API

[accessKeyExampleImg]: https://raw.githubusercontent.com/SoKnight/EasyDonate4J/master/images/wiki/access-key-example.png

## Доступные реализации API
На данный момент в актуальной версии EasyDonate4J реализована поддержка следующих API платформы EasyDonate:
| API | ID модуля | Описание |
|:---:|:---:|:---|
| [API v3][apiV3Docs] | `api-v3` | Основной API интерфейс, представляющий доступ<br>к данным о магазине и подключённых плагинах |
| [Callback API][callbackApiDocs] | `callback-api` | Имплементация серверного обработчика<br>уведомлений Callback API и проверки подписей |

**[Tip]** Подробнее о каждом модуле проекта Вы можете почитать [здесь][projectModules].

## Получение ключа доступа
Для использования любого из доступных API Вам обязательно понадобится ключ доступа. _(a.k.a. API - ключ)_<br>
Вы можете найти его в **Панели управления** Вашим магазином в правом верхнем углу.

По нажатию на **переключатель** ключ доступа отобразится в открытом виде.<br>
Скопируйте его, выделив **двойным кликом ЛКМ** по нему.

### Пример ключа в открытом виде на изображении ниже:
![Пример ключа в открытом виде][accessKeyExampleImg]

## Изучение документации к нужному модулю
В зависимости от того, с каким API из списка реализованных Вы хотите работать,<br>
Вам необходимо изучить документацию к соответствующим модулям.

Например, документация по работе с **API v3** размещена на [этой][workingWithApiV3] странице, а по работе с **Callback API** — на [этой][workingWithCallbackApi].<br>
Вы также можете изучить соответствующие разделы в боковом меню.