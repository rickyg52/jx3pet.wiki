# 区服
## GET /api/servers 
返回：所有区服

`[
  {
    "region": "电信七区",
    "servers": [
      {
        "name": "一苇渡江",
        "id": 1
      },
      {
        "name": "情深似海",
        "id": 2
      }
]`

## GET /api/servers/:id
返回：区服及开服信息

`[
  {
    "region": "电信七区",
    "servers": [
      {
        "name": "一苇渡江",
        "id": 1
      },
      {
        "name": "情深似海",
        "id": 2
      }
]`

## PUT /api/servers/show_by_name
参数：name=服务器名 如：战无不胜

返回：区服信息及开服信息

`{
  "name": "战无不胜",
  "id": 18,
  "open": true
} `

## PUT /api/servers/:server_id/last_triggers
参数：count=查询记录数

返回：群所属区服前N个宠物获取记录

`[{time: , timestamp: , reporter: 5499174, diff: { hour:, minutes: }] `

## GET /api/servers/:server_id/all_in_cd
返回：群所属区服所有在CD宠物

`[{time: , timestamp: , reporter: 5499174, diff: { hour:, minutes: }]`

## GET /api/servers/:server_id/all_aliases
返回：本群所有绑定的宠物别名

`[{ pet: '捉妖记', alias: '酒客' }]`

#群
## GET /api/groups/

返回: 所有可记录宠物CD的群

`[{
    "num": ,
    "server":
  }]`

## GET /api/groups/:group_num/format
返回：本群宠物记录格式，{time}替换时间 {event}替换宠物名 例如：`{time} {event} {502}`

`{'format': 格式}`

#宠物
:server_id: 服务器编号， :id : 宠物别名/宠物名

## GET /api/servers/:server_id/pets/:id

返回： 宠物CD

## PUT /api/servers/:server_id/pet_aliases/:id/previous_cd

参数：count=查询记录数

返回：该宠物在群所属区服前N次触发

`{ pet: '捉妖记', history: [ time: , timestamp: , reporter: ] }`
## GET /api/servers/:server_id/pet_aliases/:id/status
返回：该宠物在在群所属区服的状态

`{
   pet: ,
   lastTrigger: {
     time: ,
     timestamp: 
     },
     diff: { hour: ,minutes: },
     status: true
     }`

## GET /api/servers/:server_id/pet_aliases
返回：该宠物在在群所属区服的状态

`[{ 
   pAlias: 捉妖记,
   pet: pet_alias.pet.name
 }]`

# 记录CD
:server_id：服务器ID， :pet_alias_id ：宠物别名/宠物名
## POST /api/servers/:server_id/pet_aliases/:pet_alias_id/pet_serendipities
time: 10位时间戳
reporter: 记录人QQ