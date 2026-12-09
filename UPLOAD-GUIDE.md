# limone 部署状态与后续操作

仓库：https://github.com/cloudplains/limone
分支：`main`
代码基线：IPTV-API v3.1.0（Guovin/iptv-api），已裁剪为 Actions 生成订阅所需的最小集合
（已删除：docs、desktop_ui、tkinter_ui、tests、Docker 相关文件、
nginx-rtmp-win32 运行时、README_en、上游 .github 杂项；
保留了 39MB 的 IP 归属地库——`utils/channel.py` 导入时即加载，删了工作流会崩；
`static/images/` 只保留了 5 个文件：favicon.svg 是 `scripts/publish_results.py`
生成 Pages 站点时的必需项，logo.svg / qrcode.jpg / alipay.jpg / appreciate.jpg 供 README 显示）

---

## 已完成

- [x] 本地仓库初始化并分 4 段提交（便于断点续推）
- [x] 推送方式改用 `ssh.github.com:443`（本机 `github.com:443` 被重置，HTTPS 推不通）
- [x] 4 段全部推送成功，远端与本地 SHA 一致（`d6042d1`）
- [x] 7 个工作流已识别且为 `active`（新仓库默认启用 Actions，无需手动开启）
- [x] `config/subscribe.txt` 远端已确认是清理后的 14 个可用源

## 待你操作的两步

### 1. 开启 GitHub Pages

仓库 → **Settings** → 左侧 **Pages** →
**Build and deployment → Source** 选 **GitHub Actions**

（不要选 "Deploy from a branch"；选完立即生效，没有保存按钮）

### 2. 手动运行工作流

仓库 → **Actions** → 左侧 **Generate playlist manually** →
右侧 **Run workflow** → 分支 `main` → 绿色按钮

首次约 10–30 分钟。运行日志里能看到订阅源抓取、测速、写入各阶段。

---

## 运行成功后的订阅地址

```
https://cloudplains.github.io/limone/result.txt
https://cloudplains.github.io/limone/result.m3u
https://cloudplains.github.io/limone/          # 结果预览页
```

Pages 首次部署后需 1–2 分钟生效。每次运行的完整结果（含日志）也会发布到本仓库的 **Releases** 里（预发布版）。

---

## 重要限制

**只能手动运行，不要加定时任务。**
`.github/workflows/main.yml` 开头明确禁止在仓库里加 `on: schedule`——上游对此有风控。
需要定时更新请用 Docker / 命令行 / GUI 在本机跑。

---

## 后续修改配置

改完本地 `config/` 后推送：

```powershell
cd "F:\WPS Cloud\WPSDrive\27050156\WPS云盘\DSH\jnsj-master"
git add -A
git commit -m "chore: update config"
git push origin main
```

推送走 SSH:443（`~/.ssh/config` 已配 `github.com` → `ssh.github.com:443`），
所以 `git@github.com:` 形式的地址可以直接用。

### 常用可调项（config/config.ini）

| 配置 | 建议 |
|---|---|
| `cdn_url` | 填 `https://gh-proxy.com/`，让 GitHub 源走镜像加速 |
| `speed_test_timeout` | 默认 10 秒，调小可加快整体耗时 |
| `open_rtmp` | Actions 里会自动关闭，无需改 |
| `output_urls_limit` | 每频道导出接口数，默认 5 |
| `min_resolution` | 最低分辨率，默认 1280x720 |

---

## 故障排查

**工作流失败**
点进失败的那次运行 → 展开红色步骤看日志。最常见是订阅源超时；
可把 `config/config.ini` 的 `cdn_url` 配成镜像后重跑。

**Pages 404**
确认 Settings → Pages 的 Source 是 `GitHub Actions`，且 `deploy-pages` 那个 job 是绿的；再等 1–2 分钟。

**本地推不上去**
先确认 SSH 通：`ssh -T git@github.com`，应返回 `Hi cloudplains!`。
若不通，检查 `~/.ssh/config` 里的 443 映射是否还在。
