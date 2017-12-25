# 筑梦-后台



[TOC]



## 一、基础事务



### 1. 登陆

post-request: /api/v1.login/bg_login

```json
{
    "username": "admin",
    "password": "7011ff49a7bf1cda8f534b9787a54533" //密码MD5加密
}
```

response: success

```json
{
    "result": "ok",
    "token": "75f08c13b588935fb15da5ce8198a5ee",
    "base_access": 1,
    "user_management": 0,
    "schema_audit": 0,
    "order_management": 0,
    "storage_management": 0
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 二、审核管理

### 1. 获取合作商列表

get-request: api/v1.Operate_Audit/get_coo_merchant_list

```json

```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "wxxid": 9,
            "name": "新江啼筑梦商城"
        },
        {
            "wxxid": 10,
            "name": "test_admin"
        },
      ......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 2. 获取店铺列表

get-request: api/v1.Operate_Audit/get_shop_list

```json
{
	"wxxid":"11"
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "shop_id": 26,
            "name": "总店"
        },
        {
            "shop_id": 27,
            "name": "长安街1号"
        },
    ......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 3.获取审核列表

get-request: api/v1.Operate_Audit/get_audit_list

```json
{
  	"token":""
	"wxxid":"11"
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "shop_id": 26,
            "name": "总店"
        },
        {
            "shop_id": 27,
            "name": "长安街1号"
        },
    ......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 