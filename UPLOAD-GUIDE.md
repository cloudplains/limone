# 上传到 GitHub 并启用自动生成订阅 —— 操作指引

> 目标仓库：你自己的 fork（例如 `https://github.com/<你的用户名>/iptv-api`）
> 本机已就绪：本地仓库已 `git init` 并完成首次提交（315 个文件，分支 `main`）

---

## 为什么不用「本地直接推」

本机到 GitHub 的直连很不稳定（之前 `git clone` 跑 10 分钟后被重置）。
而 **Fork 是 GitHub 服务器端复制**，秒级完成、零上传。
本地相对官方 v3.1.0 **只改了 3 个配置文件**，所以只需在网页上替换这 3 个文件即可，
完全不用传 57MB 的整个仓库。

---

## 第 0 步：确认只有 3 个文件需要替换

| 文件 | 大小 | 说明 |
|---|---|---|
| `config/subscribe.txt` | 1.1 KB | 你清理后的 14 个可用订阅源 |
| `config/demo.txt` | 6.7 KB | 你保留的 331 行频道模板 |
| `config/blacklist.txt` | 369 B | 你保留的黑名单 |

其余文件与官方 v3.1.0 完全一致（时间戳都是 `2026-10-14 09:21:34`）。

---

## 第 1 步：Fork 官方仓库（服务器端复制，很快）

1. 打开 https://github.com/Guovin/iptv-api
2. 右上角点 **Fork**
3. Owner 选你自己，仓库名保持 `iptv-api`（也可以改名）
4. **取消勾选** "Copy the `main` branch only"（若出现），或保持默认
5. 点 **Create fork**

等几秒，页面跳到 `https://github.com/<你的用户名>/iptv-api` 就成功了。

---

## 第 2 步：启用 Fork 里的工作流（关键，容易漏）

Fork 仓库默认**禁用**所有 Actions。

1. 进入你 fork 的仓库 → 顶部 **Actions** 标签
2. 会看到提示 "Workflows aren't being run on this fork"
3. 点 **I understand my workflows, go ahead and enable them**

> 不做这一步，后面第 4 步会找不到 `Generate playlist manually` 这个工作流。

---

## 第 3 步：替换 3 个配置文件

逐个文件用「网页编辑 + 粘贴」的方式，最快也最稳。

对每个文件重复：

1. 在你 fork 的仓库里点开该文件，例如 `config/subscribe.txt`
2. 点右上角的 **铅笔图标**（Edit this file）
3. 全选（Ctrl+A）→ 删除
4. 打开本机 `F:\WPS Cloud\WPSDrive\27050156\WPS云盘\DSH\jnsj-master\config\subscribe.txt`，
   全选复制 → 粘贴到网页编辑器
5. 页面下方 **Commit changes** → 直接提交到 `main`

三个文件都这样做：

- `config/subscribe.txt`
- `config/demo.txt`
- `config/blacklist.txt`

> 提交信息随便写，例如 `chore: update sources`。

---

## 第 4 步：开启 GitHub Pages

1. 仓库 → **Settings**（顶部标签）
2. 左侧栏 → **Pages**
3. **Build and deployment → Source** 选 **GitHub Actions**
   （不要选 "Deploy from a branch"）
4. 不需要保存按钮，选完即生效

---

## 第 5 步：手动运行工作流生成订阅

1. 仓库 → **Actions** → 左侧选 **Generate playlist manually**
2. 右侧 **Run workflow** → 分支选 `main` → 绿色 **Run workflow**
3. 等待运行（首次约 10–30 分钟，取决于源响应速度）

> ⚠️ 这个工作流**只能手动触发**。官方明确禁止在 fork 里加 `on: schedule` 定时任务，
> 加了对账号有风险。需要定时更新请用 Docker / 命令行 / GUI。

---

## 第 6 步：拿到订阅地址

运行成功后：

- 打开 `https://<你的用户名>.github.io/iptv-api/` 查看结果页
- 直接可用的订阅链接：

```
https://<你的用户名>.github.io/iptv-api/result.txt
https://<你的用户名>.github.io/iptv-api/result.m3u
```

> 首次部署 Pages 需要 1–2 分钟生效，若 404 稍等再试。
> 每次运行的完整结果也会在这个仓库的 **Releases** 里（预发布版）。

---

## 备选方案：本地直接推（网络好时可用）

如果哪天 GitHub 直连变快，在 `F:\WPS Cloud\WPSDrive\27050156\WPS云盘\DSH\jnsj-master` 里执行：

```powershell
git remote add origin https://github.com/<你的用户名>/iptv-api.git
git push -u origin main --force
```

> `--force` 会覆盖 fork 的 `main`，前提是你的本地树就是想要的最终状态。
> 上传量约 45–57 MB，网络不稳时容易中断，可重试（git 会断点续传 pack 之外要重来）。

---

## 常见问题

**Q：Actions 跑失败了怎么办？**
点进失败的那次运行，看 `Generate playlist results` 步骤的日志。
最常见原因是订阅源全部超时。你的 `subscribe.txt` 已经清理过，一般不回。

**Q：想要自己的域名？**
Settings → Pages → Custom domain（需要 DNS 配 CNAME）。

**Q：想改端口/推流/测速参数？**
改 `config/config.ini` 后重新 Run workflow。常用项：
- `open_rtmp`：Actions 里会自动关闭，不用管
- `cdn_url`：填 `https://gh-proxy.com/` 可让 GitHub 源走镜像
- `speed_test_timeout`：调小可加快

**Q：fork 之后想同步官方更新？**
仓库首页点 **Sync fork** → **Update branch**。
注意：同步会覆盖你的 `config/` 改动，需要重新替换一次。
