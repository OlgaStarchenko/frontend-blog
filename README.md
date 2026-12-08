Области хранения данных:

-база данных на json-server
-BFF эмулятор посредник
-reduxStore

Сущности приложения:

- пользователь: БД (список пользователей), BFF (сессия текущего пользователя), reduxStore (отображение в браузере)
- роль пользователя: БД (список ролей), BFF (сессия пользователя с ролью), reduxStore (использование на коиенте)
  -статья: БД (список статей), reduxStore (отображение в браузере)
  -комментарии: БД (список комментариев), reduxStore (отображение в браузере)

Таблицы БД:

-пользователи-users: id / login / password / registred_at / role_id /
-роли - rols: id / name
-статьи - posts: id / title / image_url / content / published_at
-комментарии - comments: id / autor_id / post_id / content

Схема состояния на BFF:

- сессия текущего пользователяЖ login / password / role

Схема для ReduxStore на клиенте:

-user: id / login / roleId

- posts: массив post: id / title / imageUrl / publishedAt / commentsCount
- post: id / title / imageUrl / content / publishedAt / comments: массив: id / autor /
  content / publishedAt
  -users: массив: user: id / login / registeredAt / role

Защита: OWASP top 10 - загуглить описание уязвимостей. Безопасность программных продуктов.

BFF (Backend for Frontend) - посредник между сервером и клиентом. Эмуляция BFF должна быть изолирована от кода приложения и не использовать общий код. Взхаимодействовать с такой эмуляцией надо только посредством созданного API, то есть с помощью публичных функций импортированных для использования извне.

Дизайн:
Макет в Figma: [ссылка](https://www.figma.com/file/qofKeWFjLkAQOZtRsa6M1O/Untitled?type=design&node-id=0%3A1&mode=design&t=Lr5xtkIRPoBOIiEX-1)

Photopea: [ссылка](https://www.photopea.com/) аналог фотошопа бесплатный

РыбаТекст: [ссылка](https://fishtext.ru/) или (https://www.denisnekrasov.dev/tools/lorem-ipsum/?utm_source=chatgpt.com)

Lorem Picsum (https://picsum.photos/)- бесплатные картинки с постоянным новым адресом url

Font Awesome - иконочный шрифт (https://fontawesome.ru/)
