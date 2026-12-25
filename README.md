# 圆瑛的GKD订阅

个人使用的 GKD 订阅源，目前在写「群报数」微信小程序的规则：跳开屏/插屏广告、进入后默认停在记录页。

## 怎么用

GKD → 订阅 → 添加订阅，粘贴下面任一地址：

```
https://cdn.jsdelivr.net/gh/xueheyunnd/gkd-sub@main/gkd.json
https://raw.githubusercontent.com/xueheyunnd/gkd-sub/main/gkd.json
```

优先 jsDelivr（国内访问快）。GKD 会额外读同目录 `gkd.version.json` 判断是否要更新。

## 规则写法上的规矩

- 只在同一屏同时出现归属条（群报数 / 接龙报名）和「跳过」「关闭」时才动作，不匹配通用「广告」字样，避免误伤其它小程序。
- 需要跳页的规则一律带业务特征锚点，不单用 `AppBrandUI00` 这个所有小程序共用的 activityId。
- 组 key 从 1000 起，与公共订阅（key 0~99）错开，不会撑号。

## 收尾

`自检-*` 几个组是验证节点可见性用的临时组，确认完会删掉。
