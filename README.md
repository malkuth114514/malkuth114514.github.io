# malkuth114514.github.io

kiii 的链接索引站 · 纯静态、零依赖、零构建，手写 HTML/CSS/JS。

线上：https://malkuth.是.gay （punycode：`malkuth.xn--0iv.gay`）

> 自定义域名由仓库根目录的 `CNAME` 文件声明，值为 punycode 形式。
> 旧的 `malkuth114514.github.io` 会自动 301 跳转到新域名。

## 结构

```
index.html                     链接索引首页，数据从 data/links.json 渲染
assets/style.css               共享样式（工业风：等宽字体 + 细网格 + 酸性绿）
data/links.json                链接数据
.github/ISSUE_TEMPLATE/link.yml  访客投稿表单
```

> 管理页不在本仓库，见下一节。

## 链接投稿流程

1. 访客点首页「提交链接」，跳到 `issues/new?template=link.yml`，填写后提交
2. 站长打开 `/manage.html`，在「已发布」容器里新增或编辑条目（右上角有「投稿 Issues」入口可对照）
3. 点「发布到 GitHub」写入 `data/links.json`
4. Pages 约 1 分钟后更新

## 管理（不进仓库）

管理页只保存在本机工作区，它的上一级目录：`../admin-local.html`。

双击用浏览器打开即可，通过 GitHub API 直接读写 `data/links.json`，改完点「发布到 GitHub」。

- 需要 fine-grained token，权限只有 `Contents: Read and write`，且只授权这一个仓库
- Token 存在本机浏览器 localStorage，可随时用「忘记」清除
- 页面不在公网，访客访问不到，因此不存在管理界面暴露、也没有任何人能通过网页写入
- 即使 token 泄露，影响范围也只是这一个仓库的内容文件，改动仍会留痕在 commit 历史里

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

不要用 `file://` 打开，`fetch('data/links.json')` 会被 CORS 拦住。
