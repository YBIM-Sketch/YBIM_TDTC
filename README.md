# 🏗️ YBIM TDTC Pro v0.2.1-3D — Phần Mềm Quản Lý Tiến Độ Thi Công BIM 4D/5D & Tối Ưu Hóa AI

[![Build Status](<https://img.shields.io/badge/Build-Succeeded%200%20Errors-success?style=for-the-badge&logo=dotnet>)](https://github.com/)
[![Framework](<https://img.shields.io/badge/.NET-8.0%20WPF%20Native-512BD4?style=for-the-badge&logo=dotnet>)](https://dotnet.microsoft.com/)
[![WebGL](<https://img.shields.io/badge/WebGL-Zero--Wait%203D%2F4D-FF6F00?style=for-the-badge&logo=three.js>)](https://threejs.org/)
[![OpenBIM](<https://img.shields.io/badge/OpenBIM-IFC%204.3%20Native-0072C6?style=for-the-badge>)](https://www.buildingsmart.org/)
[![Graphics](<https://img.shields.io/badge/Engine-SkiaSharp%2060%20FPS-27AE60?style=for-the-badge>)](https://skiasharp.dev/)
[![License](<https://img.shields.io/badge/License-3--Tier%20Commercial-blueviolet?style=for-the-badge>)](De_Xuat_Gia_Ban_Phan_Mem.pdf)

> **YBIM TDTC Pro** (Time, Cost, Trade-off) là ứng dụng Desktop thế hệ mới xây dựng trên nền tảng **.NET 8 WPF Native**, kết hợp sức mạnh của **Động cơ Tiến độ CPM**, **Thuật toán Di truyền (Genetic Algorithm NSGA-II)**, **Mô phỏng Thi công BIM 4D/5D WebGL siêu tốc**, **Tiến độ Xiên Line of Balance (LOB)** và **Động cơ Xuất Video Báo cáo 4K kèm Thuyết minh Giọng nói AI (Edge-TTS)**.

---

## ⚡ Các Tính Năng Đột Phá Mới Nhất (v0.2.1-3D)

### 📈 1. Tiến Độ Xiên / Dây Chuyền SkiaSharp 60 FPS (Line of Balance - LOB)

- **Render 60 FPS siêu mượt**: Sử dụng GPU đồ họa SkiaSharp 2D trực quan hóa các đường xiên dây chuyền (Flowlines) với Trục hoành = Thời gian, Trục tung = Phân đoạn/Tầng (LBS).
- **Phát hiện đụng độ mặt bằng thi công (Location-Time Collision Detection)**: Tự động tính toán điểm cắt không gian - thời gian giữa các tổ đội thi công và vẽ cắm cờ đỏ cảnh báo đụng độ (**Crimson Red `#EF4444` Collision Marker**).

![Đồ thị Tiến độ Xiên Line of Balance SkiaSharp GPU](lob_test_output.png)

---

### 📏 2. Tự Động Hóa Bóc Tách Khối Lượng 5D QTO (`Bim5DQtoService`)

- **Metadata Parser siêu tốc**: Tự động trích xuất các thông số thể tích ($Volume - m^3$), diện tích ($Area - m^2$), chiều dài ($Length - m$) từ thuộc tính Psets trong JSON Metadata IFC 4.3.
- **Tự động liên kết Đơn giá Tài nguyên (`StandardRate`)**: Tự động nhân khối lượng 3D bóc tách được với đơn giá tiêu chuẩn trong bảng Tài nguyên dự án (`YResource.StandardRate`) để tính chi phí dự toán 5D công tác (`Cost = Quantity * UnitPrice`).

---

### 🎮 3. Động Cơ Mô Phỏng BIM 4D WebGL $O(1)$ Cached Indexing

- **Thuật toán Cached Mesh Indexing $O(1)$**: Triệt tiêu hoàn toàn giật lag lặp cây đồ họa Three.js trên từng tick timer (đã kiểm thử mượt mượt trên các mô hình lớn như `56VV-iDECO-DD-BR_GE-M3-MO_M1_TRU_T25.ifc` 13.5 MB).
- **Trực quan hóa Đường găng 4D (Critical Path)**: Tự động tô màu đỏ rực rỡ Crimson (`#EF4444`) cho các cấu kiện thuộc công tác găng đang thi công trong không gian 3D.
- **Thanh tua Timeline Scrubber & Nút Pause/Resume/Speed 1x-10x**: Cho phép kéo tua mượt mượt tiến độ bằng tay và chọn tốc độ tua mô phỏng 1x, 2x, 5x, 10x.

---

### 🧩 3.1 Bộ Công Cụ Gán Dữ Liệu 3D Cho Từng Công Tác (4D Task Assignment Suite)

- **Split-Screen Panel Integration**: Chia đôi màn hình Viewer 3D và Bảng Quản lý Công tác 4D (`ColTaskPanel3D`) với thanh kéo GridSplitter linh hoạt và nút bấm `📊 Bảng Công Tác 4D` trên Ribbon để Ẩn/Hiện 1-click.
- **Trực quan hóa Trạng thái Gán 3D**: Tìm kiếm công tác bằng ô `TxtSearchTask3D` (theo WBS/Tên) và quan sát trực tiếp Badge trạng thái `✓ X Cấu kiện` (Xanh lá) hoặc `Chưa gán` (Xám).
- **Thao tác 1-Click Ribbon & Quick Card**:
  - `🔗 Gán Cấu Kiện Chọn`: Gán danh sách GUID 3D đang chọn trong 3D Viewport cho công tác đang chọn.
  - `👁️ Xem Đã Gán`: Tô màu highlight cấu kiện đã liên kết với công tác.
  - `⚡ Gán Tự Động`: Gán hàng loạt cấu kiện cho công tác theo quy tắc Level/Category.
  - `❌ Xóa Gán`: Xóa liên kết 3D khỏi công tác.

---

### 🔑 4. Động Cơ Cấp Phép Bản Quyền 3 Gói (Basic, Pro, Enterprise)

- **Mã hóa AES-256 6 trường thông tin**: `Email | HardwareId | ExpirationDate | Edition | MaxUsers | MaintenanceDate`.
- **Phân quyền cờ tính năng (`FeatureFlag`)**:
  - 🟢 **BASIC**: Tiến độ CPM cơ bản, Gantt 2D SkiaSharp, Nhập/Xuất Excel & Project XML, Viewer 3D GLB/IFC.
  - 🔵 **PROFESSIONAL**: Đầy đủ tính năng Basic + Tối ưu AI Di truyền GA, Tua 4D Growth Animation, 5D QTO Metadata, Tiến độ Xiên LOB, Xuất Video 4K AI Voiceover & PPTX Vector, QC Audit.
  - 🟣 **ENTERPRISE**: Đầy đủ tính năng Pro + OpenBIM IFC 4.3 WorkSchedule, REST API/SDK ERP Integration, In ấn Gantt TCVN/ISO.

---

### 🏢 5. Bộ Chức Năng Doanh Nghiệp Pro (v0.2.1-PRO)

- **OpenBIM IFC 4.3 WorkSchedule Engine (`Services/IfcWorkScheduleService`)**: Đọc/Ghi dữ liệu tiến độ chuẩn ISO 16739-1:2024 (STEP `.ifc` & `.ifcxml`), bảo toàn ma trận CPM `IfcRelSequence` và liên kết 3D GUID `IfcRelAssignsToProcess`.
- **Embedded REST API Server & SDK ERP Gateway (`Services/ErpRestApiService`)**: Chạy ngầm `HttpListener` trên port 8085 kết nối 2 chiều SAP, Odoo, Bravo ERP với 4 Endpoints (`health`, `tasks`, `evm`, `resources`) và xác thực API Key `X-YBIM-API-Key`.
- **In ấn Vector Gantt TCVN 5671:2012 / ISO 7200 (`Services/TcvnGanttPrintService`)**: Render Khung tên bản vẽ kỹ thuật Việt Nam chuẩn ISO 7200, phân trang A0-A4 (Landscape/Portrait), xem trước realtime, in trực tiếp `PrintDialog` và xuất PDF Vector sắc nét.

---

### 🛡️ 6. Tối Ưu Hóa Trải Nghiệm & Rà Soát Mã Nguồn Tiêu Chuẩn (Global Standards Code Hardening)

- **Strix AI Security Scanner**: Vá triệt để các lỗ hổng Timing Attack trong xác thực REST API (`CryptographicOperations.FixedTimeEquals`) và phòng chống Command Injection trong xử lý quy trình nền. Nâng cấp mã hóa `Rfc2898DeriveBytes` sang tiêu chuẩn HMAC-SHA256 1000 iterations.
- **Làm sạch Mã Nguồn (Clean Code & Warning Elimination)**: Hoàn thành rà soát và triệt tiêu 100% các khối lệnh "nuốt ngoại lệ" rỗng (`catch(Exception) {}`). Nâng cấp các API đồ họa lỗi thời như `SKPaint.TextSize` sang `SKFont.Size` và giải quyết xung đột namespace chuẩn xác.
- **Bản Vá Hiển Thị 3D BIM Viewer**: Sửa đổi luồng khởi chạy WebView2 và tinh chỉnh logic CSS, khắc phục hoàn toàn hiện tượng kẹt màn hình "Engine: Detecting..." (màn hình đen) khi khách hàng mở File chưa gán mô hình BIM. Hiển thị thông báo dẫn đường thân thiện và tự động đồng bộ WebView2 Context vào vùng an toàn của `%LOCALAPPDATA%`.

---

## 🏛️ Sơ Đồ Kiến Trúc Hệ Thống (Clean Architecture)

```mermaid
graph TD
    UI[🖥️ Presentation Layer - WPF / SkiaSharp / WebView2] --> App[⚙️ Application Layer - Services & AI Agents]
    App --> Domain[🧠 Domain Layer - YTask / YResource / CPM Model]
    App --> Infra[💾 Infrastructure Layer - LiteDB / MPXJ / WebGL / Hyperframes]
  
    subgraph "AI & Optimization Engines"
        GA[🧬 Genetic Algorithm NSGA-II]
        TCTO[🚀 Greedy Crashing Optimizer]
        QC[🤖 Agent QC Audit]
        QTO[📏 5D QTO Metadata Engine]
    end
  
    App --> GA
    App --> TCTO
    App --> QC
    App --> QTO
```

---

## 📊 Bảng So Sánh Với Các Phần Mềm Hàng Đầu Thị Trường

| Tiêu Chí So Sánh                             | YBIM TDTC Pro v0.2.1-3D                            | Oracle Primavera P6     | MS Project Pro                                                          | Bentley Synchro 4D   | Bexel Manager             |
| :---------------------------------------------- | :------------------------------------------------- | :---------------------- | :---------------------------------------------------------------------- | :------------------- | :------------------------ |
| **Động cơ Tiến độ & CPM**           | ✅ Chuẩn CPM                                      | 🚀 Tiêu chuẩn vàng   | ✅ Tiêu chuẩn phổ thông                                             | ✅ Tích hợp 4D     | ✅ Tích hợp LOB         |
| **San bằng Tài nguyên**                | 🚀**AI Genetic Algorithm (NSGA-II)**         | ⚠️ Heuristic 1 chiều | ⚠️ Heuristic cơ bản                                                 | ⚠️ Thủ công      | ✅ Rule-based Flowline    |
| **Tối ưu Thời gian - Chi phí (TCTO)** | 🚀**Greedy Crashing & GA**                   | ❌ Không có           | ❌ Không có                                                           | ❌ Không có        | ⚠️ Giới hạn trên QTO |
| **4D BIM Rendering Engine**               | 🚀**Zero-Wait WebGL O(1)**                   | ❌ Phải dùng plugin   | ❌ Không có                                                           | 🚀 4D Advanced       | 🚀 4D/5D Data-driven      |
| **Bóc Khối Lượng 5D QTO**             | 🚀**Tự động từ IFC Psets**               | ❌ Không có           | ❌ Không có                                                           | ⚠️ Phụ thuộc P6  | 🚀 5D QTO Data-driven     |
| **Tiến Độ Xiên (Line of Balance)**    | 🚀**SkiaSharp 60 FPS + Collision**           | ❌ Không có           | ❌ Không có                                                           | ⚠️ Giới hạn      | ✅ Hỗ trợ Flowline      |
| **Báo cáo & Video Truyền thông**      | 🚀**Video 4K Hyperframes + Thuyết minh AI** | ⚠️ Tĩnh (PDF)        | ⚠️ Tĩnh (PDF)                                                        | ⚠️ Render AVI thô | ⚠️ PDF/Excel tĩnh      |
| **Chi phí & Triển khai (TCO)**          | 🚀**Portable LiteDB, 100% Offline**          | ❌ $3,000 - $5,000/năm | ⚠️ $1,000+ / user | ❌ $4,000 - $8,000/năm | ❌ $3,500 - $7,000/năm |                      |                           |

---
---

## 📚 Các Lần Cập Nhật Nâng Cấp Nổi Bật Gần Đây

- **Rà soát An ninh & Bảo mật Strix AI Scanner (v0.2.1-3D):** Gia cố xác thực API Key chống tấn công timing attack bằng `FixedTimeEquals`, mã hóa HMAC-SHA256 chuẩn PBKDF2 và tham số hóa lệnh subprocess `ArgumentList` bảo vệ 100% trước Command Injection.
- **Chuẩn hóa Động cơ Tiến độ CPM & TCTO:** Tính toán Slack theo ngày làm việc thực tế (`YCalendar.GetWorkingDaysBetween`), tịnh tiến ngày tiến độ AI theo lịch làm việc và cố định độ dốc chi phí nén `CostSlope` chuẩn TCTO.
- **Kết xuất Video Báo Cáo & Lọc Lũy Kế Theo Ngày (v0.2.1-3D):** Engine Hyperframes cục bộ & Thuyết minh Giọng nói AI bằng `edge-tts` dynamic duration sync qua `ffprobe`.
- **PowerPoint Slide Vector (.pptx) & S-Curve động:** Xuất bản slide dạng hình vẽ Vector và tích hợp biểu đồ Excel S-Curve nhấp đúp chỉnh sửa trực tiếp.
- **Trình mô phỏng 4D BIM Growth Animation:** Đồng bộ WebView2 + Three.js clipping plane mô phỏng thi công mọc từ dưới lên.
- **Tiện ích PowerToys-like Suite:** Tích hợp File Locksmith, Smart Paste (Ctrl+Shift+V), YBIM Awake, Presentation Mode, Shortcut Guide (F1), WBS Bulk Renamer và Gantt Ruler.

---

## 📞 Liên Hệ & Hỗ Trợ Kỹ Thuật

- **Đơn vị phát triển:** YBIM TDTC Team — Advanced Agentic Coding
- **Hotline / Zalo:** 0917.433.147
- **Tài liệu hướng dẫn:** [Huong_Dan_Su_Dung_YBIM_TDTC.md](Huong_Dan_Su_Dung_YBIM_TDTC.md)
