# 🚁 Giao diện ChatGPT ↔ AirSim

[![Video minh họa](https://user-images.githubusercontent.com/2274262/220220258-db492b6b-2a69-48ef-94a2-208c783f0b8a.png)](https://www.youtube.com/watch?v=iE5tZ6_ZYE8)

Thư mục này cung cấp giao diện mẫu cho phép người dùng **ra lệnh cho drone trong Microsoft AirSim bằng ngôn ngữ tự nhiên thông qua ChatGPT**.

LLM không cần truy cập trực tiếp toàn bộ API AirSim. Thay vào đó, nó được cấp một tập hàm robotics cấp cao như cất cánh, hạ cánh, đọc vị trí, bay tới tọa độ hoặc đi theo quỹ đạo. Các hàm này được ánh xạ sang AirSim thông qua lớp `AirSimWrapper` trong `airsim_wrapper.py`.

## 🧠 Luồng hoạt động

```text
Người dùng
   ↓
Yêu cầu tiếng Việt / ngôn ngữ tự nhiên
   ↓
System prompt + prompt mô tả kỹ năng
   ↓
LLM lập kế hoạch và sinh mã Python
   ↓
chatgpt_airsim.py
   ↓
AirSimWrapper
   ↓
Microsoft AirSim
   ↓
Drone mô phỏng
```

## 🧩 Thành phần

| Tệp | Vai trò |
|---|---|
| `chatgpt_airsim.py` | Điều phối hội thoại, gọi mô hình và chuyển lệnh sang AirSim |
| `airsim_wrapper.py` | Bọc API AirSim thành các hàm điều khiển cấp cao |
| `prompts/airsim_basic.txt` | Mô tả kỹ năng, vật thể, quy ước tọa độ và quy tắc hỏi lại |
| `system_prompts/airsim_basic.txt` | Quy định vai trò và giới hạn của trợ lý |
| `config.json` | Cấu hình kết nối mô hình |
| `settings.json` | Cấu hình AirSim |
| `environment.yml` | Môi trường Conda của dự án |

## 🖥️ Cài đặt trên Windows

### 1. Tạo môi trường Conda

```bash
conda env create -f environment.yml
```

### 2. Kích hoạt môi trường và cài AirSim client

```bash
conda activate chatgpt
pip install airsim
```

### 3. Cấu hình dịch vụ mô hình

Cấu hình thông tin truy cập theo tệp `config.json` của dự án. Không đưa thông tin xác thực thật lên repository công khai; với môi trường sử dụng lâu dài nên chuyển thông tin bí mật sang biến môi trường hoặc secret manager.

### 4. Chuẩn bị AirSim

Tải môi trường mô phỏng AirSim phù hợp, sau đó sao chép `settings.json` vào thư mục AirSim của người dùng Windows:

```text
C:\Users\<username>\Documents\AirSim\
```

## ▶️ Chạy giao diện

Khởi động môi trường AirSim trước. Sau khi simulator sẵn sàng, tại thư mục `chatgpt_airsim` chạy:

```bash
python chatgpt_airsim.py
```

Khi sẵn sàng, chương trình hiển thị dấu nhắc:

```text
AirSim>
```

Ví dụ yêu cầu bằng tiếng Việt:

```text
AirSim> Cất cánh và bay lên cao thêm 10 đơn vị.
```

## 🗣️ Lệnh tiện ích

| Lệnh | Chức năng |
|---|---|
| `!clear` | Xóa màn hình console |
| `!quit` | Thoát chương trình |
| `!exit` | Thoát chương trình |

## 🧭 Quy ước trong prompt mẫu

Prompt mẫu mô tả các vật thể bằng tên cố định như:

```text
turbine1, turbine2, solarpanels, car, crowd,
tower1, tower2, tower3
```

Nếu yêu cầu mơ hồ, ví dụ “bay tới turbine” trong khi có nhiều turbine, trợ lý phải **hỏi lại** thay vì tự chọn một mục tiêu.

Prompt cũng quy định cách diễn giải các hướng `X`, `Y`, `Z` để LLM ánh xạ câu lệnh ngôn ngữ tự nhiên sang tọa độ của wrapper.

## 🛡️ Cảnh báo an toàn

Mẫu nghiên cứu gốc có cơ chế thực thi trực tiếp phần mã do mô hình sinh ra để minh họa luồng `ngôn ngữ → mã → mô phỏng`. Cách tiếp cận này chỉ nên dùng trong **sandbox mô phỏng được kiểm soát**.

Trước khi áp dụng lên robot thật, nên bổ sung:

- danh sách hàm được phép gọi;
- kiểm tra cú pháp và cấu trúc lệnh trước khi thực thi;
- xác thực tham số;
- giới hạn không gian, tốc độ và độ cao;
- kiểm tra va chạm;
- xác nhận của con người đối với tác vụ rủi ro;
- cơ chế dừng khẩn cấp độc lập với LLM;
- ghi log đầy đủ prompt, phản hồi và hành động.

## 🔬 Mục tiêu nghiên cứu

Giao diện này phù hợp để:

- học Prompt Engineering cho robotics;
- đánh giá khả năng suy luận không gian của LLM;
- thử nghiệm ánh xạ ngôn ngữ tự nhiên thành primitive robotics;
- quan sát tình huống LLM hiểu sai hoặc cần hỏi lại;
- phát triển thêm wrapper, prompt và lớp kiểm soát an toàn.

LLM trong kiến trúc này đóng vai trò **lập kế hoạch và sinh hành động cấp cao**, không thay thế bộ điều khiển thời gian thực hoặc các hệ thống an toàn của robot.

## 📚 Tài liệu tham khảo

- [Microsoft AirSim](https://github.com/microsoft/AirSim)
- [Tài liệu AirSim](https://microsoft.github.io/AirSim/)
- [PromptCraft-Robotics gốc](https://github.com/microsoft/PromptCraft-Robotics)
- [ChatGPT for Robotics](https://aka.ms/ChatGPT-Robotics)

---

> **Bản Việt hóa giữ nguyên logic kỹ thuật của mẫu gốc, đồng thời bổ sung giải thích về kiến trúc, luồng dữ liệu và các nguyên tắc an toàn khi kết nối LLM với robotics.**
