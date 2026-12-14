| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
| :---: | :---: | :---: | :---: |
| dòng 9 (dòng 10 mới), thiếu dòng alt | Sửa | Khi ảnh lỗi dẫn đến trống, không đạt chuẩn HTML | <img src="images-fair/Screenshot 2026-12-14 192901.png">  |
| dòng 35,thừa dòng td | Loại bỏ | ở dòng 30 đang dùng rowspan để ghép hàng, nếu không xóa sẽ khiến bị thừa | <img src="images-fair/Screenshot 2026-12-14 194556.png">, <img src="images-fair/Screenshot 2026-12-14 201120.png"> |
| html lang="vi" (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Trình kiểm không báo gì về dòng này |
| ở head thiếu meta name=viewport... | Sửa |  Vì thiếu dùng meta name=viewport khiến cho trang bị cố định dù chỉ 390px dẫn tới chữ rất bé, khó đọc | <img src="images-fair/Screenshot 2026-12-14 200937.png"> |
| meta charset="UTF-8" | Giữ | Không bị lỗi font hay biến thành các ký tự lạ | Trình kiểm không báo gì về dòng này |
| width="400", height="240" | Sửa | Khiến ảnh bị tràn khỏi khung ở 390px | <img src="images-fair/Screenshot 2026-12-14 202211.png"> |