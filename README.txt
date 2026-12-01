DAKĐRINH OPERATION DATA CENTER – GÓI SẴN SÀNG ĐƯA LÊN GITHUB PAGES

Cấu trúc:
- index.html: giao diện website.
- data.js: dữ liệu mẫu được trích từ file Excel "Cập nhật dữ liệu vận hành(3).xlsx".
- README.txt: hướng dẫn triển khai.

CÁCH ĐƯA LÊN GITHUB
1. Mở repository GitHub Pages của bạn: dakdrinh/baocaovanhanh.
2. Sao lưu hoặc tải về phiên bản hiện tại trước khi thay thế.
3. Giải nén gói ZIP này.
4. Tải cả index.html và data.js lên thư mục gốc (root) của repository.
5. Commit changes.
6. Chờ GitHub Pages triển khai xong rồi mở:
   https://dakdrinh.github.io/baocaovanhanh/

LƯU Ý QUAN TRỌNG
- Đây là bản giao diện tĩnh, dùng dữ liệu mẫu trích từ file Excel mới nhất bạn gửi.
- Website CHƯA kết nối Google Sheets và không tự cập nhật dữ liệu.
- Khi cập nhật dữ liệu mẫu thủ công, cần cập nhật data.js.
- Không đưa dữ liệu nội bộ/nhạy cảm lên repository công khai nếu chưa được đơn vị cho phép.
- Bản này đã bỏ H1 và H2 khỏi phần giao diện sản lượng; chỉ giữ tổng sản lượng và các chỉ tiêu thương mại.
- Sản lượng thương mại ngày = sản lượng đo đếm phía 110kV × hệ số thương mại (giá trị thương mại đã có trong sheet nguồn).
- Lũy kế tháng là lũy kế sản lượng thương mại, theo đúng xác nhận của người dùng.
- Lũy kế năm và lũy kế từ khi vận hành giữ nguyên ý nghĩa/cột trong file nguồn.
- Qc: dữ liệu ngày gồm 48 chu kỳ 30 phút. Dữ liệu được định hướng lưu nối tiếp, không ghi đè; tháng hiện tại xem chi tiết, các tháng đã qua chỉ xem tổng hợp.
- Sheet Thủy văn ngày hiện không có bản ghi trong file Excel mới nhất nên website chưa có bảng thống kê thủy văn ngày.
- Mọi số liệu chỉ dùng để kiểm tra giao diện, không dùng cho điều độ hoặc quyết định vận hành.

DỮ LIỆU NGUỒN
Cập nhật dữ liệu vận hành(3).xlsx

- Đã bổ sung khu vực Báo cáo vận hành qua Zalo ở trang Tổng quan: xem trước, sao chép nội dung và mở Zalo Web.
- Chức năng không tự động gửi tin nhắn. Người dùng kiểm tra nội dung, chọn người nhận và nhấn gửi trong Zalo.

- Logo PV Power DHC được đặt tại assets/pv-power-dhc.webp; cần giữ nguyên thư mục assets khi tải lên GitHub.
- Chức năng Báo cáo qua Zalo đã được gỡ bỏ theo yêu cầu.
