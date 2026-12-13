# TPHCM: Cơn Thịnh Nộ — Mô phỏng

Website mô phỏng hiệu ứng giả tưởng chạy hoàn toàn trong trình duyệt, với giao diện tối màu đỏ/đen và các hiệu ứng hoạt họa.

## Tính năng

- Các hiệu ứng thời tiết và thiên tai giả tưởng: bão, mưa, gió, lũ, lửa, động đất.
- Các chế độ fantasy: Tận Thế, Thần Hủy Diệt, Đại Đế Tối Cao, Long Thần, Không Gian Sụp Đổ, Tam Giới Đại Loạn, Ma Vương, Vũ Trụ Diệt Thế, Chí Tôn Vô Thượng.
- Các chế độ mở rộng: Cửu Long Thần, Thiên Hà Chi Chủ, Phần Thiên Chi Nộ, Cổng Không Gian, Chiến Trường Tam Giới, Sáng Thế Chí Tôn.
- Sáu hiệu ứng mới: Vạn Long Triều Bái, Thời Không Đảo Ngược, Cửu U Nghiệp Hỏa, Hỗn Độn Chi Thần, Thiên Cung Giáng Lâm, Vô Cực Sáng Thế.
- Bảng trạng thái, nhật ký hiệu ứng và nút đặt lại.

## Chạy trên máy

1. Tải hoặc clone repository.
2. Mở `index.html` bằng trình duyệt hiện đại.
3. Không cần cài đặt package hay chạy máy chủ.

## Đưa website lên GitHub Pages

1. Tạo repository trên GitHub và đưa `index.html`, `README.md` cùng thư mục `.github/workflows/` vào repository.
2. Vào **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai nếu GitHub yêu cầu.
3. Push lên nhánh `main`. Workflow `deploy.yml` sẽ tự động triển khai website.
4. Mở **Actions** để xem trạng thái triển khai; URL website sẽ hiển thị trong phần GitHub Pages của repository.

## Cấu trúc

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý

Đây là sản phẩm giải trí/mô phỏng giao diện. Tất cả hiệu ứng chỉ thay đổi hình ảnh trong trang web; không điều khiển, tác động hoặc mô phỏng chính xác hạ tầng, hệ thống cảnh báo hay thiên tai ngoài đời thực.
