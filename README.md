# malkuth114514.github.io

kiii 的个人站点 · 纯静态、零依赖、零构建，手写 HTML/CSS/JS。

线上：https://malkuth.是.gay （punycode：`malkuth.xn--0iv.gay`）

> 自定义域名由仓库根目录的 `CNAME` 文件声明，值为 punycode 形式。
> 旧的 `malkuth114514.github.io` 会自动 301 跳转到新域名。

## 结构

```
index.html            首页（索引 / 工具 / 关于），卡片数据从 data/site.json 渲染
admin.html            内容管理页（浏览器内编辑 + 通过 GitHub API 提交）
assets/style.css      共享样式（工业风：等宽字体 + 细网格 + 酸性绿）
data/site.json        站点内容（名字、简介、项目列表）
tools/index.html      工具列表
tools/json.html       JSON 格式化 / 压缩 / 校验
tools/base64.html     Base64 编解码（UTF-8 / URL-safe）
tools/timestamp.html  时间戳转换
tools/password.html   密码生成（crypto 随机源）
```

## 改内容

**方式一：管理页（推荐）**

打开 `/admin.html`，填一个 GitHub fine-grained token（仅该仓库 `Contents: Read and write`），
读取线上内容 → 表单编辑 → 提交。Token 只存本机 localStorage。

**方式二：直接改文件**

改 `data/site.json` 或 `index.html`，提交推送即可。

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

不要用 `file://` 打开，`fetch('data/site.json')` 会被 CORS 拦住。
