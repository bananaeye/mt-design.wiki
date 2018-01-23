# 筑梦-后台



[TOC]



## 一、基础事务



### 1. 登陆

post-request: v1/bg_login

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
    "token": "ae41e1c9419e5fbca7e6348c5e2cd234",
    "roles": {
        "base_access": 1,
        "user_management": 1,
        "schema_audit": 1,
        "order_management": 1,
        "storage_management": 1
    }
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 2. 统计----基础信息

get-request: v1/op_tally/basics

```json
{
    "token": "4499f503537a52b179f67591a06e81c3",
}
```

response: success

```json
{
    "result": "ok",
    "wait_schemas_num": 0,
    "wait_orders_num": 0,
    "goods_supplies_num": 9
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 3. 统计----折线统计

get-request: v1/op_tally/line

```json
{
    "token": "4499f503537a52b179f67591a06e81c3",
}
```

response: success

```json
{
    "result": "ok",
    "data": {
        "deal_price": [
            "49111.00",
            "11943.00",
            "56464075.00"
        ],
        "deal_order": [
            "3",
            "10",
            "6"
        ],
        "date": [
            "2018-01-08",
            "2018-01-09",
            "2018-01-10"
        ]
    }
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 4. 统计----表格统计

get-request: v1/op_tally/pie

```json
{
    "token": "4499f503537a52b179f67591a06e81c3",
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "wxxid": 11,
            "wxapp_name": "test_admin_xjt",
            "value": "20920000"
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



### 5. 统计----表格统计

get-request: v1/op_tally/count

```json
{
    "token": "4499f503537a52b179f67591a06e81c3",
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "wxxid": 11,
            "shop_name": "梦想车_筑梦",
            "sales_times": 5,
            "living_threads_times": 4,
            "turnover_sum": 0,
            "return_threads_times": 0,
            "goods_supplies_times": 9
        },
        {
            "wxxid": 9,
            "shop_name": "新江啼筑梦商城",
            "sales_times": 0,
            "living_threads_times": 0,
            "turnover_sum": 0,
            "return_threads_times": 0,
            "goods_supplies_times": 0
        }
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

get-request:  v1/audit_schemas

```json
{
	"token":"1f51463912691b80032a38d9d6ba0063",
	"page":"1",
  	"size":"20",
  	"status":"prepare",  //'prepare','auditing_1st','auditing_2nd','pass'
	"wxxid":"11",
	"shop_id":"",
	"keyword":""  //销售人员名称/客户名称/渠道名
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": "1",
        "size": 20,
        "total": 5
    },
    "models": [
        {
            "id": 15,
            "submit_time": "2018-01-16 18:30:11",
            "status": "prepare",
            "thread_name": "张小凡",
            "thread_phone": "18200321768",
            "model_name": "2017款 奔驰GLA级 GLA200 动感型",
            "operator_name": "新江啼",
            "shop_name": "奔腾一汽",
            "first_payment": "27200",
            "month_supply_1st_year": "9739",
            "status_name": "待审核"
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

###   4. 获取审核详情

get-request: v1/audit_schemas/:id

```json
{
	"token":"75f08c13b588935fb15da5ce8198a5ee",
	"id":"1"
}
```

response: success

```json
{
    "result": "ok",
    "wxxid": 11,
    "shop_name": "奔腾一汽",
    "sales_name": "曾小小",
    "sales_phone": "18111674220",
    "custom_unionid": "6",
    "thread_id": 99,
    "schemas_id": 79,
    "credit_info_id": 48,
    "submit_time": "2018-01-08 16:36:03"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 5. 修改审核状态

post-request: v1/audit_schemas/:id

```json
{
  "token":"75f08c13b588935fb15da5ce8198a5ee",
  "id":"1",
  "type":"audit_2nd" //audit_2nd,fail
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

##  三.操作员管理

### 1. 列表

get-request: v1/bg_users

```json
{
  "token":"",
  "page":"",
  "size":"",
  "staus":""
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 2
    },
    "models": [
        {
            "id": 4,
            "username": "test",
            "phone": "0",
            "base_access": 1,
            "schema_audit": 0,
            "user_management": 0,
            "order_management": 0,
            "storage_management": 0,
            "status": "enable"
        },
   		.......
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

###  2. 详情

get-request: v1/bg_users/:id

```json
{
  "token":"",
  "id":""
}
```

response: success

```json
{
    "result": "ok",
    "id": 1,
    "username": "admin",
    "phone": "0",
    "base_access": 1,
    "schema_audit": 1,
    "user_management": 1,
    "order_management": 1,
    "storage_management": 1,
    "status": "enable"  //enable 启用    disable 关闭
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

###  3. 添加修改

post-request: v1/bg_users/:id

```json
{
  "token":"",
  "id":""//有为跟新 无为添加
  "username":"",
  "password":"",//MD5 加密后
  "phone":"",
  "base_access":0,//基础权限
  "schema_audit":1,//审核权限
  "user_management":1,//用户管理
  "order_management":1,//订单管理
  "storage_management":0//仓库管理
  "status":"" //enable 启用(默认)   disable 关闭 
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

### 4.删除

```
delete-request: v1/bg_users/:id
```

```json
{
  "token":"",
  "id":""
}
```

response: success

```json
{
  "result":"ok",
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

##  四.订单跟进

### 1列表

get-request: v1/orders

```json
{
  	"token":"",
	"page":"",
  	"status":"", //normal正常  service_payment已交服务费   first_payment已交首付
  	"keyword":"", //客户姓名 销售顾问姓名
  	"wxxid":"",  
  	"shop_id":"",
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 2
    },
    "models": [
        {
            "id": 2,
            "wxxid": 11,
            "shop_id": 32,
            "sales_id": 44,
            "audit_schema_id": 4,
            "shop_name": "奔腾一汽",
            "model_name": "2017款 奔驰C级 改款 C180L 动感型运动版",
            "first_payment": null,
            "sales_price": "280000",
            "sales_name": "曾小小",
            "sales_phone": "18111674220",
            "thread_name": "",
            "thread_phone": "",
            "create_time": "2018-01-08 17:35:15",
            "\r\ndeal_time": "0000-00-00 00:00:00",
            "status": "normal"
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

## 五.货源管理

### 1.列表

get-request: v1/c/supplies

```json
{
  	"token":"ae41e1c9419e5fbca7e6348c5e2cd234",
	"page":9,
	"size":20, //默认20
  	"is_my_supplies":0, //是否是我的货源  1是 0否
  	"city":"成都",
  	"car_model_id":"", //车型id
  	"is_shelf_off":0,//是否下架  1是 0否
  	"keyword":"" //关键字
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 9
    },
    "models": [
        {
            "id": 77,
            "store_name": "成都第一店铺",
            "model_name": "2017款 奔驰C级 改款 C180L 动感型运动版",
            "price": "250000",
            "outer_color": "红色",
            "inner_color": "白色",
            "city": "成都市",
            "stock": 1,
            "is_shelf_off": 0,
            "invoice_type": "ZZP",
            "invoice_price": "250000",
            "formalities_delay_days": 0,
            "series_pic": "http://seriespic.che300.com/10d85d2cf3091e4a9083103dd0557157",
            "shop_name": null,
            "model_info": "红色/白色"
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



## 六.其它

### 1梦想车回调接口

post-request: v1/dream_car

```json
{
	"audit_schema_id":"9",
	"status":"pass" //pass通过 refuse拒绝
}
```

response: success

```json
{
    "result": "ok"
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