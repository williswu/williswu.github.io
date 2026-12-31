---
name: safe-deploy
description: 安全部署苏州澹宸官网（williswu.github.io）到 GitHub Pages 与 hwc-flexus:/var/www/szdanchen/，防止误删服务器上未入库的 store.html、checkout.html 与 dl/ 目录。
---

# 官网安全部署规范

## 1. 本地提交
在 `/Users/weiwu/williswu.github.io` 修改完成后，先检查 `git diff` 确认无个人隐私信息（个人邮箱、详细门牌地址、密钥）泄露，然后 `git add && git commit && git push`。

## 2. 同步至 hwc-flexus（严禁无排除参数的 `--delete`）
服务器 `/var/www/szdanchen/` 上存在未纳入 Git 的生产文件（`store.html`、`checkout.html`、`dl/`），同步时**必须**带上排除参数：

```bash
rsync -avz --delete \
  --exclude='.git/' \
  --exclude='store.html' \
  --exclude='checkout.html' \
  --exclude='dl/' \
  /Users/weiwu/williswu.github.io/ hwc-flexus:/var/www/szdanchen/
```

## 3. 上线后必跑静态门禁
部署完成后必须验证全线返回 `HTTP/2 200`：
- `https://www.szdanchen.cn/`
- `https://www.szdanchen.cn/privacy/`
- `https://www.szdanchen.cn/support/`
- `https://www.szdanchen.cn/store.html`
- `https://www.szdanchen.cn/dl/tidyport/install.sh`
