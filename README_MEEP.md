# Sổ tay Cài đặt, Lệnh tắt & Quy trình Mô phỏng MEEP / MPB (Ubuntu)

> **Mục đích:** Bộ công cụ và quy trình làm việc mã nguồn mở dùng xuyên suốt lộ trình **Silicon Photonics** (thay thế Ansys Lumerical MODE / FDTD).

---

## 1. Hướng dẫn cài đặt MEEP / MPB từ đầu trên Ubuntu

Thực hiện lần lượt các bước dưới đây trên Terminal (`Ctrl + Alt + T`) khi cài mới trên máy ảo Ubuntu:

### Bước 1: Tải và cài đặt Miniconda
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
* Trong quá trình cài: nhấn `Enter` để đọc điều khoản → gõ `yes` để đồng ý → nhấn `Enter` giữ đường dẫn mặc định → gõ `yes` khi được hỏi *"Do you wish to update your shell profile?"*.
* **Đóng Terminal và mở lại cửa sổ Terminal mới** để thấy chữ `(base)` xuất hiện ở đầu dòng nhắc lệnh.

### Bước 2: Chấp nhận Điều khoản dịch vụ (Terms of Service - ToS) của Anaconda
Các phiên bản Conda/Miniconda mới yêu cầu chấp nhận ToS cho 2 kênh mặc định trước khi tạo môi trường:
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

### Bước 3: Tạo môi trường ảo `pmp` và cài đặt `pymeep` (kèm MPB)
```bash
conda create -n pmp -c conda-forge pymeep matplotlib numpy -y
```
Kích hoạt môi trường vừa tạo:
```bash
conda activate pmp
```
Kiểm tra cài đặt thành công:
```bash
python -c "import meep as mp; from meep import mpb; print('OK:', mp.__version__)"
```
> Nếu màn hình in ra `OK: 1.xx.x` mà không báo lỗi đỏ là bạn đã cài thành công cả **MEEP** lẫn **MPB**.

### Bước 4: Cài thêm JupyterLab & hỗ trợ đa luồng MPI (khuyên dùng)
* **Cài JupyterLab (tránh lỗi xung đột Python 3.13):**
  ```bash
  pip install jupyterlab
  ```
* **Kiểm tra & cài đặt hỗ trợ song song đa nhân MPI (cho `sim_meep_fast`):**
  ```bash
  which mpirun && python -c "import meep as mp; print('MPI:', mp.with_mpi())"
  ```
  Nếu báo `False` hoặc chưa có `mpirun`, chạy lệnh sau để cài bản hỗ trợ MPI:
  ```bash
  conda install -c conda-forge "pymeep=*=mpi_mpich_*" mpich -y
  ```

---

## 2. Bảng tra cứu 6 lệnh tắt hằng ngày

Tất cả file code và ảnh kết quả mặc định được quản lý gọn gàng trong thư mục: `~/meep_projects`.

| Lệnh | Công dụng cụ thể | Ví dụ thực tế |
| :--- | :--- | :--- |
| **`start_meep`** | Tự kích hoạt môi trường `pmp`, chuyển vào `~/meep_projects` và mở **JupyterLab** (hoặc VS Code nếu chưa cài JupyterLab). | `start_meep` |
| **`sim_meep <tên_file>`** | Chạy mô phỏng nhanh một file Python bất kỳ (tự thêm đuôi `.py`, tự kích hoạt môi trường `pmp`). | `sim_meep ex6_7_mpb_mode` |
| **`sim_meep_fast <tên_file> [số_nhân]`** | Chạy mô phỏng **song song đa nhân** bằng `mpirun` (dành cho các bài 3D FDTD nặng như Y-branch, Grating Coupler, Ring...). | `sim_meep_fast y_branch 4` |
| **`edit_meep <tên_file>`** | Mở nhanh file code bằng `nano` (tự tạo file mới trong `~/meep_projects` nếu chưa có). Lưu: `Ctrl+O` → `Enter`, Thoát: `Ctrl+X`. | `edit_meep bai_moi` |
| **`ls_meep`** | Liệt kê tất cả file code (`.py`, `.ipynb`) và ảnh kết quả (`.png`) trong `~/meep_projects`. | `ls_meep` |
| **`view_meep <tên_ảnh>`** | Mở xem nhanh ảnh đồ thị kết quả (tự thêm đuôi `.png`). | `view_meep ex6_te0_profile` |

> **Lưu ý khi dùng `sim_meep_fast` (MPI):** Trong code Python, hãy bọc các lệnh `print()` và `plt.savefig()` trong `if mp.am_master():` để chỉ có 1 luồng chính in chữ và lưu ảnh, tránh bị in lặp hoặc ghi đè file.

---

## 3. Quy tắc đổi đơn vị chuẩn trong MEEP / MPB

MEEP/MPB sử dụng hệ đơn vị không thứ nguyên. Khi quy ước $1\text{ đơn vị} = 1\ \mu\text{m}$:

* **Kích thước hình học:** $500\text{ nm} \rightarrow 0.5$ | $220\text{ nm} \rightarrow 0.22$
* **Bước sóng & Tần số:** $\lambda = 1550\text{ nm} \rightarrow$ `wavelength = 1.55`, `freq = 1.0 / 1.55`
* **Độ phân giải lưới:** $\text{resolution} = \frac{1000}{\text{mesh\_nm}}$
  * Lưới $40\text{ nm} \rightarrow$ `resolution = 25`
  * Lưới $20\text{ nm} \rightarrow$ `resolution = 50`
  * Lưới $10\text{ nm} \rightarrow$ `resolution = 100`

---

## 4. Phân vai công cụ trong lộ trình

| Công cụ | Môi trường | Vai trò chính |
| :--- | :--- | :--- |
| **KLayout + SiEPIC** | Ubuntu | Vẽ layout mặt nạ, nối linh kiện (`Path to Waveguide`), kiểm tra lỗi (`Functional Verification`) và xuất file `.gds`. |
| **MEEP / MPB** | Ubuntu | **MPB:** Giải mode 2D/3D (tìm $n_{\text{eff}}$, phân bố trường TE/TM, kiểm tra hội tụ).<br>**MEEP:** Mô phỏng sóng FDTD (Y-branch, bend loss, import `.gds`, S-parameters). |
| **MATLAB** | Windows | Giải bài toán giải tích/ma trận nhanh: Fresnel ($R, T$), TMM (Bragg Grating), mô phỏng hệ thống UWOC, Monte Carlo, vẽ biểu đồ báo cáo. |

---

## 5. Đoạn mã cấu hình bộ 6 lệnh tắt (Dự phòng cho `~/.bashrc`)

Nếu chuyển sang máy ảo Ubuntu mới, bạn chỉ cần copy toàn bộ đoạn dưới dán vào Terminal, nhấn `Enter` rồi chạy `source ~/.bashrc`:

```bash
cat << 'EOF' >> ~/.bashrc

# ==========================================================
# BO LENH TAT MEEP / MPB CA NHAN (THU MUC: ~/meep_projects)
# ==========================================================
export MEEP_DIR="$HOME/meep_projects"
mkdir -p "$MEEP_DIR"

start_meep() {
    conda activate pmp
    cd "$MEEP_DIR" || return
    echo ">>> Da vao moi truong MEEP (pmp) tai: $MEEP_DIR"
    if command -v jupyter-lab &> /dev/null; then
        jupyter-lab
    elif command -v code &> /dev/null; then
        code .
    else
        echo "Chua cai JupyterLab/VS Code. Ban co the dung lenh: edit_meep tenfile"
    fi
}

sim_meep() {
    if [ -z "$1" ]; then echo "Cach dung: sim_meep tenfile"; return 1; fi
    conda activate pmp
    local target="$1"; [[ "$target" != *.py ]] && target="${target}.py"
    if [ -f "$target" ]; then python "$target"
    elif [ -f "$MEEP_DIR/$target" ]; then python "$MEEP_DIR/$target"
    else echo "Khong tim thay file: $target"; return 1; fi
}

sim_meep_fast() {
    if [ -z "$1" ]; then echo "Cach dung: sim_meep_fast tenfile [so_nhan_CPU]"; return 1; fi
    conda activate pmp
    local target="$1"; [[ "$target" != *.py ]] && target="${target}.py"
    local cores="${2:-$(nproc)}"
    if ! command -v mpirun &> /dev/null; then echo "Chua co mpirun!"; return 1; fi
    local filepath=""
    if [ -f "$target" ]; then filepath="$target"
    elif [ -f "$MEEP_DIR/$target" ]; then filepath="$MEEP_DIR/$target"
    else echo "Khong tim thay file: $target"; return 1; fi
    echo ">>> Dang chay SONG SONG ($cores nhan CPU): $filepath ..."
    mpirun -np "$cores" python "$filepath"
}

edit_meep() {
    if [ -z "$1" ]; then echo "Cach dung: edit_meep tenfile"; return 1; fi
    local target="$1"; [[ "$target" != *.py ]] && target="${target}.py"
    mkdir -p "$MEEP_DIR"
    nano "$MEEP_DIR/$target"
}

ls_meep() {
    echo "=== CAC FILE CODE & ANH TRONG $MEEP_DIR ==="
    ls -lh "$MEEP_DIR"/*.py "$MEEP_DIR"/*.png "$MEEP_DIR"/*.ipynb 2>/dev/null || echo "(Chua co file nao)"
}

view_meep() {
    if [ -z "$1" ]; then echo "Cach dung: view_meep ten_anh"; return 1; fi
    local img="$1"; [[ "$img" != *.png ]] && img="${img}.png"
    if [ -f "$img" ]; then xdg-open "$img" &
    elif [ -f "$MEEP_DIR/$img" ]; then xdg-open "$MEEP_DIR/$img" &
    else echo "Khong tim thay anh: $img"; fi
}
EOF
source ~/.bashrc
```

---

## 6. Mẹo gom file cũ vào thư mục dự án
```bash
mv ~/ex6_7_mpb_mode.py ~/ex6_te0_profile.png ~/meep_projects/ 2>/dev/null
```