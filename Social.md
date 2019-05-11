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