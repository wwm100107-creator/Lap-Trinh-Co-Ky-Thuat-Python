# Interactive Engineering Mechanics (Python) Learning Platform — HCMUT

[![License: MIT](https://img.shields.io/badge/License-MIT-2563eb?style=flat-square)](LICENSE)
[![Curriculum: Python + NumPy + Tkinter](https://img.shields.io/badge/Curriculum-Python_%2B_NumPy_%2B_Tkinter-3776ab?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Platform: Static JS / HTML5](https://img.shields.io/badge/Platform-Static_JS_%2F_HTML5-f7df1e?style=flat-square&logo=javascript&logoColor=black)](https://github.com/wwm100107-creator/Lap-Trinh-Co-Ky-Thuat-Python)
[![HCMUT: Engineering Mechanics](https://img.shields.io/badge/HCMUT-Engineering_Mechanics-0369a1?style=flat-square)](https://github.com/wwm100107-creator/Lap-Trinh-Co-Ky-Thuat-Python)
[![Last Commit](https://img.shields.io/github/last-commit/wwm100107-creator/Lap-Trinh-Co-Ky-Thuat-Python?style=flat-square&color=0f766e)](https://github.com/wwm100107-creator/Lap-Trinh-Co-Ky-Thuat-Python/commits/main)

> **English Summary:** An offline-first, interactive web learning platform designed for **Engineering Mechanics (Python)** students at Ho Chi Minh City University of Technology (**HCMUT**). Covering Chapters 0 through 8—from core Python data structures and OOP geometry to NumPy numerical linear algebra, Matplotlib scientific visualization, and Tkinter GUI development—it integrates Mermaid algorithm flowcharts, a comprehensive graded practice exercise bank, interactive quizzes with detailed explanations, quick cheatsheets, and automatic browser `localStorage` progress tracking.

---

# HỆ THỐNG HỌC TẬP TƯƠNG TÁC: LẬP TRÌNH CƠ KỸ THUẬT (PYTHON)
**Bộ môn Cơ Kỹ Thuật — Trường Đại học Bách Khoa TP.HCM (HCMUT)**

Hệ thống được thiết kế theo đúng tôn chỉ: **"Học là hiểu — Học là áp dụng — Học là nhớ"**, bao quát 100% chương trình lý thuyết và toàn bộ ngân hàng bài tập thực hành của PGS. TS. Nguyễn Thanh Nhã.

---

## CÁCH MỞ VÀ SỬ DỤNG
1. **Mở trực tiếp trên trình duyệt:**
   * Bạn chỉ cần nhấp đúp chuột (Double click) vào file `index.html` trong thư mục này.
   * Trang web sẽ mở ra ngay lập tức trên Google Chrome, Microsoft Edge, Cốc Cốc hoặc Firefox mà không cần cài đặt thêm bất kỳ phần mềm máy chủ nào.
2. **Tiến độ học tập:**
   * Hệ thống tự động ghi nhớ các chương bạn đã hoàn thành vào bộ nhớ máy tính (`localStorage`). Bạn có thể tắt máy và mở lại bất cứ lúc nào mà không sợ mất tiến độ.

---

## CÁC TÍNH NĂNG CHÍNH

### 1. Lý Thuyết Chuyên Sâu (Theory)
* **Bao quát từ Chương 0 đến Chương 8:**
  * **Chương 0 & 1:** Giới thiệu môn học & Cơ sở phần cứng, thông dịch Python.
  * **Chương 2 & 3:** Biến, toán tử, và 4 kiểu dữ liệu nền tảng (List, Tuple, Dict, Set).
  * **Chương 4:** Cấu trúc điều khiển nâng cao (`if-elif-else`, `for`, `while`, so sánh số thực an toàn `math.isclose`).
  * **Chương 5:** Hàm & Module (`*args`, `**kwargs`, cơ chế Pass-by-object-reference, module `vectorEM.py` và `matrixEM.py`, tích phân số).
  * **Chương 6:** Lập trình Hướng đối tượng OOP (`Point2D`, `Triangle`, `Quadrangle` $\rightarrow$ `Rectangle` $\rightarrow$ `Square`).
  * **Chương 7:** Tính toán số NumPy (`linalg.solve`, `inv`, `det`) & Trực quan hóa Matplotlib (Subplot đa khung, công thức LaTeX, vẽ Logo Bách Khoa).
  * **Chương 8:** Lập trình Giao diện Đồ họa GUI Tkinter (Xây dựng phần mềm giải bài toán cơ học kết cấu hoàn chỉnh).

### 2. Sơ Đồ Khối Tương Tác (Mermaid Flowcharts)
* Mọi thuật toán quan trọng đều có sơ đồ khối trực quan:
  * Thuật toán giải phương trình bậc hai đầy đủ các trường hợp suy biến.
  * Thuật toán kiểm tra điểm $D$ thuộc hay không thuộc tam giác $ABC$.
  * Sơ đồ đệ quy tính định thức ma trận vuông cấp $n$ (Laplace expansion).
  * Biểu đồ lớp (Class Diagram) thể hiện mối quan hệ kế thừa hình học.
  * Vòng lặp sự kiện (Event Loop) trong Tkinter GUI.

### 3. Ngân Hàng Bài Tập Thực Hành (Exercises Bank)
* Tích hợp toàn bộ bài tập từ các file `BT Chuong 2`, `3`, `4`, `5`, `5 bis`, `6a`, `7`, `TEST` và `Đề Thi Thử`.
* Mỗi bài tập đều có:
  * Phân tích toán học & cơ học kỹ thuật.
  * Sơ đồ khối Flowchart.
  * Mã nguồn chuẩn kèm nút **Copy Code** tiện lợi.
  * Chú thích các bẫy thường gặp trong đề thi.
  * Bộ lọc linh hoạt theo từng Chương và theo Độ khó (*Dễ, Trung bình, Nâng cao, Đề thi*).

### 4. Trắc Nghiệm Tương Tác (Học Là Nhớ)
* Bộ câu hỏi đánh giá mức độ hiểu sâu bản chất ngôn ngữ và thuật toán.
* Bấm chọn đáp án sẽ lập tức hiển thị Đúng/Sai kèm hộp **Giải thích chi tiết** lý do tại sao máy tính lại hoạt động như vậy.

### 5. Bảng Tra Cứu Nhanh (Cheatsheet)
* Tra cứu nhanh cú pháp f-string, lát cắt danh sách (slicing), các hàm NumPy ma trận, bảng màu/marker Matplotlib, và các công thức cơ kỹ thuật hay dùng nhất.
