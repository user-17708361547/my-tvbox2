# my-tvbox2

个人自用的 TVBox 订阅配置，18 个苹果CMS 采集接口。

## 订阅地址

仓库开启 GitHub Pages 后，在 TVBox 里填：

```
https://user-17708361547.github.io/my-tvbox2/tvbox.json
```

## 文件说明

| 文件 | 用途 |
|---|---|
| `tvbox.json` | TVBox 标准配置，含 18 个站点（type=1 苹果CMS JSON 接口） |
| `api.txt` | 纯文本接口清单，一行一个「名称,地址」，方便复制到别的软件 |

## 怎么改

1. 改 `tvbox.json` 里的 `sites` 数组：加一条就是加一个源，删一条就是去掉一个源
2. 每条最少需要 `key`（唯一标识）、`name`（显示名）、`type`、`api`
3. 改完 Commit + Push，TVBox 里下拉刷新配置即可生效

## 站点的关键字段

```json
{
  "key": "zy360",            // 唯一标识，不能和别的重复
  "name": "360资源",          // 电视上显示的名字
  "type": 1,                 // 1 = 苹果CMS JSON 接口；0 = XML；3 = 自定义(需 spider)
  "api": "https://.../api.php/provide/vod/",   // 采集地址，结尾带斜杠更稳
  "searchable": 1,           // 允许搜索
  "quickSearch": 1,          // 允许快速搜索
  "filterable": 1            // 允许筛选
}
```

## 注意

- 接口来自公开采集站，域名随时可能换、可能失效，失效了就换新的
- 只放配置和接口地址，不放任何视频文件本身
- 个人自用，别外传
