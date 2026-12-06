# Ylimhs TVBox 配置托管

由「Ylimhs 抓包下载器 · 源转换」生成并托管的 TVBox / 影视仓配置。

## 配置地址（直接填进 TVBox）

```
https://raw.githubusercontent.com/qchengq/ylimhs-tvbox/main/tvbox/ylimhs-tvbox.json
```

TVBox：设置 → 配置地址 → 粘贴上面的地址 → 确定，回到首页刷新即可。
影视仓：设置 → 接口 / 配置地址，同理。

## 目录

- `tvbox/ylimhs-tvbox.json`：单文件配置，当前含 3 个苹果 CMS（type=1）源，无需 spider jar。
- `tvbox/index.json`：多仓索引（可选，导出方式选「多仓索引」时生成）。
- `tvbox/sites/`：多仓子配置目录。

## 说明

- 单文件模式：所有站点在一个 JSON 里，改完重传，地址不变。
- 多仓模式：每个站点一个子文件，索引里存 raw 地址；单条源失效只影响对应子仓库。
- 仓库必须是公开的，私有仓库的 raw 地址在电视端拉不到。
- 刚上传后 CDN 可能有几分钟缓存，没生效就等一会儿再刷新。

## 更新方式

用 Ylimhs 抓包下载器「源转换」页解析站点 → 选导出方式 → 「托管到 GitHub」，仓库填 `qchengq/ylimhs-tvbox`、分支 `main`、目录 `tvbox`。

---

Ylimhs 系列 · 个人自用配置仓库
