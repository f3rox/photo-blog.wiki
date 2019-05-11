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