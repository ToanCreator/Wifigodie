<div align="center">

# Wifigodie 🛡️

**Ethical Hacking Toolkit** — Công cụ hỗ trợ kiểm thử bảo mật mạng Wi-Fi trong môi trường được cấp phép.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)

</div>

---

## ⚠️ Tuyên bố miễn trừ trách nhiệm

Dự án **Wifigodie** được phát triển **chỉ nhằm mục đích giáo dục và kiểm thử bảo mật (Ethical Hacking)** trong các môi trường mà bạn **được cấp phép** (ví dụ: mạng của chính bạn, hoặc có sự đồng ý bằng văn bản của chủ sở hữu mạng).

* ❌ **KHÔNG** sử dụng công cụ này để tấn công, xâm nhập hoặc gây hại đến bất kỳ mạng Wi-Fi nào không thuộc quyền sở hữu của bạn.
* ❌ **KHÔNG** sử dụng cho bất kỳ mục đích bất hợp pháp nào.
* ✅ Người dùng **hoàn toàn chịu trách nhiệm** về mọi hành vi khi sử dụng công cụ này.

> *Tác giả không chịu trách nhiệm cho bất kỳ thiệt hại hoặc vi phạm pháp luật nào do việc sử dụng sai mục đích gây ra.*

---

## 📋 Yêu cầu hệ thống

Trước khi cài đặt, hãy đảm bảo thiết bị của bạn đáp ứng các yêu cầu sau:

* **Python 3.8+**: [Tải tại đây](https://www.python.org/downloads/)
* **Git**: [Tải tại đây](https://git-scm.com/downloads)
* **Hệ điều hành**: Windows / Linux / macOS
* **Phần cứng**: Card Wi-Fi hỗ trợ chế độ Monitor *(khuyến nghị cho các tính năng nâng cao)*

---

## 🚀 Hướng dẫn cài đặt

### Bước 1: Mở cửa sổ dòng lệnh
* **Windows:** Nhấn tổ hợp phím `Win + R` $\rightarrow$ gõ `cmd` $\rightarrow$ nhấn **Enter**.
* **Linux / macOS:** Mở **Terminal** từ menu ứng dụng hoặc nhấn `Ctrl + Alt + T`.

### Bước 2: Tải mã nguồn và khởi chạy
Sao chép và dán lần lượt các lệnh sau vào cửa sổ CMD/Terminal:

```bash
git clone https://github.com/ToanCreator/Wifigodie.git
cd Wifigodie
python main.py
```

> 💡 **Mẹo:** Trên Windows, bạn chỉ cần **nhấp chuột phải** vào cửa sổ CMD để dán nhanh các lệnh đã sao chép.

---

## 📁 Cấu trúc dự án

```text
Wifigodie/
├── Pass/                # Thư mục chứa dữ liệu mật khẩu/wordlist (4 mục)
├── Results/             # Thư mục lưu trữ kết quả sau khi quét
├── main.py              # Tệp thực thi khởi chạy chương trình chính
└── README.md            # Tài liệu hướng dẫn sử dụng
```

---

## 🖥️ Hướng dẫn sử dụng

1. Sau khi thực thi lệnh `python main.py`, giao diện dòng lệnh của chương trình sẽ hiển thị.
2. Làm theo các chỉ dẫn trên màn hình để lựa chọn tính năng kiểm thử bạn muốn sử dụng.

> 📝 **Lưu ý:** Trên hệ điều hành **Linux** hoặc **macOS**, bạn cần cấp quyền quản trị (`root`) để công cụ có thể can thiệp và tương tác với card mạng:
> ```bash
> sudo python main.py
> ```