# BÀI LÀM PHA 2 – HACKATHON 01
- **Mã đề:** 04
- **Họ tên:** Văn Hữu Luân
- **Lớp:** CNTT1
- **Link repository:**https://github.com/IT101-CNTT1KS26/HCM-K26--CNTT1_GDWeb_H01..git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/gYtqxM7bSRQa
  <dán link share cuộc trò chuyện của bạn>

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5: `img { width: 100%; height: 300px; }` | Ở mọi bề rộng (390px, 768px, 1280px), ảnh bị ép rộng 100% và cố định cao 300px gây méo tỷ lệ khung hình, ảnh nhỏ bị phóng vỡ nét. | Đổi thành `max-width: 100%; height: auto;` (nếu cần khung cố định cho ảnh bìa thì dùng class riêng kết hợp `object-fit: cover;`). |
| 2 | Dòng 22: `@media (min-width: 768)` | Thiếu đơn vị `px` làm media query sai cú pháp và bị trình duyệt bỏ qua. Từ 768px trở lên, `.header-inner` và `.stats` vẫn xếp dọc; ở 768px–1023px, `.card` không chia 2 cột. | Sửa thành `@media (min-width: 768px)`. |
| 3 | Dòng 16–20 (`@media (min-width: 1024px)`) viết trước dòng 22–35 (`@media (min-width: 768px)`) | Sau khi sửa đơn vị `px`, từ 1024px trở lên (ví dụ 1280px), `.card { flex-basis: 48%; }` viết sau ghi đè `flex-basis: 23%` viết trước theo quy tắc Cascade, khiến trang chỉ hiện 2 thẻ/hàng thay vì 4 thẻ/hàng. | Chuyển khối `@media (min-width: 768px)` lên trước khối `@media (min-width: 1024px)`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | <điền số px đo được> | Không |
| 768px | 2 | <điền số px đo được> | Không |
| 1280px | 4 | <điền số px đo được> | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo tại 390px, 768px và 1280px đều khớp yêu cầu 1 / 2 / 4 thẻ mỗi hàng của Mục 4.7 và không phát sinh thanh cuộn ngang.