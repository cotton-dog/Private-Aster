收藏站 PWA 使用说明
====================

【重要限制】
PWA 无法通过直接双击 index.html (file://) 安装，浏览器出于安全限制，
必须在 HTTPS 网址 或 http://localhost 环境下才会触发安装与离线缓存。

【快速部署方式（任选其一）】
1. Cloudflare Pages / Vercel / Netlify（最省事，免费 HTTPS）：
   把解压后的整个文件夹直接拖进 Cloudflare Pages 或 Netlify Drop，
   拿到 https 链接后，在手机或电脑浏览器打开即可「安装到桌面 / 添加到主屏幕」。

2. GitHub Pages：
   新建仓库上传这几个文件 -> Settings -> Pages 开启即可。
   * 注意：页面代码是公开的，但你存的 API 密钥和密码只保存在你自己设备的浏览器本地，
     不会上传到服务器。千万不要把「导出备份」的 JSON 文件传进公开仓库！

3. 本机局域网/本地运行：
   在解压目录打开终端运行：python3 -m http.server 8080
   然后浏览器访问 http://localhost:8080 即可安装。
