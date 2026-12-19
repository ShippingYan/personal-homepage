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

## 四、上线前需要替换的占位信息

1. `_config.yml` 中 `url`：改为你的博客子域名，如 `https://blog.example.com`；
2. 站点 `title / subtitle / author / description`：改为真实名称与简介；
3. `_config.next.yml` 中 `social`：GitHub、邮箱改为真实链接；
4. `source/about/index.md`：替换个人介绍；
5. `source/index.html`：主页头像字、简介、标签、联系方式按需修改；
6. 文章 `source/_posts/hello-world.md` 为示例，正式发布前删除或替换。

## 五、部署思路（Vercel）

1. 将本工程推送到 GitHub 仓库；
2. Vercel 导入仓库，构建命令 `hexo generate`，输出目录 `public`；
3. 绑定域名：根域名指向主页，博客通过子路径 `/blog/` 访问；
4. 阿里云 DNS 按后续对照表添加解析记录。

## 六、已启用功能

- 框架：Hexo 7 + NexT 主题（Gemini 方案，浅色卡片风，对齐 windliang.wang）；
- 分类 / 标签 / 归档 / 相册页面；
- 站内本地搜索（searchdb）；
- RSS 订阅（atom.xml）；
- 代码高亮、文章目录、响应式布局。
