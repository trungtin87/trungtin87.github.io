---
tieu_de: 'ĐẶC TẢ DỰ ÁN: HÌNH ÂM NGỮ (HINH AM NGU)'
danh_muc: Bài viết
chuyen_muc: bai-viet
slug: dac-ta-du-an-hinh-am-ngu-hinh-am-ngu
tags:
  - bai-viet
  - dac-ta-du
  - 1-tong-quan
  - 11-tam-nhin
  - 12-nguyen-tac
mo_ta: 'ĐẶC TẢ DỰ ÁN: HÌNH ÂM NGỮ (HINH AM NGU) Phiên bản: 1.0 (Bản phác thảo kiến trúc & sản phẩm) Loại hình: Ứng dụng Web Đa nền tảng (PWA - Progressive…'
ngay: '2026-12-06'
anh_bia: /tainguyen/hinhanh/og-default.svg
nhap: false
seo_title: 'ĐẶC TẢ DỰ ÁN: HÌNH ÂM NGỮ (HINH AM NGU)'
seo_description: 'ĐẶC TẢ DỰ ÁN: HÌNH ÂM NGỮ (HINH AM NGU) Phiên bản: 1.0 (Bản phác thảo kiến trúc & sản phẩm) Loại hình: Ứng dụng Web Đa nền tảng (PWA - Progressive Web…'
---

# ĐẶC TẢ DỰ ÁN: HÌNH ÂM NGỮ (HINH AM NGU)
**Phiên bản:** 1.0 (Bản phác thảo kiến trúc & sản phẩm)  
**Loại hình:** Ứng dụng Web Đa nền tảng (PWA - Progressive Web App) / Local-First  
**Triết lý thiết kế:** *Lấy Hình ảnh làm Tâm điểm – Âm thanh làm Cầu nối – Không dịch trung gian*

---

## 1. TỔNG QUAN DỰ ÁN & MỤC TIÊU

### 1.1. Tầm nhìn sản phẩm
**Hình Âm Ngữ** là hệ thống học đa ngôn ngữ trực quan, giúp người dùng chinh phục cùng lúc tối đa **7 ngôn ngữ** (bao gồm 6 ngôn ngữ phổ biến toàn cầu: *Anh, Tây Ban Nha, Pháp, Ả Rập, Trung Phổ thông, Nga* + *1 ngôn ngữ mẹ đẻ của người dùng*) thông qua phương pháp neo khái niệm bằng hình ảnh (Visual Anchoring) và phản xạ âm thanh (Audio Reflex).

### 1.2. Nguyên tắc cốt lõi (Core Principles)
* **Visual-Centric (Hình ảnh là gốc):** Mọi từ vựng và mẫu câu đều xoay quanh một hình ảnh/biểu tượng đại diện duy nhất. Não bộ liên kết trực tiếp `Hình ảnh <-> Âm thanh` của từng ngôn ngữ mà không cần dịch qua tiếng mẹ đẻ.
* **Local-First & Zero-Server:** Toàn bộ tiến độ học tập, điểm phát âm, lịch ôn tập và dữ liệu gói từ vựng được lưu trữ cục bộ ngay trên thiết bị của người dùng. Không yêu cầu đăng nhập, không thu thập dữ liệu cá nhân, hoạt động mượt mà ngay cả khi ngoại tuyến (Offline).
* **Đa nền tảng từ một mã nguồn:** Phát triển chuẩn Web hiện đại trước (chạy trên mọi trình duyệt PC/Mobile), sau đó đóng gói sang Android/iOS (qua Capacitor) và Desktop (qua Tauri).

---

## 2. ĐỐI TƯỢNG & PHẠM VI NGÔN NGỮ

### 2.1. Danh sách 7 ngôn ngữ hỗ trợ
1. **Tiếng mẹ đẻ của người dùng** (Mặc định: Tiếng Việt `vi-VN`, có thể tùy chọn ngôn ngữ gốc khác).
2. **Tiếng Anh** (`en-US` / `en-GB`) – Ngôn ngữ toàn cầu.
3. **Tiếng Tây Ban Nha** (`es-ES` / `es-419`) – Khu vực châu Mỹ Latinh & Tây Ban Nha.
4. **Tiếng Pháp** (`fr-FR`) – Châu Âu, Bắc/Tây Phi, Canada.
5. **Tiếng Ả Rập** (`ar-SA`) – Trung Đông & Bắc Phi.
6. **Tiếng Trung Phổ thông** (`zh-CN`) – Đông Á & cộng đồng Hoa ngữ toàn cầu.
7. **Tiếng Nga** (`ru-RU`) – Đông Âu & Trung Á.

### 2.2. Cơ chế chọn ngôn ngữ linh hoạt ($N \in [1..7]$)
Người học có thể bật/tắt từ **1 đến 7 ngôn ngữ** bất kỳ lúc nào. Hình khối 3D của thẻ học sẽ tự động biến đổi tương ứng với số ngôn ngữ đang kích hoạt ($N + 1$ mặt).

---

## 3. HỆ THỐNG CƠ CHẾ HỌC TẬP & TƯƠNG TÁC

### 3.1. Thẻ Học Lăng Trụ 3D Động (Dynamic 3D Prism Flashcard)
Thẻ học được thiết kế dưới dạng khối lăng trụ đứng xoay quanh trục dọc (trục Y), bao gồm **1 Mặt Gốc (Hình ảnh)** và **$N$ Mặt Ngôn ngữ**:

| Số ngôn ngữ chọn ($N$) | Tổng số mặt ($N+1$) | Hình khối 3D hiển thị | Góc xoay mỗi lần vuốt |
| :--- | :--- | :--- | :--- |
| **1 ngôn ngữ** | 2 mặt | Thẻ phẳng 3D lật 2 mặt (Flip Card) | $180^\circ$ |
| **2 ngôn ngữ** | 3 mặt | Khối lăng trụ **Tam giác** | $120^\circ$ |
| **3 ngôn ngữ** | 4 mặt | Khối lăng trụ **Tứ giác** | $90^\circ$ |
| **4 ngôn ngữ** | 5 mặt | Khối lăng trụ **Ngũ giác** | $72^\circ$ |
| **5 ngôn ngữ** | 6 mặt | Khối lăng trụ **Lục giác** | $60^\circ$ |
| **6 ngôn ngữ** | 7 mặt | Khối lăng trụ **Thất giác** | $\approx 51.43^\circ$ |
| **7 ngôn ngữ** | 8 mặt | Khối lăng trụ **Bát giác** | $45^\circ$ |

* **Cấu trúc từng mặt:**
  * **Mặt Ảnh (Mặt 0):** Hình ảnh minh họa chuẩn hóa (`.webp` / `.svg`), biểu tượng chủ đề và nút đánh dấu mức độ ghi nhớ tổng quát.
  * **Mặt Ngôn ngữ ($1 \rightarrow N$):** Cờ quốc gia nhỏ ở góc, từ/câu viết chuẩn, phiên âm (IPA / Pinyin / Latinh hóa), **nút Loa TTS** (đọc chuẩn tốc độ 1.0x và nút đọc chậm 0.7x), và nút đánh dấu *"Đã thuộc ngôn ngữ này"*.

### 3.2. Phân hệ Thực hành từ Lõi Hình Ảnh (Practice Modes)
Mọi bài tập đều lấy **Hình ảnh** làm đề bài trung tâm để kích hoạt phản xạ tự nhiên:

1. **Chế độ 1: Hình + Cờ $\rightarrow$ Luyện Phát Âm (Speaking & Scoring)**
   * **Hiển thị:** Màn hình chỉ hiện **Hình ảnh** ở trung tâm và **Lá cờ quốc gia** (ẩn hoàn toàn mặt chữ).
   * **Thao tác:** Người dùng nhấn giữ nút Micro và đọc từ/câu bằng ngôn ngữ tương ứng với lá cờ.
   * **Chấm điểm & Phản hồi:** Hệ thống dùng Web Speech API nhận diện giọng nói, so khớp với đáp án chuẩn bằng thuật toán Levenshtein, chấm điểm thang `0 - 100%` và tô màu từng từ/âm tiết (Xanh: chuẩn, Vàng: gần đúng, Đỏ: sai) kèm nút nghe lại giọng mẫu TTS.
   * **Chế độ nâng cao ("Nhảy cóc đa ngữ"):** Giữ nguyên 1 hình ảnh, hệ thống liên tục đổi ngẫu nhiên lá cờ các ngôn ngữ để luyện phản xạ chuyển đổi ngôn ngữ tức thì.

2. **Chế độ 2: Nghe Âm Thanh $\rightarrow$ Chọn Hình Ảnh (Listening Reflex)**
   * Hệ thống phát âm thanh TTS của một ngôn ngữ ngẫu nhiên, người học chọn đúng 1 trong 4 hình ảnh hiển thị trên màn hình.

3. **Chế độ 3: Ghép Bối Cảnh Hội Thoại (Visual Scene Builder - Dành cho Tầng 2 & 4)**
   * Ghép 2–3 hình ảnh đơn lẻ (ví dụ: *Hình Nhân vật + Hình Quán ăn + Hình Hóa đơn*) để tạo thành ngữ cảnh giao tiếp cho mẫu câu *"Cho tôi tính tiền"*.

---

## 4. LỘ TRÌNH HỌC TẬP PHÂN TẦNG (4 TẦNG TỐT NGHIỆP)

Nội dung học được chia thành 4 tầng tiến hóa liên tục, quản lý theo thuật toán lặp lại ngắt quãng (SRS - Spaced Repetition System) độc lập cho từng mặt ngôn ngữ:

* **Tầng 1 – Nền móng Từ vựng (5.000 từ phổ thông):**
  * Tập trung vào danh từ cụ thể, động từ hành động, tính từ mô tả, số đếm, màu sắc, thời gian dễ minh họa bằng hình ảnh trực quan.
* **Tầng 2 – Phản xạ Giao tiếp (1.500 mẫu câu phổ thông):**
  * Các mẫu câu khung dùng trong du lịch, sinh hoạt hàng ngày, chào hỏi, ăn uống, mua sắm và xử lý tình huống khẩn cấp.
* **Tầng 3 – Mở rộng Chuyên sâu (10.000 từ vựng):**
  * Bao quát các chủ đề đời sống xã hội, cảm xúc, công việc, văn hóa và các khái niệm trừu tượng hơn.
* **Tầng 4 – Làm chủ Ngôn ngữ / Tốt nghiệp (5.000 mẫu câu):**
  * Hoàn thiện kho mẫu câu giao tiếp tự nhiên, thành ngữ cửa miệng, sắc thái biểu cảm đa dạng để đạt ngưỡng giao tiếp thành thạo.

---

## 5. KIẾN TRÚC KỸ THUẬT & CẤU TRÚC DỮ LIỆU

### 5.1. Ngăn xếp công nghệ (Tech Stack)
* **Giao diện & Đồ họa 3D:** HTML5, CSS3 (CSS 3D Transforms `preserve-3d`, `rotateY`, `translateZ` cho hiệu năng mượt trên mọi thiết bị), Vanilla JavaScript / TypeScript (hoặc framework nhẹ).
* **Âm thanh & Giọng nói (Zero-Cost Browser APIs):**
  * **Phát âm (TTS):** `window.speechSynthesis` (tận dụng bộ giọng đọc bản xứ có sẵn trên hệ điều hành Android/iOS/Windows/macOS).
  * **Nhận diện giọng nói (STT):** `window.SpeechRecognition` / `webkitSpeechRecognition` kết hợp `Web Audio API` để vẽ sóng âm (Waveform) theo thời gian thực.
* **Lưu trữ Cục bộ (Local-First Storage):**
  * **IndexedDB:** Lưu trữ cơ sở dữ liệu 15.000 khái niệm, lịch sử điểm phát âm, trạng thái SRS của từng ngôn ngữ trên từng thẻ.
  * **Service Worker & Cache API:** Lưu bộ nhớ đệm toàn bộ mã nguồn và gói hình ảnh đã tải để chạy Offline 100% dưới dạng PWA.
* **Sao lưu & Đồng bộ thủ công:** Tính năng **Xuất/Nhập (Export/Import)** toàn bộ tiến độ học dưới dạng file `.json` gọn nhẹ để người dùng tự lưu trữ hoặc chuyển sang thiết bị khác.

### 5.2. Mô hình Dữ liệu Chuẩn (Schema JSON)

#### A. Bảng Khái niệm Lõi (`concepts.json`)
```json
{
  "id": "t1_0001",
  "tier": 1,
  "topic": "food_and_drink",
  "image": "img/t1/water.webp",
  "lang": {
    "vi": { "text": "Nước", "phonetic": "", "code": "vi-VN" },
    "en": { "text": "Water", "phonetic": "/ˈwɔː.tər/", "code": "en-US" },
    "es": { "text": "Agua", "phonetic": "/ˈa.ɣwa/", "code": "es-ES" },
    "fr": { "text": "Eau", "phonetic": "/o/", "code": "fr-FR" },
    "ar": { "text": "ماء", "phonetic": "/maːʔ/", "code": "ar-SA" },
    "zh": { "text": "水", "phonetic": "shuǐ", "code": "zh-CN" },
    "ru": { "text": "Вода", "phonetic": "/vɐˈda/", "code": "ru-RU" }
  }
}
```

#### B. Bảng Tiến độ Học tập Cục bộ (`user_progress` trong IndexedDB)
```json
{
  "concept_id": "t1_0001",
  "progress_by_lang": {
    "en": { "srs_level": 4, "next_review": 1796544000, "best_pronunciation_score": 95, "mastered": true },
    "es": { "srs_level": 2, "next_review": 1796457600, "best_pronunciation_score": 78, "mastered": false },
    "zh": { "srs_level": 1, "next_review": 1796371200, "best_pronunciation_score": 60, "mastered": false }
  }
}
```

---

## 6. CẤU TRÚC THƯ MỤC DỰ ÁN ĐỀ XUẤT

```text
hinh-am-ngu/
├── index.html                  # Giao diện chính (Khung sân khấu 3D & Khu thực hành)
├── manifest.json               # Cấu hình cài đặt PWA (App icon, tên app, chế độ toàn màn hình)
├── sw.js                       # Service Worker quản lý chạy Offline
├── css/
│   ├── main.css                # Giao diện tổng thể, biến màu, responsive
│   └── prism-3d.css            # Hệ thống hiệu ứng khối lăng trụ 3D biến hình (2 đến 8 mặt)
├── js/
│   ├── app.js                  # Điều phối luồng ứng dụng & cấu hình số ngôn ngữ
│   ├── prism-engine.js         # Thuật toán tính góc quay & bán kính nội tiếp cho khối lăng trụ
│   ├── speech-engine.js        # Quản lý TTS (đọc mẫu) & STT (thu âm + chấm điểm Levenshtein)
│   ├── db-local.js             # Quản lý IndexedDB (lưu tiến độ SRS & xuất/nhập JSON)
│   └── practice-mode.js        # Logic phòng luyện tập (Hình + Cờ, Nhảy cóc đa ngữ)
├── data/
│   ├── tier1_words_5000.json   # Dữ liệu Tầng 1
│   ├── tier2_sentences_1500.json
│   ├── tier3_words_10000.json
│   └── tier4_sentences_5000.json
└── assets/
    ├── flags/                  # Icon cờ 7 quốc gia (.svg)
    └── images/                 # Kho hình ảnh minh họa nén chuẩn (.webp)
```

---

## 7. LỘ TRÌNH PHÁT TRIỂN (ROADMAP)

* **Giai đoạn 1 – Nguyên mẫu Lõi (MVP Web):**
  * Hoàn thiện bộ dựng khối lăng trụ 3D tự co giãn từ 2 đến 8 mặt.
  * Tích hợp bộ đọc TTS và bộ thu âm chấm điểm phát âm cơ bản.
  * Nạp dữ liệu mẫu 100 từ vựng Tầng 1 kèm hình ảnh để kiểm thử trải nghiệm thực tế trên điện thoại và máy tính.
* **Giai đoạn 2 – Hoàn thiện Hệ thống Lưu trữ & PWA:**
  * Xây dựng IndexedDB lưu tiến độ SRS độc lập cho từng ngôn ngữ, màn hình "Hộ chiếu Đa ngôn ngữ" và tính năng Xuất/Nhập file sao lưu `.json`.
  * Tích hợp màn hình kiểm tra gói giọng đọc TTS có sẵn trên thiết bị người dùng.
* **Giai đoạn 3 – Mở rộng Nội dung 4 Tầng:**
  * Biên soạn và chuẩn hóa trọn bộ dữ liệu 4 tầng (5.000 từ $\rightarrow$ 1.500 câu $\rightarrow$ 10.000 từ $\rightarrow$ 5.000 câu) chia thành các gói tải về theo từng chủ đề để tối ưu dung lượng bộ nhớ.
* **Giai đoạn 4 – Đóng gói Đa nền tảng Native:**
  * Đóng gói thành ứng dụng Android/iOS (Capacitor) và ứng dụng Desktop Offline (Tauri).
