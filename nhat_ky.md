# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Bùi Hoàng Anh
Lớp: CNTT3

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
| --- | :---: | --- | --- |
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền | Ngăn Computed của thẻ: `box-sizing: border-box`, hình hộp ghi bề rộng 320 |
| `.site-header` (`css/style.css`, dòng 17 đến 24; thêm `top: 0;` ở dòng 23) | Sửa | Có `position: sticky` nhưng thiếu tọa độ nên phần đầu trang trôi mất khi cuộn, người xem không còn thanh điều hướng | Script "Định vị dùng đúng": chưa đạt. Computed trước sửa: `top: auto`; cuộn 600 px ở 390 px thì mép trên phần đầu trang là -600, sau sửa là 0 |
| `height: 22rem;` (`css/style.css`, dòng 78; sửa `height: 22rem;` thành `height: auto;`) | Sửa | Chiều cao cố định làm chữ và giá của thẻ cốc tràn ra ngoài viền, lấn khoảng cách với mục Bảo hành | Trước sửa, thẻ 3: cao bên trong 350, nội dung 377, đáy dòng giá thấp hơn đáy thẻ 26 px. Sau sửa: 393 và 393 |
| `.product-card` (`css/style.css`, dòng 76 đến 87; thêm `position: relative;` ở dòng 85) | Sửa | Thẻ không phải điểm tựa nên hai nhãn chồng lên nhau ở góc mục Sản phẩm, thẻ 750 ml trông như không giảm giá | Trước sửa ở 390 px: hai nhãn cùng vị trí (276, 343). Sau sửa: (260, 398) và (260, 764), mỗi nhãn cách mép ngoài thẻ 13 px (viền 1 + 12) |
| `.badge` (`css/style.css`, dòng 112 đến 123) | Giữ | `position: absolute`, `top` và `right` 0.75rem, đệm, bo góc, màu đúng bản thiết kế; lỗi vị trí nằm ở điểm tựa, không ở nhãn | Sau khi thêm điểm tựa: nhãn cao 29, không đẩy nội dung; chữ trắng trên `#c2410c` tương phản khoảng 5,2 : 1 |
| `main { width: 90%; margin: 0 auto; }` (`css/style.css`, dòng 39 đến 42) | Giữ | Đúng yêu cầu rộng 90%, nằm giữa, không gây cuộn ngang | Bề rộng trang (`scrollWidth`) bằng 390 ở màn 390 px và bằng 1280 ở màn 1280 px |
| `.price` (`css/style.css`, dòng 106 đến 110) | Giữ | Cỡ, độ đậm, màu đúng bảng thành phần | `#c2410c` trên nền trắng tương phản khoảng 5,2 : 1; script đạt mục cỡ chữ rem và mã HEX |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| Phần đầu trang không dính khi cuộn (`css/style.css`, `.site-header`) | Thấy | Không | Thấy (Computed `top: auto`) | Thấy (phải cuộn) |
| Chữ thẻ cốc tràn khỏi thẻ (`css/style.css`, `height: 22rem`) | Không | Không | Thấy (hình hộp, chiều cao nội dung) | Thấy (phải cuộn tới thẻ 3) |
| Hai nhãn SALE chồng ở góc mục (`css/style.css`, `.product-card`) | Không | Không | Thấy (vị trí nhãn) | Thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: nhờ Claude (AI) đọc đề, tìm lỗi và viết nhật ký.
- Đề xuất tôi giữ, và cách tôi kiểm chứng:
  - Giữ: `.badge`, `main { width: 90%; margin: 0 auto; }`, `.price`
  - Cách kiểm chứng: Chạy `kiem_tra.py`, Đo bằng DevTool của Chrome ở 390 px và 1280 px.
- Đề xuất tôi loại, và vì sao: ...