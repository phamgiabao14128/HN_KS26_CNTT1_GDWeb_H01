# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 12
- **Họ tên:** Phạm Gia Bảo  
- **Lớp:** CNTT1-KS26
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

    > Chấm trực tiếp trên file banhxe/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5 (`img { width: 100%; height: 300px; }`, cụ thể dòng 4 `height: 300px;`) | Ở mọi bề rộng (390px, 768px, 1280px), vì ảnh gốc có tỉ lệ 600×400 (3:2) nên ép cố định `height: 300px` kèm `width: 100%` (không có `object-fit`) làm ảnh bị kéo dãn/nén, biến dạng tỉ lệ. | Thay bằng `max-width: 100%; height: auto;` để ảnh tự co giãn giữ nguyên tỉ lệ gốc (nếu muốn cố định chiều cao thì phải thêm `object-fit: cover;`). |
| 2 | Dòng 15–33 (`@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)`) | Ở bề rộng từ `1024px` trở lên (ví dụ 1280px), cả hai media query đều khớp; do `@media (min-width: 768px)` đứng sau và có cùng độ ưu tiên nên `flex-basis: 48%` ghi đè `flex-basis: 33.33%`, khiến hàng chỉ hiện **2 thẻ/hàng** thay vì **3 thẻ/hàng**. | Đảo thứ tự theo chuẩn mobile-first tăng dần: đặt `@media (min-width: 768px)` trước `@media (min-width: 1024px)`. |
| 3 | Dòng 24–26 (`.card { flex-basis: 33.33%; }`, cụ thể dòng 25) | Ở bề rộng từ `1024px` trở lên (ví dụ 1280px), dù đã đảo thứ tự media query, `.card-list` có `gap: 1.25rem` (2 khe giữa 3 thẻ = `2.5rem`), nên `3 × 33.33% + 2.5rem > 100%` làm thẻ thứ 3 bị rớt xuống hàng dưới, hàng đầu vẫn chỉ còn **2 thẻ/hàng**. | Dùng `flex-basis: calc((100% - 2.5rem) / 3);` để trừ đúng phần `gap` cho 3 thẻ/hàng (và nên dùng `calc((100% - 1.25rem) / 2)` cho 2 thẻ/hàng ở `768px`). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 634 | Có (`scrollWidth` = 922px) |
| 768px | 1 | 634 | Có (`scrollWidth` = 937px) |
| 1280px | 1 | 905.59 (khoảng 906px) | Không (`scrollWidth` = 1280px) |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Ở cả 3 bề rộng, trang chưa đạt Mục 4.7 vì `banhxe/css/style.css` hiện chưa có các quy tắc responsive: thẻ `img` thiếu `max-width: 100%; height: auto;` nên ảnh giữ nguyên rộng 600px làm thẻ rộng tối thiểu 634px và `.layout` không xếp dọc (`.sidebar` cố định `width: 240px`) gây cuộn ngang ở 390px và 768px. Ngoài ra, `.card` giữ nguyên `flex-basis: 100%` và thiếu `@media (min-width: 768px)` / `@media (min-width: 1024px)` nên cả 768px và 1280px đều chỉ có 1 thẻ trên hàng đầu thay vì 2 và 3 thẻ.
