# ex14 – 6 kỳ quan thiên nhiên Việt Nam

![Demo](screenshots/demo.png)

## Description

Trang giới thiệu 6 kỳ quan thiên nhiên Việt Nam: Vịnh Hạ Long, Hang Sơn Đoòng, Thác Bản Giốc,
Fansipan, Đồng bằng sông Cửu Long, Động Phong Nha. Bài 14 môn CSE122.

- Dải tiêu đề nền `#2E7D32`, chữ vàng `#FFEB3B`, căn giữa.
- Đoạn dẫn nhập chữ `#1b5e20`, in nghiêng.
- Mỗi kỳ quan là một `article`: ảnh cao 150px, viền đáy `3px solid #2E7D32`, thẻ bo góc 8px, tiêu đề đánh số 1–6
  màu `#1b5e20`, đoạn mô tả.
- Bố cục **CSS Grid 3 cột** trên máy tính. Màn hình vừa (≤ 900px): mỗi khối nằm ngang và
  `:nth-child(even)` đảo ảnh sang phải tạo bố cục **ảnh – chữ so le**. Điện thoại: 1 cột.
- Tự chuyển sang **giao diện tối** theo cài đặt của máy (`prefers-color-scheme: dark`).

## Công nghệ

- HTML5: `header`, `main`, `article`, `footer`, `loading="lazy"`, `fetchpriority`
- CSS3: Grid, Flexbox, `:nth-child(even)`, `aspect-ratio`, `object-fit`, media query
- JavaScript: nút “↑ Đầu trang” hiện khi cuộn xuống, sự kiện `scroll` và `click`, `scrollTo`

## Cấu trúc thư mục

```
ex14/
├── README.md
├── css/style.css
├── images/1-vinh-ha-long.jpg
├── images/2-son-doong.jpg
├── images/3-thac-ban-gioc.jpg
├── images/4-fansipan.jpg
├── images/5-mekong.jpg
├── images/6-phong-nha.jpg
├── index.html
├── js/script.js
└── screenshots/demo.png
```

## Installation

1. Clone repository:
   ```bash
   git clone https://github.com/Yanxigum/cse122-2551271199
   ```
2. Mở thư mục `ex14/` bằng VS Code.

## Usage

- Mở `index.html` bằng trình duyệt, dùng extension **Live Server** trong VS Code,
  hoặc chạy `npm run ex14` ở thư mục gốc.
- Cuộn xuống để hiện nút **↑ Đầu trang**; thu hẹp cửa sổ dưới 900px để thấy bố cục ảnh – chữ so le.

## Author / Contact

- Họ tên: Dương Tuấn Phong
- MSSV: 2551271199
- Môn học: CSE122

