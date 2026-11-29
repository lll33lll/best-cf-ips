# best-cf-ips 镜像

[LancelotRar/best-cf-ips](https://github.com/LancelotRar/best-cf-ips)（Cloudflare 优选 IP List，电信 IPv4）的**镜像**。

内容与上游逐字节一致（仅首行加 `# mirrored from ...` 来源标记），定时拉取，上游更新即自动跟进。

## 产物

| 文件 | 条数 | 说明 |
|---|---|---|
| `best-cf-ip-scanned-top20.txt` | 20 | 分档版（向上包含） |
| `best-cf-ip-scanned-top50.txt` | 50 | |
| `best-cf-ip-scanned-top100.txt` | 100 | |
| `best-cf-ip-scanned-top200.txt` | 200 | |
| `best-cf-ip-scanned-top400.txt` | 400 | |

**每档都是向上包含的，挑一个用即可，多选只会重复。**

```
https://raw.githubusercontent.com/lll33lll/best-cf-ips/main/best-cf-ip-scanned-top20.txt
https://raw.githubusercontent.com/lll33lll/best-cf-ips/main/best-cf-ip-scanned-top50.txt
https://raw.githubusercontent.com/lll33lll/best-cf-ips/main/best-cf-ip-scanned-top100.txt
https://raw.githubusercontent.com/lll33lll/best-cf-ips/main/best-cf-ip-scanned-top200.txt
https://raw.githubusercontent.com/lll33lll/best-cf-ips/main/best-cf-ip-scanned-top400.txt
```

> 上游 2026-10-29 已取消「采集聚合优选 IP List」（`best-cf-ip-collected.txt`，因上游数据源产出不稳定），本镜像同步移除该文件。

## 格式

```
# mirrored from LancelotRar/best-cf-ips at 2026-11-29 09:33
# 20 best cf ips scanned at 2026-11-29 06:34
172.64.229.21:443#JP 🇯🇵
172.64.229.43:443#JP 🇯🇵
```

首行是镜像标记，第二行起是上游原样内容（上游在第二行标注自己的扫描时间）。

## 怎么用

### edgetunnel 自定义订阅

进 Cloudflare Worker 的 `/自定义订阅` 页面，把 URL **直接粘到 IP 输入框**（不要点「订阅接口」按钮）。支持填多个 List 链接。

### byJoey/cfnew

填到「优选 IP 来源 URL」框，只支持单个链接。

### Mihomo / Clash

按国家码过滤建策略组，`url-test` 只在同区域内浮动：

```yaml
proxy-groups:
  - name: "JP"
    type: url-test
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50
    filter: "JP"
    use: [订阅名]
```

## 关于 `#CC` 标签

**`#CC` 是「解析出口地区」，不是 IP 的物理位置。**

Cloudflare 是 anycast，同一个 IP 在不同地区解析出的落点不同。上游的标签来自**扫描机实测的落点地区**（调 CF 探针拿边缘机房三字码），反映的是「从扫描机看该 IP 的出口」，不是你本地的实际延迟 —— 本地跑起来可能落到别的机房、标 `#JP` 的在你这里未必最快。

## 维护

自动镜像，无需人工干预：

- `.github/workflows/update.yml` 每 5 小时检查一次（UTC 0/5/10/15/20 点 37 分；上游约每 6 小时更新一次，GitHub 定时任务偶有延迟/跳过）
- `mirror.py` 拉取上游 5 个分档文件，与原内容比对，有变化才提交
- 手动触发：Actions → `Mirror Best CF IPs` → Run workflow

上游：[LancelotRar/best-cf-ips](https://github.com/LancelotRar/best-cf-ips)

## 许可

镜像内容版权归上游所有。本项目代码（mirror.py）MIT。
