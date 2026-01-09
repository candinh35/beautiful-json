# Hướng dẫn Triển khai Website

## Các phương án triển khai miễn phí

### 1. GitHub Pages (Khuyến nghị - Dễ nhất)

**Ưu điểm:**
- Miễn phí hoàn toàn
- Tự động deploy khi push code
- HTTPS tự động
- Tên miền tùy chỉnh được hỗ trợ

**Cách làm:**
1. Tạo repository trên GitHub
2. Upload tất cả files lên repository
3. Vào Settings > Pages
4. Chọn branch `main` và folder `/ (root)`
5. Click Save
6. Website sẽ có URL: `https://username.github.io/repository-name`

**Lưu ý:** 
- Cần đổi tên file `index.html` thành `index.html` (đã đúng)
- Cập nhật `sitemap.xml` và `robots.txt` với URL mới

### 2. Netlify

**Ưu điểm:**
- Miễn phí
- Deploy tự động từ GitHub
- HTTPS tự động
- CDN toàn cầu

**Cách làm:**
1. Đăng ký tại https://www.netlify.com/
2. Kéo thả thư mục `project_tool` vào Netlify Drop
3. Hoặc kết nối GitHub repository
4. Website sẽ có URL: `https://random-name.netlify.app`

### 3. Vercel

**Ưu điểm:**
- Miễn phí
- Deploy nhanh
- Tốc độ cao

**Cách làm:**
```bash
npm i -g vercel
cd project_tool
vercel
```
Hoặc kết nối GitHub repository qua web interface.

### 4. Cloudflare Pages

**Ưu điểm:**
- Miễn phí
- CDN mạnh
- Tốc độ cao

**Cách làm:**
1. Đăng ký Cloudflare
2. Vào Pages > Create a project
3. Kết nối GitHub repository
4. Deploy

### 5. Firebase Hosting

**Ưu điểm:**
- Miễn phí (có giới hạn)
- Tốc độ cao
- Dễ quản lý

**Cách làm:**
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

## Triển khai lên Server riêng

### VPS/Shared Hosting

1. **Upload files:**
   - Sử dụng FTP/SFTP (FileZilla, WinSCP)
   - Hoặc SSH: `scp -r project_tool/* user@server:/var/www/html/`

2. **Cấu hình web server:**

**Apache (.htaccess):**
```apache
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

**Nginx:**
```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## Cấu hình Domain

### GitHub Pages
1. Vào repository Settings > Pages
2. Nhập custom domain
3. Thêm CNAME record trong DNS:
   - Type: CNAME
   - Name: @ hoặc www
   - Value: username.github.io

### Netlify
1. Vào Site settings > Domain management
2. Add custom domain
3. Làm theo hướng dẫn DNS

## Checklist trước khi deploy

- [ ] Đã thay thế `YOUR_PUBLISHER_ID` trong `index.html`
- [ ] Đã thay thế `YOUR_AD_SLOT_*` trong `index.html`
- [ ] Đã cập nhật `sitemap.xml` với URL thực
- [ ] Đã cập nhật `robots.txt` với URL thực
- [ ] Đã test tất cả các tools hoạt động đúng
- [ ] Đã test responsive trên mobile
- [ ] Đã kiểm tra không có lỗi console

## Sau khi deploy

1. **Submit sitemap lên Google Search Console:**
   - Đăng ký tại https://search.google.com/search-console
   - Thêm property (website)
   - Submit sitemap: `https://yourdomain.com/sitemap.xml`

2. **Kiểm tra AdSense:**
   - Đợi 24-48 giờ
   - Vào AdSense dashboard xem có impressions không

3. **Monitor performance:**
   - Google Analytics (nếu có)
   - AdSense dashboard
   - Server logs

## Tối ưu Performance

1. **Minify HTML/CSS/JS** (nếu cần)
2. **Enable Gzip compression** trên server
3. **Use CDN** cho static assets (nếu có)
4. **Optimize images** (nếu thêm images sau)

## Bảo mật

1. **HTTPS:** Đảm bảo website chạy HTTPS (hầu hết hosting miễn phí đã có)
2. **Security headers:** Thêm vào server config nếu có quyền
3. **Regular updates:** Cập nhật code thường xuyên

## Backup

- **GitHub:** Code đã được backup tự động
- **Database:** Không cần (static site)
- **Files:** Backup định kỳ nếu host trên server riêng

---

**Lưu ý:** Nhớ cập nhật tất cả `yourdomain.com` trong các file bằng domain thực của bạn!

