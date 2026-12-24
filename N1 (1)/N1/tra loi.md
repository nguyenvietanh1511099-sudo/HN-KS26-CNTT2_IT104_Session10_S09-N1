# Báo cáo kiểm tra giao diện N1

## 1. 

- **(390 px):**
  - Thanh điều hướng (`.site-nav ul`): hiển thị trên **2 dòng** (3 link đầu cùng `y`, link cuối xuống dòng dưới).
  - Danh sách nhãn giống hoa (`.variety-list`): hiển thị trên **7 dòng** (hàng đầu có 2 nhãn, 6 nhãn còn lại mỗi cái 1 dòng).

- **(1280 px):**
  - Thanh điều hướng (`.site-nav ul`): hiển thị gọn trên **1 dòng** 1 dòng (cả 4 link cùng y).
  - Danh sách nhãn giống hoa (`.variety-list`): hiển thị trên **2 dòng** 2 dòng (hàng đầu 6 nhãn, hàng sau 2 nhãn).
## 2.

Ban đầu, do các phần tử nhãn trong hộp flex chưa được cho phép xuống dòng nên chúng bị dồn chung vào một hàng ngang, làm tổng chiều rộng vượt quá kích thước khung nhìn và sinh ra thanh cuộn ngang; khi thêm `flex-wrap: wrap`, các nhãn sẽ tự động chuyển xuống dòng dưới.

