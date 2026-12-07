---
tieu_de: BẢN ĐẶC TẢ KỸ THUẬT HỆ ĐIỀU HÀNH VIETOS (PHIÊN BẢN 1.0)
danh_muc: Bài viết
chuyen_muc: bai-viet
slug: ban-dac-ta-ky-thuat-he-dieu-hanh-vietos-phien-ban-1-0
tags:
  - bai-viet
  - ban-dac-ta
  - 1-kien-truc
  - 2-dac-ta
  - 21-tang-1
mo_ta: BẢN ĐẶC TẢ KỸ THUẬT HỆ ĐIỀU HÀNH VIETOS (PHIÊN BẢN 1.0)
ngay: '2026-12-07'
anh_bia: /tainguyen/hinhanh/uploads/20261207-19f58a028d895a3de681c8429a616fb6-gvjd0t.webp
nhap: false
seo_title: BẢN ĐẶC TẢ KỸ THUẬT HỆ ĐIỀU HÀNH VIETOS (PHIÊN BẢN 1.0)
seo_description: BẢN ĐẶC TẢ KỸ THUẬT HỆ ĐIỀU HÀNH VIETOS (PHIÊN BẢN 1.0)
---

# BẢN ĐẶC TẢ KỸ THUẬT HỆ ĐIỀU HÀNH VIETOS (PHIÊN BẢN 1.0)

* **Tên hệ điều hành:** VietOS
* **Triết lý thiết kế:** Thuần Việt hoàn toàn (tiếng Việt không dấu chuẩn hóa ở tầng hệ thống và tiếng Việt có dấu tự nhiên ở tầng giao diện), an toàn bộ nhớ với ngôn ngữ Rust làm nòng cốt, bảo mật phân quyền bắt buộc và trải nghiệm đồ họa tinh gọn, ổn định.
* **Nền tảng lõi:** Nhân Linux LTS trên nền Debian Stable, kết hợp kho gói tách lớp và không gian tên hệ thống tập tin tiếng Việt (V-FHS).

---

## 1. Kiến trúc tổng thể 5 tầng của VietOS

```text
+---------------------------------------------------------------------------------+
| TẦNG 5: QUẢN TRỊ MIỀN, ĐỒNG BỘ & KIỂM SOÁT KHÓA CỨNG (Rust Management Plane)    |
|  • vietos-guardd (Daemon Rust): Chế độ Kiosk, Whitelist chữ ký số ứng dụng     |
|  • Quản trị miền tập trung (FreeIPA/SSSD), đồng bộ dữ liệu, chính sách nhóm     |
+---------------------------------------------------------------------------------+
| TẦNG 4: ỨNG DỤNG LÕI THUẦN RUST & BẢN ĐỊA HÓA SÂU (VietOS Core Suite)           |
|  • Bộ gõ Telex/VNI nhúng tầng Wayland • Trình duyệt tự dịch Anh-Việt tức thì   |
|  • Quản lý tập tin • Xem ảnh • Nghe nhạc • Terminal tiếng Việt tương tác       |
+---------------------------------------------------------------------------------+
| TẦNG 3: TƯƠNG THÍCH ỨNG DỤNG & CÔ LẬP SANDBOX (Isolation & Runtime Layer)       |
|  • Chạy phần mềm Windows (.exe) qua Wine/DXVK tiền tố độc lập                   |
|  • Cô lập tiến trình bằng Bubblewrap (bwrap) & Namespace tách biệt              |
+---------------------------------------------------------------------------------+
| TẦNG 2: ĐỒ HỌA & MÔI TRƯỜNG DESKTOP RUST (Wayland Compositor & Iced UI)         |
|  • Nền tảng COSMIC / Smithay thuần Rust • Bố cục kiểu macOS (Top Bar + Dock)    |
|  • Hiệu ứng đồ họa tối giản (tắt blur nặng), ưu tiên tốc độ phản hồi & ổn định |
+---------------------------------------------------------------------------------+
| TẦNG 1: LÕI BẢO MẬT, HỆ THỐNG TẬP TIN V-FHS & KHO GÓI 2 LỚP (Hardened Core)     |
|  • Debian Stable + Nhân Linux cứng hóa + MAC (SELinux/AppArmor) + IMA/EVM       |
|  • Hệ thống tập tin tiếng Việt không dấu (/he_thong, /ca_nhan, /thiet_bi...)    |
|  • Kho gói .deb 2 lớp (Kho Nền Tảng + Kho VietOS) & phân vùng hệ thống chỉ đọc  |
+---------------------------------------------------------------------------------+
```

---

## 2. Đặc tả chi tiết từng thành phần kỹ thuật

### 2.1. Tầng 1: Lõi bảo mật, Hệ thống tập tin V-FHS & Kho gói 2 lớp
* **Kiến trúc bảo mật lõi (Mô hình Astra Linux):**
  * **Kiểm soát truy cập bắt buộc (MAC):** Kích hoạt SELinux (chế độ `Enforcing`) hoặc AppArmor ở cấp nhân Linux. Mọi tiến trình, tập tin và thiết bị được gắn nhãn mức độ truy cập; ngăn chặn tiến trình cấp thấp xâm nhập dữ liệu hệ thống ngay cả khi xảy ra leo thang đặc quyền cục bộ.
  * **Toàn vẹn mã thực thi (IMA/EVM) & Khóa hệ thống chỉ đọc:** Phân vùng `/he_thong` và `/cau_hinh` được gắn kết ở chế độ bất biến (Immutable / Read-only qua `OverlayFS` hoặc `OSTree`). Tường lửa `nftables` mặc định chặn toàn bộ kết nối đến trái phép.
* **Hệ thống tập tin chuẩn tiếng Việt không dấu (V-FHS):**
  * Thay thế toàn bộ cấu trúc thư mục gốc tiếng Anh truyền thống bằng định danh `snake_case` tiếng Việt không dấu, kết hợp cơ chế ánh xạ không gian tên ẩn (Mount Namespace Bridge) ở giai đoạn `initramfs` để các thư viện kế thừa vẫn hoạt động bình thường mà không làm lộ thư mục tiếng Anh ra giao diện người dùng:
    * `/he_thong`: Thay thế `/usr`, `/bin`, `/sbin`, `/lib` (chứa nhân, thư viện và ứng dụng lõi).
    * `/cau_hinh`: Thay thế `/etc` (toàn bộ tệp cấu hình mạng, bảo mật, hệ thống).
    * `/ca_nhan`: Thay thế `/home` (chứa thư mục người dùng như `tai_lieu`, `hinh_anh`, `am_nhac`, `tai_ve`).
    * `/quan_tri`: Thay thế `/root` (thư mục quản trị tối cao).
    * `/thiet_bi`: Thay thế `/dev` (quản lý bởi `udev`, ví dụ `/thiet_bi/bo_nho`, `/thiet_bi/o_cung_1`).
    * `/tien_trinh`: Thay thế `/proc` và `/sys` (giao tiếp thông số nhân và tiến trình).
    * `/du_lieu_dong`: Thay thế `/var` (nhật ký `nhat_ky`, cơ sở dữ liệu, hàng đợi).
    * `/tam_thoi`: Thay thế `/tmp` và `/run` (lưu trữ trên RAM `tmpfs`).
    * `/ung_dung_ngoai`: Thay thế `/opt` (chứa gói ứng dụng bên thứ ba và sandbox Wine).
    * `/khoi_dong`: Thay thế `/boot` (nhân Linux, `initrd`, bộ nạp khởi động).
    * `/gan_ket`: Thay thế `/mnt` và `/media` (điểm gắn thiết bị lưu trữ gắn ngoài).
* **Kho gói `.deb` tách 2 lớp (Mô hình Deepin/UOS):**
  * **Lớp 1 – Kho Nền Tảng (Base Repo):** Đồng bộ có kiểm duyệt từ kho Debian Stable để đảm bảo tính ổn định cho các thư viện hệ thống cấp thấp và trình điều khiển phần cứng.
  * **Lớp 2 – Kho VietOS (VietOS Repo):** Lưu trữ toàn bộ các gói biên dịch bằng Rust, nhân Linux tùy biến, giao diện, bộ gõ và công cụ quản trị của VietOS để phát hành cập nhật độc lập.

---

### 2.2. Tầng 2: Đồ họa & Môi trường Desktop viết bằng Rust
* **Nền tảng kỹ thuật:** Phát triển dựa trên kiến trúc **COSMIC Desktop** (sử dụng compositor Wayland **Smithay** và thư viện giao diện **Iced** viết bằng Rust). Việc dùng Rust và giao thức Wayland giúp loại bỏ lỗi tràn bộ nhớ ở tầng đồ họa và cô lập hoàn toàn sự kiện bàn phím/chuột giữa các cửa sổ.
* **Bố cục giao diện kiểu macOS:**
  * **Thanh trạng thái trên cùng (Top Bar):** Cố định ở cạnh trên màn hình, hiển thị biểu tượng hệ thống VietOS, tên ứng dụng đang hoạt động, trình chuyển đổi bộ gõ tiếng Việt, trạng thái mạng/âm thanh/pin và đồng hồ.
  * **Thanh công cụ dưới đáy (Dock):** Cố định hoặc tự động ẩn ở cạnh dưới, chứa các ứng dụng lõi được ghim và danh sách ứng dụng đang mở.
* **Tối ưu hiệu năng và độ ổn định:**
  * Loại bỏ các hiệu ứng làm mờ thời gian thực (Gaussian blur) xuyên cửa sổ và các hiệu ứng 3D phức tạp tiêu tốn GPU.
  * Sử dụng kết xuất phần cứng `wgpu` với hoạt ảnh chuyển cảnh ngắn gọn, đổ bóng phẳng (flat shadow), giúp hệ thống khởi động nhanh và hoạt động ổn định trên cả máy cấu hình tầm trung.

---

### 2.3. Tầng 3: Tương thích ứng dụng Windows & Môi trường Sandbox
* **Chạy phần mềm Windows tích hợp:**
  * Tích hợp sẵn **Wine** kết hợp **DXVK** và bộ phông chữ tương thích. Mỗi ứng dụng Windows (`.exe`, `.msi`) khi cài đặt được tự động tạo một tiền tố (Wineprefix) riêng biệt trong `/ung_dung_ngoai`, cho phép khởi chạy trực tiếp từ trình quản lý tập tin hoặc thanh Dock.
* **Cô lập tiến trình bằng Sandbox:**
  * Mọi ứng dụng Windows và phần mềm bên thứ ba đều chạy bên trong vỏ bọc **Bubblewrap (`bwrap`)** với không gian tên (PID, Network, Mount namespace) tách biệt.
  * Ứng dụng mặc định bị chặn quyền đọc thư mục `/ca_nhan` và chỉ được cấp quyền truy cập vào thư mục làm việc được chỉ định hoặc thiết bị phần cứng (webcam, micro) khi có sự cho phép của chính sách hệ thống.

---

### 2.4. Tầng 4: Bộ ứng dụng lõi thuần Rust & Bản địa hóa tiếng Việt toàn diện
Toàn bộ phần mềm mặc định đi kèm hệ điều hành được xây dựng trên ngôn ngữ **Rust** (dùng chung thư viện UI `Iced` để đồng bộ giao diện và tối ưu bộ nhớ):
* **Bộ gõ tiếng Việt tích hợp sâu (`vietos-im`):** Tích hợp trực tiếp vào tầng nhập liệu của Wayland compositor (`text-input` / `input-method` protocol), hỗ trợ kiểu gõ Telex và VNI xuyên suốt từ màn hình đăng nhập, Terminal cho tới ứng dụng Windows chạy qua Wine mà không cần tiến trình nền rời rạc.
* **Trình duyệt web tự động dịch Anh – Việt:** Tích hợp công cụ nhận diện ngôn ngữ tự động dịch toàn bộ nội dung trang web tiếng Anh sang tiếng Việt ngay khi tải trang, kèm nút chuyển đổi nhanh sang bản gốc để đối chiếu thuật ngữ.
* **Bộ ứng dụng hệ thống thuần Rust:**
  * **Quản lý tập tin (`quan_ly_tep`):** Tùy biến từ `cosmic-files`, hỗ trợ xem trước nhanh nội dung tập tin bằng phím Space, phân loại nhãn màu và hiển thị đường dẫn thuần Việt.
  * **Trình xem ảnh (`xem_anh`):** Xây dựng trên `image-rs` và `wgpu`, mở nhanh các định dạng ảnh phổ biến và ảnh RAW, hỗ trợ xoay, cắt cơ bản.
  * **Trình nghe nhạc & đa phương tiện (`nghe_nhac`):** Sử dụng lõi giải mã âm thanh thuần Rust (`Symphonia`) kết hợp `mpv`, hỗ trợ phát nhạc chất lượng cao và quản lý thư viện nhạc offline.
  * **Terminal tiếng Việt (`cua_so_lenh`):** Tích hợp lớp shell thông dịch cú pháp lệnh tiếng Việt không dấu/có dấu ánh xạ sang lệnh hệ thống, kèm bộ thông báo lỗi tiếng Việt rõ ràng, dễ hiểu và cảnh báo an toàn trước các lệnh nguy hiểm.

---

### 2.5. Tầng 5: Quản trị miền, Đồng bộ & Kiểm soát khóa cứng ứng dụng
* **Dịch vụ giám sát hệ thống (`vietos-guardd`):** Viết bằng Rust, chạy dưới quyền hệ thống thông qua `systemd`, giao tiếp nội bộ qua D-Bus và kết nối máy chủ quản trị qua gRPC bảo mật (mTLS).
* **Quản trị miền & Đồng bộ dữ liệu:**
  * Tích hợp **SSSD** kết hợp máy chủ **FreeIPA / Samba AD** để quản lý danh tính tập trung (SSO), phân quyền người dùng theo phòng ban và áp đặt chính sách cấu hình từ xa.
  * Tích hợp dịch vụ đồng bộ thư mục làm việc cá nhân trong `/ca_nhan` qua mạng nội bộ hoặc đám mây riêng.
* **Chế độ kiểm soát khóa cứng ứng dụng (Application Whitelisting & Kiosk Mode):**
  * Kết hợp **fapolicyd** và chữ ký số khóa công khai của VietOS: nhân Linux chỉ cho phép thực thi các tệp nhị phân có chữ ký hợp lệ hoặc nằm trong danh sách cho phép (Allowlist) do quản trị viên ban hành. Mọi tệp thực thi lạ tải từ Internet hoặc USB đều bị từ chối chạy.
  * Khi bật **Chế độ Khóa Cứng (Kiosk / Văn phòng chuẩn hóa)**: ẩn cài đặt hệ thống, khóa quyền truy cập dòng lệnh và chỉ hiển thị đúng các ứng dụng nghiệp vụ được cấp phép trên thanh Dock.

---

## 3. Lộ trình xây dựng dự án (4 Giai đoạn)

* **Giai đoạn 1 – Xây dựng Lõi Hệ Thống & V-FHS (Tuần 1 – 6):**
  * Thiết lập máy chủ xây dựng gói và kho lưu trữ `.deb` 2 lớp trên nền Debian Stable.
  * Cấu hình nhân Linux cứng hóa (SELinux/AppArmor, IMA/EVM, `nftables`).
  * Xây dựng kịch bản `initramfs`, quy tắc `udev` cho `/thiet_bi` và cơ chế ánh xạ không gian tên V-FHS tiếng Việt không dấu.
  * Xuất bản thử nghiệm bản chạy dòng lệnh tối giản (`VietOS-Core.iso`).
* **Giai đoạn 2 – Phát triển Môi trường Đồ họa Rust & Bộ gõ (Tuần 7 – 14):**
  * Biên dịch và tùy biến compositor COSMIC/Smithay sang bố cục Top Bar + Dock kiểu macOS, tối giản hiệu ứng đồ họa.
  * Phát triển và nhúng bộ gõ tiếng Việt (`vietos-im`) vào tầng Wayland.
  * Hoàn thiện trình quản lý đăng nhập thuần Việt và kiểm thử độ ổn định giao diện.
* **Giai đoạn 3 – Phát triển Bộ Ứng dụng Rust & Tầng Sandbox (Tuần 15 – 22):**
  * Đóng gói bộ ứng dụng mặc định bằng Rust (`quan_ly_tep`, `xem_anh`, `nghe_nhac`, `cua_so_lenh` tiếng Việt).
  * Tích hợp trình duyệt web với cơ chế tự động dịch Anh – Việt mặc định.
  * Xây dựng bộ bọc `Bubblewrap + Wine/DXVK` để chạy ứng dụng Windows trong sandbox cô lập.
* **Giai đoạn 4 – Hệ thống Quản trị, Khóa cứng & Đóng gói ISO Hoàn chỉnh (Tuần 23 – 30):**
  * Phát triển daemon quản trị `vietos-guardd` bằng Rust, tích hợp `fapolicyd` khóa cứng danh sách phần mềm và kết nối miền FreeIPA/SSSD.
  * Thiết lập bộ cài đặt đồ họa tiếng Việt (Installer) và quy trình đóng gói tự động ra tệp cài đặt chính thức (`VietOS-1.0.iso`).
  * Kiểm thử tải nặng, kiểm thử xâm nhập bảo mật và sửa lỗi toàn diện.

---

## 4. Bảng giám sát tiến độ dự án VietOS

| Mã hạng mục | Phân hệ / Giai đoạn | Đầu mục công việc cụ thể | Công nghệ / Tiêu chuẩn áp dụng | Sản phẩm đầu ra (Deliverable) | Trạng thái | Tiến độ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GĐ1-01** | Lõi & Kho gói | Dựng hạ tầng kho gói `.deb` 2 lớp và quy trình build tự động | Debian Stable, `reprepro`, `live-build` | Máy chủ kho gói nội bộ & pipeline build ISO | Chưa bắt đầu | 0% |
| **GĐ1-02** | Lõi & Bảo mật | Biên dịch nhân Linux cứng hóa, cấu hình MAC và phân vùng chỉ đọc | Linux Kernel LTS, SELinux/AppArmor, OverlayFS | Gói `vietos-kernel` & chính sách bảo mật lõi | Chưa bắt đầu | 0% |
| **GĐ1-03** | Hệ thống V-FHS | Thiết lập cây thư mục tiếng Việt không dấu, quy tắc `udev` và Mount Namespace | `initramfs`, `udev`, Rust `vietos-init` | Cấu trúc `/he_thong`, `/ca_nhan`, `/thiet_bi` hoạt động | Chưa bắt đầu | 0% |
| **GĐ2-01** | Đồ họa Rust | Tùy biến COSMIC Desktop theo bố cục macOS (Top Bar + Dock), tối giản hiệu ứng | Rust, Smithay, Iced, Wayland | Gói môi trường đồ họa `vietos-desktop` | Chưa bắt đầu | 0% |
| **GĐ2-02** | Nhập liệu | Xây dựng bộ gõ tiếng Việt Telex/VNI tích hợp sâu vào compositor Wayland | Rust, Wayland `input-method` protocol | Dịch vụ `vietos-im` chạy xuyên suốt hệ thống | Chưa bắt đầu | 0% |
| **GĐ3-01** | Ứng dụng Rust | Phát triển bộ ứng dụng lõi: Quản lý file, Xem ảnh, Nghe nhạc, Terminal tiếng Việt | Rust, Iced, `wgpu`, `Symphonia` | Bộ gói `vietos-core-apps` đồng bộ giao diện | Chưa bắt đầu | 0% |
| **GĐ3-02** | Trình duyệt | Cấu hình trình duyệt mặc định tự động dịch trang tiếng Anh sang tiếng Việt | Chromium/Firefox Engine, Extension dịch tự động | Gói `vietos-browser` kèm bộ dịch tích hợp | Chưa bắt đầu | 0% |
| **GĐ3-03** | Sandbox & Wine | Đóng gói lớp tương thích chạy phần mềm Windows trong môi trường cô lập | Wine, DXVK, Bubblewrap (`bwrap`) | Trình khởi chạy `vietos-sandbox` cho tệp `.exe` | Chưa bắt đầu | 0% |
| **GĐ4-01** | Quản trị & Khóa cứng | Viết daemon quản trị tập trung, kết nối miền và cơ chế Whitelist phần mềm | Rust (`vietos-guardd`), `fapolicyd`, IMA/EVM, SSSD | Dịch vụ quản trị miền & chế độ Kiosk khóa cứng | Chưa bắt đầu | 0% |
| **GĐ4-02** | Đóng gói & QA | Xây dựng bộ cài đặt đồ họa tiếng Việt, kiểm thử bảo mật và xuất bản ISO chính thức | Calamares/Rust Installer, bộ kiểm thử tự động | Tệp cài đặt `VietOS-1.0-amd64.iso` hoàn chỉnh | Chưa bắt đầu | 0% |
