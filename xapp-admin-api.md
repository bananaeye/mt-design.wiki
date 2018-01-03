# 筑梦-小程序 API



[TOC]



## 一、基础事务



### 1. 获取用户信息

post-request: api/v1.admin_basics/get_user_info

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "name": "test_admin_xjt",
    "description": "test_admin_xjt", //描述
    "is_admin": 0, //是否是主管理员
    "logo": "",
    "wxxid": "11"
}
```

response: error

```json
{
  result:"fail",
}
```



### 2. 获取微信access_token

post-request: api/v1.admin_basics/get_wx_access_token

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "access_token": "5_AuySGHcNTnChl49VWzbs3bNYGEF-7a7zsf0uL-Z8ny4FJ2IhguM4hq2MDterGJgdNs3DVK8pHL5gq0RJ2s9Ltxy1v3ztIJDDA6M63yEQCH-4zqgNpU2KJhRUBy6RfRT2zvebrewQ9fvmh4zTTRHcAFAHFV"
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

### 3. 获取小程序二维码

post-request: api/v1.admin_basics/get_wxa_code_un_limit

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"scene":"staff_id=15",
	"page":"pages/index/index"
}
```

response: success

```json
{
    "result": "ok",
    "path": ""
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

### 4. 获取基础统计

post-request: api/v1.admin_tally/get_basics_tally

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "shop_times": 4,
    "applies_shop_times": 0,
    "living_threads_times": 5,
    "sure_threads_times": 154,
    "goods_times": 4
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

























## 二、店铺管理



### 1.获取列表

post-request: api/v1.admin_shops/get_shops_list

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "request_list": [
        {
            "id": 1,
            "name": "古月",
            "phone": "13022223333",
            "shop_name": "古月车坊",
            "avatar": "https://wx.qlogo.cn/mmopen/vi_32/4CoLYYnwDBZxZV7bRWKZCMibHcj2MIpniaKuAoDNOUJDFpRA6e6icpwGq8lwW6YdkicSQiaMfg8EBcUslpKlnNjEdUA/0"
        },
      ......
    ],
    "pass_list": [
        {
            "id": 13,
            "shop_name": "总店",
            "master_name": null,
            "phone": "",
            "logo": null,
            "is_head_shop": 1,
            "sales_number": 0
        },
        {
            "id": 14,
            "shop_name": "啦啦啦",
            "master_name": "曾哒哒",
            "phone": "18111674222",
            "logo": "https://wx.qlogo.cn/mmopen/vi_32/H9rLPuz4FpphVvGfrLia0LpPCFozd6N2lWtnElTg9iaKkb8ptlCUiasfKhkz63Cka4IgSzVnWqCGBMuN2dvZyLgtA/0",
            "is_head_shop": 0,
            "sales_number": 1
        },
       ......
    ]
}
```

response: error

```json
{
  result:"fail",
}
```



### 2.获取审核店铺详情审核

post-request: api/v1.admin_shops/get_applies_shop_info

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"applies_shop_id":"8"
}
```

response: success

```json
{
    "result": "ok",
    "id": 8,
    "create_time": "2017-12-22 10:24:11",
    "shop_name": "南方梦想车",
    "city": "广东省深圳市福田区",
    "master_name": "赖敏",
   "avatar": "https://wx.qlogo.cn/mmopen/vi_32/IBK29XEnJYhAGe13DVEibUXhYib1ib8WrRnwWI8QCUX4lu2ibFC1bamrhvdvicncb0lkNKVusrNnLaxVbia7dS3b3R1Q/0",
    "phone": "18628280266",
    "address": "副天店",
    "introduction": "基地及覅"
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 3.审核店铺

post-request: api/v1.admin_shops/audit_shop

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"applies_shop_id":"7", //审核表id
	"approved":"0" //审核状态 0:拒绝 1通过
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



### 4.获取通过审核店铺详情

post-request: api/v1.admin_shops/get_shops_info

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"shop_id":"9"
}
```

response: success

```json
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

```json
{
  	"result":"fail",
  	"message":"",
}
```



### 5.编辑店铺

post-request: api/v1.admin_shops/edit

```json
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

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":"",
}
```

### 6.删除店铺

post-request: api/v1.admin_shops/del_shop

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"shop_id":"9"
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

## 二、客户跟进

### 7.成交记录

post-request: /api/v1.AdminOrder/list_for_deal

```json
{
  "token":""，
  "message_id":433,
  "staff_id":40,
  "time_range":20 , //时间范围 天(可不传)
  "shop_name":"洪鑫", // (可不传)
  "key_words":"关键字查询" //(可不传)
}
```

response: success

```json
{
  "result":"ok",
  "list_for_deal":{
      "shop_name":"", //店铺名称
      "name":"",  //客户名
      "model_name":""//车型 名称
    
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

## 三、线索分配

### 1.线索列表

post-request: api/v1.admin_threads/get_threads_list

```json
{
  "token":""，
  "message_id":433,
  "staff_id":40,
  "time_range":20 , //时间范围 天(可不传)
  "shop_name":"洪鑫", // (可不传)
  "key_words":"关键字查询" //(可不传)
}
```

response: success

```json
{
  "result":"ok",
  "list_for_deal":{
      "shop_name":"", //店铺名称
      "name":"",  //客户名
      "model_name":""//车型 名称
    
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

### 2.线索详情

post-request: api/v1.admin_threads/get_threads_list

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"thread_id":"117"
}
```

response: success

```json
{
    "result": "ok",
    "thread_info": {
        "id": 117,
        "avatar": "", //头像
        "name": "0", //名字
        "create_time": "2017-12-23 14:26:24",
        "shop_name": null, //店铺
        "phone": "0", //电话
        "model_name": "2016款 RAV4 2.0L CVT两驱都市版",
        "demand": null, //意向
        "clue_source": "other",  //来源
        "give_back_times": 0  //返还次数
    },
    "follow_up_records": [
        {
            "name": "测试",
            "intention_level": "middle",
            "message": "我的跟进"
        },
        {
            "name": "测试",
            "intention_level": "middle",
            "message": "我的跟进"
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

### 3.指派店铺

post-request: api/v1.admin_threads/get_threads_list

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"target_shop_id":"15",
	"thread_ids":[106,109,117,121]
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

### 4.关闭线索

post-request: api/v1.admin_threads/close_threads

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"target_shop_id":"15",
	"thread_ids":[106,109,117,121]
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

##  













## 四、货源管理

## 五、成交记录