# 筑梦-小程序 API



## 零、规约



* 除登录接口外，所有的接口调用需要token参数做身份验证；
* 作为服务器的响应，'result'参数是必备的，它有以下三种取值：
  * 'ok' => 表示请求成功，可以根据接口文档获取响应参数
  * 'fail' => 表示请求失败，可以从'message'参数中获取错误信息
  * 'no-data' => 表示响应结果无数据
  * 'token-invalid' => 表示请带入的参数是无效的（未传入/错误/过期）
  * 'permission-deny' => 表示当前用户无权请求相应的接口



## 一、基础事务



### 1.登陆请求

post-request: /api/v1/login

```json
{
  "wxxid":"",
  "jscode":""
}
```

response: success

```json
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

```json
{
  "result":"fail",
  "redirect_to_apply":"",
  "token":"",
  "message":""
}
```



### 2.店铺申请

put-request: /api/v1/shop/apply

```json
{
  "token":"",
  "wxxid":"",
  "shop_name":"",
  "master_name":"",
  "avatar":"",
  "shop_phone":"",
  "city":"",
  "address":"",
  "latitude":"",
  "longitude":"",
  "introduction":"",
  "form_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 3.店员申请

put-request: /api/v1/staff/apply

```json
{
  "token":"",
  "wxxid":"",
  "name":"",
  "avatar":"",
  "phone":"",
  "shop_phone":"",
  "is_sales":"",
  "is_store_keeper":"",
  "introduction":"",
  "form_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4.店员列表

get-request: /api/v1/staffs

```json
{
  "token":"",
  "shop_id":"",
  "staff_id":"",
  "page_size":"",
  "page_index":""
}
```

response: success

```json
{
  "result":"ok",
  "page_size":"",
  "page_index":"",
  "staffs":[
    {
      "id":"",
      "name":"",
      "avatar":"",
      "phone":"",
      "is_master":"",
      "is_sales":"",
      "is_store_keeper":""
    },
    {
      "...":"..."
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



### 5.店员申请列表

get-request: /api/v1/staff/applies

```json
{
  "token":"",
  "shop_id":"",
  "page_size":"",
  "page_index":""
}
```

response: success

```json
{
  "result":"ok",
  "page_size":"",
  "page_index":"",
  "applies":[
    {
      "apply_id":"",
      "name":"",
      "avatar":"",
      "phone":"",
      "is_sales":"",
      "is_store_keeper":"",
      "introduction":"",
      "submit_time":""
    },
    {
      "...":"..."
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



### 6.通过店员申请

post-request: /api/v1/staff/apply/process

```json
{
  "token":"",
  "wxxid":"",
  "staff_id":"",
  "apply_id":"",
  "agree":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 7.删除店员

delete-request: /api/v1/staff/delete

```json
{
  "token":"",
  "staff_id":"",
  "shop_id":"",
  "target_staff_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 8.获取店员信息

get-request: /api/v1/staff

```json
{
  "token":"",
  "staff_id":"",
  "shop_id":""
}
```

response: success

```json
{
  "result":"ok",
  "shop_id":"",
  "staff":{
    "id":"",
    "name":"",
    "avatar":"",
    "phone":"",
    "is_master":"",
    "is_sales":"",
    "is_store_keeper":"",
    "shop_name":"",
    "sales_achievement":{
      "relation_thread":"",
      "deal_count":"",
      "deal_rate":"",
      "deal_price_total":"",
      "in_store_times":"",
      "following_threads":"",
      "follow_up_times":"",
      "give_back_times":""
    },
    "store_keeper_achievement":{
      "add_vehicle":"",
      "update_vehicle":""
    },
     "authstr_count":1,//待审核店员数量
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



### 9.店员授权

post-request: /api/v1/staff/grant

```json
{
  "token":"",
  "staff_id":"",
  "shop_id":"",
  "target_staff_id":"",
  "is_sales":"",
  "is_store_keeper":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 10.查询店员服务的店铺

get-request: /api/v1/staff/services_shops

```json
{
  "token":"",
  "staff_id":""
}
```

response: success

```json
{
  "result":"ok",
  "shops":[
    {
      "id":"",
      "name":"",
      "phone":"",
      "logo":"",
      "add_time":"",
      "during_apply":""
    },
    {
      "...":"..."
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



### 11.退出店铺服务

delete-request: /api/v1/staff/stop_services

```json
{
  "token":"",
  "staff_id":"",
  "shop_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 12.店铺的仓库列表

get-request: /api/v1/stores

```json
{
  "token":"",
  "shop_id":""
}
```

response: success

```json
{
  "result":"ok",
  "shop_id":"",
  "stores":[
    {
      "id":"",
      "logo":"",
      "name":"",
      "city":"",
      "address":"",
      "latitude":"",
      "longitude":"",
      "introduction":""
    },
    {
      "...":"..."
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



### 13.添加与更新仓库

post-request: /api/v1/store/upsert

```json
{
  "token":"",
  "wxxid":"",
  "shop_id":"",
  "staff_id":"",
  "store_id":"", // just for update
  "name":"",
  "logo":"",//文件
  "city":"",
  "address":"",
  "latitude":"",
  "longitude":"",
  "introduction":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 14.删除仓库

delete-request: /api/v1/store/delete

```json
{
  "token":"",
  "staff_id":"",
  "store_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 15.店员认证绑定

post-request: api/v1.staffs/binding

```json
{
	"key":"",  
	"name":"",
	"js_code":"",
	"avatar":""
}
```

response: success

```json
{
  	"result":"ok"
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 16.开通业务的城市

get-request:api/v1/cities/opening

```json
{
  "token":""
}
```

response normal:

```json
{
  "result":"ok",
  "cities":[
    {
      "name":"",
      "letter_head":"",
      "supply_contact":"",
      "supply_contact_phone":""
    },
    {
      "...":"..."
    }
  ]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 17.运费查询

post-request: api/v1.supplies/get_transportation_costs

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"from_city":"成都",
	"to_city":"北京"
}
```

response: success

```json
{
    "result": "ok",
    "base_fee": "800"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 18.店员身份绑定提示消息

post-request: api/v1.staffs/binding_prompt

```json
{
	"key":"0615f6047f7fc12ebfa953d5bf7bc03d"
}
```

response: success

```json
{
    "result": "ok",
    "operator_name": "新江啼",
    "shop_name": "总店"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 19.销售业绩统计

get-request: api/v1.statistics/staff_performance

```json
{
	"token":"",
  	"staff_id":""
  	"shop_id":""
}
```

response: success

```json
{
    "result": "ok",
  	"sales":{
        "living_customs_now": "10",//当前跟进客户数量
    	"turnover_ratio": "12",//成交率%
        "deal_30days":"11",//30天内成交
        "living_customs_30days":"40",//30天内跟进的客户
        "to_shop_count_30days":"25",//30天内到店客户数量
        "give_back_thread_30days":"30",//30天内返还线束
      	"follow_up_records_30days":"",//30天内跟进人次
        "thread_missing_30days":"",//30天内丢失的线索条数
    },
   "store_keeper":{
       "putaway_car_30days":"",//30天内上架车品
     	"update_car_30days":"",//30天内更新车品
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



### 20.扫码二维码关联店长

get-request: /v1/staff/upgraded_manager

```json
{
	"token":"",
  	"unionid":""
  	"shop_id":""
  	"wxxid":""
  	"name":""
  	"avatar":""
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



### 21.个人中心消息气泡

get-request: /v1/person_center/attentions

```json
{
	"token":"",
  	"shop_ids":"",
  	"staff_id":""
}
```

response: success

```json
{
    "result": "ok",
    "unread_message_amount":"",
    "staff_applies_amount":""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 22.发送短信验证码

post-request: /v1/xapp/tools/smscode

```json
{
	"token":"",
  	"phone":"",
  	"type":"auth" //验证码类型 auth：实名认证等，后续补充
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





## 二、线索管理



### 1.线索计数

get-request: /api/v1/threads/amount

```json
{
  "token":"",
  "shop_ids":[],
  "for_give_back":""
}
```

response: success

```json
{
  "result":"ok",
  "amount":""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 2.线索列表

list-request: /api/v1/threads

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"shop_ids":[1,2],
	"page_index":"1",
	"page_size":"10",
	"for_give_back":"0"	//0 新线索  1返还线索
}
```

response: success

```json
{
    "result": "ok",
    "page_index": "1",
    "page_size": "10",
    "count":"",
    "threads": [
        {
            "id": 347,
            "shop_id":"",
            "custom_unionid": null,
            "name": "啵儿",
            "avatar": "",
            "phone": "15612345678",
            "model_id": 32607,
            "model_name": "2016款 ALPINA B4 BITURBO Coupe",
            "is_auto_give_back": 0,
            "clue_source": "other",
            "last_update": "2017-12-26 19:18:08",
            "give_back_times": 0,
            "last_message": "再次跟进",
            "demand": null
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



### 3.抢线索

post-request: /api/v1/thread/snatching

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "request_refresh":"",
  "message":""
}
```



### 4.线索详情

get-request: /api/v1/thread

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"thread_id":"49",
    "for_give_back":""
}
```

response: success

```json
  {
    "result": "ok",
    "avatar": "",
    "name": "赖总",
    "phone": "13985869999",
    "model_name": "2017款 揽胜极光 2.0T SE PLUS 智享版",
    "give_back_times": 1,
    "follow_up_records": [
        {
            "avatar": "",
            "sales_name": "测试",
            "intention_level": "none",
            "method": "phone",
            "create_time": "2017-12-15 11:01:13",
            "message": "测试好运抢到了此条线索"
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

​                

### 5.手动返还线索

put-request: /api/v1/thread/give_back_manual

```json
{
  "token":"",
  "shop_id":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 6.关闭线索

post-request: /api/v1/thread/close

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 7.切换线索的销售顾问

post-request:/api/v1.Threads/exchange_Sales_thread

```json
{
  "token":"",
  "staff_id":"",
  "thread_id":"",
  "origin_sales_id":"",
  "target_sales_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 三、客户管理



### 1.跟进的客户列表

get-request: /bd/living_customs

```json
{
  "token":"",
  "sales_id":"",
  "custom_name_like":"",
  "intentional_level":"",
  "page_size":"",
  "page_index":""
}
```

response: success

```json
{
  "result":"ok",
  "page_size":"",
  "page_index":"",
  "threads":[
    {
      "id":"",
      "name":"",
      "avatar":"",
      "phone":"",
      "model_name":"",
      "intentional_level":"",
      "sales_id":"",
      "sales_name":"",
      "last_update":"",
      "last_message":""
    },
    {
      "...":"..."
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



### 2.历史客户列表

get-request: /api/v1/customs/history

```json
{
  "token":"",
  "sales_id":"",
  "req_all_customs":"",			// 1: request all following customs of shop by master
  								// 0: request customs following by sales
  "custom_name_like":"",
  "date_range":"", 				// data range: yesterday, last-3days, last-week, last-month
  "page_size":"",
  "page_index":""
}
```

response: success

```json
{
  "result":"ok",
  "page_size":"",
  "page_index":"",
  "threads":[
    {
      "id":"",
      "name":"",
      "avatar":"",
      "phone":"",
      "intentional_vehicle":"",
      "sales_id":"",
      "last_update":"",
      "last_message":""
    },
    {
      "...":"..."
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



### 3.手动添加客户

post-request: api/v1.customs/add_customer

```json
{
	"token":"0615f6047f7fc12ebfa953d5bf7bc03d",
	"wxxid":"11",
	"name":"张三",
	"phone":"13000000000",
    "sales_id":"",
  	"shop_id":"22",
	"model_id":"30452",
	"model_name":"2016款 奥迪A3 Sportback 35 TFSI 进取型",
	"demand":"想买车的很",
  "clue_source":'in-store',//'in-store','wechat','activity','expansion'   
}
```

response: success

```json
{
    "result": "ok",
  	"thread_id":"106"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4.客户详情

get-request: /api/v1/custom

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
  "result":"ok",
  "id":"",
  "custom_unionid":"",
  "name":"",
  "avatar":"",
  "phone":"",
  "intentional_vehicle":{
    "model_id":"",
    "model_name":""
  },
  "schema_id":"",
  "is_schema_computed":"",
  "is_realname_audited":"",
  "status":"",
  "audit_notice":{
    "audit_id":"",
    "result":"",
    "reason":"",
    "message":"",
    "show_tips":""
  },
  "credit_info": {
    "credit_info_id": ,
    "name": "",
    "phone": "",
    "bank_card_no": "",
    "id_card_no": "",
    "approved":1,//1 表批准通过
  },
  "follow_up_records":[
    {
      "id":"",
      "sales_id":"",
      "sales_name":"",
      "sales_avatar":"",
      "time":"",
      "method":"",
      "intention_level":"",
      "message":""
    },
    {
      "...":"..."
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



### 5.切换计算方案

post-request: /api/v1/schemas/switch

```json
{
  "token":"",
  "staff_id":"",
  "thread_id":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 6.实名认证图片上传

post-request: /api/v1/credit_register/upload_photo

```json
{
  "token":"",
  "wxxid":"",
  "credit_register_id":"",	// if has
  "custom_unionid":"",
  "image_for":"",			// id_card / driver_license / bank_card / application_form
  "file":""
}
```

response: success

```json
{
  "result":"ok",
  "credit_register_id":""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 7.实名认证

post-request: /api/v1/credit_register/submit

```json
{
  "token":"",
  "wxxid":"",
  "credit_register_id":"",	// if has image uploaded.
  "custom_unionid":"",
  "name":"",
  "phone":"",
  "id_card_no":"",
  "bank_card_no":"",
  "code":""//短信验证码
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 8.实名认证记录

get-request: /api/v1/credit_register

```json
{
  "token":"",
  "wxxid":"",
  "custom_unionid":""
}
```

response: success

```json
{
  "result":"ok",
  "wxxid":"",
  "custom_unionid":""
  "credit_register_id":"",
  "name":"",
  "phone":"",
  "id_card_no":"",
  "bank_card_no":"",
  "id_card_photo":"",
  "bank_card_photo":"",
  "driver_license_photo":"",
  "application_form_photo":""
}
```

response: no-record

```json
{
  "result":"no-data"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 9.添加跟进

put-request:  /v1/follow_up

```json
{
  "token":"",
  "wxxid":"",
  "sale_id":"",
  "thread_id":"",
  "method":"",
  "intention_level":"",
  "message":"",
  "next_follow_time":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 10.删除自己的跟进记录

delete-request: api/v1.customs/delete_follow_up_by_self

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":"",
  "follow_up_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```


### 11.提交审核

put-request: /api/v1/custom/schema_audit

```json
{
  "token":"",
  "wxxid":"",
  "sales_id":"",
  "thread_id":"",
  "credit_info_id":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 12.关闭审核通知

post-request: /api/v1/audit_notice/dismiss

```json
{
  "token":"",
  "audit_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 13.确认收到服务费

post-request: /api/v1/custom/deal

```json
{
  "token":"",
  "wxxid":"",
  "sales_id":"",
  "thread_id":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 14.实名认证确认

post-request: /v1/xapp/customs/auth/affirm

```json
{
  "token":"",
  "id":"",
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```





## 四、方案计算



### 1.方案列表

get-request: /api/v1/schemas

```json
{
  "token":"",
  "model_name_like":"",
  "thread_id":"",
  "page_size":"",
  "page_index":""
}
```

response: success

```json
{
  "result":"ok",
  "thread_id":"",
  "page_size":"",
  "page_index":"",
  "total_amount":"",
  "schemas":[
    {
      "id":"",
      "is_current":"",
      "model_id":"",
      "model_name":"",
      "model_price":"",
      "logo":"",
      "brand":"",
      "serial":"",
      "market_price":"",
      "first_payment":"",
      "month_supply_1st_year":"",
      "update_time":""
    },
    {
      "...":"..."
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



### 2.添加或更新方案

post-request: /api/v1/schema/upsert

```json
{
  "token":"",
  "wxxid":"",
  "for_validate":"",					// 1: for price validate, otherwise for upsert
  "sales_id":"",
  "thread_id":"",
  "schema_id":"", 						// just set it when update
  "is_current":"",

  "model_id":"",						// 车型ID
  
  "settled_city":"",					// 落户地
  "model_price":"",						// 指导价
  "market_price":"",					// 采购行情价
  
  "upstream_invoice_type":"",			// 上游发票类型
  "upstream_invoice_price":"",			// 上游发票额
  
  "sales_price":"",						// 实际销售价
  "invoice_price":"",					// 最终落户发票价
  
  "profit_financing":"",				// 经销商利润加融
  
  "freight":"",							// 运费
  "freight_invoice":"",					// 运费发票
  "decoration":"",						// 装饰费
  "decoration_invoice":"",				// 装饰费发票
  
  "purchase_tax":"",                  	// 购置税
  "vav_tax":"",                       	// 车船税
  "strong_insurance":"",              	// 交强险
  "commercial_insurance":"",			// 商业险

  "first_payment":"",					// 首付
  "retainage":"",						// 尾款
  "average_month_supply_phase"			// 平均月供的尾款期数
}
```

response: success

```json
{
  "result":"ok",
  "schema_detail":{
  
    "id":"",
    
    "settled_city":"",                    	// 落户地

    "upstream_invoice_type":"",           	// 上游发票类型
    "upstream_invoice_price":"",          	// 上游发票额
    "sales_price":"",                     	// 实际销售价
    "invoice_price":"",                   	// 最终落户发票额
    
    "first_payment":"",                   	// 首付
    "retainage":"",                       	// 一年后的尾款
    
    // 采购附加费加融，除下列项外，还要计算：实际销售价超过最终落户票的金额部分
    
    "profit_financing":"",                	// 经销商利润加融
    "freight":"",                         	// 运费
    "freight_invoice":"",                 	// 运费发票
    "decoration":"", 	                	// 附加装饰费
    "decoration_invoice":"",              	// 装饰费发票
    
    "financial_cost":"",                  	// 财务成本
    
    "purchase_tax":"",                    	// 购置税
    "vav_tax":"",                         	// 车船税
    "strong_insurance":"",                	// 交强险
    "commercial_insurance":"",
    
    // 其它附加费加融
    
    "gps_installation_fee":"",            	// GPS安装费
    "etc_fee":"",                         	// ETC费用
    "loss_contact_insurance":"",          	// 失联险
    
    // 运营成本费加融
    
    "reserve_profit":"",                  	// 预留利润
    "vehicle_license_regist":"",            // 上牌费
    "open_shop_subsidy":"",               	// 建店补贴
    "marketing_reward":"",                	// 营销奖励
    
    "financing_addition":"",               	// 新增加融（优化月供）
    
    // 合计项
    
    "buying_saling_fee_addition":"",		// 采购附加费
    "other_fee_addition":"",				// 其它附加费
    "operation_fee_addition":"",			// 运营成本附加费
    "buying_selling_tax":"",              	// 进销税费成本加融：自动计算

    // 校验
    
    "vehicle_price_validate":"",			// 裸车价校验结果
    "vehicle_price_add_space":"",			// 裸车价可提高空间
    
    "invoice_validate":"",					// 发票校验结果
    "invoice_tax_diff":"",					// 差额

    "insurance_validate":"",				// 保险校验结果
    "insurance_diff":"",					// 差额

    "financing_validate":"",				// 加融校验结果
    "financing_diff":"",					// 差额

    "financing_addition_validate":"",		// 新增加融校验结果
    "financing_addition_diff":"",			// 差额

    "month_supply_1st_year":"",				// 首年月供
    "gross_profit":"",						// 毛利润
    
    "need_financing_price":"",				// 期望融资
    "total_financing_price_in_limit":"",	// 限制内容融资额
    "month_supply_1st_year":""				// 首年月供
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



### 3.方案明细

get-request: /api/v1/schema/detail

```json
{
  "token":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok",
  "thread_id":"",                         	// 关联的线索ID
  "vehicle":{
    "brand":"",								// 品牌
    "serial":"",							// 车系
    "model_id":"",							// 车型ID
    "model_name":"",						// 车型名
    "seat":"",								// 座位数
    "liter":"",								// 排量
    "model_price":"",						// 指导价
    "market_price":"",						// 采购行情价
    "logo":""								// 车型图片
  },
   "seals": {
        "staff_id": 44,						//销售id
        "staff_name": "曾小小",			  //销售名称
        "avatar": "",					     //头像
        "phone": "18111674220",              //手机号
        "shop_name": "奔腾一汽"				  //店铺名称
    },
  "schema":{
  
    "settled_city":"",                    	// 落户地

    "upstream_invoice_type":"",           	// 上游发票类型
    "upstream_invoice_price":"",          	// 上游发票额
    "sales_price":"",                     	// 实际销售价
    "invoice_price":"",                   	// 最终落户发票额
    
    "first_payment":"",                   	// 首付
    "retainage":"",                       	// 一年后的尾款
    "retainage_of_evaluation":"",           // 一年后的尾款评估值

    
    // 采购附加费加融，除下列项外，还要计算：实际销售价超过最终落户票的金额部分
    
    "profit_financing":"",                	// 经销商利润加融
    "freight":"",                         	// 运费
    "freight_invoice":"",                 	// 运费发票
    "decoration":"", 	                	// 附加装饰费
    "decoration_invoice":"",              	// 装饰费发票
    
    "financial_cost":"",                  	// 财务成本
    
    "purchase_tax":"",                    	// 购置税
    "vav_tax":"",                         	// 车船税
    "strong_insurance":"",                	// 交强险
    "commercial_insurance":"",
    
    // 其它附加费加融
    
    "gps_installation_fee":"",            	// GPS安装费
    "etc_fee":"",                         	// ETC费用
    "loss_contact_insurance":"",          	// 失联险
    
    // 运营成本费加融
    
    "reserve_profit":"",                  	// 预留利润
    "vehicle_license_regist":"",            // 上牌费
    "open_shop_subsidy":"",               	// 建店补贴
    "marketing_reward":"",                	// 营销奖励
    
    "financing_addition":"",               	// 新增加融（优化月供）
    
    // 合计项
    
    "buying_saling_fee_addition":"",		// 采购附加费
    "other_fee_addition":"",				// 其它附加费
    "operation_fee_addition":"",			// 运营成本附加费
    "buying_selling_tax":"",              	// 进销税费成本加融：自动计算

    // 校验
    
    "vehicle_price_validate":"",			// 裸车价校验结果
    "vehicle_price_add_space":"",			// 裸车价可提高空间
    
    "invoice_validate":"",					// 发票校验结果
    "invoice_tax_diff":"",					// 差额

    "insurance_validate":"",				// 保险校验结果
    "insurance_diff":"",					// 差额

    "financing_validate":"",				// 加融校验结果
    "financing_diff":"",					// 差额

    "financing_addition_validate":"",		// 新增加融校验结果
    "financing_addition_diff":"",			// 差额

    "month_supply_1st_year":"",				// 首年月供
    "gross_profit":"",						// 毛利润
    
    "need_financing_price":"",				// 期望融资
    "total_financing_price_in_limit":"",	// 限制内容融资额
    "month_supply_1st_year":""				// 首年月供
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



### 4.方案分期计算

get-request: /api/v1/schema/installment_plan

```json
{
  "token":"",
  "schema_id":"",
  "first_payment":"",
  "retainage":"",
  "last_adjust_factor":"",				// first_payment / retainage
  "average_monthly_supply_phase":"36"
}
```

response normal:

```json
{
  "result":"ok",
  "first_payment":"",
  "retainage":"";
  "retainage_range":["<min>", "<max>"],
  "month_supply_1st_year":"",
  "month_supply_retainage_36m":"",
  "month_supply_retainage_48m":""
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 5.删除方案

delete-request: /v1/schema/delete

```json
{
  "token":"",
  "staff_id":"",
  "thread_id":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 五、货源管理



### 1.按车型查找货源

get-request: /api/v1/supply/storage

```json
{
  "token":"",
  "model_id":"",
  "city":""
}
```

response normal:

```json
{
  "result":"ok",
  "supplies":[
    {
      "id":"",
      "city":"",
	  "outer_color":"",
      "inner_color":"",
	  "stock":"",
	  "price":"",
      "invoice_type":"",
      "invoice_price":"",
	  "supplier_name":"",
	  "supplier_phone":"",
      "freight_cost":"",
  	},
    {
      "...":""
    }
  ]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 2.货源首页的banner

get-request: /bd/supply_banners

```json
{
  "token":"",
  "sales_id":""
}
```

response: success

```json
{
  "result":"ok",
  "banners":[
    {
      "id":"",
      "link":"",
      "image":"",
      "title":""
    },
    ...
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



### 3.获取首页货源列表

get-request: api/v1.supplies/get_goods_list

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"page_index":"1",
	"page_size":"6",
	"model_id":"",
	"city":"成都",
  	"brand_name":"奥迪"
  	"vehicle_name_like":"A3"
}
```

response normal:

```json
{
    "result": "ok",
    "supplies":[
        {
            "id": 8,
            "series_pic": "",
            "model_name": "2017款 奥迪A3 Sportback 35 TFSI 进取型",
            "price": "350000",
            "outer_color": "红色",
            "inner_color": "卡其",
            "city": "成都"
        },
      ...
    ]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 4.获取我的货源列表

get-request: api/v1.supplies/get_my_goods_list

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"staff_id":"19",
  	"shop_id":"12",
	"store_id":"9",
	"page_index":"1",
	"page_size":"2",
	"is_shelf_off":"",
  	"brand_name":"奥迪"
	"vehicle_name_like":"2017款"
}
```

response: success

```json
{
    "result": "ok",
    "supplies":[
        {
            "id": 8,
            "series_pic": "",
            "model_name": "2017款 奥迪A3 Sportback 35 TFSI 进取型",
            "price": "350000",
            "outer_color": "红色",
            "inner_color": "卡其",
            "city": "成都"
          	"is_shelf_off":"0"
        },
      ...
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



### 5.货源详情

get-request: api/v1.supplies/get_goods_info

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_id":"3"
}
```

response: success

```json
{
  "result": "ok",
  "id": 3,
  "wxxid": 11,
  "model_id": 1128962,
  "shop_id": 9,
  "staff_id": 19,
  "store_id": 6,
  "model_name": "2017款 奥迪A3 Sportback 35 TFSI 进取型",
  "vehicle_guide_price": "350000.00",
  "vehicle_general_price": "340000.00",
  "city": "成都",
  "supplier_name": null,
  "supplier_phone": "",
  "outer_color": "红色",
  "inner_color": "卡其",
  "price": "350000",
  "invoice_type": "ZZP", //发票类型 ZZP:增值税发票  LHP:落户发票
  "invoice_price": "3600",
  "formalities_delay_days": 6,
  "create_time": "2017-12-18 15:19:37",
  "is_shelf_off": 0,
  "query_number": 0,
  "series_pic": "",
  "guide_price": "360000" //指导价
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 6.添加或更新货源

post-request:api/v1.supplies/add_edit

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_id":"",
	"wxxid":"11",
	"model_id":"1128962",
	"shop_id":"9",
	"staff_id":"19",
	"store_id":"6",
	"model_name":"2017款 奥迪A3 Sportback 35 TFSI 进取型",
	"stock":"35", //库存
	"city":"成都",
	"outer_color":"红色",
	"inner_color":"卡其",
	"price":"350000",
	"invoice_type":"ZZP", //发票类型 ZZP:增值税发票  LHP:落户发票
	"invoice_price":"3600",
	"formalities_delay_days":"6"
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 7.批量上下架货源

post-request: api/v1.supplies/edit_shelves_type

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_ids":["1","2"],
	"is_shelf_off":"1"
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 8.批量删除货源

post-request: /api/v1.supplies/del

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_ids":["1","2"],
	"is_shelf_off":"1"
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```




##六、车辆信息



###1.品牌列表

get-request: /api/index.php/v1/vehicles/brands

```json
{
  "token":"",
  "hot":""
}
```

response normal:
```json
{
  "result":"ok",
  "brands":[
    {
      "id":"",
      "name":"",
      "logo":"",
      "letter_head":""
    },
    {
      "...":"..."
    }
  ]
}
```

response error:
```json
{
  "result":"fail",
  "message":""
}
```



###2.车系列表

get-request: /api/index.php/v1/vehicles/serials

```json
{
  "token":"",
  "brand_id":""
}
```

response normal:
```json
{
  "result":"ok",
  "groups":[
    {
      "id":"",
      "name":"",
      "letter_head":"",
      "serials":[
        {
          "id":"",
          "name":"",
          "letter_head":""
        },
        {
          "...":"..."
        }
      ]
    },
    {
      "...":"..."
    }
  ]
}
```

response error:
```json
{
  "result":"fail",
  "message":""
}
```



###3.车型列表

get-request: /api/index.php/v1/vehicles/models

```json
{
  "token":"",
  "serial_id":"",
  "liter":"",
  "gear":""
}
```

response normal:
```json
{
	"result":"ok",
	"year_groups":[
		{
			"year":"2017",
			"models":[
				{
					"id":"",
					"model_name":"",
					"model_price":"",
					"gear_type":"",
					"liter":""
				},
				{
					"...":""
				}
			]
		},
		{
		"...":""
		}
	]
}
```

response error:
```json
{
  "result":"fail",
  "message":""
}
```



###4.车型信息

get-request: /api/v1/vehicles/model

```json
{
  "token":"",
  "model_id":"",
  "city":""			// just for local price
}
```

response normal:
```json
{
  "result":"ok",
  "id":"",
  "brand":"",
  "serial":"",
  "seriel_image":"",                      // 车系图片
  "model_name":"",
  "liter":"",
  "gear":"",
  "model_price":"",
  "model_year":"",
  "in_sale_years":["<from-year>","<to-year>"],
  "discharge_standard":"",              // 排放标准
  "seat_number":"",
  "market_price":"",
  "purchase_tax":"",					// 购置税
  "vav_tax":"",							// 车船税
  "strong_insurance":"",				// 交强险
  "retainage_of_evaluation":""			// 1年后的估算残值
}
```

response error:
```json
{
  "result":"fail",
  "message":""
}
```



###5.车型参数

get-request: /api/v1/vehicles/params

```json
{
  "token":"",
  "model_id":""
}
```

response normal:
```json
{
  "result":"ok",
  "params": {
    "基本参数":{
      "最高车速km/h":"217",
      "厂商":"奥迪",
      "...":"..."
    },
    "...":{
      "...":"..."
    }
  }
}
```

response error:
```json
{
  "result":"fail",
  "message":""
}
```



### 6.车辆市场价

get-request: /api/v1/vehicles/market_price

```json
{
  "token":"",
  "model_id":"",
  "city":""
}
```

response normal:

```json
{
  "result":"ok",
  "market_price": ""
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```




## 七、后台管理接口



### 1.运营平台登录

post-request: /api/v1/bg_login

```json
{
  "username":"",
  "password":""
}
```

response: success

```json
{
  "result":"ok",
  "token":""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

## 八、消息中心接口



### 1.消息计数

get-request: /api/v1/messages/amount

```json
{
  "token":"",
  "staff_id":""
}
```

response: success

```json
{
  "result":"ok",
  "amount":10
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 2.消息列表

get-request: /api/v1/messages

```json
{
  "token":"",
  "staff_id":"",
  "page_size":10,
  "page_index":0
}
```

response: success

```json
{
  "result":"ok",
  "page_size":"",
  "page_index":"",
  "messages":{
      "id":"",
      "sender":"",
      "sender_avatar":"",
      "title":"",
      "message":"",
      "create_time":""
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



### 3.消息列表删除

delete-request: /api/v1/messages/delete

```json
{
  "token":""，
  "message_ids":[10,145],
  "staff_id":40
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4.标记消息已读状态

post-request: /api/v1/message/mark_read_already

```json
{
  "token":""，
  "id":433,
  "staff_id":40
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 九、PC后台接口



### 1.成交记录

post-request: /api/v1.AdminOrder/list_for_deal

```json
{
  "token":""，
  "message_id":433,
  "staff_id":40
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



## 十、PC运营后台用户管理接口



### 1.运营后台用户列表

post-add 、alter: /api/v1.OperateUser/list_for_user

```json
{
  "token":""
}
```

response: success

```json
{
  "result":"ok",
  "users":{
      "id":"", //账号id
      "username":"",  //客户名
      "phone":""，
      "base_access":"", 
      "schema_audit":"",  
      "user_management":""
      "order_management":"",  //客户名
      "storage_management":""，
      "status":enable // 'enable'使用   'disable'禁用
    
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



### 2.添加/修改用户

post-add 、alter: /api/v1.OperateUser/list_for_user

```json
{
  "token":""，
  "add":1 // 表示添加 修改可传0 或不传
  "id":12, //账号id 修改时传
  "username":"",  //客户名
  "password":"",
  "phone":""，
  "base_access":"", 
  "schema_audit":"",  
  "user_management":""
  "order_management":"",  //客户名
  "storage_management":""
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
  "message":"此用户处理失败"
}
```



### 3.店铺销售业绩详情

get-request: api/v1/admin_tally/shop_performance

```json
{
	"token":"",
  	"shop_id":""
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "staff_name": "张米莱",//用户名
            "living_threads_times": 0,//跟进线索
            "return_threads_times": 0,//返还线索
          	"follow_up_records_times":0,//跟进次数 
            "turnover_sum": 0,//成交额
            "deal_orders_sum": 0//成交订单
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

