# NT219 Final Review Platform

Trang web tĩnh để ôn tập cuối kỳ môn **NT219 — Mật mã học**. Trang chính (`index.html`) gom 7 bản đồ kiến thức trong `knowledge/` vào một chỗ, cho chọn theo **tuần → phần**, đánh dấu tiến độ và tìm kiếm.

## Nội dung

| Tuần | File | Chủ đề | Số phần |
|---|---|---|---|
| 4–5 | `knowledge/week4-5.html` | AES & Các chế độ vận hành mã khối | 5 |
| 6 | `knowledge/week6.html` | Hệ mật RSA và Thám mã | 6 |
| 7 | `knowledge/week7.html` | Logarit rời rạc, Diffie–Hellman, ElGamal & Thám mã DLP | 8 |
| 8 | `knowledge/week8.html` | Mật mã đường cong Elliptic (ECC) | 6 |
| 9–10 | `knowledge/week9-10.html` | Hash, MAC/HMAC & Chuyển tiếp sang Chữ ký số | 6 |
| 11–12 | `knowledge/week11-12.html` | Chữ ký số, Hậu lượng tử & Cầu nối PKI | 7 |
| 13 | `knowledge/week13.html` | TLS & Truyền thông an toàn | 7 |

## Chạy

Không cần cài đặt hay build. Chọn một trong hai cách:

- **Mở trực tiếp:** double-click `index.html`.
- **Qua server cục bộ:**
  ```bash
  python -m http.server 8000
  # mở http://localhost:8000
  ```

> Cần Internet để tải Google Fonts và các thư viện CDN (KaTeX, Chart.js, Lucide) mà một số trang tuần sử dụng.

## Tính năng

- **Sidebar theo tuần:** bấm vào một phần để nhảy thẳng tới `knowledge/weekX.html#sec-id` trong khung xem bên phải.
- **Link trực tiếp tới từng phần:** `index.html#week6/sec-attacks`, dùng được để đánh dấu trang hoặc chia sẻ; nút Back/Forward của trình duyệt hoạt động bình thường.
- **Tiến độ ôn tập:** tick ô vuông hoặc bấm **✓ Đã ôn**. Dữ liệu lưu trong `localStorage` của trình duyệt; nút **Tiếp tục** đưa về phần ôn gần nhất.
- **Tìm kiếm:** gõ không dấu cũng được (`chu ky so`, `hmac`, `x509`, `gcm`…).
- **Phím tắt:**

  | Phím | Tác dụng |
  |---|---|
  | `[` / `]` | Phần trước / sau (chuyển được sang tuần kế tiếp) |
  | `/` | Focus ô tìm kiếm |
  | `Esc` | Đóng menu / bỏ focus |

  Phím tắt không hoạt động khi đang click bên trong trang tuần; click vào thanh trên cùng trước.
- **Responsive:** dưới 900px, sidebar thu thành ngăn kéo mở bằng nút ☰.
- **Mở tab mới:** nút ↗ để đọc trang tuần ở chế độ toàn màn hình.

## Cấu trúc

```
.
├── index.html        # Trang chính: sidebar + khung xem iframe (HTML/CSS/JS trong một file)
├── README.md
└── knowledge/        # Bản đồ kiến thức từng tuần (chỉ đọc)
    ├── week4-5.html
    ├── week6.html
    ├── week7.html
    ├── week8.html
    ├── week9-10.html
    ├── week11-12.html
    └── week13.html
```

## Quy ước

- **Không sửa file trong `knowledge/`.** `index.html` chỉ liên kết tới các file này qua `id` của từng `<section>`.
- `index.html` dùng chung bộ màu, font và thành phần giao diện (`dossier-bar`, `dossier-pill`, `index-num`, `figure-card`…) với các trang tuần để trông đồng bộ.

## Thêm tuần mới

1. Đặt file mới vào `knowledge/`, ví dụ `knowledge/week14.html`.
2. Mở `index.html` và thêm một mục vào mảng `WEEKS`:
   ```js
   {
     id: 'week14', label: 'Tuần 14', file: 'knowledge/week14.html',
     title: 'Tiêu đề tuần',
     summary: 'Tóm tắt một câu.',
     keywords: 'tu khoa khong dau de tim kiem',
     sections: [
       { id: 'sec-map', n: '00', label: 'Bản đồ Phân cấp' },
       // id phải khớp với <section id="..."> trong file tuần
     ]
   }
   ```
3. Kiểm tra mọi `id` trong `sections` đều tồn tại trong file (PowerShell):
   ```powershell
   Select-String -Path knowledge\week14.html -Pattern '<section[^>]*id="([^"]+)"' -AllMatches |
     ForEach-Object { $_.Matches.Groups[1].Value }
   ```
