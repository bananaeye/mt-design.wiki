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

### 3. 获取审核列表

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

### 4. 获取审核列表

get-request: api/v1.Operate_Audit/get_audit_info

```json
{
	"token":"75f08c13b588935fb15da5ce8198a5ee",
	"page":"1",
	"wxxid":"11",
	"shop_id":"",
	"keyword":""
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "id": 1,
            "vehicle_full_name": null,
            "vehicle_pic": null,
            "vehicle_guide_price": null,
            "vehicle_market_price": null,
            "first_payment": null,
            "month_supply_1st_year": null,
            "shop_name": null,
            "staffs_name": null,
            "staffs_phone": null,
            "thread_name": null,
            "thread_phone": null,
            "id_card_photo": null,
            "driver_license_photo": null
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

###   5. 获取审核详情

get-request: api/v1.Operate_Audit/get_audit_info

```json
{
	"token":"75f08c13b588935fb15da5ce8198a5ee",
	"audit_id":"1"
}
```

response: success

```json
{
    "result": "ok",
    "id": 1,
    "status": "prepare", //状态 'prepare','auditing_1st','auditing_2nd','pass'
    "not_pass_reason": "", //未通过原因 'pause_by_credit','stop_by_credit','pause_by_price'
    "shop_name": null,
    "master_name": null,
    "master_phone": null,
    "thread_name": null,
    "thread_phone": null,
    "id_card_no": null,
    "id_card_photo": null,
    "bank_card_photo": null,
    "driver_license_photo": null,
    "vehicle_full_name": null,
    "vehicle_pic": null,
    "vehicle_guide_price": null,
    "vehicle_market_price": null,
    "price_1st_year": null,
    "first_payment": null,
    "month_supply_1st_year": null,
    "retainage": null,
    "month_supply_retainage_24m": null,
    "month_supply_retainage_36m": null
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 6. 修改审核状态

post-request: v1.Operate_Audit/edit_audit_type

```json
{
  "token":"75f08c13b588935fb15da5ce8198a5ee",
  "audit_id":"1",
  "type":"pause_by_credit" // auditing_2nd,pause_by_credit,stop_by_credit,pause_by_price
}

```

response: success

```json
{
  "result": "ok",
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