# Hướng dẫn cấu hình Google AdSense

## Bước 1: Đăng ký Google AdSense

1. Truy cập: https://www.google.com/adsense/
2. Đăng nhập bằng tài khoản Google
3. Click "Get Started"
4. Nhập URL website của bạn
5. Chọn quốc gia và chấp nhận điều khoản
6. Submit và chờ phê duyệt (thường 1-2 tuần)

## Bước 2: Lấy Publisher ID

Sau khi được phê duyệt:
1. Vào AdSense Dashboard
2. Vào Settings > Account
3. Copy **Publisher ID** (dạng: `ca-pub-1234567890123456`)

## Bước 3: Tạo Ad Units

1. Vào **Ads** > **Ad units** trong AdSense
2. Click **+ New ad unit**

### Tạo Ad Unit 1: Top Banner
- **Name**: Top Banner
- **Type**: Display ads
- **Size**: Responsive (hoặc 728x90)
- **Copy Ad Unit ID** (dạng: `1234567890`)

### Tạo Ad Unit 2: In-Content
- **Name**: In-Content
- **Type**: Display ads  
- **Size**: Responsive
- **Copy Ad Unit ID**

### Tạo Ad Unit 3: Sidebar (tùy chọn)
- **Name**: Sidebar
- **Type**: Display ads
- **Size**: 300x250
- **Copy Ad Unit ID**

## Bước 4: Cập nhật code trong index.html

Mở file `index.html` và tìm các dòng sau để thay thế:

### 1. Thay Publisher ID (dòng ~15)
```html
<!-- Tìm dòng này -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-YOUR_PUBLISHER_ID"

<!-- Thay YOUR_PUBLISHER_ID bằng Publisher ID của bạn -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-1234567890123456"
```

### 2. Thay Ad Slot cho Top Banner
Tìm đoạn code:
```html
<ins class="adsbygoogle"
     style="display:block"
     data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
     data-ad-slot="YOUR_AD_SLOT_TOP"
```

Thay thành:
```html
<ins class="adsbygoogle"
     style="display:block"
     data-ad-client="ca-pub-1234567890123456"
     data-ad-slot="1234567890"
```

### 3. Thay Ad Slot cho In-Content
Tìm tất cả các đoạn:
```html
data-ad-slot="YOUR_AD_SLOT_CONTENT"
```

Thay bằng Ad Unit ID của In-Content (ví dụ: `0987654321`)

## Bước 5: Kiểm tra

1. Upload file lên website
2. Mở website và kiểm tra:
   - Quảng cáo hiển thị ở top banner
   - Quảng cáo hiển thị trong content
3. Vào AdSense > Ads > Ad units để xem số lần hiển thị

## Lưu ý quan trọng

⚠️ **Không click vào quảng cáo của chính mình!** Google sẽ ban tài khoản nếu phát hiện click gian lận.

⚠️ **Chờ 24-48 giờ** sau khi cập nhật code để AdSense bắt đầu hiển thị quảng cáo.

⚠️ **Đảm bảo website có nội dung chất lượng** để được phê duyệt AdSense.

## Troubleshooting

### Quảng cáo không hiển thị?
- Kiểm tra Publisher ID và Ad Slot ID đã đúng chưa
- Đợi 24-48 giờ sau khi cập nhật
- Kiểm tra AdSense dashboard xem có lỗi gì không
- Thử xóa cache trình duyệt

### Website chưa được phê duyệt?
- Đảm bảo website có đủ nội dung (ít nhất 10-15 trang/tool)
- Có Privacy Policy và Terms of Service
- Website đã hoạt động ít nhất vài tuần
- Có traffic thực từ người dùng

## Tối ưu thu nhập

1. **Đặt quảng cáo ở vị trí dễ nhìn** nhưng không làm phiền người dùng
2. **Sử dụng responsive ads** để tự động điều chỉnh kích thước
3. **Thêm nhiều ad units** nhưng không quá nhiều (Google khuyến nghị 3-4 ads/page)
4. **Tạo nội dung chất lượng** để tăng traffic và CTR

## Hỗ trợ

Nếu gặp vấn đề, tham khảo:
- [AdSense Help Center](https://support.google.com/adsense)
- [AdSense Policies](https://support.google.com/adsense/answer/48182)

