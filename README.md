# SNACK DISTRICT — IntelliJ IDEA project

## Стек
- Java 21
- Spring Boot 3.5.7
- Maven
- HTML / CSS / JavaScript (статический frontend)

## Как открыть
1. Распакуйте архив.
2. В IntelliJ IDEA выберите **File → Open**.
3. Выберите папку `SNACK_DISTRICT_IntelliJ` или файл `pom.xml`.
4. Дождитесь импорта Maven и загрузки зависимостей.
5. Убедитесь, что выбран JDK 21.
6. Запустите `SnackDistrictApplication`.

Сайт будет доступен по адресу:
http://localhost:8080

## Где менять сайт
`src/main/resources/static/index.html`

## Важно
Это IntelliJ-ready Spring Boot оболочка для текущего frontend-прототипа.
Каталог и корзина работают на стороне браузера. Backend для товаров, PostgreSQL,
админ-панель, отправка заявок в Telegram/email и реальная авторизация пока не реализованы.
Цены на frontend демонстрационные и должны быть заменены после подтверждения оптового прайса.
