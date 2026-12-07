# malkuth114514.github.io

7714链接资源站的链接索引 · 纯静态、零依赖、零构建，手写 HTML/CSS/JS。

线上：https://malkuth.是.gay （punycode：`malkuth.xn--0iv.gay`）

> 自定义域名由仓库根目录的 `CNAME` 文件声明，值为 punycode 形式。
> 旧的 `malkuth114514.github.io` 会自动 301 跳转到新域名。

## 结构

```
index.html                     链接索引首页（分类 / 搜索 / 置顶 / 每 50 条一组）
submit.html                    提交说明页（GitHub Issue 或邮箱）
assets/style.css               共享样式（工业风，支持深/浅色）
data/links.json                链接数据、分类、置顶、受理状态
.github/ISSUE_TEMPLATE/link.yml  访客投稿表单
```

> 发布页不在仓库里，见「发布」一节。

## 链接投稿流程

1. 访客点首页「提交链接」，跳到 `issues/new?template=link.yml`，填写后提交
2. 站长打开本机 `admin-local.html`，点「从 Issue 导入」在弹窗里勾选，导入后该 Issue 自动关闭
3. 点「发布到 GitHub」写入 `data/links.json`
4. Pages 约 1 分钟后更新

## 发布

发布页只在本地，不进仓库：工作区根目录的 `admin-local.html`，双击用浏览器打开。

页面不在公网，访客访问不到；即使有人拿到文件，没有 token 也无法写入。

首次使用填 GitHub fine-grained token，连接后会读取线上 `data/links.json`。

### Token 权限

| 用途 | 需要的权限 |
|---|---|
| 读取 / 写入 `data/links.json` | `Repository permissions → Contents: Read and write` |
| 「从 Issue 导入」拉取投稿 | `Repository permissions → Issues: Read` |

`Repository access` 必须勾上 `malkuth114514.github.io` 这一个仓库。
权限没给够时 GitHub 返回 `Resource not accessible by personal access token`。

Token 只存本机 localStorage，可随时用「忘记」清除。

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

不要用 `file://` 打开，`fetch('data/links.json')` 会被 CORS 拦住。
