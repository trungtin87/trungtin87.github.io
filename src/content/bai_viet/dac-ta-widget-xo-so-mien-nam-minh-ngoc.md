---
tieu_de: 'Đặc tả: Widget Xổ Số Miền Nam (Minh Ngọc)'
danh_muc: Ghi chép
chuyen_muc: ghi-chep
slug: dac-ta-widget-xo-so-mien-nam-minh-ngoc
tags: []
mo_ta: 'Đặc tả: Widget Xổ Số Miền Nam Minh Ngọc Phiên bản 1.0 · Nền tảng: Android · Phạm vi: chỉ miền Nam 1. Tổng quan Ứng dụng Android lấy kết quả xổ số miền Nam từ tr...'
ngay: '2026-12-07'
anh_bia: https://trungtin87.github.io/tainguyen/hinhanh/og-default.svg
nhap: false
---

# Đặc tả: Widget Xổ Số Miền Nam (Minh Ngọc)

Phiên bản 1.0 · Nền tảng: Android · Phạm vi: chỉ miền Nam

## 1. Tổng quan

Ứng dụng Android lấy kết quả xổ số miền Nam từ trang Minh Ngọc, lưu trên điện thoại và hiển thị bằng một widget cỡ 4x6 trên màn hình chính. Widget mặc định hiện 3 đài. Người dùng chuyển ngày và chuyển nhóm đài bằng các nút qua lại. Dữ liệu tự cập nhật mỗi ngày lúc 16:45.

## 2. Mục tiêu và ngoài phạm vi

**Mục tiêu**

- Xem kết quả miền Nam ngay trên màn hình chính, không cần mở app.
- Tự cập nhật hàng ngày, không cần thao tác.
- Xem lại được kết quả của 30 ngày gần nhất, kể cả khi mất mạng.

**Ngoài phạm vi (phiên bản này)**

- Miền Bắc, miền Trung, xổ số điện toán.
- API trung gian hoặc máy chủ riêng.
- Dò vé, thông báo trúng thưởng, dự đoán, thống kê.
- Đồng bộ đám mây, tài khoản người dùng.
- Chuyển ngày/đài bằng cử chỉ vuốt (launcher thường chặn cử chỉ này, nên dùng nút).

## 3. Yêu cầu chức năng

| Mã | Yêu cầu |
| --- | --- |
| CN-01 | Widget cỡ 4x6, cho phép đổi kích thước theo cả hai chiều. |
| CN-02 | Mặc định hiện 3 đài. Ngày có hơn 3 đài (thứ Bảy có 4 đài) thì chia thành nhiều trang, mỗi trang tối đa 3 đài. |
| CN-03 | Có cặp nút ◀ ▶ để chuyển trang đài. Hiển thị "Đài x/y". |
| CN-04 | Có cặp nút ◀ ▶ để chuyển ngày. Hiển thị ngày dạng dd/MM/yyyy. Chỉ cho lùi tối đa 30 ngày, không tiến quá hôm nay. |
| CN-05 | Khi đổi ngày, trang đài quay về trang đầu. |
| CN-06 | Mỗi đài hiển thị đủ các giải: 8, 7, 6, 5, 4, 3, 2, 1 và đặc biệt. |
| CN-07 | Tự lấy dữ liệu lúc 16:45 mỗi ngày. Nếu trang chưa có đủ kết quả thì thử lại mỗi 5 phút, tối đa 6 lần. |
| CN-08 | Dữ liệu lưu trên máy. Sau mỗi lần cập nhật thành công, xoá dữ liệu cũ hơn 30 ngày. |
| CN-09 | Mất mạng hoặc cập nhật lỗi thì widget vẫn hiện dữ liệu đã lưu. |
| CN-10 | Ngày không có dữ liệu thì hiện dòng "Chưa có dữ liệu ngày này". |
| CN-11 | Sau khi khởi động lại máy, báo thức 16:45 được đặt lại tự động. |
| CN-12 | Lần mở app đầu tiên: đặt báo thức và chạy cập nhật ngay một lần. |

## 4. Giao diện widget 4x6

Kích thước tối thiểu khoảng 250dp x 390dp.

```
┌──────────────────────────────┐
│  ◀       02/12/2026       ▶  │   thanh chọn ngày
├──────────┬─────────┬─────────┤
│ Đài 1    │ Đài 2   │ Đài 3   │   tên đài (đậm)
│ Giải 8   │ ...     │ ...     │
│ Giải 7   │         │         │
│ ...      │         │         │
│ Đặc biệt │         │         │
├──────────┴─────────┴─────────┤
│  ◀        Đài 1/2        ▶   │   thanh chọn đài
└──────────────────────────────┘
```

- Chữ giải từ 10sp trở lên, giải đặc biệt in đậm.
- Vùng bấm của nút tối thiểu 48dp.
- Hỗ trợ nền sáng; chế độ tối để giai đoạn sau.

## 5. Luồng dữ liệu và lịch cập nhật

1. Báo thức 16:45 (AlarmManager, không cần quyền báo thức chính xác) kích hoạt bộ thu sóng.
2. Bộ thu sóng đặt lại báo thức cho ngày kế tiếp và đưa một công việc vào WorkManager.
3. Công việc tải trang Minh Ngọc, đọc kết quả miền Nam của hôm nay.
4. Kiểm tra đủ kết quả: có ít nhất 3 đài và giải đặc biệt của mọi đài có đủ 6 chữ số.
5. Nếu đủ: lưu vào cơ sở dữ liệu, xoá dữ liệu cũ hơn 30 ngày, làm mới widget.
6. Nếu chưa đủ hoặc lỗi mạng: thử lại sau 5 phút (chính sách lùi tuyến tính), tối đa 6 lần rồi dừng.

Ghi chú về giờ quay: miền Nam quay khoảng 16:15 đến 16:30 tuỳ nguồn, nên mốc 16:45 để chừa thời gian cho trang cập nhật.

## 6. Mô hình dữ liệu

Bảng `ket_qua_dai` (Room):

| Cột | Kiểu | Ý nghĩa |
| --- | --- | --- |
| ngay | Chuỗi ISO (2026-12-02) | Khoá chính, phần 1 |
| tenDai | Chuỗi | Khoá chính, phần 2 |
| thuTuDai | Số nguyên | Thứ tự hiển thị trong ngày |
| noiDungJson | Chuỗi JSON | Tên giải → danh sách số trúng, ví dụ {"Giai 8":\["12"\],"Dac biet":\["123456"\]} |

- Xoá dữ liệu cũ: `ngay < hôm nay - 30 ngày`.
- Trạng thái xem của widget (ngày đang xem, trang đài) lưu bằng Preferences của Glance, tách khỏi cơ sở dữ liệu.

## 7. Kiến trúc và công nghệ

| Thành phần | Lựa chọn |
| --- | --- |
| Ngôn ngữ | Kotlin |
| Widget | Jetpack Glance (targetCellWidth=4, targetCellHeight=6) |
| Đọc trang web | Jsoup, tách riêng trong một lớp `BoDocMinhNgoc` |
| Lưu trữ | Room |
| Nền | WorkManager + AlarmManager |
| Quy ước đặt tên | Tên hàm, biến, lớp bằng tiếng Việt rõ nghĩa (camelCase) |

Tách riêng lớp đọc dữ liệu để khi Minh Ngọc đổi giao diện, chỉ phải sửa đúng một file.

## 8. Quyền và cấu hình

- `INTERNET`
- `RECEIVE_BOOT_COMPLETED`
- Không cần quyền báo thức chính xác, không cần quyền thông báo.
- minSdk đề xuất: 26. Với máy dưới Android 12, widget dùng minWidth/minHeight thay cho số ô.

## 9. Xử lý lỗi

| Tình huống | Hành vi |
| --- | --- |
| Mất mạng | Thử lại theo lịch, widget giữ dữ liệu cũ |
| Trang đổi giao diện, không đọc được | Coi như chưa đủ kết quả, thử lại rồi dừng; giữ dữ liệu cũ |
| Trang đã có ngày mới nhưng chưa có kết quả | Không ghi đè, chờ lần thử sau |
| Hết 6 lần thử | Dừng đến báo thức hôm sau |
| Máy đang tiết kiệm pin hoặc hãng máy chặn nền | Cập nhật có thể trễ; hướng dẫn người dùng tắt tối ưu pin cho app |

## 10. Rủi ro

- **Đọc HTML dễ vỡ:** phụ thuộc cấu trúc trang Minh Ngọc. Selector cần được kiểm tra trên HTML thật; hiện chưa xác minh.
- **Điều khoản sử dụng:** cần xem điều khoản của Minh Ngọc về việc lấy dữ liệu tự động. Để giảm tải, mỗi máy chỉ gọi tối đa 7 lần mỗi ngày (1 lần chính và các lần thử lại).
- **Hãng máy chặn nền:** Xiaomi, Oppo, Vivo thường trễ hoặc huỷ báo thức.
- **Lịch sử:** máy mới cài chỉ có dữ liệu từ ngày cài; 30 ngày đầy dần theo thời gian, trừ khi bổ sung chức năng lấy bù.

## 11. Kiểm thử

- Kiểm thử đơn vị: đọc HTML mẫu đã lưu, kiểm tra đủ kết quả, xoá dữ liệu cũ đúng mốc 30 ngày, giới hạn nút chuyển ngày.
- Kiểm thử giao diện widget: ngày 3 đài, ngày 4 đài (thứ Bảy), ngày không có dữ liệu, đổi kích thước widget.
- Kiểm thử thủ công: chuyển múi giờ, khởi động lại máy, tắt mạng lúc 16:45, chế độ tiết kiệm pin.

## 12. Lộ trình

1. **Bản 1:** đọc dữ liệu, lưu máy, widget 4x6 với hai cặp nút, báo thức 16:45 (phạm vi tài liệu này).
2. **Bản 2:** lấy bù 30 ngày khi cài lần đầu (nếu trang có địa chỉ theo ngày), chế độ tối.
3. **Bản 3 (nếu cần):** nút làm mới thủ công, thông báo khi có kết quả mới.

## 13. Câu hỏi còn mở

- Cấu trúc HTML thật của khối kết quả miền Nam trên Minh Ngọc.
- Minh Ngọc có địa chỉ riêng cho từng ngày để lấy bù lịch sử hay không.
- Có cần nút làm mới thủ công trên widget hay không.
- Tên và biểu tượng của ứng dụng.
