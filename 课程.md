```javascript
{
    "id": "133009", 
    "semester": "2015-2016-2", 
    "course_number": "30230832", 
    "course_sequence": "0", 
    "name": "媒体与认知", 
    "credit": 2, 
    "hour": 32, 
    "description": "  与人类视听觉感知密切相关的图像、语音和文本（语言）信息...", 
    "time_locations": [
        {
            "weeks": "全周"
            "day_of_week": 2, 
            "period_of_day": 3, 
            "location": "三教2101", 
        }
    ]
    "teachers": [
        {
            "id": "200xxxxxxx", 
            "name": "王生进", 
            "type": "研究员"
            "department": "电子工程系", 
            "gender": "男", 
            "email": "xxxxx@tsinghua.edu.cn", 
            "phone": "6xxxxxxx-xxx", 
        }
    ],
    "Assistants": [
        // ...
    ]
}
```

## 所选课程

    GET /users/me/attended

### 参数

|   参数名   |  类型  |                                                                                                     描述                                                                                                    |
|------------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `semester` | string | 指定返回特定学期的所选课程，可能的取值有 `latest`（若下学期有课则为下学期，否则为本学期）, `this`（本学期）, `next`（下学期）, `past`（本学期之前的所有学期）, `all`（所有学期）和学期ID（形如 2015-2016-1) |