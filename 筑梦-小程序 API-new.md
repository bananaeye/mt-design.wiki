# 筑梦-小程序 API



## 零、规约

- 除登录接口外，所有的接口调用需要token参数做身份验证；

- 作为服务器的响应，'result'参数是必备的，它有以下三种取值：

  - 'ok' => 表示请求成功，可以根据接口文档获取响应参数
  - 'fail' => 表示请求失败，可以从'message'参数中获取错误信息
  - 'no-data' => 表示响应结果无数据
  - 'token-invalid' => 表示请带入的参数是无效的（未传入/错误/过期）
  - 'permission-deny' => 表示当前用户无权请求相应的接口

  ​



## 一、登录

### 1、小程序登录

post-request: /v1/xapp/login

```
{
  "wxxid":"",
  "jscode":""
}
```

response: success

```
{
  "result":"ok",
  "token":"",
  "staff_id":"",
  "name":"",
  "avatar":"",
  "services_for_shops":[
    {
      "shop_id":"",
      "is_master":"",
      "is_sales":"",
      "is_store_keeper":"",
      "deal_30days":0,
      "turnover_30days":0,
      "living_customs_now":0
    },
    {
      "...":"..."
    }
  ]
}
```

response: error

```
{
  "result":"fail",
  "redirect_to_apply":"",
  "token":"",
  "message":""
}
```



### 2、运营平台登录

post-request: /v1/op/login

```
{
  "username":"",
  "password":""
}
```

response: success

```
{
  "result":"ok",
  "token":""
}
```

response: error

```
{
  "result":"fail",
  "message":""
}
```



## 二、店铺

### 1、店铺列表(partner)

get-request: /v1/partner/shops

```
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 10
    },
    "models": [
        {
            "id": 58,
            "shop_name": "总店",
            "phone": "",
            "logo": null,
            "is_head_shop": 1,
            "master_name": "",
            "avatar": null,
            "sales_number": 0
        },
        {
            "id": 68,
            "shop_name": "赖店铺",
            "phone": "18628280266",
            "logo": "",
            "is_head_shop": 0,
            "master_name": "赖敏",
            "avatar": "",
            "sales_number": 0
        }
		......
    ]
}
```

response: error

```
{
  result:"fail",
}
```



### 2、获取通过审核店铺详情

get-request: v1/:client/shops/:id

```
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"9"
}
```

response: success

```
{
    "result": "ok",
    "id": 21,
    "master_staff_id": 33,
    "shop_name": "奔腾一汽",
    "master_name": "曾小小",
    "city": "四川省成都市高新区",
    "address": "高新区天府三街",
    "phone": "18111674220",
    "logo": "https://wx.qlogo.cn/mmopen/vi_32/H9rLPuz4FpphVvGfrLia0LpPCFozd6N2lWtnElTg9iaKkb8ptlCUiasfKhkz63Cka4IgSzVnWqCGBMuN2dvZyLgtA/0",
    "create_time": "2017-12-22 18:42:24",
    "is_head_shop": 0
}
```

response: error

```
{
  	"result":"fail",
  	"message":"",
}
```

### 3、修改店铺

post-request: v1/partner/shops/:id

```
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"shop_id":"22",
	"shop_name":"西南第一店",
	"city":"上海市,上海市,徐汇区",
	"address":"中山路1号",
	"introduction":"店铺介绍店铺介绍店铺介绍店铺介绍店铺介绍店铺介绍店铺介绍店铺介绍店铺介绍",	
	"phone":"18628280266",
	"master_name":"赖店长"
}
```

response: success

```
{
    "result": "ok",
}
```

response: error

```
{
  	"result":"fail",
  	"message":"",
}
```

### 4、删除店铺

delet-request: v1/partner/shops/:id

```
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"9"
}
```

response: success

```
{
    "result": "ok",
}
```

response: error

```
{
  	"result":"fail",
    "message":""
}
```

### 5、店铺搜索建议

get-request: /v1/:client/shops/suggestions

```
{
	"wxxid":"11"
}
```

response: success

```
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 10
    },
    "models": [
        {
            "id": 58,
            "shop_name": "总店",
            "phone": "",
            "logo": null,
            "is_head_shop": 1,
            "master_name": "",
            "avatar": null,
            "sales_number": 0
        },
        {
            "id": 68,
            "shop_name": "赖店铺",
            "phone": "18628280266",
            "logo": "",
            "is_head_shop": 0,
            "master_name": "赖敏",
            "avatar": "",
            "sales_number": 0
        }
		......
    ]
}
```

response: error

```
{
  result:"fail",
}
```





