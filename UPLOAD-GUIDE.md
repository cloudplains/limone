# Limone 部署说明

仓库：https://github.com/cloudplains/limone ｜ 分支：`main`

## 订阅地址

```
https://cloudplains.github.io/limone/result.txt
https://cloudplains.github.io/limone/result.m3u
https://cloudplains.github.io/limone/          # 结果预览 / 下载页
```

## 运行方式

- **自动**：每周一 06:00（北京时间）由 GitHub Actions 运行；
- **手动**：仓库 → Actions → `Generate playlist` → Run workflow。

流水线只有两个 job：`generate`（生成订阅）→ `deploy-pages`（发布 Pages）。
结果只发布到 Pages，不提交回 Git，也不再生成 Release。

## 目录结构

```
limone
├── .github/workflows/main.yml   工作流
├── config/                      频道模板、订阅源、黑白名单、运行参数
├── scripts/publish_results.py   结果发布
├── service/                     结果页面服务
├── updates/                     订阅源抓取
├── utils/                       核心工具（含 IP 归属地库）
├── static/images/favicon.svg    Pages 站点图标
├── main.py                      入口
└── version.json                 版本信息
```

## 修改配置

```powershell
cd "F:\WPS Cloud\WPSDrive\27050156\WPS云盘\DSH\jnsj-master"
git add -A
git commit -m "chore: update config"
git push origin main
```

推送走 SSH:443（`~/.ssh/config` 已把 `github.com` 映射到 `ssh.github.com:443`，
因为本机直连 `github.com:443` 会被重置），`git@github.com:` 地址可直接用。

### 常用可调项（`config/config.ini`）

| 配置 | 说明 |
|---|---|
| `cdn_url` | 填 `https://gh-proxy.com/` 可让 GitHub 源走镜像加速 |
| `speed_test_timeout` | 单接口测速超时，默认 10 秒 |
| `output_urls_limit` | 每频道导出接口数，默认 5 |
| `min_resolution` | 最低分辨率，默认 1280x720 |
| `open_rtmp` | Actions 里自动关闭，无需关心 |

## 故障排查

**工作流失败**：点进失败的那次运行，展开红色步骤看日志。
最常见是订阅源超时——把 `cdn_url` 配上镜像再重跑。

**Pages 404**：确认 Settings → Pages 的 Source 是 `GitHub Actions`，
且 `deploy-pages` job 是绿的；首次部署后等 1–2 分钟。

**本地推不上去**：先确认 SSH 通——`ssh -T git@github.com` 应返回
`Hi cloudplains!`。不通就检查 `~/.ssh/config` 的 443 映射。

## 说明

本项目基于开源项目二次开发，遵循 GNU AGPL-3.0 许可证（见 `LICENSE`）。
`config/subscribe.txt` 中仍保留了一个来自公开仓库的订阅源，属正常数据来源。
