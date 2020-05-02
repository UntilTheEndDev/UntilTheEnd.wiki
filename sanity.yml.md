# sanity.yml

| 主键 | 描述 | 数据类型 |  默认值 |
| ----: | :---- | ----: | :---- |
| ~~disguiseRangeX~~ | 已过时 | | 10.0 |
| ~~disguiseRangeY~~ | 已过时 | | 5.0  |
| ~~disguiseRangeZ~~ | 已过时 | | 10.0 |
| ~~disguiseSanity~~ | 已过时 | | 0.15 |
| confusionSanity   | 玩家理智低于多少时开始范围(0 - 1) | 百分比 | 0.6 |
| moveWronglySanity | 玩家理智低于百分之几,移动有几率晕头转向 （0 - 1） | 百分比 | 0.45 |
| moveWronglyPercent| 玩家理智过低时,晕头转向的几率 (0 - 1) | 百分比 | 0.05 |
| chatablessSanity  | 玩家理智低于多少时, 说出的话是乱码 (0 - 1) | 百分比 | 0.3 |
| - | | | |
| auraRangeX | 理智光环判定范围（东西）| 半径 | 5.0 |
| auraRangeY | 理智光环判定范围（上下）| 半径 | 3.0 |
| auraRangeZ | 理智光环判定范围（南北）| 半径 | 5.0 |
| auraPeriod | 单位时间（刻）该值越大, 执行频率越低 |游戏刻| 40 |
| monsterChangeSanity | 玩家周围有怪物时 单位时间auraPeriod 变化的理智值 | 变化数值 | -1 |
| playerChangeSanity  | 玩家周围有别的玩家 单位时间auraPeriod 内变化的理智值 | 变化数值 | 1 |
| humidityPeriod | 玩家湿度影响理智多少刻计算一次, 该值越大, 计算频率越低 | 游戏刻 | 100 |
| timePeriod | 世界时间影响理智多少刻计算一次（黑夜为该值*2）（黄昏为该值）该值越大, 计算频率越低  | 游戏刻 | 150 |
| evening | 黄昏开始的时间（MC世界时间刻） | MC世界时间刻 | 13000 |
| night   | 黑夜开始的时间（MC世界时间刻） | MC世界时间刻 | 16000 |
| day     | 白天开始的时间（MC世界时间刻） | MC世界时间刻 | 23000 |
| function| 当理智过低时采用的转换格式, 具体见配置注释 | \<MagicValue\> | v2 |
| creatureAura | 不同怪物给玩家的光环效果（以单位时间auraPeriod为周期变化） | Map(具体见配置注释) | \<MagicValue\> |

