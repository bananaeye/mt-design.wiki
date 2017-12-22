# 筑梦-小程序 API



[TOC]



## 一、基础事务



### 1. 登陆请求

post-request: /api/v1/login

```json
{
  wxxid:"",
  jscode:""
}
```

response: success

```json
{
  result:"ok",
  token:"",
  staff_id:"",
  name:"",
  avatar:"",
  services_for_shops:[
    {
      shop_id:"",
      is_master:"",
      is_sales:"",
      is_store_keeper:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  redirect_to_apply:"",
  token:"",
  message:""
}
```



### 2. 店铺申请

put-request: /api/v1/shop/apply

```json
{
  token:"",
  wxxid:"",
  shop_name:"",
  master_name:"",
  avatar:"",
  shop_phone:"",
  city:"",
  address:"",
  latitude:"",
  longitude:"",
  introduction:"",
  form_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 店员申请

put-request: /api/v1/staff/apply

```json
{
  token:"",
  wxxid:"",
  name:"",
  avatar:"",
  phone:"",
  shop_phone:"",
  is_sales:"",
  is_store_keeper:"",
  introduction:"",
  form_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 4. 店员列表

get-request: /api/v1/staffs

```json
{
  token:"",
  shop_id:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  staffs:[
    {
      id:"",
      name:"",
      avatar:"",
      phone:"",
      is_master:"",
      is_sales:"",
      is_store_keeper:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 5. 店员申请列表

get-request: /api/v1/staff/applies

```json
{
  token:"",
  shop_id:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  applies:[
    {
      apply_id:"",
      name:"",
      avatar:"",
      phone:"",
      is_sales:"",
      is_store_keeper:"",
      introduction:"",
      submit_time:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 审核店员申请

post-request: /api/v1/staff/apply/process

```json
{
  token:"",
  wxxid:"",
  staff_id:"",
  apply_id:"",
  agree:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 删除店员

delete-request: /api/v1/staff/delete

```json
{
  token:"",
  staff_id:"",
  shop_id:"",
  target_staff_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 8. 获取店员信息

get-request: /api/v1/staff

```json
{
  token:"",
  staff_id:"",
  shop_id:""
}
```

response: success

```json
{
  result:"ok",
  shop_id:"",
  staff: {
    id:"",
    name:"",
    avatar:"",
    phone:"",
    is_master:"",
    is_sales:"",
    is_store_keeper:"",
    sales_achievement: {
      relation_thread:"",  	 // 跟进线索数
      deal_count:"",		// 成交数
      deal_rate:"",			// 成交率
      in_store_times:"",     // 到店人次
      follow_up_times:"",    // 跟进次数
      give_back_times:""     // 返还次数
    },
    store_keeper_achievement: {
      add_vehicle:"",        // 上货源数
      update_vehicle:""      // 更新货源数
    }
  }
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 9. 店员授权

post-request: /api/v1/staff/grant

```json
{
  token:"",
  staff_id:"",
  shop_id:"",
  target_staff_id:"",
  is_sales:"",
  is_store_keeper:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 10. 查询店员服务的店铺

get-request: /api/v1/staff/services_shops

```json
{
  token:"",
  staff_id:""
}
```

response: success

```json
{
  result:"ok",
  shops:[
    {
      id:"",
      name:"",
      phone:"",
      logo:"",
      add_time:"",
      during_apply:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 11. 退出店铺服务

delete-request: /api/v1/staff/stop_services

```json
{
  token:"",
  staff_id:"",
  shop_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 12. 店铺的仓库列表

get-request: /api/v1/stores

```json
{
  token:"",
  shop_id:""
}
```

response: success

```json
{
  result:"ok",
  shop_id:"",
  stores:[
    {
      id:"",
      logo:"",
      name:"",
      city:"",
      address:"",
      latitude:"",
      longitude:"",
      introduction:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 13. 添加与更新仓库

post-request: /api/v1/store/upsert

```json
{
  token:"",
  wxxid:"",
  shop_id:"",
  staff_id:"",
  store_id:"", // just for update
  name:"",
  logo:"",
  city:"",
  address:"",
  latitude:"",
  longitude:"",
  introduction:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 14. 删除仓库

delete-request: /api/v1/store/delete

```json
{
  token:"",
  staff_id:"",
  store_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



## 二、线索管理



### 1. 线索计数

get-request: /api/v1/threads/amount

```json
{
  token:"",
  shop_ids:"", // split by (,)
  for_give_back:""
}
```

response: success

```json
{
  result:"ok",
  amount:""
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 2. 线索列表

get-request: /api/v1/threads

```json
{
  token:"",
  shop_ids:"", // split by (,)
  page_size:"",
  page_index:"",
  for_give_back:"" //0新   1返还
}
```

response: success

```json
{
  result:"ok",
  count：45，//总数（当前条件查询）
  page_size:"",
  page_index:"",
  threads:[
    {
      id:"",
      custom:{
        unionid:"",
        name:"",
        avatar:"",
        phone:""
      },
      intentional_vehicle:{
        model_id:"",
        full_name:""
      },
      sales_id:"",
      is_give_back:"",
      is_auto_give_back:"",
      clue_source:"",
      last_update:"",
      last_message:"",
      give_back_times:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 抢线索

post-request: /api/v1/thread/snatching

```json
{
  token:"",
  wxxid:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  request_refresh:"",
  message:""
}
```



### 4. 线索详情

get-request: /bd/thread

```json
{
  token:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok",
  thread:{
    id:"",
    custom:{
      unionid:"",
      name:"",
      avatar:"",
      phone:""
    },
    intentional_vehicle:{
      model_id:"",
      full_name:""
    },
    sales_id:"",
    clue_source:"",
    follow_up_records:[
      {
        sales_id:"",
        sales_name:"",
        sales_avatar:"",
        time:"",
        method:"",
        intention_level:"",
        message:""
      },
      ...
    ]
  },
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 5. 手动返还线索

put-request: /bd/give_back_manual

```json
{
  token:"",
  shop_id:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 关闭线索

put-request: /bd/close_thread

```json
{
  token:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 切换线索的销售顾问

put-request: /bd/close_thread

```json
{
  token:"",
  staff_id:"",
  thread_id:"",
  origin_sales_id:"",
  target_sales_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



## 三、客户管理



### 1.  跟进的客户列表

get-request: /api/v1/customs/following

```json
{
  token:"",
  sales_id:"",
  custom_name_like:"",
  intentional_level:"", // ENUM('none', 'low', 'middle', 'high')
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  threads:[
    {
      id:"",
      name:"",
      avatar:"",
      phone:"",
      intentional_vehicle:"",
      sales_id:"",
      last_update:"",
      last_message:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 2.  客户详情

get-request: /api/v1/custom

```json
{
  token:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok",
  id:"",
  custom_unionid:"",
  name:"",
  avatar:"",
  phone:"",
  intentional_vehicle:{
    model_id:"",
    full_name:""
  },
  schema_id:"",
  is_schema_computed:"",
  is_realname_audited:"",
  status:"",
  audit_notice:{
    audit_id:"",
    result:"",
    reason:"",
    message:"",
    show_tips:""
  },
  follow_up_records:[
    {
      sales_id:"",
      name:"",
      avatar:"",
      create_time:"",
      method:"",
      intention_level:"",
      message:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 客户方案列表

get-request: /api/v1/schemas

```json
{
  token:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok",
  thread_id:"",
  schemas:[
    {
      id:"",
      is_current:"",
      model_id:"",
      vehicle_full_name:"",
      vehicle_guid_price:"",
      vehicle_market_price:"",
      total_price:"",
      first_payment:"",
      month_supply_1st_year:"",
      retainage:"",
      month_supply_retainage_24m:"",
      month_supply_retainage_36m:"",
      update_time:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 4. 添加或更新方案

post-request: /api/v1/schema/upsert

```json
{
  token:"",
  wxxid:"",
  sales_id:"",
  thread_id:"",
  schema_id:"", // just set it when update
  is_current:"",
  model_id:"",
  vehicle_full_name:"",
  vehicle_guid_price:"",
  vechicle_market_price:"",
  vechicle_pic:"",
  total_price:"",
  first_payment:"",
  month_supply_1st_year:"",
  retainage:"",
  month_supply_retainage_24m:"",
  month_supply_retainage_36m:"",
  update_time:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 5. 切换方案

put-request: /api/v1/schema/switch

```json
{
  token:"",
  staff_id:"",
  thread_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 删除方案

delete-request: /bd/schema

```json
{
  token:"",
  staff_id:"",
  thread_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 实名认证

post-request: /bd/real_name_audit

```json
{
  token:"",
  sales_id:"",
  custom_unionid:"",
  thread_id:"",
  audit_info:{
    realname:"",
    id_card_no:"",
    bank_no:"",
    bank_bind_phone:"",
    id_card_photo:"",
    bank_card_photo:"",
    driver_license_photo:
  }
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```

### 7.2 实名认证图片上传

post-request: /bd/audit_pics

```json
{
  token:"",
  sales_id:"1",
  thread_id:"2",
  bank_no:"6217003810020833938"
  id_card_photo:"",
  bank_card_photo:"",
  driver_license_photo:
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 8. 添加跟进

put-request: /bd/follow_up_record

```json
{
  token:"",
  sale_id:"",
  thread_id:"",
  follow_up_record:{
    method:"",
    intention_level:"",
    message:""
  }
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 9. 删除自己的跟进记录

delete-request: /bd/follow_up_record

```json
{
  token:"",
  sales_id:"",
  thread_id:"",
  follow_up_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 10. 提交审核

post-request: /bd/schema_audit

```json
{
  token:"",
  wxxid:"",
  sales_id:"",
  thread_id:"",
  credit_info_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 11. 关闭审核通知

post-request: /api/v1/audit_notice/dismiss

```json
{
  token:"",
  audit_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 12. 确认收到服务费

post-request: /api/v1/services_fee_received

```json
{
  token:"",
  wxxid:"",
  sales_id:"",
  thread_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 13. 历史客户列表

get-request: /api/v1/customs/history

```json
{
  token:"",
  sales_id:"",
  custom_name_like:"",
  date_range:"", // data range: yesterday, last-week, last-month
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  threads:[
    {
      id:"",
      name:"",
      avatar:"",
      phone:"",
      intentional_vehicle:"",
      sales_id:"",
      last_update:"",
      last_message:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



## 四、货源管理



### 1. 货源首页的banner

get-request: /bd/supply_banners

```json
{
  token:"",
  sales_id:""
}
```

response: success

```json
{
  result:"ok",
  banners:[
    {
      id:"",
      link:"",
      image:"",
      title:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 2. 货源列表

get-request: api/v1.supplies/get_list

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"staff_id":"19",
	"shop_id":"9",
	"page_index":"1"//当前页
	"page_size":"2",//页面数量
	"is_shelf_off":"",//是否下架 0否 1是
	"vehicle_name_like":"2017款" //车名关键字
}
```

response: success

```json
{
    "result": "ok",
    "supplies": [
        {
            "vehicle_full_name": "2017款 奥迪A3 Sportback 35 TFSI 进取型",
            "vehicle_guide_price": "350000.00",
            "vehicle_general_price": "340000.00",
            "city": "成都",
            "outer_color": "红色",
            "inner_color": "卡其",
            "price": "350000",
            "invoice_type": "ZZP",
            "invoice_price": "3600",
            "formalities_delay_days": 6,
            "create_time": "2017-12-18 15:19:41"
        },
      .....
    ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 货源详情

get-request:  api/v1.supplies/get_info

```json
{
  	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_id":"1"
}
```

response: success

```json
{
    "result": "ok",
    "vehicle_full_name": "2017款 奥迪A3 Sportback 35 TFSI 进取型",
    "vehicle_guide_price": "350000.00",
    "vehicle_general_price": "340000.00",
    "city": "成都",
    "outer_color": "红色",
    "inner_color": "卡其",
    "price": "350000",
    "invoice_type": "ZZP",
    "invoice_price": "3600",
    "formalities_delay_days": 6,
    "create_time": "2017-12-18 14:28:37"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 4. 运费查询

get-request: api/v1.supplies/get_transportation_costs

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
  result:"fail",
  message:""
}
```



### 5. 添加或更新货源

post-request: api/v1.supplies/add_edit

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_id":"1", //货源id 跟新时发送 默认为空(添加)
	"wxxid":"11",
	"model_id":"1128962",
	"shop_id":"9",
	"staff_id":"19",
	"store_id":"6",
	"vehicle_full_name":"2017款 奥迪A3 Sportback 35 TFSI 进取型",
	"vehicle_guide_price":"350000",
	"vehicle_general_price":"340000",
	"city":"成都",
	"outer_color":"红色",
	"inner_color":"卡其",
	"price":"350000",
	"invoice_type":"ZZP",  //发票类型 ZZP:增值税发票  LHP:落户发票
	"invoice_price":"3600",
	"formalities_delay_days":"6"
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 批量上下架货源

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
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 批量删除货源

post-request: 

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_ids":["1","2"]
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```


### 7. 首页货源列表 赛选

post-request: 

```json
{
	'token',
	'brand_name'
	'city',
	'keywords'
}
```

response: success

```json
{
  {
    'pic':'',
    'price':'',
    'outer_color':'',
    'inner_color'
    'city'
  }
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```


## 五、后台管理接口



### 1. 运营平台登录

post-request: /api/v1/bg_login

```json
{
  username:"",
  password:""
}
```

response: success

```json
{
  result:"ok",
  token:"",
  
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```

