# Báo cáo bài tập: Xây dựng ứng dụng Android bằng MIT App Inventor

| Thông tin | Nội dung |
|---|---|
| Họ và tên | Bùi Duy Linh |
| Mã số sinh viên | K235480106041 |
| Lớp | K59KTP.K01 |
| Ngày thực hiện | 18/12/2026 |
| Tên dự án | `GiaiToanHCN` |

---

## Mục lục

1. [Tìm hiểu về MIT App Inventor](#1-tìm-hiểu-về-mit-app-inventor)
2. [Bài toán và thiết kế ứng dụng](#2-bài-toán-và-thiết-kế-ứng-dụng)
3. [Lập trình bằng Blocks](#3-lập-trình-bằng-blocks)
4. [Build file APK và mã QR](#4-build-file-apk-và-mã-qr)
5. [Cài đặt và chạy ứng dụng](#5-cài-đặt-và-chạy-ứng-dụng)
6. [Sử dụng ứng dụng và đánh giá kết quả](#6-sử-dụng-ứng-dụng-và-đánh-giá-kết-quả)
7. [Hướng dẫn người khác: vì sao công cụ này "easy"](#7-hướng-dẫn-người-khác-vì-sao-công-cụ-này-easy)
8. [Kết luận](#8-kết-luận)

---

## 1. Tìm hiểu về MIT App Inventor

**MIT App Inventor** là nền tảng lập trình ứng dụng di động bằng cách **kéo thả**, chạy hoàn toàn trên trình duyệt và miễn phí. Công cụ do Google khởi tạo, sau đó được chuyển giao cho MIT (Viện Công nghệ Massachusetts, Hoa Kỳ) phát triển và duy trì. Mục tiêu là giúp người chưa biết lập trình, đặc biệt là học sinh, sinh viên, vẫn tự làm được ứng dụng Android thật.

### Nguyên lý hoạt động

App Inventor dùng **lập trình khối lệnh** (block-based programming). Mỗi khối là một lệnh hoặc một giá trị. Các khối chỉ ghép được với nhau khi đúng logic nên người dùng ít mắc lỗi cú pháp như khi gõ code.

### Các thành phần chính

| Thành phần | Vai trò |
|---|---|
| **Designer** | Thiết kế giao diện: nút bấm, nhãn, ô nhập, hình ảnh, nhiều màn hình |
| **Blocks** | Lập trình hành vi của ứng dụng bằng khối lệnh |
| **Companion** | Ứng dụng trên điện thoại để chạy thử tức thời |
| **Emulator** | Máy ảo để chạy thử khi không có điện thoại |
| **Build** | Xuất file cài đặt **.apk** |

### Ưu điểm và hạn chế

- **Ưu điểm:** miễn phí, không cần cài phần mềm nặng, dễ học, thấy kết quả ngay, phù hợp giảng dạy.
- **Hạn chế:** khó làm ứng dụng lớn và phức tạp, tùy biến giao diện hạn chế, nhiều khối thì khó quản lý, cần Internet khi thiết kế.

---

## 2. Bài toán và thiết kế ứng dụng

**Bài toán:** Nhập chiều dài và chiều rộng của hình chữ nhật, tính **diện tích** và **chu vi**.

- Diện tích = dài × rộng
- Chu vi = (dài + rộng) × 2

### Cấu trúc 3 màn hình

| Màn hình | Nội dung | Thành phần |
|---|---|---|
| **Screen1** | Thông báo bài toán | Label, `btnVaoGiai` (Vào giải toán), `btnTacGia` (Xem thông tin tác giả) |
| **Screen2** | Thông tin tác giả | Label họ tên, lớp, MSSV, `btnQuayLai2` (Quay lại) |
| **Screen3** | Nhập input, giải, output | `txtDai`, `txtRong`, `btnGiai`, `lblKetQua`, `btnQuayLai3` |

### Ảnh giao diện Designer

| Screen1 | Screen2 | Screen3 |
|---|---|---|
| ![Screen1](images/designer-screen1.png) | ![Screen2](images/designer-screen2.png) | ![Screen3](images/designer-screen3.png) |

---

## 3. Lập trình bằng Blocks

### Screen1

```
when btnVaoGiai.Click
do  open another screen  screenName: "Screen3"

when btnTacGia.Click
do  open another screen  screenName: "Screen2"
```

![Blocks Screen1](images/blocks-screen1.png)

### Screen2

```
when btnQuayLai2.Click
do  close screen
```

![Blocks Screen2](images/blocks-screen2.png)

### Screen3

```
when btnQuayLai3.Click
do  close screen

when btnGiai.Click
do  if   txtDai.Text = ""  or  txtRong.Text = ""
    then set lblKetQua.Text to "Vui lòng nhập đủ 2 số"
    else set lblKetQua.Text to join(
            "Diện tích = ",
            txtDai.Text × txtRong.Text,
            "\nChu vi = ",
            (txtDai.Text + txtRong.Text) × 2 )
```

![Blocks Screen3](images/blocks-screen3.png)

**Giải thích:** Khi bấm **Giải**, chương trình kiểm tra hai ô nhập. Nếu một trong hai ô trống thì báo lỗi. Ngược lại, ghép chuỗi gồm diện tích và chu vi rồi hiển thị lên `lblKetQua`. Ký hiệu `\n` dùng để xuống dòng.

---

## 4. Build file APK và mã QR

### Các bước thực hiện

1. Mở dự án trên [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu).
2. Chọn menu **Build → Android App (.apk)**.
3. Đợi 1 đến 3 phút cho đến khi hiện mã QR và nút **Download .apk now**.
4. Tải file `.apk` về máy tính.

![Build APK và mã QR](images/build-qr.png)

### File APK và mã QR dùng để làm gì?

- **File APK** (Android Package) là file cài đặt ứng dụng Android, tương tự file `.exe` trên Windows. Chép file này vào điện thoại hoặc máy ảo Android là cài được ứng dụng mà không cần App Inventor.
- **Mã QR** chứa đường dẫn tải file APK. Dùng điện thoại quét mã sẽ tải thẳng APK về máy để cài, không cần cáp hay chép file. Mã chỉ có hiệu lực trong thời gian ngắn (khoảng 2 giờ), hết hạn thì phải Build lại.

---

## 5. Cài đặt và chạy ứng dụng

### 5.1. Cài trên máy ảo (giả lập)

Giả lập sử dụng: **LDPlayer 14.0.36.0** (chạy trên Windows).

1. Cài và mở LDPlayer, đợi máy ảo khởi động xong.
2. Kéo thả file `.apk` vào cửa sổ giả lập (hoặc dùng chức năng **Install APK**).
3. Đợi cài xong, icon ứng dụng **GiaiToanHCN** xuất hiện trên màn hình máy ảo, bấm vào để chạy.

**Ứng dụng đã cài thành công trên màn hình chính của LDPlayer:**

![App GiaiToanHCN trên LDPlayer](images/emulator-install.png)

**Ứng dụng chạy trên máy ảo:**

| Screen1 (thông báo bài toán) | Screen2 (thông tin tác giả) | Screen3 (giải toán) |
|---|---|---|
| ![Screen1 trên LDPlayer](images/emulator-screen1.png) | ![Screen2 trên LDPlayer](images/emulator-screen2.png) | ![Screen3 trên LDPlayer](images/emulator-screen3.png) |

### 5.2. Cài trên điện thoại Android thật

> **Lưu ý:** Em không có điện thoại Android thật nên **chưa thực hiện** phần này, chỉ chạy thử trên máy ảo LDPlayer (mục 5.1). Dưới đây là quy trình cài đặt trên điện thoại thật theo tìm hiểu của em.

1. Quét mã QR sau khi build (hoặc chép file APK sang điện thoại bằng cáp USB, Zalo, Google Drive).
2. Mở file APK vừa tải. Nếu máy báo chặn, bật **Cho phép cài đặt từ nguồn này** (Install unknown apps) trong Cài đặt.
3. Bấm **Cài đặt**, sau đó bấm **Mở** để chạy ứng dụng.

Cách cài này giống với cách cài trên máy ảo: cùng một file APK, chỉ khác nơi cài đặt.

---

## 6. Sử dụng ứng dụng và đánh giá kết quả

### Quy trình thao tác

1. Màn hình 1: bấm **Xem thông tin tác giả**, sau đó bấm **Quay lại**.
2. Bấm **Vào giải toán**.
3. Nhập chiều dài, chiều rộng và bấm **Giải**.

### Bảng kiểm thử

| STT | Dài | Rộng | Kết quả mong đợi | Kết quả thực tế | Đánh giá |
|---|---|---|---|---|---|
| 1 | 9 | 7 | Diện tích = 63, Chu vi = 32 | Diện tích = 63, Chu vi = 32 | Đạt |
| 2 | 5 | 3 | Diện tích = 15, Chu vi = 16 | `[Điền]` | `[Đạt / Không đạt]` |
| 3 | 10 | 2 | Diện tích = 20, Chu vi = 24 | `[Điền]` | `[Đạt / Không đạt]` |
| 4 | (trống) | 4 | Báo "Vui lòng nhập đủ 2 số" | `[Điền]` | `[Đạt / Không đạt]` |

Ảnh minh họa kiểm thử số 1 (nhập 9 và 7 trên LDPlayer):

![Kết quả kiểm thử](images/emulator-screen3.png)

### Nhận xét và đánh giá

- Ứng dụng có đủ 3 màn hình, chuyển qua lại giữa các màn hình đúng yêu cầu.
- Tính đúng diện tích và chu vi hình chữ nhật.
- Có xử lý trường hợp người dùng bỏ trống ô nhập.
- **Hạn chế:** giao diện còn đơn giản, chưa kiểm tra số âm hoặc chiều dài bằng 0, chưa có định dạng số thập phân đẹp.
- **Hướng cải thiện:** thêm kiểm tra dữ liệu đầu vào, trang trí giao diện, thêm tính năng tính cho các hình khác (tam giác, hình tròn).

---

## 7. Hướng dẫn người khác: vì sao công cụ này "easy"

1. **Không cần cài đặt nặng:** chỉ cần trình duyệt và tài khoản Google.
2. **Thiết kế bằng kéo thả:** muốn thêm nút bấm thì kéo từ danh sách vào màn hình, không phải gõ code giao diện.
3. **Lập trình bằng ghép khối:** các khối chỉ khớp khi đúng logic, giống xếp Lego nên ít lỗi cú pháp.
4. **Chạy thử ngay:** dùng Companion hoặc Emulator thấy kết quả tức thì.
5. **Nhanh ra sản phẩm:** chỉ vài phút là có file APK cài lên điện thoại thật.

---

## 8. Kết luận

Qua bài tập, em đã tìm hiểu được cách MIT App Inventor hoạt động, tự thiết kế và lập trình một ứng dụng Android gồm 3 màn hình giải bài toán tính diện tích và chu vi hình chữ nhật, build ra file APK, cài đặt và chạy thử trên máy ảo LDPlayer. Công cụ phù hợp cho người mới bắt đầu và để tạo nhanh bản mẫu ứng dụng.

---

## Cấu trúc thư mục repo

```
.
├── README.md
├── GiaiToanHCN.aia        # file dự án xuất từ App Inventor
├── GiaiToanHCN.apk        # file cài đặt ứng dụng
└── images/
    ├── designer-screen1.png
    ├── designer-screen2.png
    ├── designer-screen3.png
    ├── blocks-screen1.png
    ├── blocks-screen2.png
    ├── blocks-screen3.png
    ├── build-qr.png
    ├── emulator-install.png
    ├── emulator-screen1.png
    ├── emulator-screen2.png
    └── emulator-screen3.png
```
