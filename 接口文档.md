## Login

`/auth/login`

**POST**

Request:
```
{
  username,
  password
}
```

JWT Token

Response:

若成功：

```
{
  token: <jwt token>
}
```

若失败：

```
{
  msg: <reason>
}
```

每次请求：

```
Authorziation: Bearer <token>
```

若 token 不合法，返回 401

## Register

`/auth/register`

**POST**

Request:

```
{
  username,
  password
}
```

Response: 

```
{
  status: 1 | 注册成功 0 | 注册失败
  msg: <reason>
}
```

## Create Team

`/api/team/create`

Request:

```
{
  name,
  user
}
```

Response:

```
{
  id,
  timestamp,
}
```

## Get Team

`/api/team`

**GET**

Param:

```
id
```

Response:

```
{
  name,
  members: [member1, member2, ...]
  timestamp,
}
```

## Recruit 

`/api/team/recruit`

Request:

```
{
  id,
  username,
}
```

Response:

```
{
  status,
  message,
}
```
