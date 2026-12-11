# Limone

每周自动聚合 IPTV 直播源，经过测速与筛选后生成可订阅列表，并发布到 GitHub Pages。

## 订阅地址

```
https://cloudplains.github.io/limone/result.txt
https://cloudplains.github.io/limone/result.m3u
```

结果预览与下载页面：<https://cloudplains.github.io/limone/>

## 它是做什么的

1. 读取 `config/demo.txt` 里的频道模板，确定要收集哪些频道；
2. 从 `config/subscribe.txt` 的订阅源抓取候选接口；
3. 按配置做协议、归属地、速率、分辨率等过滤，并测速排序；
4. 生成 `result.txt` / `result.m3u`，发布到 GitHub Pages。

## 配置

| 文件 | 作用 |
|---|---|
| `config/demo.txt` | 频道模板，`分类,#genre#` 后面跟频道名 |
| `config/subscribe.txt` | 订阅源列表，每行一个地址 |
| `config/local.txt` | 本地源，格式 `频道名,接口地址` |
| `config/whitelist.txt` | 接口白名单，命中的接口不测速、排在最前 |
| `config/blacklist.txt` | 接口黑名单，按关键字拦截 |
| `config/epg.txt` | EPG 节目单地址 |
| `config/config.ini` | 全部运行参数（测速、过滤、服务、语言等） |

## 运行方式

**自动**：GitHub Actions 每周一 06:00（北京时间）运行一次。

**手动**：仓库 → Actions → `Generate playlist` → Run workflow。

**本地**：

```bash
pipenv install
pipenv run dev
```

## 目录结构

```
limone
├── .github/workflows/main.yml   工作流（生成 + 发布 Pages）
├── config/                      频道模板与数据源
├── scripts/publish_results.py   结果发布
├── service/                     结果页面服务
├── updates/                     订阅源抓取
├── utils/                       核心工具
├── main.py                      入口
└── version.json                 版本信息
```

## 许可

本项目基于开源项目二次开发，遵循 GNU AGPL-3.0 许可证，详见 [LICENSE](./LICENSE)。
