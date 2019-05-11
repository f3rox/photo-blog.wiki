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

## `DELETE` Удалить пост
**URL**\
`http://localhost:8080/posts/:id`

**Path Variables**
<table>
<tr><td><b>id</b></td><td>ID удаляемого поста</td></tr>
</table>