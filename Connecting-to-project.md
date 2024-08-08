[mavenReleaseImg]: https://img.shields.io/maven-central/v/ru.easydonate.easydonate4j/parent?label=актуальная%20версия&color=3BAF18&style=for-the-badge
[mavenRelease]: https://search.maven.org/search?q=g:ru.easydonate.easydonate4j

Для использования нашего SDK в своём проекте Вам необходимо подключить его как стороннюю библиотеку.<br>
**Не забывайте**, что с версии `2.0.0` в SDK используется **[[модульная система|Project-modules]]**!

Если Вы не имеете опыта работы с инструментами сборки Maven и Gradle, то Вы<br>
всегда можете импортировать библиотеку вручную, средствами Вашей IDE.<br>
Информацию об этом можно найти в интернете, а нужные JAR-файлы в 
[репозитории](https://mvnrepository.com/artifact/ru.easydonate.easydonate4j).

# Содержание
* [[Добавление зависимости в проект с Maven|Connecting-to-project#import-with-maven]]
* [[Добавление зависимости в проект с Gradle|Connecting-to-project#import-with-gradle]]

[![mavenReleaseImg]][mavenRelease]

## Import with Maven
Начиная с версии `2.0.0` все артифакты загружаются в центральный репозиторий Maven.<br>
Поэтому здесь Вам достаточно только добавить зависимость для нужных модулей.

Например, способ подключения модуля для работы с API v3:
```xml
    <dependencies>
        <dependency>
            <groupId>ru.easydonate.easydonate4j</groupId>
            <artifactId>api-v3</artifactId>
            <version>VERSION</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>
```
**ВАЖНО!** Не забудьте заменить `VERSION` на актуальную версию библиотеки.<br>
Информацию об актуальной версии Вы можете получить, взглянув немного выше.

## Import with Gradle
Здесь, как и в случае с Maven, Вам достаточно просто добавить нужные зависимости.

Например, способ подключения модуля для работы с API v3:
```groovy
// Groovy DSL
dependencies {
    implementation 'ru.easydonate.easydonate4j:api-v3:VERSION'
}
```
```kotlin
// Kotlin DSL
dependencies {
    implementation("ru.easydonate.easydonate4j:api-v3:VERSION")
}
```

**ВАЖНО!** Не забудьте заменить `VERSION` на актуальную версию библиотеки.<br>
Информацию об актуальной версии Вы можете получить, взглянув немного выше.