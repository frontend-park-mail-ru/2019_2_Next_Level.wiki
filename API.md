# API

- [auth](#auth)
  - [isAuthorized](#isAuthorized)
  - [signIn](#signIn)
  - [signUp](#signUp)
  - [signOut](#signOut)
- [profile](#profile)
  - [get](#get)
  - [editUserInfo](#editUserInfo)
  - [editPassword](#editPassword)
- [messages](#messages)
  - [getUnreadCount](#getUnreadCount)
  - [get](#get-1)
  - [getByPage](#getByPage)
  - [send](#send)
  - [read](#read)
  - [unread](#unread)
  - [remove](#remove)
- [support](#support)
  - [start](#startChat)
  - [getChat](#getChat)
  - [close](#closeChat)
  - [sendMessage](#sendMessage)
  - [getMessage](#getMessage)
  - [getChatList](#getChatList)

## Коды ошибок
В ходе выполнения могут произойти общие ошибки. Их описание находится на [отдельной странице](Коды-ошибок).

## support
Для всех запросов посылается cookie для идентификации пользователя
### startChat
**/create/** _**[POST]**_
#### Параметры
<table>
	<tr>
		<th>Theme</th>
		<td>Тема обращения</td>
	</tr>
</table>

#### Результат
`{"status":"ok", "chat":{"chatId":"id", "supporterName":"name"}}`

### getChat
**/chat/{id}/** _**[GET]**_
#### Результат
`{"status":"ok", "chat": {"id":string, "theme":string, "isopen":bool, "startDate":string, "messages": [ {"id":string, "sent":string, "wasRead":bool, "userNick":string, "body":string}, ...]`

### getChatList
**/chat/** _**[GET]**_
#### Результат
`{"status":"ok", "chats": [ {"id":string, "theme":string, "isopen":bool, "startDate":string}, ...]`

### closeChat
**/chat/{id}/close** _**[POST]**_
#### Параметры
<table>
        <tr>
	</tr>
</table>

#### Результат
`{"status":"ok"}`

### sendMessage
**/chat/{id}/send** _**[POST]**_
#### Параметры
<table>
	<tr>
		<th>Body</th>
		<td>Сообщение</td>
	</tr>
</table>

#### Результат
`{"status":"ok"}`

### getMessage
**/chat/{id}/message/{message_id}/** _**[GET]**_
#### Результат
`{"status":"ok", "message":{"id":string, "sent":Time, "wasRead":bool, "body":string}}`



## auth
### isAuthorized
[⟰](#API) Возвращает информацию об авторизованности пользователя

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`.

#### Коды возможных ошибок
4.

### signIn
[⟰](#API) Авторизовать пользователя.

#### Параметры
<table>
	<tr>
		<th>login</th>
		<td>Логин (без @nlmail.ru), строка</td>
	</tr>
	<tr>
		<th>password</th>
		<td>Пароль, строка</td>
	</tr>
</table>

#### Результат
После успешного выполнения авторизует пользователя, возвращает `{"status": "ok"}` и устанавливает куку `session_id`.

#### Коды возможных ошибок
10, 11.

### signUp
[⟰](#API) Зарегистрировать пользователя.

#### Параметры
<table>
	<tr>
		<th>firstName</th>
		<td>Имя, строка</td>
	</tr>
	<tr>
		<th>secondName</th>
		<td>Фамилия, строка</td>
	</tr>
	<tr>
		<th>birthDate</th>
		<td>Дата рождения, строка в формате <code>mm.dd.yyyy</code></td>
	</tr>
	<tr>
		<th>sex</th>
		<td>Пол, строка в формате <code>(fe)?male</code></td>
	</tr>
	<tr>
		<th>login</th>
		<td>Логин (без @nlmail.ru), строка</td>
	</tr>
	<tr>
		<th>password</th>
		<td>Пароль, строка</td>
	</tr>
</table>

#### Результат
После успешного выполнения авторизует пользователя, возвращает `{"status": "ok"}` и устанавливает куку `session_id`.

#### Коды возможных ошибок
12, 13, 15, 16, 17, 18, 19.

### signOut
[⟰](#API) Деавторизация пользователя.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}` и деавторизует пользователя.

#### Коды возможных ошибок
4.

## profile
### get
[⟰](#API) Информация о пользователе.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok", userInfo}`.

```js
userInfo = {
	login: const string,
	firstName: string,
	secondName: string,
	nickName: string,
	avatar: string /* url */,
	birthDate: string /* dd.mm.yyyy */,
	sex: string /* '(fe)?male' */,
}
```
#### Коды возможных ошибок.
4

### editUserInfo
[⟰](#API) Изменить информацию о пользователе.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>userInfo</th>
		<td>Информация о пользователе, объект</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`. 

#### Коды возможных ошибок
4, 12, 13, 14, 15, 16.

### editPassword
[⟰](#API) Изменить информацию о пользователе.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>currentPassowrd</th>
		<td>Текущий пароль, строка</td>
	</tr>
	<tr>
		<th>newPassword</th>
		<td>Новый пароль, строка</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`. 

#### Коды возможных ошибок
4, 11, 18, 20.

## messages
### Структура письма
Отправляемого
```js
{
	to: [...emails],	// Кому
	subject: string,	// Тема
	[reply_to]: id,		// ID пересланного сообщения
	content: string,	// Содержимое
}
```

Получаемого
```js
{
	id: number,		// Идентификатор письма
	folder: string,		// 'inbox' или 'sent'
	read: boolean,		// true если прочитано
	from: {			// От
		name: string,
		email: string,
	},
	to: [...emails],	// Кому
	subject: string,	// Тема
	content: string,	// Содержимое
	date: string,		// dd.mm.yyyy hh:mm:ss
	replies: [...ids],	// Цепочка пересланных сообщений [TODO]
}
```

### getUnreadCount
[⟰](#API) Получить количество непрочитанных сообщений

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>folder</th>
		<td>Папка, <code>inbox</code> или <code>sent</code></td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok", count}`.

#### Коды возможных ошибок
4, 34.

### get
[⟰](#API) Получить письмо.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>id</th>
		<td>Идентификатор письма, число</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok", message}`.

#### Коды возможных ошибок
4, 5, 35.

### getByPage
[⟰](#API) Получить список писем на странице.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>perPage</th>
		<td>Максимальное количество писем на странице, число</td>
	</tr>
	<tr>
		<th>page</th>
		<td>Страница, число</td>
	</tr>
	<tr>
		<th>folder</th>
		<td>Папка, <code>inbox</code> или <code>sent</code></td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok", pagesCount, page, messages}`, где `pagesCount` — количество страниц (натуральное число), `page` — номер возвращённой страницы (может отличаться от запрашиваемой), `messages` — массив писем.

Если запрашиваемая страница превышает количество страниц, возвращается последняя, если запрашивается страница с неположительным номером — возвращается первая. Если писем нет, то это страница 1. Если `perPage` не указан или невалиден, то по умолчанию пагинируется по 25 писем на странице.

#### Коды возможных ошибок
4.

### send
[⟰](#API) Отправить письмо.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>message</th>
		<td>Письмо</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`.

#### Коды возможных ошибок
4, 30, 31, 32, 33.

### read
[⟰](#API) Пометить письма как прочитанные.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>messages</th>
		<td>IDs писем, массив чисел</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`.

#### Коды возможных ошибок
4, 5.

### unread
[⟰](#API) Пометить письма как непрочитанные.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>messages</th>
		<td>IDs писем, массив чисел</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`.

#### Коды возможных ошибок
4, 5.

### remove
[⟰](#API) Удалить письма.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, кука</td>
	</tr>
	<tr>
		<th>messages</th>
		<td>IDs писем, массив чисел</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`.

#### Коды возможных ошибок
4, 5.