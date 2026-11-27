## Bước 1: Liệt kê 4 lỗi thiết kế trong bản wireframe cũ

1.  **Tiến trình đơn hàng chỉ hiển thị dòng chữ tĩnh `Processing...`:**
    
    -   **Vị trí:** Khu vực tiến trình đơn hàng.
        
    -   **Lỗi vi phạm:** Vi phạm **Heuristic #1 (Hiển thị trạng thái hệ thống - Visibility of System Status)**. Người dùng không biết đơn hàng đang ở chặng nào trong 4 chặng, không rõ thời gian dự kiến giao (còn khoảng 18 phút) và không biết hệ thống đang xử lý ra sao.
        
2.  **Thanh tiêu đề ghi tiếng Anh `Order Tracking` và thiếu nút Quay lại (`Back`):**
    
    -   **Vị trí:** Thanh tiêu đề trên cùng (Header).
        
    -   **Lỗi vi phạm:** Vi phạm **Heuristic #3 (Quyền kiểm soát và tự do của người dùng - User Control and Freedom)** vì thiếu nút Quay lại khiến người dùng bị kẹt ở màn hình theo dõi thay vì chủ động quay về trang chủ/danh sách đơn. Đồng thời vi phạm **quy chuẩn Wireframe Low-fidelity** (dùng nội dung tiếng Anh thay vì tiếng Việt thực tế) và giao diện bị tô màu cam đậm, chữ trắng làm mất tính phác thảo đen - trắng - xám.
        
3.  **Tên tài xế dùng chữ giả `Lorem Ipsum` và nút Gọi điện / Nhắn tin nhỏ ($32 \times 32$ dp):**
    
    -   **Vị trí:** Khối thông tin tài xế.
        
    -   **Lỗi vi phạm:** Vi phạm **quy chuẩn kích thước vùng chạm trên di động** (nhỏ hơn mức tối thiểu $48 \times 48$ dp trên Android, dễ bấm nhầm hoặc khó thao tác) và vi phạm **quy chuẩn Wireframe Low-fidelity** do dùng nội dung giữ chỗ `Lorem Ipsum` thay vì dữ liệu tiếng Việt thực tế.
        
4.  **Nút Hủy đơn luôn bấm được và đặt sát nút Liên hệ hỗ trợ:**
    
    -   **Vị trí:** Đáy màn hình (Footer).
        
    -   **Lỗi vi phạm:** Vi phạm **Heuristic #5 (Phòng ngừa lỗi - Error Prevention)** và **quy tắc nghiệp vụ hủy đơn**. Khi đơn đã sang chặng 2 ("Quán đang chuẩn bị món"), cho phép bấm hủy tự do dễ gây xung đột nghiệp vụ/lãng phí thực phẩm; đặt sát nút Liên hệ hỗ trợ cũng làm tăng nguy cơ bấm nhầm.
        

## Bước 2: Hướng dẫn dựng lại Wireframe Low-Fidelity chuẩn trên FigJam

Vì mình không thể xuất trực tiếp file `.figjam` có thể chỉnh sửa lên đây, bạn có thể dùng sơ đồ cấu trúc và bảng bố cục dưới đây để kéo thả nhanh trên **FigJam** trong khoảng 10–15 phút:

-   **Bảng màu & nét vẽ:** Chỉ dùng nền trắng (`#FFFFFF`), khung/viền/chữ xám đậm hoặc đen (`#111111`,  `#4B5563`,  `#9CA3AF`), nền xám nhạt (`#F3F4F6`) cho vùng bị khóa/nhấn nhẹ. Không dùng màu cam hay đỏ.
    
-   **Hình ảnh/Avatar:** Vẽ khung chữ nhật có đường chéo `[IMG]` cho ảnh đại diện tài xế hoặc ảnh quán.
    
-   **Kích thước vùng chạm:** Mọi nút bấm (`Quay lại`,  `Gọi điện`,  `Nhắn tin`,  `Liên hệ hỗ trợ`) đều có chiều cao/rộng tối thiểu $48 \times 48$ dp.
[Bắt đầu: Theo dõi đơn hàng (Đang ở chặng 2: Quán đang chuẩn bị món - Còn khoảng 18 phút)]
  |
  v
[Hiển thị màn hình Theo dõi đơn hàng (Low-Fi: Đen - Trắng - Xám, tiếng Việt, nút >= 48x48 dp)]
  |-- Thanh tiêu đề: Nút [<- Quay lại] + Tiêu đề "Theo dõi đơn hàng"
  |-- Tiến trình 4 chặng: (1) Chờ quán xác nhận -> [2. Quán đang chuẩn bị món - Đang xử lý] -> (3) Tài xế đang đến quán -> (4) Đang giao hàng
  |-- Khối tài xế: [IMG] + Tên thật & biển số + Nút [Gọi điện] + Nút [Nhắn tin]
  |-- Khu vực cuối màn hình: Nút [Hủy đơn] (bị khóa/làm mờ + ghi chú "Quán đang nấu, không thể tự hủy") đặt tách biệt với Nút [Liên hệ hỗ trợ]
  |
  v
<Người dùng chọn thao tác nào?>
  |
  |-- [Quay lại] --------------------> [Chuyển về màn hình Trang chủ / Danh sách đơn hàng]
  |
  |-- [Gọi điện / Nhắn tin] ---------> [Mở trình gọi điện / khung chat với tài xế]
  |
  |-- [Bấm nút Hủy đơn] ------------> <Đơn hàng còn ở chặng 1 (Chờ quán xác nhận) không?>
  |                                       |-- Có  --> [Cho phép hủy đơn -> Cập nhật trạng thái Đã hủy]
  |                                       |-- Không (Đang ở chặng >= 2: Quán đang chuẩn bị món)
  |                                           --> [Nút bị khóa / Báo: "Quán đang nấu, không thể tự hủy"]
  |                                           --> [Hướng dẫn người dùng chọn "Liên hệ hỗ trợ"]
  |
  |-- [Liên hệ hỗ trợ] -------------> [Mở kênh hỗ trợ khách hàng để xử lý yêu cầu]


**Khu vực trên FigJam**

**Nội dung tiếng Việt thực tế**

**Lưu ý triển khai trên FigJam**

**Thanh tiêu đề**

`<-` (Quay lại) — `Theo dõi đơn hàng`

Nút Quay lại đặt góc trên bên trái, vùng chạm $\ge 48 \times 48$ dp.

**Tiến trình 4 chặng**

`1. Chờ quán xác nhận`, `2. Quán đang chuẩn bị món` (đánh dấu đang diễn ra), `3. Tài xế đang đến quán`, `4. Đang giao hàng` + `Còn khoảng 18 phút`

Dùng chấm tròn đen/đậm cho bước hiện tại, dấu tích/xám cho bước đã qua, viền nét đứt/nhạt cho bước chưa tới.

**Thông tin tài xế**

`[IMG]`, tên thật tiếng Việt (ví dụ: `Trần Quốc Bảo`), nút `Gọi điện` và `Nhắn tin`

Mỗi nút có kích thước tối thiểu $48 \times 48$ dp, tách khoảng cách rõ ràng.

**Khu vực cuối màn hình**

Nút `Hủy đơn` làm mờ/khóa + dòng `Quán đang nấu, không thể tự hủy`; phía dưới tách biệt là nút `Liên hệ hỗ trợ`

Tạo khoảng cách dọc lớn giữa hai nút để tránh bấm nhầm.

## Bước 3: Phân biệt UI và UX

Việc khóa nút Hủy đơn khi quán đã nấu và tách xa nút Liên hệ hỗ trợ thuộc phạm vi **UX** (kết hợp thể hiện ra giao diện **UI**), vì quyết định này xuất phát từ việc bảo vệ luồng nghiệp vụ, ngăn ngừa lỗi thao tác nhầm lẫn và định hướng đúng hành trình xử lý của người dùng khi không thể tự hủy đơn.
