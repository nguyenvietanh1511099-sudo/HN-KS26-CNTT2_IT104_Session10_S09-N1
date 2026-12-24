# Báo cáo kiểm tra giao diện N1

## 1. Thống kê số dòng hiển thị (đo theo tọa độ `y` trong DevTools)

- **Ở màn hình điện thoại (390 px):**
  - Thanh điều hướng (`.site-nav ul`): hiển thị trên **2 dòng**.
  - Danh sách nhãn giống hoa (`.variety-list`): hiển thị trên **7 dòng**.

- **Ở màn hình máy tính (1280 px):**
  - Thanh điều hướng (`.site-nav ul`): hiển thị gọn trên **1 dòng**.
  - Danh sách nhãn giống hoa (`.variety-list`): hiển thị trên **2 dòng**.

## 2. Giải thích hiện tượng cuộn ngang ban đầu

Ban đầu, do các phần tử nhãn trong hộp flex chưa được cho phép xuống dòng nên chúng bị dồn chung vào một hàng ngang, làm tổng chiều rộng vượt quá kích thước khung nhìn và sinh ra thanh cuộn ngang; khi thêm `flex-wrap: wrap`, các nhãn sẽ tự động chuyển xuống dòng dưới.

