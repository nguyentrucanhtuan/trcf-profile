# TRCF Link Profile

Trang link profile (link-in-bio) tĩnh, một file `index.html` duy nhất — không cần build.

## Tuỳ chỉnh
- **Avatar / tên / bio**: phần `Header` trong `index.html`.
- **Mạng xã hội**: thay `href="#"` trong khối `.socials`.
- **Liên kết**: mỗi thẻ `<a class="link">` là một nút; thêm class `featured` để làm nổi bật.
- **Màu sắc**: biến CSS trong `:root` (tự động hỗ trợ dark mode).

## Deploy
Bật GitHub Pages: *Settings → Pages → Branch: `main` / root*.
