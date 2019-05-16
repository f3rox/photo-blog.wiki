## 1. MySQL
### [Sequelize](http://docs.sequelizejs.com/)
Используется для взаимодействия с MySQL.
> _**Sequelize** - ORM-библиотека (Object-Relational Mapping) для приложений на Node.js, которая осуществляет сопоставление таблиц в БД и отношений между ними с классами. При использовании Sequelize мы можем не писать SQL-запросы, а работать с данными как с обычными объектами._
#### Модель
`cats-app/server/models/User.js`
```js
module.exports = db.sequelize.define(
    config.mysql.table,
    {
        id: {
            type: Sequelize.INTEGER,
            primaryKey: true,
            autoIncrement: true
        },
        username: {
            type: Sequelize.STRING
        },
        password: {
            type: Sequelize.STRING
        },
        email: {
            type: Sequelize.STRING
        },
        created: {
            type: Sequelize.DATE,
            defaultValue: Sequelize.NOW
        }
    });
```

### Таблица с аккаунтами пользователей

![MySQL_Table](https://user-images.githubusercontent.com/45100318/57831656-6a27de00-77be-11e9-810a-1875962d5ca9.PNG)

### Шифрование паролей
Для шифрования паролей используется [**bcrypt**](https://ru.wikipedia.org/wiki/Bcrypt).
> _**bcrypt** - адаптивная криптографическая хеш функция формирования ключа, используемая для защищенного хранения паролей. Разработчики: Нильс Провос и David Mazières. Функция основана на шифре Blowfish, впервые представлена на USENIX в 1999 году. Для защиты от атак с помощью радужных таблиц bcrypt использует соль (salt); кроме того, функция является адаптивной, время её работы легко настраивается и её можно замедлить, чтобы усложнить атаку перебором._


## 2. MongoDB
### [Mongoose](https://mongoosejs.com/).
Используется для взаимодействия с MongoDB.
> _**Mongoose** - ODM-библиотека (Object Data Modelling) для работы с MongoDB, которая позволяет сопоставлять объекты классов и документы коллекций из базы данных._



### 1. Коллекция с постами пользователей.

![MongoDB_Posts](https://user-images.githubusercontent.com/45100318/57832478-6f862800-77c0-11e9-9748-ce27824ec8f8.PNG)

**Модель:**

`cats-app/server/models/Post.js`
```js
const PostSchema = new Schema({
        author: {
            type: String,
            required: true
        },
        text: {
            type: String,
            required: true
        },
        title: String,
        pic: String,
        createdAt: Date,
        likes: [String]
    });
```
### 2. Коллекция с подписками пользователей.

**Пример:**

```js
{
    "_id" : ObjectId("5cdd09546e10541808940bef"),
    "subscriptions" : [ 
        "admin", 
        "moderator", 
        "testuser", 
        "user1", 
        "user2", 
        "user3"
    ],
    "username" : "iodkowski"
}
```
**Модель:**

`cats-app/server/models/UserSubscriptions.js`
```js
const UserSubscriptionsSchema = new Schema({
        username: {
            type: String,
            required: true
        },
        subscriptions: [String]
    });
```