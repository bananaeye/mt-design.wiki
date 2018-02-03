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



### 2、运营平台登录

post-request: /v1/op/login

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



## 二、店铺

### 1、店铺列表

get-request: /v1/partner/shops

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



### 2、获取通过审核店铺详情

get-request: v1/:client/shops/:id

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

### 3、修改店铺

post-request: v1/partner/shops/:id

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

### 4、删除店铺

delet-request: v1/partner/shops/:id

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

### 5、店铺搜索建议

get-request: /v1/:client/shops/suggestions

```json
{
	"wxxid":"11"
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



### 6、申请店铺

post-request: /v1/xapp/shops/apply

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

### 7、店铺申请列表

get-request: /v1/partner/shops/applies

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



### 8、店铺申请详情

get-request:/v1/:client/shops/applies/:id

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

### 9、店铺申请审核

post-request:/v1/partner/shops/applies/:id/audit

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



### 10、店铺的仓库列表

get-request: /v1/:client/shops/:shop_id/stores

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



###	11、店员列表

get-request: /v1/:client/shops/:shop_id/staff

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



### 12、删除店员

delete-request: /v1/:client/shops/:shop_id/staff/:id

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



### 13、店员申请列表

get-request: /v1/xapp/shops/:shop_id/staff/applies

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



### 14、店员申请

post-request: /v1/xapp/shops/staff/apply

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



### 15、通过店铺店员申请

post-request: /v1/xapp/shops/staff/pass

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



## 三、店员

### 1、店员认证绑定

post-request: /v1/xapp/staff/wechat/bind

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



### 2、店员身份绑定提示消息

post-request: /v1/xapp/staff/wechat/bind_message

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



### 3、店员信息

get-request: /v1/xapp/staff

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



## 四、仓库

###1、仓库添加修改

post-request: /v1/:client/store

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



### 2、删除仓库

delete-request:/v1/:client/store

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



## 五、货源

### 1、获取首页货源列表(xapp)

get-request: /v1/xapp/supplies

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

### 2、货源列表(partner)

get-request: /v1/partner/supplies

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



### 3、货源列表（op）

get-request: /v1/op/supplies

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

### 4、我的货源列表

get-request:/v1/xapp/supplies/my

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



### 5、货源详情

get-request:/v1/:client/supplies/:id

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



### 6、添加货源

post-request: /v1/supplies

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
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



### 7、编辑货源

put-request: /v1/supplies/:id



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

### 8、批量上下架货源

post-request: /v1/:client/supplies/muti/publish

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



### 9、批量删除货源

post-request: /v1/:client/supplies/muti/delete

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



### 10、上传excel

post-request: /v1/partner/supplies/excel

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



