# H5邀请函部署指南

本文档详细介绍如何将H5邀请函部署到各种平台，包括免费和付费选项。

## 🚀 快速部署（推荐新手）

### 1. Vercel（免费，推荐）

**优势：**
- 完全免费
- 自动HTTPS
- 全球CDN
- 自动部署
- 支持自定义域名

**步骤：**

1. **注册账号**
   - 访问 [vercel.com](https://vercel.com)
   - 使用GitHub/GitLab/Bitbucket账号登录

2. **上传代码**
   ```bash
   # 方法1：使用Git（推荐）
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/你的用户名/你的仓库名.git
   git push -u origin main
   
   # 方法2：直接拖拽文件夹到Vercel网站
   ```

3. **部署设置**
   - 在Vercel控制台点击"New Project"
   - 选择你的Git仓库
   - 设置根目录为 `h5`
   - 点击"Deploy"

4. **访问网站**
   - 部署完成后会得到一个 `.vercel.app` 域名
   - 例如：`https://your-project.vercel.app`

### 2. Netlify（免费）

**优势：**
- 免费额度充足
- 拖拽部署
- 表单处理
- 函数支持

**步骤：**

1. **注册账号**
   - 访问 [netlify.com](https://netlify.com)
   - 注册账号

2. **部署方式**
   
   **方法1：拖拽部署**
   - 将整个 `h5` 文件夹拖拽到Netlify部署页面
   - 等待部署完成
   
   **方法2：Git部署**
   - 连接GitHub仓库
   - 设置构建目录为 `h5`
   - 自动部署

3. **自定义域名**
   - 在Site settings中设置自定义域名
   - 配置DNS记录

### 3. GitHub Pages（免费）

**优势：**
- 完全免费
- 与GitHub集成
- 简单易用

**步骤：**

1. **创建仓库**
   ```bash
   # 创建新仓库并上传代码
   git init
   git add .
   git commit -m "Add H5 invitation"
   git branch -M main
   git remote add origin https://github.com/你的用户名/invitation-h5.git
   git push -u origin main
   ```

2. **启用Pages**
   - 进入仓库设置页面
   - 找到"Pages"选项
   - 选择"Deploy from a branch"
   - 选择"main"分支和"/ (root)"文件夹
   - 保存设置

3. **访问网站**
   - 网址格式：`https://你的用户名.github.io/invitation-h5/h5/`

## 💰 付费部署（更好性能）

### 1. 阿里云（国内推荐）

**优势：**
- 国内访问速度快
- 完整的云服务生态
- 支持备案

**步骤：**

1. **购买服务器**
   - 登录阿里云控制台
   - 购买ECS云服务器（最低配置即可）
   - 选择操作系统（推荐Ubuntu 20.04）

2. **安装Web服务器**
   ```bash
   # 连接服务器
   ssh root@你的服务器IP
   
   # 更新系统
   apt update && apt upgrade -y
   
   # 安装Nginx
   apt install nginx -y
   
   # 启动Nginx
   systemctl start nginx
   systemctl enable nginx
   ```

3. **上传文件**
   ```bash
   # 使用scp上传文件
   scp -r h5/* root@你的服务器IP:/var/www/html/
   
   # 或使用FTP工具如FileZilla
   ```

4. **配置Nginx**
   ```bash
   # 编辑配置文件
   nano /etc/nginx/sites-available/default
   ```
   
   ```nginx
   server {
       listen 80;
       server_name 你的域名.com;
       root /var/www/html;
       index index.html;
       
       location / {
           try_files $uri $uri/ /index.html;
       }
       
       # 启用gzip压缩
       gzip on;
       gzip_vary on;
       gzip_min_length 1024;
       gzip_types text/css application/javascript image/svg+xml;
       
       # 设置缓存
       location ~* \.(css|js|png|jpg|jpeg|gif|svg|ico)$ {
           expires 1y;
           add_header Cache-Control "public, immutable";
       }
   }
   ```

5. **配置SSL证书**
   ```bash
   # 安装Certbot
   apt install certbot python3-certbot-nginx -y
   
   # 获取SSL证书
   certbot --nginx -d 你的域名.com
   ```

### 2. 腾讯云

**步骤类似阿里云：**

1. 购买云服务器CVM
2. 安装宝塔面板（可选，图形化管理）
   ```bash
   wget -O install.sh http://download.bt.cn/install/install-ubuntu_6.0.sh && sudo bash install.sh
   ```
3. 通过宝塔面板管理网站
4. 配置域名和SSL

### 3. 华为云

**特点：**
- 国内云服务商
- 价格相对便宜
- 适合企业用户

**部署步骤与阿里云类似**

## 🌐 CDN加速部署

### 1. 阿里云CDN

1. **开通CDN服务**
   - 登录阿里云控制台
   - 开通CDN服务

2. **添加加速域名**
   - 填写加速域名
   - 选择业务类型："图片小文件"
   - 设置源站信息

3. **配置缓存规则**
   ```
   .html     缓存时间：1小时
   .css,.js  缓存时间：1天
   .png,.jpg,.svg,.gif  缓存时间：30天
   ```

### 2. 腾讯云CDN

1. **开通CDN**
   - 登录腾讯云控制台
   - 开通内容分发网络CDN

2. **添加域名**
   - 填写加速域名
   - 配置源站
   - 选择加速区域

3. **配置缓存**
   - 设置缓存过期时间
   - 配置回源设置

## 📱 微信生态部署

### 1. 微信公众号

**步骤：**

1. **申请公众号**
   - 注册微信公众号
   - 完成认证（可选）

2. **设置菜单**
   - 在公众号后台设置自定义菜单
   - 菜单类型选择"跳转网页"
   - 填入H5页面URL

3. **配置JS安全域名**
   - 在公众号设置中添加JS接口安全域名
   - 上传验证文件

### 2. 小程序Web-view

**步骤：**

1. **创建小程序页面**
   ```xml
   <!-- pages/webview/webview.wxml -->
   <web-view src="{{webUrl}}"></web-view>
   ```

2. **配置业务域名**
   - 在小程序后台配置业务域名
   - 上传验证文件

3. **页面跳转**
   ```javascript
   // 跳转到web-view页面
   wx.navigateTo({
     url: '/pages/webview/webview?url=' + encodeURIComponent('https://你的域名.com')
   })
   ```

## 🔧 高级配置

### 1. 自定义域名配置

**DNS配置：**
```
类型    名称    值
A       @       你的服务器IP
A       www     你的服务器IP
CNAME   cdn     你的CDN域名
```

### 2. HTTPS配置

**Let's Encrypt免费证书：**
```bash
# 安装certbot
sudo apt install certbot python3-certbot-nginx

# 获取证书
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# 自动续期
sudo crontab -e
# 添加：0 12 * * * /usr/bin/certbot renew --quiet
```

### 3. 性能优化

**Nginx配置优化：**
```nginx
# 启用HTTP/2
listen 443 ssl http2;

# 启用OCSP Stapling
ssl_stapling on;
ssl_stapling_verify on;

# 安全头
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";

# 压缩配置
gzip on;
gzip_vary on;
gzip_comp_level 6;
gzip_types
    text/plain
    text/css
    text/xml
    text/javascript
    application/javascript
    application/xml+rss
    application/json;
```

## 📊 监控和分析

### 1. Google Analytics

```html
<!-- 在index.html的<head>中添加 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 2. 百度统计

```html
<script>
var _hmt = _hmt || [];
(function() {
  var hm = document.createElement("script");
  hm.src = "https://hm.baidu.com/hm.js?你的统计代码";
  var s = document.getElementsByTagName("script")[0]; 
  s.parentNode.insertBefore(hm, s);
})();
</script>
```

### 3. 错误监控

```javascript
// 添加到script.js中
window.addEventListener('error', function(e) {
    console.error('页面错误:', e.error);
    // 可以发送错误信息到监控服务
});

window.addEventListener('unhandledrejection', function(e) {
    console.error('未处理的Promise错误:', e.reason);
});
```

## 🛠️ 故障排除

### 常见问题

1. **图片不显示**
   - 检查图片路径
   - 确认使用HTTP服务器
   - 检查CORS设置

2. **分享功能失效**
   - 确认HTTPS环境
   - 检查Web Share API支持
   - 验证域名配置

3. **页面加载慢**
   - 启用CDN
   - 压缩资源文件
   - 优化图片大小

4. **移动端适配问题**
   - 检查viewport设置
   - 测试不同设备
   - 调整CSS媒体查询

### 调试工具

```javascript
// 添加调试信息
console.log('页面加载完成');
console.log('用户代理:', navigator.userAgent);
console.log('屏幕尺寸:', window.screen.width + 'x' + window.screen.height);
```

## 📞 技术支持

如果在部署过程中遇到问题：

1. 检查浏览器控制台错误
2. 验证网络连接
3. 确认服务器配置
4. 查看服务器日志

**常用命令：**
```bash
# 查看Nginx日志
sudo tail -f /var/log/nginx/error.log

# 检查端口占用
sudo netstat -tlnp | grep :80

# 测试网站连通性
curl -I http://你的域名.com
```

部署成功后，你的H5邀请函就可以在全世界范围内访问了！