# malkuth114514.github.io

kiii 的链接索引站 · 纯静态、零依赖、零构建，手写 HTML/CSS/JS。

线上：https://malkuth.是.gay （punycode：`malkuth.xn--0iv.gay`）

> 自定义域名由仓库根目录的 `CNAME` 文件声明，值为 punycode 形式。
> 旧的 `malkuth114514.github.io` 会自动 301 跳转到新域名。

## 结构

```
index.html                     链接索引首页，数据从 data/links.json 渲染
manage.html                    独立管理页（审核 Issue / 编辑链接 / 提交），noindex
assets/style.css               共享样式（工业风：等宽字体 + 细网格 + 酸性绿）
data/links.json                链接数据
tools/index.html               工具列表
tools/json.html                JSON 格式化 / 压缩 / 校验
tools/base64.html              Base64 编解码（UTF-8 / URL-safe）
tools/timestamp.html           时间戳转换
tools/password.html            密码生成（crypto 随机源）
.github/ISSUE_TEMPLATE/link.yml  访客投稿表单
```

## 链接投稿流程

1. 访客点首页「提交链接」，跳到 `issues/new?template=link.yml`，填写后提交
2. 站长打开 `/manage.html`，填入 token，左侧「待审核」会列出 open issues
3. 点「采纳」把链接并入列表 → 点「提交到 GitHub」写入 `data/links.json`
4. 提交成功后，被采纳的 issue 自动关闭，Pages 约 1 分钟后更新

## 管理页

访问 `/manage.html`，需要 GitHub fine-grained token：

- 仓库：`malkuth114514/malkuth114514.github.io`
- 权限：`Contents: Read and write` + `Issues: Read and write`

Token 只存本机 `localStorage`，可用「忘记」清除。管理页有 `noindex`，尚未从任何页面链接过去。

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

不要用 `file://` 打开，`fetch('data/links.json')` 会被 CORS 拦住。
