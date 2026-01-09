# Developer Tools - Bộ công cụ đa năng

Bộ công cụ miễn phí và mạnh mẽ dành cho developers, bao gồm các công cụ hữu ích như JSON formatter, Excel formula generator, Text diff, Date calculator, Timezone converter và Tax calculator.

## 🚀 Tính năng

### 1. JSON/CSV Formatter
- Format JSON đẹp với indent
- Minify JSON
- Chuyển đổi JSON ↔ CSV
- Copy kết quả dễ dàng

### 2. Excel Formula Generator
- Tạo công thức Excel phổ biến: SUM, AVERAGE, IF, VLOOKUP, COUNTIF, SUMIF, CONCATENATE, DATE
- Preview công thức real-time
- Copy công thức trực tiếp

### 3. Text Diff Tool
- So sánh 2 đoạn text
- Highlight phần thêm/xóa
- Hiển thị từng dòng khác biệt

### 4. Date Calculator
- Tính chênh lệch giữa 2 ngày (năm, tháng, tuần, ngày)
- Cộng/trừ số ngày từ một ngày
- Hiển thị kết quả chi tiết

### 5. Timezone Converter
- Chuyển đổi giữa các timezone phổ biến
- Hỗ trợ: UTC, Vietnam, EST, PST, GMT, JST, CST
- Hiển thị chênh lệch giờ
- Sử dụng thời gian hiện tại

### 6. Tax Calculator
- Tính thuế từ số tiền gốc
- Tính ngược (từ tổng có thuế → tiền gốc)
- Định dạng tiền tệ VND
- Tùy chỉnh thuế suất

## 📦 Cài đặt và Triển khai

### Yêu cầu
- Web server (Apache, Nginx, hoặc bất kỳ web server nào)
- Hoặc có thể host trên GitHub Pages, Netlify, Vercel, etc.

### Cách triển khai

#### 1. Triển khai lên GitHub Pages
```bash
# Clone repository
git clone <your-repo-url>
cd project_tool

# Push lên GitHub
git add .
git commit -m "Initial commit"
git push origin main

# Enable GitHub Pages trong Settings > Pages
```

#### 2. Triển khai lên Netlify
1. Kéo thả thư mục `project_tool` vào [Netlify Drop](https://app.netlify.com/drop)
2. Hoặc kết nối GitHub repository với Netlify

#### 3. Triển khai lên Vercel
```bash
npm i -g vercel
vercel
```

#### 4. Triển khai lên server riêng
- Upload tất cả files lên web server
- Đảm bảo file `index.html` là file chính

## 🎯 Cấu hình Google AdSense

### Bước 1: Đăng ký Google AdSense
1. Truy cập [Google AdSense](https://www.google.com/adsense/)
2. Đăng ký tài khoản với website của bạn
3. Chờ phê duyệt (thường 1-2 tuần)

### Bước 2: Lấy Publisher ID
1. Sau khi được phê duyệt, vào AdSense dashboard
2. Copy Publisher ID (dạng: `ca-pub-XXXXXXXXXX`)

### Bước 3: Tạo Ad Units
1. Vào AdSense > Ads > Ad units
2. Tạo các ad units:
   - Top Banner (728x90 hoặc responsive)
   - In-Content (responsive)
   - Sidebar (300x250)

### Bước 4: Cập nhật code
Mở file `index.html` và thay thế:

1. **Publisher ID** (dòng 15):
```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-YOUR_PUBLISHER_ID"
```
Thay `YOUR_PUBLISHER_ID` bằng Publisher ID của bạn.

2. **Ad Slot IDs** - Tìm và thay thế các dòng:
```html
data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
data-ad-slot="YOUR_AD_SLOT_TOP"
```
Thay `YOUR_AD_SLOT_TOP`, `YOUR_AD_SLOT_CONTENT` bằng Ad Slot IDs từ AdSense.

### Vị trí quảng cáo đã được tích hợp:
- **Top Banner**: Sau header, trước tabs
- **In-Content**: Đầu mỗi tool tab (JSON/CSV, Excel Formula)

Bạn có thể thêm nhiều vị trí quảng cáo khác nếu cần.

## 🔧 Tùy chỉnh

### Thay đổi màu sắc
Chỉnh sửa CSS trong phần `<style>` của `index.html`:
- Gradient background: `background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);`
- Màu chính: `#667eea` và `#764ba2`

### Thêm tool mới
1. Thêm tab button trong phần `.tabs`
2. Tạo tab content mới với class `tab-content`
3. Thêm JavaScript functions tương ứng

## 📄 File Structure
```
project_tool/
├── index.html          # File chính chứa tất cả tools
├── README.md          # File hướng dẫn này
├── robots.txt         # File cho search engines
└── sitemap.xml        # Sitemap cho SEO
```

## 🌐 SEO Optimization

Trang web đã được tối ưu SEO với:
- Meta tags đầy đủ (description, keywords)
- Open Graph tags
- Canonical URL
- Semantic HTML
- Responsive design

## 📱 Responsive Design

Trang web hoàn toàn responsive, hoạt động tốt trên:
- Desktop
- Tablet
- Mobile

## 🔒 Privacy & Security

- Không thu thập dữ liệu người dùng
- Tất cả xử lý đều ở client-side
- Không có tracking cookies (trừ Google AdSense)

## 📝 License

Free to use và modify theo nhu cầu.

## 🤝 Đóng góp

Nếu bạn muốn đóng góp hoặc báo lỗi, vui lòng tạo issue hoặc pull request.

## 📧 Liên hệ

Nếu có câu hỏi hoặc cần hỗ trợ, vui lòng tạo issue trên repository.

---

**Lưu ý**: Nhớ thay thế `YOUR_PUBLISHER_ID` và các `YOUR_AD_SLOT_*` bằng thông tin thực từ Google AdSense trước khi triển khai!

