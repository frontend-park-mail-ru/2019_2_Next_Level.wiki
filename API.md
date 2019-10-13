### Успешный запрос 
```js
{"response": {"status": "ok", ...}}
```

### Неуспешный запрос
```js
{"response": {"status": "error", "error": {"error_code": code, "error_msg": msg}}}
```

### API
<table>
	<tr>
		<th>Описание</th>
		<th>Тип запроса, URL</th>
		<th>Тело запроса</th>
		<th>Тело ответа</th>
	</tr>
	<tr>
		<td>Авторизация</td>
		<td>POST, /auth.signin</td>
		<td>email, password</td>
		<td>status</td>
	</tr>
	<tr>
		<td>Регистрация</td>
		<td>POST, /auth.signup</td>
		<td>name, email, password</td>
		<td>status</td>
	</tr>
        <tr>
		<td>Запрос профиля</td>
		<td>GET, /settings/profile</td>
		<td></td>
		<td>status, JSON{User}</td>
	</tr>
        <tr>
		<td>Изменение профиля</td>
		<td>POST, /settings/profile</td>
		<td>JSON{User}, image</td>
		<td>status</td>
	</tr>
        <tr>
		<td>Получение статики</td>
		<td>GET, /{filename}</td>
		<td></td>
		<td>file</td>
	</tr>
	<tr>
		<td>Входящие</td>
		<td>GET, /mail.inbox</td>
		<td>page</td>
		<td>letters</td>
	</tr>
	<tr>
		<td>Отправленные</td>
		<td>GET, /mail.sent</td>
		<td>page</td>
		<td>letters</td>
	</tr>
	<tr>
		<td>Удалённые</td>
		<td>GET, /mail.trash</td>
		<td>page</td>
		<td>letters</td>
	</tr>
	<tr>
		<td>Отправить письмо</td>
		<td>POST, /mail.send</td>
		<td>letter</td>
		<td>status</td>
	</tr>
</table>