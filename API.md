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

## Коды ошибок
В ходе выполнения могут произойти общие ошибки. Их описание находится на [отдельной странице](Коды-ошибок).

## auth

### isAuthorized
Возвращает информацию об авторизованности пользователя

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, строка</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`.

#### Коды возможных ошибок
4.

### signIn
Авторизовать пользователя.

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
Зарегистрировать пользователя.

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
Деавторизация пользователя.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, строка</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}` и деавторизует пользователя.

#### Коды возможных ошибок
4.

## profile
### get
Информация о пользователе.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, строка</td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok", firstName, secondName, nickName, avatar, bitrhDate, sex}`.

#### Коды возможных ошибок.
4

### editUserInfo
Изменить информацию о пользователе.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, строка</td>
	</tr>
	<tr>
		<th>firstName</th>
		<td>Имя, строка</td>
	</tr>
	<tr>
		<th>secondName</th>
		<td>Фамилия, строка</td>
	</tr>
	<tr>
		<th>nickName</th>
		<td>Никнэйм, строка</td>
	</tr>
	<tr>
		<th>avatar</th>
		<td>Аватар, изображение</td>
	</tr>
	<tr>
		<th>birthDate</th>
		<td>Дата рождения, строка в формате <code>mm.dd.yyyy</code></td>
	</tr>
	<tr>
		<th>sex</th>
		<td>Пол, строка в формате <code>(fe)?male</code></td>
	</tr>
</table>

#### Результат
После успешного выполнения возвращает `{"status": "ok"}`. 

#### Коды возможных ошибок
4, 12, 13, 14, 15, 16.

### editPassword
Изменить информацию о пользователе.

#### Параметры
<table>
	<tr>
		<th>session_id</th>
		<td>Идентификатор сессии, строка</td>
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