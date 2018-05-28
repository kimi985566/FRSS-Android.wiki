# 1.用户相关

## FRSS 注册

### Request Url

```java
@POST("user/register")
```

### Request Param

参数名称|参数值|参数说明|是否必填
-:|-:|-:|-:
Id|13800138000|用户名|是
pwd|1234abcd|账户密码|是

### Response Body

```json
//注册成功
{
    "errorNo":0,
    "errorMsg":""
}

//注册失败
{
    "errorNo":-1,
    "errorMsg":"账号已被注册"
}
```

## FRSS 登陆

### Request Url

```java
@POST("user/login")
```

### Request Param

参数名称|参数值|参数说明|是否必填
-:|-:|-:|-:
Id|13800138000|用户名|是
pwd|1234abcd|账户密码|是

### Response Body

```json
//登陆成功
{
    "errorNo":0,
    "errorMsg":""
    "data":{
       //UserInfo待确定
    }
}

//登陆失败
//1. 手机号码为空
{
    "errorNo":-1,
    "errorMsg":"手机号码为空"
}
//2. 密码为空
{
    "errorNo":-2,
    "errorMsg":"密码为空"
}
//3. 用户不存在
{
    "errorNo":-3,
    "errorMsg":"用户不存在"
}
//4. 密码错误
{
    "errorNo":-4,
    "errorMsg":"密码错误"
}
```


