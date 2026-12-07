---
tieu_de: 'ĐẶC TẢ CHI TIẾT: `vietos_chu_viet` (NV-A1) VÀ `vietos_bo_go` (NV-A2)'
danh_muc: Ghi chép
chuyen_muc: ghi-chep
slug: dac-ta-chi-tiet-vietos-chu-viet-nv-a1-va-vietos-bo-go-nv-a2
tags:
  - ghi-chep
  - dac-ta-chi
  - 0-nguyen-tac
  - phan-i-vietoschuviet
  - 1-muc-tieu
mo_ta: 'ĐẶC TẢ CHI TIẾT: vietos chu viet (NV-A1) VÀ vietos bo go (NV-A2)'
ngay: '2026-12-07'
anh_bia: https://trungtin87.github.io/tainguyen/hinhanh/og-default.svg
nhap: false
seo_title: 'ĐẶC TẢ CHI TIẾT: `vietos_chu_viet` (NV-A1) VÀ…'
seo_description: 'ĐẶC TẢ CHI TIẾT: vietos chu viet (NV-A1) VÀ vietos bo go (NV-A2)'
---

# ĐẶC TẢ CHI TIẾT: `vietos_chu_viet` (NV-A1) VÀ `vietos_bo_go` (NV-A2)

* **Phiên bản:** 1.0 (06/12/2026) — thuộc bộ đặc tả VietOS v1.1
* **Trạng thái:** bản thiết kế để bắt đầu lập trình. Quy tắc gõ đã được kiểm chứng bằng **bản cài đặt tham chiếu (Python)**: 400/400 ca của bộ 100 câu, 113/113 vector vàng, 96.000 chuỗi phím ngẫu nhiên không lỗi. Bản tham chiếu **không phải sản phẩm** và **không thay cho thử nghiệm trên ứng dụng thật** (GĐ0-03).
* **Thứ tự làm:** `vietos_chu_viet` trước (1 tuần), `vietos_bo_go` sau (3–4 tuần) vì engine dùng lại quy tắc đặt dấu thanh và phân tích âm tiết của `vietos_chu_viet`.

---

## 0. Nguyên tắc chung cho cả hai crate

| # | Nguyên tắc | Cách kiểm tra |
|:-:|:---|:---|
| 1 | **Lõi thuần:** không đọc đĩa, không gọi mạng, không đọc đồng hồ, không phụ thuộc giao diện đồ họa | `cargo tree` không có `std::fs`/`std::net` ở lõi; CI chặn phụ thuộc mới |
| 2 | **Không `unsafe`** trong lõi (`#![forbid(unsafe_code)]`); `unsafe` chỉ nằm ở crate FFI | `cargo geiger` / lint |
| 3 | **Không panic với đầu vào bất kỳ**, kể cả chuỗi không hợp lệ hoặc rất dài; mọi lỗi trả về `Result`/`Option` | Fuzz, thuộc tính `proptest` |
| 4 | **Quy ước đặt tên theo mục 2.12 của đặc tả v1.1:** crate `snake_case`, hàm `snake_case`, kiểu `PascalCase`, tên tiếng Việt không dấu, **không viết tắt tối nghĩa** | Lint tùy biến trong CI |
| 5 | **Đầu ra luôn ở dạng NFC**; đầu vào chấp nhận NFC lẫn NFD | Kiểm thử thuộc tính |
| 6 | **Rust tối thiểu (MSRV) 1.75**; Debian 13 có bản mới hơn | CI chạy trên 1.75 và bản ổn định |
| 7 | `cargo clippy -D warnings`, `cargo fmt --check`, `cargo deny`, `cargo audit` đều sạch | CI |
| 8 | Phiên bản `0.x` cho đến khi tích hợp vào `fcitx5` và `quan_ly_tep`; sau đó khóa `1.0` | Quyết định thủ công |

**Bố cục kho mã (workspace):**

```text
vietos/
  Cargo.toml                       # [workspace]
  crates/
    vietos_chu_viet/
      src/{lib, bang_chu, bo_dau, chuan_hoa, ten_tep, so_sanh, tim_kiem, am_tiet, dat_dau}.rs
      tests/  benches/  du_lieu/
    vietos_bo_go/
      src/{lib, tuy_chon, bo_dem, telex, vni, viqr, chinh_ta, go_tat, hien_thi}.rs
      tests/  benches/  fuzz/
    vietos_bo_go_ffi/              # lớp C ABI (chứa unsafe), sinh header bằng cbindgen
  du_lieu/
    cau_kiem_thu_go.tsv            # 100 câu × Telex/VNI × kiểu cũ/mới
    vector_bo_go.tsv               # 113 vector vàng cho hành vi khó
    thuat_ngu.toml
```

---

# PHẦN I: `vietos_chu_viet` (NV-A1)

## 1. Mục tiêu và phạm vi

**Mục tiêu:** một thư viện nhỏ, nhanh, không phụ thuộc giao diện, gom mọi thao tác chữ tiếng Việt mà nhiều thành phần VietOS cần: bỏ dấu, chuẩn hóa Unicode, tên tệp hợp lệ, sắp xếp đúng thứ tự từ điển, tìm kiếm không phân biệt dấu, phân tích âm tiết và đặt dấu thanh.

**Người dùng của crate này:** `vietos_bo_go` (đặt dấu, kiểm tra chính tả), `quan_ly_tep` (sắp xếp, tìm kiếm, tên tệp), `vietos_vfhs` (sinh tên đăng nhập), `vietos_dich` (áp dụng thuật ngữ), bộ cài.

**Ngoài phạm vi:** dịch máy, tách từ (word segmentation) đa âm tiết, kiểm tra chính tả mức từ, nhận dạng ngôn ngữ, giao diện.

## 2. Cấu hình tính năng (feature flags) và phụ thuộc

| Feature | Mặc định | Tác dụng | Phụ thuộc thêm |
|:---|:-:|:---|:---|
| `chuan_hoa_unicode` | bật | NFC/NFD đầy đủ cho mọi chữ, kể cả chữ không phải tiếng Việt | `unicode-normalization` |
| `am_tiet` | bật | Phân tích âm tiết, đặt dấu thanh | không |
| `serde` | tắt | `Serialize/Deserialize` cho kiểu dữ liệu công khai | `serde` |

**Lõi (bảng chữ cái, bỏ dấu, đặt dấu, âm tiết) không phụ thuộc thư viện ngoài**, để `vietos_bo_go` nhúng vào addon `fcitx5` mà không kéo thêm. Khi tắt `chuan_hoa_unicode`, các hàm chỉ xử lý chữ tiếng Việt và ASCII; chữ khác được giữ nguyên.

## 3. Mô hình dữ liệu

```rust
/// 6 thanh điệu, theo thứ tự từ điển tiếng Việt: ngang, huyền, hỏi, ngã, sắc, nặng.
#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Debug, Hash)]
pub enum DauThanh { Ngang, Huyen, Hoi, Nga, Sac, Nang }

/// Dấu phụ của nguyên âm: mũ (â ê ô), trăng (ă), râu (ơ ư).
#[derive(Clone, Copy, PartialEq, Eq, Debug, Hash)]
pub enum DauPhu { Khong, Mu, Trang, Rau }

/// Một chữ cái tiếng Việt đã tách: chữ cơ sở + dấu phụ + thanh + hoa/thường.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub struct KyTuViet { pub co_so: char /* chữ thường a-z, hoặc 'đ' */, pub dau_phu: DauPhu, pub thanh: DauThanh, pub hoa: bool }
```

* **Bảng chữ cái 29 chữ, theo thứ tự:** `a ă â b c d đ e ê g h i k l m n o ô ơ p q r s t u ư v x y`.
* **Số ký tự dựng sẵn cần hỗ trợ:** 12 nguyên âm cơ sở (a ă â e ê i o ô ơ u ư y) × 6 thanh × 2 kiểu chữ = **144**, cộng `Đ`/`đ`.

## 4. Giao diện lập trình (chữ ký đề xuất)

> Chữ ký dưới đây là thiết kế đề xuất, chưa biên dịch. Khi lập trình có thể điều chỉnh nhỏ nhưng **phải giữ ngữ nghĩa** và kiểm thử ở mục 7.

```rust
// --- bang_chu ---
pub fn phan_tich_ky_tu(c: char) -> Option<KyTuViet>;     // 'ế' -> {co_so:'e', Mu, Sac}
pub fn ghep_ky_tu(k: KyTuViet) -> char;                  // ngược lại, ra ký tự dựng sẵn (NFC)
pub fn la_nguyen_am(c: char) -> bool;                    // 12 nguyên âm cơ sở, mọi dấu

// --- bo_dau ---
pub fn bo_dau_hoan_toan(s: &str) -> String;              // "Nguyễn Đạt" -> "Nguyen Dat"
pub fn bo_dau_thanh(s: &str) -> String;                  // chỉ bỏ 5 dấu thanh: "Nguyễn" -> "Nguyên"
pub fn gap_dau(s: &str) -> String;                       // NFC + bỏ dấu + chữ thường, dùng để so khớp

// --- chuan_hoa ---
pub fn la_nfc(s: &str) -> bool;
pub fn sang_nfc(s: &str) -> String;
pub fn sang_nfd(s: &str) -> String;

// --- ten_tep ---
pub struct TuyChonTenTep { pub tuong_thich_windows: bool, pub toi_da_byte: usize /* mặc định 255 */ }
pub enum LoiTenTep { Rong, DauCham, ChuaKyTuCam(char), QuaDai, TenDanhRieng(String), KetThucBangDauCachHoacCham }
pub fn chuan_hoa_ten_tep(ten: &str, tuy_chon: &TuyChonTenTep) -> Result<String, LoiTenTep>;
pub fn cat_ten_tep(ten: &str, toi_da_byte: usize) -> String;   // cắt ở ranh giới chữ cái, không làm đứt dấu
pub fn tim_ten_trung_sau_chuan_hoa<'a>(ds: &[&'a str]) -> Vec<Vec<&'a str>>;

// --- so_sanh ---
pub fn khoa_sap_xep(s: &str) -> Vec<u8>;                 // khóa so sánh theo byte, dùng cho CSDL/danh sách tệp
pub fn so_sanh_tieng_viet(a: &str, b: &str) -> core::cmp::Ordering;

// --- tim_kiem ---
pub enum CheDoTim { KhongDau, ThongMinh, ChinhXac }
pub struct TuyChonTim { pub che_do: CheDoTim, pub phan_biet_hoa_thuong: bool }
pub fn khop(kho: &str, mau: &str, t: &TuyChonTim) -> bool;
pub fn tim(kho: &str, mau: &str, t: &TuyChonTim) -> Option<core::ops::Range<usize>>;   // khoảng BYTE trong `kho` gốc
pub fn tim_tat_ca(kho: &str, mau: &str, t: &TuyChonTim) -> Vec<core::ops::Range<usize>>;

// --- am_tiet (feature `am_tiet`) ---
pub struct AmTiet { pub phu_am_dau: String, pub nguyen_am: String, pub am_cuoi: String, pub thanh: DauThanh }
pub enum CheDoChinhTa { Tat, Long, Nghiem }
pub fn phan_tich_am_tiet(s: &str) -> Option<AmTiet>;
pub fn la_am_tiet_hop_le(s: &str, che_do: CheDoChinhTa) -> bool;
pub fn la_tien_to_am_tiet_hop_le(s: &str, che_do: CheDoChinhTa) -> bool;    // dành cho bộ gõ

// --- dat_dau ---
pub enum KieuBoDau { Moi, Cu }
pub fn vi_tri_dau(chu: &[KyTuViet], kieu: KieuBoDau) -> Option<usize>;     // chỉ số chữ cái mang dấu
pub fn dat_dau(am_tiet_khong_dau: &str, thanh: DauThanh, kieu: KieuBoDau) -> String;
pub fn doi_kieu_bo_dau(van_ban: &str, tu: KieuBoDau, sang: KieuBoDau) -> String; // "hòa" <-> "hoà" trên cả đoạn văn
```

## 5. Quy tắc nghiệp vụ

### 5.1. Bỏ dấu

* `bo_dau_hoan_toan`: bỏ mọi dấu thanh và dấu phụ; `đ→d`, `Đ→D`; giữ nguyên chữ hoa/thường và ký tự không phải chữ cái. Ví dụ: `Nguyễn Văn Đạt → Nguyen Van Dat`, `ươ → uo`.
* `bo_dau_thanh`: chỉ bỏ 5 dấu thanh, **giữ** dấu phụ và `đ`. Ví dụ: `Nguyễn → Nguyên`, `hoà → hoa`.
* `gap_dau`: `sang_nfc` → `bo_dau_hoan_toan` → chữ thường. Dùng để so khớp. **Không** đổi ký tự không phải chữ cái.

### 5.2. Chuẩn hóa Unicode

* Mọi hàm nhận cả NFC lẫn NFD; kết quả luôn NFC.
* Chữ `đ`/`Đ` không có dạng phân rã, nên không cần xử lý riêng ở NFC/NFD nhưng **phải** được xử lý ở bỏ dấu.

### 5.3. Tên tệp hợp lệ (`chuan_hoa_ten_tep`)

Thứ tự xử lý: (1) chuyển NFC → (2) cắt khoảng trắng đầu và cuối → (3) kiểm tra.

| Điều kiện | Kết quả |
|:---|:---|
| Rỗng sau khi cắt | `Rong` |
| Chính xác `.` hoặc `..` | `DauCham` |
| Chứa `/` hoặc `\0` hoặc ký tự điều khiển (U+0000–U+001F, U+007F) | `ChuaKyTuCam(c)` |
| Dài hơn `toi_da_byte` byte UTF-8 | `QuaDai` (hàm `cat_ten_tep` để cắt chủ động) |
| `tuong_thich_windows = true` và chứa `< > : " \ | ? *` | `ChuaKyTuCam(c)` |
| `tuong_thich_windows = true` và là tên dành riêng (`CON PRN AUX NUL COM1–9 LPT1–9`, không phân biệt hoa/thường, kể cả có đuôi) | `TenDanhRieng(..)` |
| `tuong_thich_windows = true` và kết thúc bằng dấu chấm hoặc dấu cách | `KetThucBangDauCachHoacCham` |

* `tim_ten_trung_sau_chuan_hoa`: gom các tên khác nhau về byte nhưng **trùng nhau sau NFC** (ví dụ tệp từ USB có tên NFD và NFC). `quan_ly_tep` dùng để cảnh báo trước khi sao chép.

### 5.4. Sắp xếp từ điển tiếng Việt (3 mức)

So sánh **cả chuỗi ở mức 1 rồi mới đến mức 2, rồi mức 3** (không so từng chữ một):

1. **Mức 1: chữ cái cơ sở theo bảng 29 chữ.** `a < ă < â < b < c < d < đ < e < ê < g …`. Chữ số và dấu câu xếp **trước** chữ cái, theo mã Unicode. Chữ La-tinh ngoài bảng xếp theo vị trí La-tinh (`f` sau `ê`, `j` sau `i`, `w` sau `v`, `z` sau `y`); chữ cái khác xếp sau cùng.
2. **Mức 2: thanh điệu**, theo thứ tự `ngang < huyền < hỏi < ngã < sắc < nặng`.
3. **Mức 3: hoa/thường**, thường trước hoa.

Hệ quả cần kiểm thử: `ngạc < ngay` (mức 1 quyết định: `c < y`, dù `ạ` có thanh), `ngay < ngày < Ngay`? **Không**: `ngay < Ngay < ngày`? Mức 2 đứng trước mức 3, nên `Ngay < ngày` (cùng mức 1; mức 2: ngang < huyền). Thứ tự đúng là **`ngay < Ngay < ngày < Ngày`**.

`khoa_sap_xep` trả mảng byte để so sánh bằng `memcmp`, thuận tiện lưu CSDL và sắp xếp danh sách tệp lớn.

### 5.5. Tìm kiếm

| `CheDoTim` | Hành vi |
|:---|:---|
| `KhongDau` | Gấp dấu cả hai phía; `tieng` khớp `Tiếng`. |
| **`ThongMinh`** (đề xuất mặc định cho `quan_ly_tep`) | Nếu **mẫu không có dấu nào** → như `KhongDau`. Nếu mẫu có ít nhất một dấu → so khớp **chính xác dấu** (kiểu "smart-case"). Gõ `tiếng` chỉ ra `tiếng`; gõ `tieng` ra cả `tiếng`, `tiêng`... |
| `ChinhXac` | So khớp từng ký tự sau NFC. |

* `phan_biet_hoa_thuong = false`: so khớp không phân biệt hoa/thường theo từng chữ cái tiếng Việt (`Đ` khớp `đ`).
* **Ánh xạ vị trí:** kết quả `Range<usize>` là khoảng byte trong chuỗi **gốc**, kể cả khi chuỗi gốc ở dạng NFD. Cài đặt: duyệt "cụm ký tự" (một chữ cơ sở + các dấu kèm), ghi lại vị trí byte gốc của từng cụm, so khớp trên chuỗi đã gấp rồi quy đổi ngược. Khoảng trả về **không bao giờ cắt giữa một cụm**.

### 5.6. Phân tích âm tiết

Âm tiết = `phụ âm đầu` + `cụm nguyên âm` + `âm cuối`, cộng thanh.

* **27 phụ âm đầu:** `b c ch d đ g gh gi h k kh l m n ng ngh nh p ph qu r s t th tr v x`.
  * `qu`: chữ `u` thuộc phụ âm đầu (`quá`, `quy`).
  * `gi`: chữ `i` thuộc phụ âm đầu **khi sau nó còn nguyên âm** (`giá`, `giữa`, `giếng`). Khi `gi` đứng một mình hoặc theo sau là phụ âm, `i` là nguyên âm (`gì`, `gìn`).
* **Âm cuối (9 mục, gồm rỗng):** `∅ c ch m n ng nh p t`.
* **Cụm nguyên âm thô** (bỏ dấu phụ, 38 mục): `a e i o u y ai ao au ay eo eu ia ie iu oa oe oi ua ue ui uo uy ye uu ieu yeu oai oay oao oeo uai uay uoi uou uye uya uyu`.
* **Cụm không đi với âm cuối** (24 mục): `ai ao au ay eo eu ia iu oi ui uu ieu yeu oai oay oao oeo uai uay uoi uou uya uyu y`.
* **Quy tắc âm cuối "tắc":** `c ch p t` chỉ đi với thanh **sắc hoặc nặng** (hoặc không dấu khi chưa quyết định thanh). Ví dụ `tác`, `tạc` hợp lệ; `tàc` không hợp lệ.

**Ba mức kiểm tra chính tả (`CheDoChinhTa`):**

| Mức | Kiểm tra | Dùng khi |
|:---|:---|:---|
| `Tat` | Không kiểm tra, mọi thứ hợp lệ | Gõ tự do |
| **`Long`** (mặc định) | Phụ âm đầu ∈ 27 mục; cụm nguyên âm thô ∈ bảng 38; âm cuối ∈ 9 mục; cụm "không đi với âm cuối" không có âm cuối; quy tắc âm cuối tắc | Bộ gõ quyết định có biến đổi phím hay không, và có tự khôi phục từ nước ngoài hay không |
| `Nghiem` | `Long` + **luật chính tả** (`k` chỉ trước `i e ê y`; `c` trước các nguyên âm còn lại; `gh`/`ngh` chỉ trước `i e ê`; `g`/`ng` trước các nguyên âm còn lại) + **bảng vần** chính xác sinh từ danh sách âm tiết chuẩn | Kiểm tra chính tả tùy chọn |

* `la_tien_to_am_tiet_hop_le` kiểm tra xem chuỗi đã gõ có thể **trở thành** âm tiết hợp lệ nếu gõ tiếp (ví dụ `ngh`, `qu`, `tr` là tiền tố hợp lệ dù chưa có nguyên âm).
* **Bảng vần chính xác của chế độ `Nghiem` không viết tay trong mã.** Sinh từ tệp `du_lieu/am_tiet_hop_le.txt` bằng công cụ `cong_cu/sinh_bang_van`, kết quả đưa vào mã nguồn dạng hằng. **Cần nguồn dữ liệu có giấy phép phù hợp** (xem câu hỏi mở Q6).

### 5.7. Đặt dấu thanh

Đầu vào: dãy chữ cái (đã tách dấu phụ) và thanh. Đầu ra: chỉ số chữ cái mang dấu thanh.

| # | Điều kiện (áp dụng lần lượt, dừng ở điều kiện đầu tiên khớp) | Dấu thanh đặt ở | Ví dụ |
|:-:|:---|:---|:---|
| 0 | Loại `u` của `qu` và `i` của `gi` (khi sau còn nguyên âm) khỏi danh sách nguyên âm | — | `quá`, `giá` |
| 1 | Chỉ còn **một** nguyên âm | nó | `má`, `bế`, `quý` |
| 2 | Có nguyên âm mang dấu phụ (â ê ô ă ơ ư) | nguyên âm mang dấu phụ **cuối cùng** | `tiếng` (ê), `muốn` (ô), `nước` (ơ), `hoặc` (ă), `thuở` (ơ), `xuất` (â), `lựu` (ư), `tối` (ô), `đều` (ê), `nguyễn` (ê) |
| 3 | **Ba** nguyên âm trở lên, không dấu phụ | nguyên âm **giữa** | `ngoài`, `xoáy`, `khuỷu` |
| 4 | Hai nguyên âm không dấu phụ, **có âm cuối** | nguyên âm thứ **hai** | `toán`, `hoàn`, `loạn` |
| 5 | Hai nguyên âm không dấu phụ, **mở**, cặp `oa`, `oe`, `uy` | **Kiểu mới:** thứ hai. **Kiểu cũ:** thứ nhất | mới `hoà khoẻ thuý`; cũ `hòa khỏe thúy` |
| 6 | Hai nguyên âm không dấu phụ, **mở**, cặp khác | thứ **nhất** | `mái`, `béo`, `mía`, `múa`, `củi`, `hỏi`, `sáu` |

`doi_kieu_bo_dau` chỉ thay đổi các từ rơi vào điều kiện 5 (hoà ↔ hòa, khoẻ ↔ khỏe, thuý ↔ thúy), không đụng vào phần còn lại của văn bản.

## 6. Hiệu năng và an toàn (mục tiêu, đo khi có mã)

| Chỉ tiêu | Mục tiêu |
|:---|:---|
| `vi_tri_dau`, `phan_tich_ky_tu`, `la_tien_to_am_tiet_hop_le` | **không cấp phát bộ nhớ** động |
| `gap_dau` trên văn bản tiếng Việt | ≥ 100 MB/s trên một nhân CPU phổ thông |
| `khoa_sap_xep` chuỗi 16 ký tự | ≤ 1 µs |
| Độ phức tạp mọi hàm | tuyến tính theo độ dài đầu vào |
| Kích thước bảng dữ liệu nhúng | ≤ 16 KiB |
| Chuỗi đầu vào không phải UTF-8 hợp lệ | không thể xảy ra (nhận `&str`); với `&[u8]` thì trả `None`/`Err` |

## 7. Kiểm thử (tiêu chí xong)

1. **Bảng 29 chữ × 6 thanh sắp xếp đúng:** 29 chữ cái, mỗi chữ cùng các thanh có thể có, xáo trộn rồi sắp xếp phải ra đúng thứ tự từ điển (**đã kiểm chứng ở bản tham chiếu**). Chuỗi chuẩn: `a à ả ã á ạ ă ằ ẳ ẵ ắ ặ â ầ ẩ ẫ ấ ậ b c d đ e è ẻ ẽ é ẹ ê ề ể ễ ế ệ g h i ì ỉ ĩ í ị k l m n o ò ỏ õ ó ọ ô ồ ổ ỗ ố ộ ơ ờ ở ỡ ớ ợ p q r s t u ù ủ ũ ú ụ ư ừ ử ữ ứ ự v x y ỳ ỷ ỹ ý ỵ`.
2. **Các cặp so sánh đã kiểm chứng (phải đúng ở bản Rust):**

Xem Phụ lục B (14 cặp/chuỗi).

3. **Bỏ dấu:** `Nguyễn Văn Đạt → Nguyen Van Dat`; `Đặng → Dang`; `ươ → uo`; `hoà → hoa`; `tiếng Việt → tieng Viet`. `gap_dau("TIẾNG Việt") = "tieng viet"`; chuỗi NFD `e\u0302\u0301` gấp thành `e`.
4. **Thuộc tính (`proptest`):**
   * `sang_nfc(sang_nfd(s)) == sang_nfc(s)`;
   * `gap_dau` luôn là ASCII khi `s` chỉ gồm chữ Việt và ASCII;
   * `bo_dau_hoan_toan` bất biến khi áp dụng hai lần;
   * `so_sanh_tieng_viet` là thứ tự toàn phần (phản đối xứng, bắc cầu);
   * `khoa_sap_xep(a) < khoa_sap_xep(b) ⇔ so_sanh_tieng_viet(a,b) == Less`;
   * `tim` trả khoảng nằm trên ranh giới ký tự và khớp lại bằng `khop`;
   * `dat_dau(x, thanh, kieu)` rồi tách thanh ra lại cho đúng `thanh`.
5. **Đặt dấu:** mọi từ trong bộ 100 câu (cả hai kiểu) đặt dấu đúng; bảng điều kiện 0–6 mỗi dòng có ít nhất 3 ví dụ.
6. **Tên tệp:** mỗi dòng của bảng 5.3 có ít nhất một ca đạt và một ca không đạt; cặp tên NFC/NFD trùng nhau được phát hiện.
7. **Phân tích âm tiết:** 100% âm tiết trong bộ 100 câu phải hợp lệ ở chế độ `Long`; tập từ nước ngoài mẫu (`window`, `fix`, `text`, `github`) phải bị loại ở chế độ `Long`.
8. **Độ phủ dòng mã ≥ 90%**, `clippy` sạch, ≥ 1 benchmark `criterion` cho mỗi chỉ tiêu mục 6.

## 8. Tiêu chí hoàn thành và lịch (1 người)

| Ngày | Việc | Sản phẩm |
|:-:|:---|:---|
| 1 | Khung workspace, CI, `bang_chu`, `bo_dau`, `chuan_hoa` | Kiểm thử mục 7.3 đạt |
| 2 | `so_sanh`, `khoa_sap_xep` | Mục 7.1, 7.2 đạt |
| 3 | `ten_tep`, `tim_kiem` (ánh xạ vị trí) | Mục 7.6 và thuộc tính `tim` (7.4) đạt |
| 4 | `am_tiet`, `dat_dau`, `doi_kieu_bo_dau` | Mục 7.5, 7.7 đạt |
| 5 | Benchmark, tài liệu `rustdoc`, ví dụ, rà soát | **Hoàn thành khi:** toàn bộ mục 7 đạt; CI xanh; `cargo doc` không cảnh báo; có `README` tiếng Việt |


---

# PHẦN II: `vietos_bo_go` (NV-A2)

## 1. Mục tiêu, phạm vi, ngoài phạm vi

**Mục tiêu:** engine gõ tiếng Việt **thuần logic**, nhận từng phím và cho biết văn bản đang soạn, độc lập với khung nhập liệu. Cùng một lõi dùng cho:

* addon `fcitx5` (giai đoạn 1 của đặc tả v1.1 dùng `fcitx5-unikey`, engine này thay thế ở giai đoạn 2);
* khung nhập liệu Wayland gốc (`input-method-v2`/`text-input-v3`) về sau;
* ô nhập của ứng dụng Rust viết riêng (không qua khung nhập liệu, ví dụ `cua_so_lenh`).

**Trong phạm vi:** Telex, VNI; kiểu bỏ dấu cũ/mới; hoàn tác; Backspace; kiểm tra chính tả 3 mức; tự khôi phục từ nước ngoài; gõ tắt; hai chế độ hiển thị (soạn thảo và thay thế); lớp C ABI. **Tùy chọn (không chặn 1.0):** VIQR.

**Ngoài phạm vi:** giao diện cấu hình, đọc/ghi tệp cấu hình, kết nối với `fcitx5`/`ibus`/Wayland (thuộc nhóm C, chờ GĐ0), sửa dấu từ đã xác nhận, gợi ý từ, bảng mã khác Unicode (TCVN3, VNI-Windows…).

## 2. Kiến trúc

```text
  Khung nhập liệu (fcitx5 addon / Wayland / ô nhập Rust)         ← KHÔNG thuộc crate này
            │  Phim::{KyTu, Lui, BienGioi, DatLai}
            ▼
  vietos_bo_go_ffi (C ABI, có unsafe, bắt panic)                 ← lớp mỏng
            ▼
  vietos_bo_go (lõi thuần, #![forbid(unsafe_code)])
     ├─ bo_dem      (trạng thái âm tiết đang soạn)
     ├─ telex / vni / viqr  (bảng phím → biến đổi)
     ├─ chinh_ta    (kiểm tra tiền tố/âm tiết, tự khôi phục)
     ├─ go_tat      (từ điển gõ tắt)
     └─ hien_thi    (soạn thảo / thay thế)
            ▼
  vietos_chu_viet (đặt dấu, phân tích âm tiết, bỏ dấu)
```

**Quyết định thiết kế đã chốt:**

1. **Thanh điệu là thuộc tính của âm tiết, không phải của một chữ cái.** Vị trí dấu **tính lại mỗi lần hiển thị**. Nhờ vậy `toasn` (thanh gõ trước âm cuối), `hoaf` đổi kiểu bỏ dấu, hay thêm nguyên âm vào sau đều ra đúng mà không phải "di chuyển dấu".
2. **Mọi biến đổi theo kiểu "thử rồi hoàn lại":** áp dụng thử lên bản sao nhỏ của trạng thái, nếu kết quả không còn là tiền tố âm tiết hợp lệ thì bỏ biến đổi và coi phím là ký tự thường.
3. **Giữ lại chuỗi phím thô** của từ hiện tại để (a) tự khôi phục từ nước ngoài, (b) gõ tắt.
4. **Không tự khôi phục sau khi người dùng chủ động can thiệp** (hoàn tác bằng bấm đôi phím, hoặc Backspace), vì kết quả đó chính là ý người gõ.
5. **Không giữ trạng thái giữa các từ** và không đọc văn bản xung quanh con trỏ.

## 3. Mô hình trạng thái

```rust
pub struct BoGo {
    tuy_chon: TuyChon,
    chu: ArrayVec<ChuCai, 32>,        // các chữ cái đã nhận, mỗi chữ: co_so, dau_phu, hoa
    thanh: DauThanh,                  // thanh của cả âm tiết (Ngang = chưa có)
    phim_tho: ArrayVec<char, 64>,     // phím gốc đã gõ trong từ này
    khoa_phim: BoPhim,                // phím đã bị hoàn tác: phần còn lại của từ chỉ là ký tự thường
    hong: bool,                       // bộ đệm không còn là tiền tố tiếng Việt hợp lệ
    da_sua: bool,                     // đã Backspace trong từ này
    bien_doi_cuoi: Option<BienDoi>,   // biến đổi do phím LIỀN TRƯỚC tạo ra, để hoàn tác
    da_gui: String,                   // chỉ dùng ở chế độ thay thế: chữ đã chèn vào ứng dụng
}
```

**Bất biến (kiểm thử bằng `debug_assert!` và thuộc tính):**

| # | Bất biến |
|:-:|:---|
| I1 | `chu.len() ≤ 32`; vượt quá thì `hong = true` |
| I2 | `thanh ≠ Ngang` ⇒ trong `chu` có ít nhất một nguyên âm |
| I3 | Khi `!hong` và `che_do_chinh_ta ≠ Tat`, `chu` luôn là tiền tố âm tiết hợp lệ (`Long`) |
| I4 | `dang_soan()` luôn ở dạng NFC |
| I5 | Sau `dat_lai()` mọi trường về trạng thái ban đầu |
| I6 | Mọi chuỗi phím trả về `da_xu_ly = true` đều để lại trạng thái thoả I1–I4 |

## 4. Giao diện lập trình

### 4.1. Rust

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug)] pub enum KieuGo { Telex, Vni, Viqr }
// KieuBoDau, CheDoChinhTa: lấy từ vietos_chu_viet

#[derive(Clone, Debug)]
pub struct TuyChon {
    pub kieu_go: KieuGo,                       // mặc định Telex
    pub kieu_bo_dau: KieuBoDau,                // mặc định Moi (xem câu hỏi mở Q2)
    pub che_do_chinh_ta: CheDoChinhTa,         // mặc định Long
    pub tu_khoi_phuc: bool,                    // mặc định true (Q3)
    pub w_dau_thanh_u: bool,                   // Telex: "w" đứng một mình → "ư"; mặc định true (Q1)
    pub bat_go_tat: bool,                      // mặc định false
}

pub enum Phim {
    KyTu(char),        // chữ/số/dấu có thể là phím gõ
    Lui,               // Backspace
    BienGioi(char),    // dấu cách, Enter, Tab, dấu câu: xác nhận từ rồi phím đi tiếp nguyên vẹn
    DatLai,            // đổi tiêu điểm, bấm chuột, phím mũi tên, Ctrl/Alt/Super+phím, Escape
}

pub struct KetQua { pub da_xu_ly: bool }        // false: khung nhập liệu phải chuyển phím gốc đi tiếp

impl BoGo {
    pub fn moi(tuy_chon: TuyChon) -> Self;
    pub fn dat_tuy_chon(&mut self, tuy_chon: TuyChon);       // áp dụng từ phím sau; không đổi từ đang soạn
    pub fn xu_ly_phim(&mut self, phim: Phim) -> KetQua;
    pub fn dang_soan(&self) -> &str;                          // chuỗi đang soạn, NFC (chế độ soạn thảo)
    pub fn xac_nhan(&mut self) -> String;                     // trả chuỗi chốt rồi đặt lại bộ đệm
    pub fn dat_lai(&mut self);
    pub fn dat_tu_dien_go_tat(&mut self, tu_dien: TuDienGoTat);
}

// Chế độ thay thế (cho ứng dụng không có vùng soạn thảo): xem mục 12
pub struct HanhDong { pub xoa_truoc: usize /* số ký tự cần xóa lùi */, pub chen: String }
impl HienThiThayThe {
    pub fn moi(bo_go: BoGo) -> Self;
    pub fn xu_ly_phim(&mut self, phim: Phim) -> (KetQua, HanhDong);
}
```

### 4.2. C ABI (`vietos_bo_go_ffi`, tiêu đề do `cbindgen` sinh)

```c
typedef struct BgBoGo BgBoGo;
typedef struct { uint8_t kieu_go, kieu_bo_dau, che_do_chinh_ta, tu_khoi_phuc, w_dau_thanh_u, bat_go_tat; } BgTuyChon;
typedef struct { uint8_t da_xu_ly; } BgKetQua;
enum { BG_PHIM_KY_TU = 0, BG_PHIM_LUI = 1, BG_PHIM_BIEN_GIOI = 2, BG_PHIM_DAT_LAI = 3 };

uint32_t     bg_phien_ban(void);                                          // phiên bản ABI
BgBoGo*      bg_tao(const BgTuyChon*);                                    // NULL nếu lỗi
void         bg_huy(BgBoGo*);
int          bg_xu_ly_phim(BgBoGo*, uint32_t loai, uint32_t ma_ky_tu, BgKetQua* ra); // 0 = thành công
const char*  bg_dang_soan(const BgBoGo*);                                 // UTF-8 kết thúc NUL, hợp lệ đến lần gọi sau
size_t       bg_xac_nhan(BgBoGo*, char* dem, size_t dung_luong);          // trả số byte cần; cắt cụt không cắt giữa ký tự
void         bg_dat_lai(BgBoGo*);
```

* Một `BgBoGo` cho một ngữ cảnh nhập liệu; **`Send` nhưng không `Sync`**, không dùng chung giữa luồng khi không khóa.
* Không có trạng thái toàn cục. Mọi `panic` bị bắt ở biên (`catch_unwind`) và trả mã lỗi khác 0.
* `repr(C)`, không thay đổi bố cục trong cùng phiên bản `bg_phien_ban()`.

## 5. Bảng phím

### 5.1. Telex

| Phím | Tác dụng | Ví dụ |
|:-:|:---|:---|
| `s f r x j` | thanh sắc, huyền, hỏi, ngã, nặng | `as → á` |
| `z` | xóa thanh | `asz → a` |
| `aa` `ee` `oo` | `â` `ê` `ô` | `vieejt → việt` |
| `aw` | `ă` | `hoawcj → hoặc` |
| `ow` `uw` | `ơ` `ư` | `ow → ơ` |
| `dd` | `đ` | `dduowngf → đường` |
| `w` | quy tắc W1–W6, mục 8 | `duongw → dương` |

* **Phím biến đổi và thanh không phân biệt hoa/thường**; chữ hoa của kết quả theo chữ cái gốc: `Aa → Â`, `DD → Đ`, `dD → đ`, `AS → Á`.
* Thanh và dấu phụ có thể gõ **sau cả âm tiết** (`toans → toán`) hoặc xen giữa (`toasn → toán`).

### 5.2. VNI

| Phím | Tác dụng |
|:-:|:---|
| `1 2 3 4 5` | sắc, huyền, hỏi, ngã, nặng |
| `0` | xóa thanh |
| `6` | mũ cho `a e o` (`â ê ô`) |
| `7` | râu cho `o u` (`ơ ư`); cụm `uo` → `ươ` theo quy tắc W2; `ua` → `ưa` |
| `8` | trăng cho `a` (`ă`) |
| `9` | `đ` |

Khi một chữ số **không áp dụng được** (không có đích hợp lệ), nó là ký tự thường: bộ gõ xác nhận từ rồi chèn chữ số (`co2012` không bị phá số).

### 5.3. VIQR (tùy chọn, giai đoạn 3)

`'` sắc, `` ` `` huyền, `?` hỏi, `~` ngã, `.` nặng; `^` mũ, `(` trăng, `+` râu; `dd` → `đ`; `\` để thoát. Chỉ coi là phím gõ khi liền sau một nguyên âm của từ đang soạn; ngoài ra là dấu câu bình thường. **Không chặn bản 1.0.**

## 6. Thuật toán xử lý một phím

`xu_ly_phim(KyTu(c))`:

```text
1. Nếu hong: ghi c vào phim_tho, thêm c nguyên văn vào chu; trả da_xu_ly = true.
2. phim_tho.push(c). Lấy bien_doi_cuoi_truoc = bien_doi_cuoi.take().
3. Theo kiểu gõ, thử lần lượt (dừng ở bước đầu tiên trả DaApDung hoặc HoanTac):
     Telex:  c ∈ {s,f,r,x,j}  → dat_thanh
             c == z           → xoa_thanh
             c ∈ {a,e,o}      → dau_mu
             c == d           → dd
             c == w           → phim_w
     VNI:    '1'..'5' → dat_thanh; '0' → xoa_thanh; '6' → dau_mu; '7' → rau; '8' → trang; '9' → dd
4. Nếu không bước nào áp dụng: chèn c như chữ cái thường vào chu,
   chuẩn hóa cụm "uơ" (quy tắc R, mục 8), rồi nếu che_do ≠ Tat và chu không còn là
   tiền tố hợp lệ thì hong = true.
```

**Mẫu "thử rồi hoàn lại" cho từng bước biến đổi:**

```text
luu = (chu, thanh);  áp_dụng_biến_đổi();
nếu che_do ≠ Tat và không là_tiền_tố_hợp_lệ(chu, thanh): (chu, thanh) = luu; trả KhongApDung
ngược lại: trả DaApDung
```

### 6.1. Thanh điệu

* Cần có ít nhất một nguyên âm; nếu phím này đã bị khóa thì `KhongApDung`.
* Nếu `thanh` hiện tại đúng bằng thanh của phím → **hoàn tác**: `thanh = Ngang`, khóa phím, chèn phím nguyên văn (`ass → as`). **Không cần liền kề** (`toanss → toans`).
* Ngược lại đặt thanh mới (đổi thanh: `asf → à`). Áp dụng quy tắc âm cuối tắc: nếu âm cuối ∈ `c ch p t` mà thanh ∉ {sắc, nặng} thì `KhongApDung`.

### 6.2. Dấu mũ (`aa` `ee` `oo`, VNI `6`)

* Đích: nguyên âm cuối cùng bằng chữ gõ, **chưa có dấu phụ**, nằm trong **cụm nguyên âm cuối cùng** của từ.
* Nếu không có đích và **phím liền trước** chính là biến đổi mũ vừa áp dụng → **hoàn tác** (`aaa → aa`).

### 6.3. `dd`, VNI `9`

* Đích: chữ cái đầu tiên của từ là `d` chưa biến đổi. Phím liền trước chính là `dd` vừa áp dụng thì hoàn tác (`ddd → dd`).

### 6.4. Hoàn tác (tổng hợp)

| Loại | Điều kiện hoàn tác | Ví dụ |
|:---|:---|:---|
| Thanh | Phím trùng thanh hiện tại (không cần liền kề) | `ass → as`, `toanss → toans` |
| Dấu mũ, `dd` | Phím trùng **và liền ngay** sau biến đổi đó | `aaa → aa`, `ddd → dd` |
| `w`/VNI 7, 8 | Phím trùng và liền ngay sau biến đổi đó; khôi phục cả bộ đệm trước biến đổi | `uww → uw`, `ww → w` |

Sau hoàn tác: phím bị **khóa** trong phần còn lại của từ (`aaaa → aaa`), và từ đó **không tự khôi phục**.

## 7. Backspace và đặt lại

* **Backspace:** nếu bộ đệm rỗng → `da_xu_ly = false` (phím đi tiếp). Ngược lại xóa **chữ cái cuối**, `da_sua = true`, `hong = false`. **Thanh bị bỏ nếu chữ mang thanh bị xóa** hoặc không còn nguyên âm nào; ngược lại thanh được giữ và dấu được tính lại. Ví dụ `vieejt` + Backspace → `việ`; `vieej` + Backspace → `vi`.
* **`BienGioi(c)`:** xác nhận từ (áp dụng tự khôi phục/gõ tắt), trả `da_xu_ly = false` để phím `c` đi tiếp.
* **`DatLai`:** bỏ bộ đệm không xác nhận (khung nhập liệu tự quyết định có chuyển chữ đang soạn vào ứng dụng trước hay không). Gọi khi đổi tiêu điểm, bấm chuột, phím mũi tên/Home/End, Ctrl/Alt/Super + phím, Escape.
* Từ dài quá 32 chữ cái: `hong = true`.

## 8. Quy tắc phím `w`, cụm `uo` và quy tắc R

**Quy tắc `w` (Telex), áp dụng lần lượt, dừng ở quy tắc đầu tiên khớp:**

| # | Điều kiện | Kết quả |
|:-:|:---|:---|
| W0 | Phím liền trước là chính `w` vừa áp dụng | Hoàn tác (khôi phục bộ đệm trước đó) |
| W1 | Không có nguyên âm | Nếu `w_dau_thanh_u`: thêm chữ `ư` (`w → ư`, `nw → nư`). Ngược lại ký tự thường |
| W2 | Cụm chứa `uo` liên tiếp | Cụm đúng `uo`, **không có âm cuối**, phụ âm đầu ∈ {`h`, `kh`, `th`, `qu`}: chỉ `o→ơ` (`thuow → thuơ`, `thuowr → thuở`). Còn lại: `ươ` (`duongw → dương`, `nguoiw → ngươi`, `tuoiw → tươi`) |
| W3 | Cụm đúng `ua`, phụ âm đầu ≠ `qu` | `u→ư` (`muaw → mưa`) |
| W4 | Cụm có `a` | `a→ă` (`quawn → quăn`, `hoawcj → hoặc`) |
| W5 | Cụm có `o` | `o→ơ` |
| W6 | Cụm có `u` | `u→ư` |

Sau mỗi quy tắc kiểm tra tiền tố hợp lệ; không hợp lệ thì bỏ và `KhongApDung`. VNI `7` dùng W2, W3, W5, W6; VNI `8` dùng W4.

**Quy tắc R (chuẩn hóa `uơ`):** khi chèn thêm một chữ cái vào cụm chứa `uơ` mà cụm đó giờ có âm cuối hoặc dài hơn 2 chữ → `u` thành `ư`. Ví dụ `huow` cho `huơ` (từ mở), gõ tiếp `ng` thành `hương`. Nếu không có quy tắc R, `huowng` sai thành `huơng`.

## 9. Kiểm tra chính tả và tự khôi phục

* **Khi gõ (quyết định có biến đổi phím hay không):** dùng `la_tien_to_am_tiet_hop_le` ở chế độ đang chọn. Nếu một chữ thường vừa chèn làm bộ đệm không còn hợp lệ → `hong = true`.
* **Khi `hong` và `tu_khoi_phuc` bật:** `dang_soan()` trả ngay **chuỗi phím thô**, không đợi xác nhận. Ví dụ `window` (sau `w→ư`, `i`, `n` → không hợp lệ) hiển thị `window`; `Facebook`, `github`, `fix` tương tự.
* **Khi xác nhận (không `hong`):** nếu `tu_khoi_phuc` bật và âm tiết **không hợp lệ** (`la_am_tiet_hop_le`) thì xuất chuỗi phím thô. Ví dụ `text`: `x` đặt thanh ngã trên `e`, rồi `t` làm âm cuối tắc với thanh ngã → không hợp lệ → `text`.
* **Không tự khôi phục** nếu `da_sua` hoặc `khoa_phim` không rỗng.
* **Giới hạn đã biết:** từ nước ngoài **trùng một âm tiết hợp lệ** vẫn bị biến đổi (`tax → tã`, `mix → mĩ`). Cách thoát: bấm đôi phím thanh (`taxx → tax`) hoặc tắt bộ gõ tạm thời.

## 10. Gõ tắt

* `TuDienGoTat`: ánh xạ **chuỗi phím thô → chuỗi thay thế**, tối đa 10.000 mục, tra cứu O(1).
* Kích hoạt khi xác nhận (`BienGioi`), so khớp trên `phim_tho` (không phải chuỗi đã biến đổi). Ví dụ khóa `ko` → `không`.
* `giu_kieu_hoa`: khóa gõ `Ko` → `Không`, `KO` → `KHÔNG`.
* **Không kích hoạt** nếu `da_sua` hoặc có hoàn tác.
* Việc đọc/ghi tệp `go_tat.toml` thuộc khung nhập liệu; crate chỉ nhận `TuDienGoTat` đã nạp.

## 11. Bảng tùy chọn và mặc định

| Tùy chọn | Mặc định | Ghi chú |
|:---|:-:|:---|
| `kieu_go` | Telex | |
| `kieu_bo_dau` | Mới (`hoà`) | **Cần bạn xác nhận (Q2)** |
| `che_do_chinh_ta` | Long | `Tat` để gõ tự do, `Nghiem` khi đã có bảng vần |
| `tu_khoi_phuc` | bật | Q3 |
| `w_dau_thanh_u` | bật | Q1 |
| `bat_go_tat` | tắt | |
| Độ dài tối đa của từ | 32 chữ cái (hằng) | |

## 12. Hai chế độ hiển thị cho khung nhập liệu

### 12.1. Chế độ **soạn thảo** (ưu tiên)

1. Khung nhập liệu gọi `xu_ly_phim`; nếu `da_xu_ly = true` thì hiển thị `dang_soan()` làm vùng soạn thảo.
2. Khi gặp `BienGioi`: gọi `xac_nhan()`, **chốt** chuỗi trả về vào ứng dụng, rồi chuyển phím biên giới đi tiếp.
3. Khi `DatLai`: khung nhập liệu quyết định chốt hay bỏ chữ đang soạn (đề xuất: chốt).
4. Phím có Ctrl/Alt/Super: gọi `xac_nhan()`, chốt, rồi chuyển phím đi tiếp.

### 12.2. Chế độ **thay thế** (ứng dụng không có vùng soạn thảo)

`HienThiThayThe` giữ `da_gui` (chữ của từ hiện tại đã chèn vào ứng dụng). Sau mỗi phím tính:

```text
moi = bo_go.dang_soan()
chung = số ký tự chung ở đầu của da_gui và moi
HanhDong { xoa_truoc: số_ký_tự(da_gui) - chung, chen: moi[chung..] }
da_gui = moi
```

Khi xác nhận, nếu chuỗi chốt khác `da_gui` (ví dụ do tự khôi phục), phát thêm một `HanhDong` sửa rồi cho phím biên giới đi tiếp. Việc tạo phím Backspace và chèn chuỗi vào ứng dụng thuộc khung nhập liệu. **Rủi ro:** một số ứng dụng đánh mất hoặc nhân đôi ký tự khi xóa lùi nhanh; ma trận thử ở GĐ0-03 sẽ cho biết.

## 13. Hiệu năng, bộ nhớ, an toàn luồng

| Chỉ tiêu | Mục tiêu |
|:---|:---|
| Thời gian xử lý mỗi phím (P99, máy phổ thông) | ≤ 20 µs |
| Bộ nhớ mỗi ngữ cảnh | ≤ 1 KiB |
| Cấp phát bộ nhớ động trên đường xử lý phím | không có (dùng `ArrayVec`); `dang_soan` trả `&str` từ bộ đệm có sẵn |
| Luồng | `Send`, không `Sync`; không trạng thái toàn cục |
| Mã không an toàn | không có trong lõi |

## 14. Kiểm thử và tiêu chí nghiệm thu

| # | Kiểm thử | Tiêu chí đạt |
|:-:|:---|:---|
| 1 | **Vector vàng** `du_lieu/vector_bo_go.tsv` (113 vector, mọi nhóm A–J, Phụ lục C) | **113/113**, kết quả đúng từng byte so với bản tham chiếu |
| 2 | **Bộ 100 câu** `du_lieu/cau_kiem_thu_go.tsv` × Telex/VNI × kiểu mới/cũ | **400/400** (bản tham chiếu đã đạt) |
| 3 | **Fuzz** chuỗi phím ngẫu nhiên (`cargo-fuzz` ≥ 1 giờ + `proptest` ≥ 10⁶ chuỗi) | 0 panic; mọi đầu ra là NFC; `độ dài ra ≤ độ dài vào + 1`; bất biến I1–I6 luôn đúng. (Bản tham chiếu: 96.000 chuỗi, 0 lỗi) |
| 4 | **Thuộc tính:** (P1) `xac_nhan` hai lần liền cho kết quả rỗng ở lần hai; (P2) `dat_lai` đưa về trạng thái ban đầu; (P3) hai kiểu bỏ dấu chỉ khác nhau ở các từ thuộc nhóm 5 của bảng đặt dấu; (P4) chuỗi phím chỉ gồm chữ cái **không** phải phím biến đổi cho đầu ra giống đầu vào; (P5) mọi âm tiết hợp lệ gõ theo Telex chuẩn ra đúng âm tiết đó | Đạt; P5 ≥ 99,9% khi có danh sách âm tiết chuẩn |
| 5 | **Vi sai** với `fcitx5-unikey` và `ibus-bamboo` trên ≥ 10⁵ âm tiết gõ chuẩn | ≥ 99% trùng; **mọi khác biệt còn lại được liệt kê và duyệt tay**, ghi thành "quyết định thiết kế" |
| 6 | **Hiệu năng:** benchmark `criterion` | Đạt mục 13 |
| 7 | **Độ phủ** ≥ 90% dòng mã lõi; `cargo miri test` lõi sạch; `clippy` sạch | Đạt |
| 8 | **FFI:** chương trình C kiểm thử vòng đời tạo → gõ → xác nhận → hủy, chạy dưới AddressSanitizer | Sạch |
| 9 | **Hồi quy ma trận ứng dụng (GĐ0-03):** tái hiện lỗi đã thấy ở ứng dụng thật thành vector mới | Mỗi lỗi có vector |

## 15. Rủi ro, giới hạn và câu hỏi mở

**Giới hạn đã biết của thiết kế:**

1. Engine **không biết văn bản quanh con trỏ**; nếu khung nhập liệu không báo `DatLai` khi con trỏ nhảy, từ đang soạn có thể bị gộp sai.
2. Từ nước ngoài trùng âm tiết hợp lệ vẫn bị biến đổi (mục 9).
3. Không tự thêm dấu mũ cho `ie/ye/uo` khi gõ thiếu (ví dụ `tiens`); phải gõ `tieens`.
4. Chưa hỗ trợ phím phụ của Telex mở rộng (`[` `]` → `ư` `ơ`).
5. Chưa hỗ trợ bảng mã khác Unicode dựng sẵn.
6. Chế độ `Nghiem` cần danh sách âm tiết chuẩn có giấy phép phù hợp.
7. **Bản tham chiếu chỉ chứng minh quy tắc nhất quán**, không chứng minh hành vi trên ứng dụng thật; quyết định cuối cùng phải dựa trên ma trận GĐ0-03.

**Câu hỏi mở cần bạn quyết:**

| # | Câu hỏi | Đề xuất |
|:-:|:---|:---|
| Q1 | `w` đứng một mình có thành `ư` mặc định không? (tiện cho Telex, nhưng gây phiền khi gõ `www`, `window`, `awk`) | Bật; tự khôi phục xử lý phần lớn từ nước ngoài |
| Q2 | Kiểu bỏ dấu mặc định: mới (`hoà`, `khoẻ`, `thuý`) hay cũ (`hòa`, `khỏe`, `thúy`)? | Chọn theo thói quen đối tượng người dùng; cần xác nhận |
| Q3 | Tự khôi phục từ nước ngoài có bật mặc định không? | Bật |
| Q4 | VIQR có vào bản 1.0 không? | Hoãn sang giai đoạn 3 |
| Q5 | Giấy phép mã nguồn (GPL-3.0-or-later như COSMIC, hay MIT/Apache-2.0)? Addon `fcitx5` sẽ liên kết với thư viện `fcitx5` (LGPL), cần kiểm tra tương thích | Bạn chọn |
| Q6 | Nguồn danh sách âm tiết tiếng Việt chuẩn cho chế độ `Nghiem` và kiểm thử P5 (cần giấy phép cho phép dùng/phân phối lại) | Tìm nguồn mở; nếu không có, tự sinh từ quy tắc và chỉ dùng làm kiểm thử |
| Q7 | Backspace giữ thanh nếu chữ mang thanh còn lại (đã chốt trong đặc tả) có phù hợp thao tác thật không? | Xác nhận sau thử trên ứng dụng thật |

## 16. Lịch (1 người, sau khi `vietos_chu_viet` xong)

| Tuần | Việc | Mốc nghiệm thu |
|:-:|:---|:---|
| 1 | Khung crate, `bo_dem`, Telex (thanh, mũ, `dd`, `w`), đặt dấu qua `vietos_chu_viet` | Vector nhóm A–D đạt; bộ 100 câu qua Telex |
| 2 | VNI, hoàn tác, Backspace, `z`, ranh giới và đặt lại, chính tả `Long`, tự khôi phục, quy tắc R | **113/113 vector; 400/400 ca của bộ 100 câu** |
| 3 | Chế độ soạn thảo và thay thế, gõ tắt, lớp FFI + chương trình C kiểm thử, fuzz | Kiểm thử 3, 8 đạt |
| 4 | Vi sai với `fcitx5-unikey`/`ibus-bamboo`, benchmark, tài liệu `rustdoc`, rà soát, (tùy chọn) VIQR | **Toàn bộ mục 14 đạt**; có `README` tiếng Việt; phát hành `0.1.0` |

**Điều kiện sang nhóm C (tích hợp):** các tiêu chí 1–8 của mục 14 đạt **và** ma trận GĐ0-03 đã chọn khung nhập liệu (`fcitx5`, `ibus` hoặc Wayland gốc).


---

# PHỤ LỤC

## Phụ lục A. Bảng dữ liệu của bản tham chiếu (nguồn cho bảng nhúng trong Rust)

* **Phụ âm đầu (27 mục, gồm `qu`, `gi`):** `b` `c` `ch` `d` `g` `gh` `gi` `h` `k` `kh` `l` `m` `n` `ng` `ngh` `nh` `p` `ph` `qu` `r` `s` `t` `th` `tr` `v` `x` `đ`
* **Cụm nguyên âm thô (38 mục):** `a` `ai` `ao` `au` `ay` `e` `eo` `eu` `i` `ia` `ie` `ieu` `iu` `o` `oa` `oai` `oao` `oay` `oe` `oeo` `oi` `u` `ua` `uai` `uay` `ue` `ui` `uo` `uoi` `uou` `uu` `uy` `uya` `uye` `uyu` `y` `ye` `yeu`
* **Cụm không đi với âm cuối (24 mục):** `ai` `ao` `au` `ay` `eo` `eu` `ia` `ieu` `iu` `oai` `oao` `oay` `oeo` `oi` `uai` `uay` `ui` `uoi` `uou` `uu` `uya` `uyu` `y` `yeu`
* **Âm cuối (9 mục):** `∅` `c` `ch` `m` `n` `ng` `nh` `p` `t`

> Các bảng này là **bản nháp đủ cho chế độ `Long`** và đã qua kiểm chứng trên bộ 100 câu. Chế độ `Nghiem` phải dùng bảng vần sinh từ danh sách âm tiết chuẩn (xem Q6), **không** viết tay thêm.

## Phụ lục B. Bảng cặp so sánh sắp xếp đã kiểm chứng (`vietos_chu_viet`)

| # | Cặp | Lý do |
|:-:|:---|:---|
| 1 | `ngạc` < `ngay` | mức 1: `c < y`, thắng cả thanh |
| 2 | `ngay` < `Ngay` | mức 3: thường trước hoa |
| 3 | `Ngay` < `ngày` | mức 2 (ngang < huyền) đứng trước mức 3 |
| 4 | `ngày` < `Ngày` | mức 3 |
| 5 | `da` < `dạ` | mức 2: ngang < nặng |
| 6 | `dạ` < `đa` | mức 1: `d < đ` |
| 7 | `lan` < `lăn` | mức 1: `a < ă` |
| 8 | `lăn` < `lân` | mức 1: `ă < â` |
| 9 | `bác` < `bạc` | mức 2: sắc < nặng |
| 10 | `ma` < `mà` | mức 2: ngang < huyền |
| 11 | `mã` < `má` | mức 2: ngã < sắc |
| 12 | `9` < `a` | chữ số trước chữ cái |
| 13 | `abc` < `ABC` | mức 3 |
| 14 | `ngay < Ngay < ngày < Ngày` | sắp xếp cả bốn chuỗi cho ra đúng thứ tự này |

## Phụ lục C. Vector vàng của `vietos_bo_go` (113 vector)

Mỗi chuỗi phím được kết thúc bằng một dấu cách để xác nhận từ; kết quả mong đợi **không** tính dấu cách đó. `<LUI>` là Backspace. Tùy chọn mặc định: `chinh_ta=long`, `khoi_phuc=bat`, `w_dau_u=bat`. Tệp gốc: `du_lieu/vector_bo_go.tsv`.

| # | Nhóm | Kiểu gõ | Kiểu bỏ dấu | Tùy chọn | Chuỗi phím (kết thúc bằng một dấu cách xác nhận) | Kết quả mong đợi | Ghi chú |
|:-:|:---|:-:|:-:|:---|:---|:---|:---|
| 1 | A.thanh | telex | moi | — | `as` | `á` |  |
| 2 | A.thanh | telex | moi | — | `af` | `à` |  |
| 3 | A.thanh | telex | moi | — | `ar` | `ả` |  |
| 4 | A.thanh | telex | moi | — | `ax` | `ã` |  |
| 5 | A.thanh | telex | moi | — | `aj` | `ạ` |  |
| 6 | A.thanh | telex | moi | — | `asz` | `a` | z xoa thanh; doi thanh khi bam phim thanh khac; thanh co the go truoc am cuoi |
| 7 | A.thanh | telex | moi | — | `asf` | `à` | z xoa thanh; doi thanh khi bam phim thanh khac; thanh co the go truoc am cuoi |
| 8 | A.thanh | telex | moi | — | `tas` | `tá` |  |
| 9 | A.thanh | telex | moi | — | `tasn` | `tán` |  |
| 10 | A.thanh | telex | moi | — | `toans` | `toán` |  |
| 11 | A.thanh | telex | moi | — | `toasn` | `toán` | z xoa thanh; doi thanh khi bam phim thanh khac; thanh co the go truoc am cuoi |
| 12 | B.dau_phu | telex | moi | — | `aa` | `â` |  |
| 13 | B.dau_phu | telex | moi | — | `aw` | `ă` |  |
| 14 | B.dau_phu | telex | moi | — | `ee` | `ê` |  |
| 15 | B.dau_phu | telex | moi | — | `oo` | `ô` |  |
| 16 | B.dau_phu | telex | moi | — | `ow` | `ơ` |  |
| 17 | B.dau_phu | telex | moi | — | `uw` | `ư` |  |
| 18 | B.dau_phu | telex | moi | — | `dd` | `đ` |  |
| 19 | B.dau_phu | telex | moi | — | `uow` | `ươ` |  |
| 20 | B.dau_phu | telex | moi | — | `uwow` | `ươ` |  |
| 21 | B.dau_phu | telex | moi | — | `duongw` | `dương` |  |
| 22 | B.dau_phu | telex | moi | — | `muaw` | `mưa` | ua (khong sau qu) -> ưa |
| 23 | B.dau_phu | telex | moi | — | `quawn` | `quăn` | sau qu, w tac dong len a |
| 24 | B.dau_phu | telex | moi | — | `hoawcj` | `hoặc` |  |
| 25 | B.dau_phu | telex | moi | — | `thuow` | `thuơ` | ngoai le: uo mo (an cuoi rong) sau h/kh/th/qu -> uơ |
| 26 | B.dau_phu | telex | moi | — | `thuowr` | `thuở` |  |
| 27 | B.dau_phu | telex | moi | — | `huowng` | `hương` | co am cuoi -> ươ |
| 28 | B.dau_phu | telex | moi | — | `tuoiw` | `tươi` |  |
| 29 | B.dau_phu | telex | moi | — | `nguoiwf` | `người` |  |
| 30 | B.dau_phu | telex | moi | — | `dduowngf` | `đường` |  |
| 31 | B.dau_phu | telex | moi | — | `dduowcj` | `được` |  |
| 32 | B.dau_phu | telex | moi | — | `truwowngf` | `trường` |  |
| 33 | B.dau_phu | telex | moi | — | `vieejt` | `việt` |  |
| 34 | B.dau_phu | telex | moi | — | `tieengs` | `tiếng` |  |
| 35 | B.dau_phu | telex | moi | — | `muoons` | `muốn` |  |
| 36 | B.dau_phu | telex | moi | — | `quoocs` | `quốc` |  |
| 37 | B.dau_phu | telex | moi | — | `nuwowcs` | `nước` |  |
| 38 | C.kieu_bo_dau | telex | moi | — | `hoaf` | `hoà` |  |
| 39 | C.kieu_bo_dau | telex | cu | — | `hoaf` | `hòa` |  |
| 40 | C.kieu_bo_dau | telex | moi | — | `khoer` | `khoẻ` |  |
| 41 | C.kieu_bo_dau | telex | cu | — | `khoer` | `khỏe` |  |
| 42 | C.kieu_bo_dau | telex | moi | — | `thuys` | `thuý` |  |
| 43 | C.kieu_bo_dau | telex | cu | — | `thuys` | `thúy` |  |
| 44 | C.kieu_bo_dau | telex | moi | — | `quys` | `quý` |  |
| 45 | C.kieu_bo_dau | telex | cu | — | `quys` | `quý` |  |
| 46 | C.kieu_bo_dau | telex | moi | — | `hoanf` | `hoàn` |  |
| 47 | C.kieu_bo_dau | telex | cu | — | `hoanf` | `hoàn` |  |
| 48 | C.kieu_bo_dau | telex | moi | — | `ngoaif` | `ngoài` |  |
| 49 | C.kieu_bo_dau | telex | cu | — | `ngoaif` | `ngoài` |  |
| 50 | C.kieu_bo_dau | telex | moi | — | `giuwax` | `giữa` |  |
| 51 | C.kieu_bo_dau | telex | cu | — | `giuwax` | `giữa` |  |
| 52 | C.kieu_bo_dau | telex | moi | — | `gias` | `giá` |  |
| 53 | C.kieu_bo_dau | telex | cu | — | `gias` | `giá` |  |
| 54 | C.kieu_bo_dau | telex | moi | — | `chaof` | `chào` |  |
| 55 | C.kieu_bo_dau | telex | cu | — | `chaof` | `chào` |  |
| 56 | C.kieu_bo_dau | telex | moi | — | `khuyur` | `khuỷu` |  |
| 57 | C.kieu_bo_dau | telex | cu | — | `khuyur` | `khuỷu` |  |
| 58 | D.chu_hoa | telex | moi | — | `Vieetj` | `Việt` |  |
| 59 | D.chu_hoa | telex | moi | — | `VIEETJ` | `VIỆT` |  |
| 60 | D.chu_hoa | telex | moi | — | `DDuowngf` | `Đường` |  |
| 61 | D.chu_hoa | telex | moi | — | `Ddaf` | `Đà` |  |
| 62 | D.chu_hoa | telex | moi | — | `dDaf` | `đà` | chu hoa theo chu cai goc; phim bien doi khong phan biet hoa/thuong |
| 63 | D.chu_hoa | telex | moi | — | `AS` | `Á` |  |
| 64 | D.chu_hoa | telex | moi | — | `Aa` | `Â` | chu hoa theo chu cai goc; phim bien doi khong phan biet hoa/thuong |
| 65 | E.hoan_tac | telex | moi | — | `aaa` | `aa` | bam doi phim bien doi = hoan tac, phim thu hai hien nguyen van; sau hoan tac khong tu khoi phuc |
| 66 | E.hoan_tac | telex | moi | — | `ass` | `as` | bam doi phim bien doi = hoan tac, phim thu hai hien nguyen van; sau hoan tac khong tu khoi phuc |
| 67 | E.hoan_tac | telex | moi | — | `ddd` | `dd` | bam doi phim bien doi = hoan tac, phim thu hai hien nguyen van; sau hoan tac khong tu khoi phuc |
| 68 | E.hoan_tac | telex | moi | — | `uww` | `uw` | bam doi phim bien doi = hoan tac, phim thu hai hien nguyen van; sau hoan tac khong tu khoi phuc |
| 69 | E.hoan_tac | telex | moi | — | `toanss` | `toans` | bam doi phim bien doi = hoan tac, phim thu hai hien nguyen van; sau hoan tac khong tu khoi phuc |
| 70 | E.hoan_tac | telex | moi | — | `www` | `ww` | bam doi phim bien doi = hoan tac, phim thu hai hien nguyen van; sau hoan tac khong tu khoi phuc |
| 71 | E.hoan_tac | telex | moi | — | `aaaa` | `aaa` | bam doi phim bien doi = hoan tac, phim thu hai hien nguyen van; sau hoan tac khong tu khoi phuc |
| 72 | F.tu_khoi_phuc | telex | moi | — | `window` | `window` | w->ư roi am tiet khong hop le -> khoi phuc phim goc |
| 73 | F.tu_khoi_phuc | telex | moi | — | `Windows` | `Windows` |  |
| 74 | F.tu_khoi_phuc | telex | moi | — | `fix` | `fix` | f khong phai phu am dau |
| 75 | F.tu_khoi_phuc | telex | moi | — | `text` | `text` | tone nga + am cuoi t khong hop le |
| 76 | F.tu_khoi_phuc | telex | moi | — | `Facebook` | `Facebook` |  |
| 77 | F.tu_khoi_phuc | telex | moi | — | `github` | `github` |  |
| 78 | F.tu_khoi_phuc | telex | moi | — | `tax` | `tã` | Chap nhan nham: "tã" la am tiet hop le |
| 79 | F.tu_khoi_phuc | telex | moi | — | `mix` | `mĩ` | Chap nhan nham: "mĩ" hop le |
| 80 | F.tu_khoi_phuc | telex | moi | — | `taxx` | `tax` | Cach go chu nuoc ngoai trung am tiet hop le: bam doi phim thanh de hoan tac |
| 81 | F.tu_khoi_phuc | telex | moi | khoi_phuc=tat | `window` | `ưindow` | tat tu khoi phuc: giu bo dem da bien doi |
| 82 | F.tu_khoi_phuc | telex | moi | chinh_ta=tat | `tacf` | `tàc` | tat chinh ta: cho phep go tu do |
| 83 | F.tu_khoi_phuc | telex | moi | — | `tacf` | `tacf` | am cuoi c/ch/p/t chi di voi sac/nang -> khong hop le -> khoi phuc |
| 84 | G.phim_w_z | telex | moi | — | `w` | `ư` |  |
| 85 | G.phim_w_z | telex | moi | — | `ww` | `w` |  |
| 86 | G.phim_w_z | telex | moi | — | `nw` | `nư` |  |
| 87 | G.phim_w_z | telex | moi | w_dau_u=tat | `w` | `w` |  |
| 88 | G.phim_w_z | telex | moi | — | `az` | `az` | z khong co thanh de xoa -> hien nguyen van |
| 89 | H.backspace | telex | moi | — | `vieejt<LUI>` | `việ` | xoa chu cuoi, giu thanh vi van con nguyen am mang dau |
| 90 | H.backspace | telex | moi | — | `vieejt<LUI>t` | `việt` |  |
| 91 | H.backspace | telex | moi | — | `vieej<LUI>` | `vi` | nguyen am mang dau bi xoa -> bo thanh |
| 92 | H.backspace | telex | moi | — | `toans<LUI>` | `toá` |  |
| 93 | H.backspace | telex | moi | — | `as<LUI><LUI>` | (rỗng) | xoa het bo dem |
| 94 | H.backspace | telex | moi | — | `aa<LUI>` | (rỗng) |  |
| 95 | I.cau | telex | moi | — | `xin chaof cacs banj` | `xin chào các bạn` |  |
| 96 | I.cau | telex | moi | — | `Vieetj Nam, ddepj!` | `Việt Nam, đẹp!` |  |
| 97 | I.cau | telex | moi | — | `gox ddau 2024` | `gõ đau 2024` | chu so khong bien doi |
| 98 | J.vni | vni | moi | — | `vie6t5` | `việt` |  |
| 99 | J.vni | vni | moi | — | `ngu7o7i2` | `người` |  |
| 100 | J.vni | vni | moi | — | `nguoi72` | `người` |  |
| 101 | J.vni | vni | moi | — | `d9a2` | `đà` |  |
| 102 | J.vni | vni | moi | — | `a8` | `ă` |  |
| 103 | J.vni | vni | moi | — | `o7` | `ơ` |  |
| 104 | J.vni | vni | moi | — | `u7` | `ư` |  |
| 105 | J.vni | vni | moi | — | `toan1` | `toán` |  |
| 106 | J.vni | vni | moi | — | `a1` | `á` |  |
| 107 | J.vni | vni | moi | — | `a66` | `a6` | a66: bam doi 6 -> hoan tac, chu so thu hai hien nguyen van |
| 108 | J.vni | vni | moi | — | `a12` | `à` |  |
| 109 | J.vni | vni | moi | — | `as3` | `as3` |  |
| 110 | J.vni | vni | moi | — | `hoa2` | `hoà` |  |
| 111 | J.vni | vni | cu | — | `hoa2` | `hòa` |  |
| 112 | J.vni | vni | moi | — | `thuo73` | `thuở` | uơ mo sau th |
| 113 | J.vni | vni | moi | — | `huo7ng` | `hương` |  |

## Phụ lục D. Tệp đi kèm trong bộ công cụ `vietos-gd0`

| Tệp | Nội dung |
|:---|:---|
| `tham_chieu/bo_go_tham_chieu.py` | Bản cài đặt tham chiếu Telex + VNI (không phải sản phẩm) |
| `tham_chieu/chu_viet_tham_chieu.py` | Bỏ dấu, gấp dấu, khóa sắp xếp từ điển |
| `tham_chieu/vector_vang.py`, `chay_vector.py`, `chay_corpus.py` | Dữ liệu và bộ chạy kiểm chứng |
| `du_lieu/vector_bo_go.tsv` | 113 vector vàng |
| `du_lieu/cau_kiem_thu_go.tsv` | 100 câu × Telex/VNI × kiểu cũ/mới |
