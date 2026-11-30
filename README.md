# 设计小屋

个人设计作品展示网站，风格温馨可爱。主页是卡片墙，点开卡片可查看四个部分：项目描述、当时的心路历程、代码地址、注解。支持登录、增删项目、编辑内容、上传图片、拖拽排序。

## 文件说明

- `index.html` — 网站主页（HTML/CSS/JS 全在一个文件里，无需构建）
- `seed-data.js` — 初始项目数据（文字 + 图片 base64）

## 部署到 Cloudflare Pages

1. 在 GitHub 新建一个仓库（比如 `design-house`），把本目录的两个文件上传上去
2. 打开 https://dash.cloudflare.com/ → Workers & Pages → 创建 → Pages → 连接 Git
3. 选择 GitHub 仓库 `design-house`
4. 构建设置：
   - 框架预设：**无 / None**
   - 构建命令：**留空**
   - 构建输出目录：**留空**（或填 `/`，表示根目录）
5. 点保存并部署，完成后得到 `https://design-house.pages.dev` 这样的网址
6. 域名买好后：项目 → 设置 → 自定义域 → 添加你的域名，并按提示配置 DNS

## 登录

账号：`mingchaowang`  密码：`1028wmcc`

## 数据说明

网站数据存在**访问者浏览器的 localStorage** 里，不依赖后端数据库。

- 第一次打开：显示 `seed-data.js` 中的初始内容（当前 4 个项目）
- 登录后编辑：改动保存在你自己的浏览器，别人看到的仍是初始内容
- **让所有人看到你的更新**：登录后点「导出数据」下载新的 `seed-data.js`，用它替换仓库里的同名文件并推送到 GitHub，Cloudflare Pages 会自动重新部署

## 本地预览

直接双击 `index.html` 即可，或在本目录运行：

```bash
python3 -m http.server 8000
```

然后访问 http://localhost:8000
