# 个人博客工程说明（Hexo + NexT）

本目录是一个已搭好的 Hexo 静态博客，含一个根域名个人主页入口页 + 挂载在 `/blog/` 下的博客。

## 一、目录结构

```
blog/
├── _config.yml          # 站点主配置（标题、域名、路径、搜索、RSS）
├── _config.next.yml      # NexT 主题配置（方案、菜单、社交、搜索、RSS）
├── source/
│   ├── index.html        # 根域名个人主页（清新自然风，静态 HTML，含 01–05 区块）
│   ├── _posts/           # 博客文章（Markdown）
│   ├── about/            # 关于页
│   ├── tags/             # 标签页
│   ├── categories/       # 分类页
│   ├── archives/         # 归档页
│   ├── gallery/          # 摄影集页
│   └── images/          # 图片资源
├── themes / node_modules  # 主题与依赖
└── public/               # 构建产物（hexo generate 后生成）
```

## 二、访问路径（本地预览）

- 个人主页：`http://localhost:4000/`
- 博客列表：`http://localhost:4000/blog/`
- 关于 / 标签 / 分类 / 归档 / 相册：根路径下对应页面
- RSS：`/blog/atom.xml`
- 站内搜索数据：`/search.xml`

## 三、常用命令

在本目录执行：

```bash
hexo server      # 本地预览（默认 4000 端口）
hexo generate    # 生成静态文件到 public/
hexo clean       # 清除缓存与 public/
hexo new "文章标题"   # 新建一篇文章
```

## 四、站点信息（已配置）

- 站名：ShippingYan 的空间；署名/作者：ShippingYan
- 域名：https://shippingyan.com（根域为主页，博客在 `/blog/` 子路径）
- 邮箱：shippingyan@gmail.com；GitHub：https://github.com/ShippingYan
- 示例文章 `source/_posts/hello-world.md` 正式发布前可删除或替换。

## 五、部署（GitHub + Vercel）

- GitHub 仓库：https://github.com/ShippingYan/personal-homepage（分支 `main`）
- Vercel 项目：`personal-homepage`；构建命令 `npm run build`（hexo generate），输出目录 `public`
- 正式域名：https://shippingyan.com （www 同名可访问）；临时地址：https://personal-homepage-lake-kappa.vercel.app
- Git 自动部署已连通：`ShippingYan/personal-homepage`（main）已连接 Vercel 项目，每次 push 到 main 自动触发生产构建；本地手动部署可执行 `vercel --prod`（需先 `vercel login`）

### 阿里云万网 DNS 解析对照（shippingyan.com）

| 记录类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| A | `@` | 216.198.79.1 |
| A | `@` | 64.29.17.1 |
| CNAME | `www` | 0d2664e796eeb0c9.vercel-dns-017.com. |

> 若已有停放用的 `@` A 记录或 `www` 记录，先删除再添加；解析生效后 Vercel 自动签发 HTTPS 证书。
> GitHub 仓库与 Vercel 已在项目面板 Git 中连通，push main 即自动部署。

## 六、已启用功能

- 框架：Hexo 7 + NexT 主题（Gemini 方案，浅色卡片风，对齐 windliang.wang）；
- 分类 / 标签 / 归档 / 相册页面；
- 站内本地搜索（searchdb）；
- RSS 订阅（atom.xml）；
- 代码高亮、文章目录、响应式布局。
