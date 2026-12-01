# ĐAKĐRINH – OPERATION DATA CENTER (Phiên bản 1)

Website tĩnh chạy trên GitHub Pages. Phiên bản này hoàn thiện khung giao diện và các phân hệ dữ liệu theo workbook người dùng cung cấp.

## Có trong phiên bản 1
- Dashboard tổng quan (chưa hiển thị số liệu vận hành khi chưa kết nối nguồn dữ liệu).
- 8 phân hệ: Sản lượng, Thủy văn, Sản lượng hợp đồng (Qc), Thị trường điện, Dự báo, Báo cáo, Theo dõi ca trực, Nhật ký cập nhật.
- Xem cấu trúc cột theo workbook hiện tại.
- Nạp CSV theo từng phân hệ, tìm kiếm, xuất CSV.
- Quy tắc Qc được ghi rõ: Qc ngày biến động theo phân bổ từng ngày; tổng Qc ngày trong tháng đối chiếu với Qc tháng.
- Giao diện tương thích máy tính và điện thoại.

## Giới hạn cần lưu ý
- Đây là frontend tĩnh. Không có đăng nhập, phân quyền, backend, nhật ký tự động hoặc đồng bộ Google Sheets.
- CSV được nạp chỉ lưu tạm trong bộ nhớ của trang; tải lại trang sẽ mất dữ liệu đã nạp.
- Không đưa dữ liệu vận hành thực tế, tài liệu nội bộ, thông tin tài khoản hoặc đường dẫn nhạy cảm lên GitHub Pages công khai. Chỉ triển khai dữ liệu thật sau khi công ty phê duyệt nền tảng lưu trữ và phương án bảo mật.
- Các con số vận hành không được nhúng vào bản demo này.

## Đưa website lên GitHub Pages
1. Tạo repository mới trên GitHub, ví dụ `dakdrinh-operation-data-center`.
2. Chọn repository Private nếu chính sách tổ chức cho phép. Lưu ý: GitHub Pages với repository private phụ thuộc gói và thiết lập của tổ chức; không mặc định coi website là riêng tư.
3. Tải toàn bộ các tệp `index.html`, `styles.css`, `app.js`, `README.md` lên thư mục gốc repository.
4. Mở **Settings → Pages**.
5. Trong **Build and deployment**, chọn **Deploy from a branch**.
6. Chọn branch `main`, folder `/ (root)`, nhấn **Save**.
7. Đợi GitHub tạo địa chỉ website tại mục Pages.

## Cấu trúc
- `index.html`: khung trang và dashboard.
- `styles.css`: giao diện và responsive.
- `app.js`: điều hướng, khai báo cấu trúc sheet, nạp/tìm kiếm/xuất CSV.

## Hướng phát triển tiếp theo
1. Kết nối backend/API có xác thực.
2. Kết nối Google Sheets theo tài khoản dịch vụ hoặc cơ chế OAuth được phê duyệt.
3. Thêm đăng nhập, vai trò và quyền xem/sửa ở phía máy chủ.
4. Thêm kiểm tra dữ liệu, đối chiếu Qc tháng và nhật ký cập nhật tự động.
5. Tự động đồng bộ `chinh.xlsm` và bảng điều tiết sau khi thử nghiệm ổn định.
