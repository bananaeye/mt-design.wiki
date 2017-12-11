# Build Dream API

### 1. 登陆请求

post-request: /bd/login

```json
{
  wxxappid:"",
  wx_login_code:"",
  nick_name:"",
  avatar:""
}
```

response: success

```json
{
  result:"OK",
  token:"",
  expiry_date:""
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 2. 获取用户信息

get-request: /bd/member

```json
{
  token:""
}
```

response: success

```json
{
  result:"OK",
  name:"",
  avatar:"",
  shop_id:"",
  is_master:"",
  is_sales:"",
  is_store_keeper:""
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 3. 城市获取

废弃



### 4.店铺申请

post-request: /db/apply_for_shop

```json
{
  token:"",
  form_id:"",
  shop_name:"",
  shop_master_name:"",
  shop_phone:"",
  city:"",
  address:"",
  latitude:"",
  longitude:"",
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 5. 店员申请

post-request: /bd/apply_for_staff

```json
{
  token:"",
  form_id:"",
  name:"",
  phone:"",
  shop_phone:"",
  is_sales:"",
  is_store_keeper:"",
  desc:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 6. 店员列表

get-request: /bd/list_staff

```json
{
  token:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"OK",
  count:"",
  page_size:"",
  page_index:"",
  staff_list:[
    {
      staff_id:"",
      name:"",
      avatar:"",
      phone:"",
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
  result:"FAIL",
  message:""
}
```



### 7. 店员申请列表

get-request: /bd/list_staff_apply

```json
{
  token:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"OK",
  count:"",
  page_size:"",
  page_index:"",
  apply_list:[
    {
      apply_id:"",
      name:"",
      avatar:"",
      phone:"",
      is_sales:"",
      is_store_keeper:"",
      submit_time:"",
      desc:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 8. 审核店员申请

post-request: /bd/staff_apply_deal

```json
{
  token:"",
  apply_id:"",
  agree:"",
  relation_message:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 9. 删除店员

delete-request: /bd/staff

```json
{
  token:"",
  staff_id:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 10. 获取店员信息

get-request: /bd/staff_info

```json
{
  token:"",
  staff_id:""
}
```

response: success

```json
{
  result:"OK",
  staff: {
    id:"",
    name:"",
    avatar:"",
    phone:"",
    is_sales:"",
    is_store_keeper:"",
    sales_achievement: {
      relation_thread:"",
      deal_count:"",
      deal_rate:"",
      in_store_times:"",
      follow_up_times:"",
      give_back_times:""
    },
    store_keeper_achievement: {
      add_vehicle:"",
      update_vehicle:""
    }
  }
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 11. 店员授权

post-request: /bd/grant_for_staff

```json
{
  token:"",
  staff_id:"",
  is_sales:"",
  is_store_keeper:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 12. 查询店员服务的店铺

get-request: /bd/services_shop_list

```json
{
  token:""
}
```

response: success

```json
{
  result:"OK",
  shop_list:[
    {
      id:"",
      name:"",
      phone:"",
      master_avatar:"",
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
  result:"FAIL",
  message:""
}
```



### 13. 退出店铺

delete-request: /bd/staff_services_shop

```json
{
  token:"",
  shop_id:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 14. 店铺的仓库列表

get-request: /bd/store_list

```json
{
  token:"",
  shop_id:""
}
```

response: success

```json
{
  result:"OK",
  store_list:[
    {
      id:"",
      logo:"",
      name:"",
      city:"",
      address:"",
      latitude:"",
      longitude:"",
      desc:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 15. 修改仓库

update-request: /bd/store

```json
{
  token:"",
  id:"",
  name:"",
  logo:"",
  city:"",
  address:"",
  latitude:"",
  longitude:"",
  desc:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 16. 删除仓库

delete-request: /bd/store

```json
{
  token:"",
  store_id:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```



### 17. 线索列表

get-request: /bd/thread_list

```json
{
  token:"",
  shop_id:"",
  page_size:"",
  page_index:"",
  for_give_back:""
}
```

response: success

```json
{
  result:"OK",
  count:"",
  page_size:"",
  page_index:"",
  thread_list:[
    {
      id:"",
      custom:{
        name:"",
        avatar:"",
        phone:""
      },
      intentional_vehicle:"",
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
result:"FAIL",
message:""
```



### 18. 抢线索

post-request: /bd/snatching_thread

```json
{
  token:"",
  thread_id:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  request_refresh:"",
  message:""
}
```



### 19. 线索详情

get-request: /bd/thread_info

```json
{
  token:"",
  thread_id:""
}
```

response: success

```json
{
  result:"OK",
  thread:{
    id:"",
    custom:{
      name:"",
      avatar:"",
      phone:""
    },
    intentional_vehicle:"",
    sales_id:"",
    clue_source:"",
    follow_up_list:[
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
  result:"FAIL",
  message:""
}
```



### 20. 手动返还线索

post-request: /bd/give_back_thread_manual

```json
{
  token:"",
  thread_id:""
}
```

response: success

```json
{
  result:"OK"
}
```

response: error

```json
{
  result:"FAIL",
  message:""
}
```
