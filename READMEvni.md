# Hướng dẫn Cài đặt Môi trường Thiết kế & Mô phỏng Silicon Photonics Mã nguồn mở (Không cần Bản quyền Lumerical)

Tài liệu này hướng dẫn từng bước thiết lập môi trường thiết kế layout và mô phỏng mạch quang tích hợp (Photonic Integrated Circuits - PICs) hoàn toàn miễn phí trên hệ điều hành **Linux (Ubuntu)** bằng **KLayout**, **SiEPIC-Tools**, và bộ giải mạch quang mã nguồn mở **OPICS** (thay thế trực tiếp cho phần mềm thương mại *Ansys Lumerical INTERCONNECT*).

---

## Mục lục
1. [Yêu cầu hệ thống & Công cụ cần chuẩn bị](#1-yêu-cầu-hệ-thống--công-cụ-cần-chuẩn-bị)
2. [Bước 1: Cài đặt KLayout và các gói Python hệ thống](#2-bước-1-cài-đặt-klayout-và-các-gói-python-hệ-thống)
3. [Bước 2: Cài đặt SiEPIC-Tools và SiEPIC_EBeam_PDK trong KLayout](#3-bước-2-cài-đặt-siepic-tools-và-siepic_ebeam_pdk-trong-klayout)
4. [Bước 3: Cài đặt bộ mô phỏng mạch quang OPICS](#4-bước-3-cài-đặt-bộ-mô-phỏng-mạch-quang-opics)
5. [Bước 4: Liên kết thư viện mô hình linh kiện (opics_ebeam & CML)](#5-bước-4-liên-kết-thư-viện-mô-hình-linh-kiện-opics_ebeam--cml)
6. [Bước 5: Chạy thử nghiệm mô phỏng mạch giao thoa MZI](#6-bước-5-chạy-thử-nghiệm-mô-phỏng-mạch-giao-thoa-mzi)
7. [Xử lý các lỗi thường gặp (Troubleshooting)](#7-xử-lý-các-lỗi-thường-gặp-troubleshooting)

---

## 1. Yêu cầu hệ thống & Công cụ cần chuẩn bị

* **Hệ điều hành:** Ubuntu 22.04 / 24.04 LTS hoặc mới hơn (chạy trực tiếp hoặc qua máy ảo VirtualBox/VMware).
* **Phần mềm chính:** KLayout (phiên bản 0.28 trở lên, khuyến nghị 0.30.0).
* **Bộ giải mô phỏng mạch quang:** OPICS (Python-based S-parameter circuit simulator).
* **PDK chuẩn:** `SiEPIC_EBeam_PDK` (thư viện linh kiện Silicon Photonics bước sóng $1550\text{ nm}$ và $1310\text{ nm}$).

---

## 2. Bước 1: Cài đặt KLayout và các gói Python hệ thống

Trên các phiên bản Ubuntu đời mới, hệ thống mặc định thiếu `pip` và thư viện giao diện `tkinter`, đồng thời áp dụng cơ chế bảo vệ môi trường Python (`PEP 668`). Mở **Terminal** và chạy các lệnh sau để chuẩn bị đầy đủ nền tảng:

```bash
# Cập nhật danh sách gói hệ thống
sudo apt update

# Cài đặt KLayout (nếu chưa cài) cùng pip, tkinter và git
sudo apt install -y klayout python3-pip python3-tk git
```

> **Kiểm tra:** Gõ `klayout -v` trên Terminal để đảm bảo KLayout đã được cài đặt thành công.

---

## 3. Bước 2: Cài đặt SiEPIC-Tools và SiEPIC_EBeam_PDK trong KLayout

1. Mở phần mềm **KLayout** bằng cách gõ `klayout` trên Terminal.
2. Trên thanh menu chính, chọn **Tools** $\rightarrow$ **Manage Packages** để mở cửa sổ **Salt Package Manager**.
3. Chuyển sang thẻ **Install New Packages**, tìm kiếm và chọn lần lượt 2 gói sau:
   * **`SiEPIC-Tools`**: Bộ công cụ tự động hóa thiết kế, kiểm tra lỗi (Functional Verification) và kết nối mô phỏng.
   * **`SiEPIC_EBeam_PDK`**: Thư viện linh kiện chuẩn (ống dẫn sóng, bộ chia chữ Y, bộ ghép định hướng, bộ ghép cách tử) kèm dữ liệu tham số tán xạ (S-parameters).
4. Nhấn nút **Apply** ở góc dưới bên phải để KLayout tự động tải và giải nén các gói vào thư mục `~/.klayout/salt/`.
5. **Khởi động lại KLayout** sau khi cài xong.

> **Lưu ý quan trọng:** Nếu khi khởi động lại, KLayout hiện hộp thoại hỏi *"Install package 'dft_phot1x' using pip?"*, hãy nhấn **Yes** (hoặc cài thủ công ở Bước 3). **Tuyệt đối không** dùng lệnh `pip install SiEPIC` bên ngoài Terminal vì sẽ gây xung đột với gói `SiEPIC-Tools` vừa cài trong KLayout.

---

## 4. Bước 3: Cài đặt bộ mô phỏng mạch quang OPICS

Để tránh lỗi lệch phiên bản Python giữa Ubuntu và KLayout, ta sẽ cài đặt nhân tính toán `opics` cùng các thư viện khoa học phụ thuộc (`scipy`, `matplotlib`, `defusedxml`) trực tiếp vào thư mục `~/.klayout/python` (nơi KLayout luôn ưu tiên quét thư viện).

Mở **Terminal** và chạy lệnh:

```bash
mkdir -p ~/.klayout/python

pip install --break-system-packages --target="$HOME/.klayout/python" opics dft_phot1x scipy matplotlib defusedxml
```

* **Giải thích tham số:**
  * `--break-system-packages`: Vượt qua cảnh báo chặn cài gói Python toàn cục trên Ubuntu đời mới.
  * `--target="$HOME/.klayout/python"`: Ép thư viện cài đúng vào đường dẫn nội bộ của KLayout.

---

## 5. Bước 4: Liên kết thư viện mô hình linh kiện (`opics_ebeam` & CML)

Gói `SiEPIC_EBeam_PDK` tải ở Bước 2 đã chứa sẵn mã nguồn thư viện `opics_ebeam` và dữ liệu mô hình thu gọn (**Compact Model Library - CML**), nhưng KLayout trên Linux thường không tự nhận diện đường dẫn này. Hãy chạy hai nhóm lệnh sau trên **Terminal** để tạo liên kết tượng trưng (symlink) chuẩn xác:

### 5.1. Liên kết thư viện Python `opics_ebeam`
```bash
ln -sf "$(find ~/.klayout/salt -type d -name 'opics_ebeam' | head -n 1)" ~/.klayout/python/opics_ebeam
```

### 5.2. Liên kết dữ liệu mô hình CML (`source_data`)
```bash
mkdir -p ~/.klayout/CML/EBeam

ln -sf "$(find ~/.klayout/salt -type d -name 'source_data' | grep -i 'ebeam' | head -n 1)" ~/.klayout/CML/EBeam/source_data
```

### 5.3. Kiểm tra lại các liên kết
Chạy lệnh kiểm tra sau trên Terminal:
```bash
ls -la ~/.klayout/python/opics_ebeam
ls ~/.klayout/CML/EBeam/source_data/gc_source/GC_TE_lookup_table.xml
```
Nếu Terminal hiển thị danh sách tệp `.py` và xác nhận tệp `GC_TE_lookup_table.xml` tồn tại (không có dòng báo lỗi `No such file or directory`), quá trình cấu hình đã hoàn tất.

---

## 6. Bước 5: Chạy thử nghiệm mô phỏng mạch giao thoa MZI

1. Khởi động lại **KLayout** từ Terminal (`klayout`).
2. Mở một mạch mẫu có sẵn bằng cách vào menu:
   **SiEPIC** $\rightarrow$ **Example Layouts** $\rightarrow$ **EBeam** $\rightarrow$ **MZI (Mach-Zehnder Interferometer)**.
3. Trên thanh menu chính, chọn:
   **SiEPIC** $\rightarrow$ **Simulation, Circuits** $\rightarrow$ **Circuit Simulation: OPICS**.
4. Khi hộp thoại *opt_in selection* hiện lên, chọn nhãn **`opt_in_TE_1550_device_Example_MZI`** và nhấn **OK**.
5. **Kết quả:** OPICS sẽ tính toán đáp ứng tần số của toàn mạch và tự động mở một tab mới trên trình duyệt web (**Firefox**) tại địa chỉ cục bộ (`http://127.0.0.1:xxxxx`) hiển thị đồ thị phổ truyền qua (Transmission Spectrum) tương tác.

---

## 7. Xử lý các lỗi thường gặp (Troubleshooting)

| Thông báo lỗi | Nguyên nhân | Cách khắc phục nhanh |
| :--- | :--- | :--- |
| `AttributeError: 'NoneType' object has no attribute 'findChild'` (mất menu SiEPIC và thư viện EBeam) | Cài nhầm gói `SiEPIC` qua `pip` gây đè lên gói gốc của KLayout. | Chạy lệnh: `pip uninstall --break-system-packages -y SiEPIC` rồi mở lại KLayout. |
| `Exception: Unable to import the library: opics_ebeam` | Chưa nối thư mục `opics_ebeam` vào `~/.klayout/python`. | Thực hiện lại **Bước 4.1**. |
| `FileNotFoundError: .../.klayout/CML/EBeam/source_data/...` | Chưa nối thư mục dữ liệu CML của EBeam. | Thực hiện lại **Bước 4.2**. |
| `Exception: Unable to import the library: opics_ebeam_dream` (khi chạy mạch `Example_MZI2`) | Mạch mẫu số 2 dùng linh kiện *Black Box* độc quyền của Dream Photonics (không có sẵn trong PDK mở). | Xóa khối *Dream Photonics Black Box Cell* trên layout, nhấn **Instance** (`I`), chọn thư viện **`EBeam`** (lưu ý không chọn `EBeam_Beta`), tìm linh kiện chuẩn **`ebeam_y_1550`** hoặc **`ebeam_bdc_te1550`** thay thế và nối lại ống dẫn sóng. |
| `SiEPIC.lumerical.load_api: Lumerical software not found` | Thông báo mặc định khi khởi động KLayout do máy không cài phần mềm thương mại Ansys Lumerical. | **Bỏ qua thông báo này.** Luôn chọn **Circuit Simulation: OPICS** thay vì các tùy chọn có chữ *Lumerical INTERCONNECT*. |