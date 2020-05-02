# disable.yml

---

禁用设置

```yaml

# 禁用的属性检查
check-type:
  # 世界名字
  world:
    # 禁用的各种属性检查, 可以在 /ute set 0
    # 的补全中找到全部可用设置
    list: [tir]
    # 世界配置映射
    mirror: [world_the_end, "$default"]

```

---

## mirror

mirror, 镜子, 也就是镜像, 代表映射(复制)配置到另外一个世界的设置里面

```yaml
check-type:
  world:
    list: [tir]
    mirror: [world_the_end]
```

和

```yaml
check-type:
  world:
    list: [tir]
  world_the_end:
    list: [tir]
```
是一样的

## $default

---
default, 默认, 也就是全局设置, 代表没有独立设置的世界所使用的配置

```yaml
check-type:
  # 整个服务器都把疲劳和理智关闭
  $default:
    list: [tir, san]
  # 但是主世界 [world] 只会关闭理智
  world:
    list: [san]
```

---
```yaml
# 禁用的职业, 你可以在 /ute role 的补全找到可用值
roles: []

```
```yaml

# 比如不允许使用威尔逊
roles:
- WILSON
```

