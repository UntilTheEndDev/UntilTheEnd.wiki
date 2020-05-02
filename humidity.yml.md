# humidity.yml

| 主键 | 秒杀 | 默认值 |
| -----: | :----- | :---- |
| weahterChangePeriod | 每N刻让在雨中的玩家湿度上升1, 该值越大, 速度越慢 | 10 |
| stateChangePeriod | 每N刻让在水中的玩家湿度上升1, 该值越大速度越慢 | 5 |
| effectHumidity | 玩家湿度高于多少时给予挖掘疲劳效果 | 10 |
| dampPeriod | 玩家背包内物品受潮计算周期(数值越大，受潮越快) | 50 |
| seasonPeriod | 玩家背包内物品风干计算周期(数值越大，风干越快) | 50 |
| dampPercent | 每次计算时受潮的概率(0 - 1) | 0.3 |
| seasonPercent | 每次计算时风干的概率(0 - 1) | 0.3 |
| seasonHumidity | 玩家湿度低于多少背包内物品开始计算风干 | 3 |
| dampHumidity | 玩家湿度高于多少背包内物品开始计算潮湿 | 10 |

