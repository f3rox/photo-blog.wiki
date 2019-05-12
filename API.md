# Посты
## `GET` Получить все посты
**URL**\
`http://localhost:8080/posts`

_Возвращает JSON-массив, содержащий все посты из базы_

## `POST` Создать пост
**URL**\
`http://localhost:8080/posts`

**Body**
<table>
<tr><td><b>author</b></td><td>Никнейм автора</td></tr>
<tr><td><b>title</b></td><td>Заголовок поста</td></tr>
<tr><td><b>text</b></td><td>Текст поста</td></tr>
</table>

_Добавляет новый пост в базу_

## `DELETE` Удалить пост
**URL**\
`http://localhost:8080/posts/:id`

**Path Variables**
<table>
<tr><td><b>id</b></td><td>ID поста</td></tr>
</table>

_Удаляет пост из базы_

## `PATCH` Обновить пост
**URL**\
`http://localhost:8080/posts/:id`

**Path Variables**
<table>
<tr><td><b>id</b></td><td>ID поста</td></tr>
</table>

**Body**
<table>
<tr><td><b>title</b></td><td>Новый заголовок поста</td></tr>
<tr><td><b>text</b></td><td>Новый текст поста</td></tr>
</table>

_Изменяет заголовок и текст поста в базе_

# Пользователи
## `POST` Аутентификация
**URL**\
`http://localhost:8080/users/login`

**Body**
<table>
<tr><td><b>email</b></td><td>Почта</td></tr>
<tr><td><b>password</b></td><td>Пароль</td></tr>
</table>

_Аутентифицирует пользователя, в случае успеха возвращает персональный токен_

## `POST` Регистрация
**URL**\
`http://localhost:8080/users/register`

**Body**
<table>
<tr><td><b>username</b></td><td>Имя пользователя</td></tr>
<tr><td><b>email</b></td><td>Почта</td></tr>
<tr><td><b>password</b></td><td>Пароль</td></tr>
</table>

_Регистрирует нового пользователя, в случае успеха добавляет пользователя в базу_

## `GET` Получить данные пользователя
**URL**\
`http://localhost:8080/users/:username`

**Path Variables**
<table>
<tr><td><b>username</b></td><td>Имя пользователя</td></tr>
</table>

_Возвращает данные пользователя_

## `GET` Получить подписки пользователя
**URL**\
`http://localhost:8080/users/subscriptions/:username`

**Path Variables**
<table>
<tr><td><b>username</b></td><td>Имя пользователя</td></tr>
</table>

_Возвращает список подписок пользователя_

# Social
## `PUT` Лайк
**URL**\
`http://localhost:8080/posts/:id`

**Path Variables**
<table>
<tr><td><b>id</b></td><td>ID поста</td></tr>
</table>

**Body**
<table>
<tr><td><b>username</b></td><td>Имя пользователя, нажавшего лайк</td></tr>
</table>

_Обрабатывает нажатие лайка_

## `POST` Подписка
**URL**\
`http://localhost:8080/users/subscribe/:username`

**Path Variables**
<table>
<tr><td><b>username</b></td><td>Имя пользователя, который подписывается</td></tr>
</table>

**Body**
<table>
<tr><td><b>username</b></td><td>Имя пользователя, на которого подписываются</td></tr>
</table>

_Обрабатывает подписку одного пользователя на другого_

# TheCatAPI
## `GET` Получить изображение
**URL**\
`http://localhost:8080/cat`

_Возвращает URL рандомной картинки из внешнего API_

## `GET` Получить несколько изображений
**URL**\
`http://localhost:8080/cats/:qt`

**Path Variables**
<table>
<tr><td><b>qt</b></td><td>Необходимое количество картинок (≤100)</td></tr>
</table>

_Возвращает JSON-массив, содержащий заданное количество URL рандомных картинок из внешнего API_