# season-tmp.yml

---
季节温度算法, 使用 Nashorn(Java的JavaScript引擎)

参考资料:
- https://www.w3school.com.cn/jsref/jsref_obj_math.asp
- https://www.runoob.com/jsref/jsref-obj-math.html
- https://www.runoob.com/js/js-obj-math.html

默认值 `default` 代表使用程序默认算法.

# 自定义季节算法

首先在 `plugins/UntilTheEnd/scripts`创建一个叫
`MyCustomSeason.js` 的文件(记得开启后缀显示)
没有这个文件夹的话自己创建

然后我们把 `spring: default` 换成 `spring: "MyCustomSeason.js"`

好, 我们可以编写我们自己的季节温度算法了!

```javascript
// day: 第 N 天
// world: 世界对象, 适合会写bukkit插件的使用
day * day
```

这样, 春天的时候, 第 N 天的温度就是 `N * N` 度

## 为高度自定义
我们提供了一个回调方法, 可以不直接写逻辑, 使用回调的方法进行返回
```javascript
var now = Date.now()
result(now & 0xF + day)
```
