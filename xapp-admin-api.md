# 筑梦-运营后台api



[TOC]



## 基础事务

### 1. 获取用户信息

get-request: v1/admin_basics/user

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

post-request: v1/admin_basics/wxa_code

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

get-request: v1/admin_tally/basics

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "shop_num": 10,
    "applies_shop_num": 0,
    "living_threads_num": 156,
    "sure_threads_num": 19,
    "supplies_num": 4
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

### 5. 获取店铺业绩折线图

get-request: v1/admin_tally/shops_line

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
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
            "7619.00"
        ],
        "deal_order": [
            "3",
            "10",
            "3"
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

### 6. 店铺销售额饼状图

get-request: v1/admin_tally/shops_pie

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "shop_id": 31,
            "shop_name": "奔腾一汽",
            "value": "20080000"
        },
        {
            "shop_id": 32,
            "shop_name": "奔腾一汽",
            "value": "840000"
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

### 7. 业绩表格统计

get-request:v1/admin_tally/shops_count

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02".
    "time_type":1 //1昨天 2 一周 3一个月
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "shop_id": 31,
            "shop_name": "总店",
            "sales_times": 0,
            "living_threads_times": 1,
            "turnover_sum": "20080000",
            "return_threads_times": 0,
            "goods_supplies_times": 0
        },
        {
            "shop_id": 32,
            "shop_name": "奔腾一汽",
            "sales_times": 2,
            "living_threads_times": 3,
            "turnover_sum": "840000",
            "return_threads_times": 0,
            "goods_supplies_times": 0
        }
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



## 审核店铺

### 1.获取列表

get-request: v1/partner_shop_applies

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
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
            "id": 1,
            "avatar": "",
            "name": "古月",
            "phone": "13022223333",
            "shop_name": "古月车坊",
            "city": "成都市",
            "create_time": "2018-01-30 10:55:34"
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



### 2.获取详情

get-request: v1/shop_applies/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"8"
}
```

response: success

```json
{
    "result": "ok",
    "id": 8,
    "create_time": "2018-01-25 11:05:06",
    "shop_name": "南方梦想车",
    "city": "广东省深圳市福田区",
    "master_name": "赖敏",
    "avatar": "",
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













## 店铺



### 1.获取列表

get-request: v1/partner_shops

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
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

```json
{
  result:"fail",
}
```





### 3.审核店铺

post-request: v1/applies_shops/:id/applies

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"7", //审核表id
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

get-request: v1/shops/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"9"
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

post-request: v1/shops/:id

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

delet-request: v1/shops/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"9"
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

## 客户/线索

### 1.列表

get-request: api/v1/admin_threads

```json
{
  "token":""，
  "page":1,
  "size":20,//默认20
  "is_follow_up":0 //是否跟进 1跟进(客户)   0未跟进(线索)
  "shop_id":2,//店铺id
  "status":"living", //订单状态 living deal closed
  "is_new":1, //是否是新线索  1是 0否 (线索+)
  "create_time":"2017-3-12 00:00:00"//创建时间  返回此时间后的数据(线索+)
  "give_back_times":2 //返还次数 包含(线索+)
  "intention_level":"none" // 意向等级 none low middle high (客户+)
  
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 160
    },
    "models": [
        {
            "id": 127,
            "avatar": "",
            "name": "娜娜",
            "phone": "18710296745",
            "model_name": "2003款 奥迪A6 1.8T 自动基本型",
            "shop_name": "总店",
            "clue_source": "other", //shop 商城  diy diy购车 other 其它
            "give_back_times": 0,
            "create_time": "2017-12-23 14:26:24",
            "last_update": "2018-01-05 09:50:15",
            "intention_level": "high"  // none  low  middle   high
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

### 2.详情

get-request: v1/admin_threads/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"117"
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

post-request: v1/admin_threads/assign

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

post-request: v1/admin_threads/close

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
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

## 货源管理

### 1.货源管理列表

get-request: v1/supplies

```json
{
  	"token"="03cd0f9bf3fd705731b731af6d063b02",
	"page"=1,
  	"page_size"=20,
  	"city"="成都",
  	"model_id"=21,
  	"is_my_goods"=0 //是否是我的店铺 0 1
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "page_size": 20,
        "total": 9
    },
    "models": [
    	{
            "id": 71,
            "store_name": "成都第一店铺",
            "model_name": "2017款 奥迪A6L 30 FSI 舒适型",
            "price": "45000",
            "outer_color": "黑色",
            "inner_color": "棕色",
            "city": "成都市",
            "stock": 1,
            "is_shelf_off": 1,
            "invoice_type": "ZZP", //发票类型 ZZP:增值税发票  LHP:落户发票
            "invoice_price": "35000",
            "formalities_delay_days": 10,
            "series_pic": "http://seriespic.che300.com/6f792c0181bf43a6af288ba926c657fa",
            "shop_name": null,
            "model_info": "黑色/棕色"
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

### 2.货源详情

get-request: v1/supplies/:id

```json
{
  	"token"="03cd0f9bf3fd705731b731af6d063b02",
	"id"=70,

}
```

response: success

```json
{
    "result": "ok",
    "id": 70,
    "wxxid": 11,
    "model_id": 32939,
    "shop_id": 33,
    "staff_id": 45,
    "store_id": 80,
    "model_name": "2017款 奥迪A6L 30 FSI 技术型",
    "city": "成都市",
    "supplier_name": null,
    "supplier_phone": "",
    "outer_color": "红色",
    "inner_color": "绿色",
    "price": "874110",
    "stock": 12,
    "invoice_type": "ZZP",
    "invoice_price": "1514545",
    "formalities_delay_days": 3,
    "create_time": "2018-01-02 14:22:47",
    "is_shelf_off": 0,
    "query_number": 0,
    "series_pic": "http://seriespic.che300.com/6f792c0181bf43a6af288ba926c657fa",
    "guide_price": 438800
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 3.修改货源详情

post-request: v1/supplies/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id": 70,
	"model_id": 32939,
	"model_name": "2017款 奥迪A6L 30 FSI 技术型",
	"city": "成都市",
	"outer_color": "红色",
    "inner_color": "绿色",
    "price": "874110",
    "stock":"32",
    "invoice_type": "ZZP",
    "invoice_price": "1514545",
    "formalities_delay_days": 3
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

###  4.批量上传excel

post-request: v1/supplies/excel_import

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"excel": 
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
    "result": "fail",
    "message": "信息匹配有误",
    "details": [
        "第2行未查找到匹配店铺!",
        "第2行未查找到匹配仓库!",
        "第3行未查找到匹配店铺!",
        "第3行未查找到匹配仓库!",
        "第4行未查找到匹配店铺!",
        "第4行未查找到匹配仓库!",
        "第5行未查找到匹配店铺!",
        "第5行未查找到匹配仓库!"
    ]
}
```

##  









## 成交记录

### 1.列表

get-request: v1/admin_orders

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 7
    },
    "models": [
        {
            "id": 8,
            "wxxid": 11,
            "shop_id": 39,
            "sales_id": 51,
            "thread_id": 0,
            "audit_schema_id": 9,
            "wxapp_name": "梦想车_筑梦",
            "shop_name": "福特4s店",
            "model_name": "2017款 奥迪A3 Sportback 35 TFSI 时尚型",
            "first_payment": "21260",
            "month_supply_1st_year": "0",
            "sales_price": "180000",
            "sales_name": "肖俐",
            "sales_phone": "17313029653",
            "thread_name": "周杰伦",
            "thread_phone": "18625250233",
            "create_time": "2018-01-12 11:45:00",
            "service_charge_accept": 0,
            "service_charge_accept_time": "2018-01-12 11:45:00",
            "first_payment_accept": 0,
            "first_payment_accept_time": null,
            "thread_avatar": null
        },
		......
    ]
}
```

response: error

```json
{
    "result": "fail",
    "message": "信息匹配有误",
    "details": [
        "第2行未查找到匹配店铺!",
        "第2行未查找到匹配仓库!",
        "第3行未查找到匹配店铺!",
        "第3行未查找到匹配仓库!",
        "第4行未查找到匹配店铺!",
        "第4行未查找到匹配仓库!",
        "第5行未查找到匹配店铺!",
        "第5行未查找到匹配仓库!"
    ]
}
```

##  