# 🤖 PromptCraft Robotics — Bản Việt hóa

<p align="center">
  <strong>Thực hành Prompt Engineering cho Robotics với mô hình ngôn ngữ lớn (LLM), AirSim và ChatGPT</strong>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-Robotics-blue?logo=python&logoColor=white">
  <img alt="AirSim" src="https://img.shields.io/badge/AirSim-Simulation-0078D4?logo=microsoft&logoColor=white">
  <img alt="LLM" src="https://img.shields.io/badge/LLM-Prompt%20Engineering-6f42c1">
  <img alt="Ngôn ngữ" src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Ti%E1%BA%BFng%20Vi%E1%BB%87t-red">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

> **Nguồn gốc:** repository này là bản fork và Việt hóa từ dự án mã nguồn mở [`microsoft/PromptCraft-Robotics`](https://github.com/microsoft/PromptCraft-Robotics). Bản Việt hóa nhằm phục vụ học tập, nghiên cứu và thử nghiệm LLM trong robotics; không phải sản phẩm chính thức của Microsoft và không hàm ý Microsoft tài trợ hay chứng thực cho bản sửa đổi này.

## 📚 Mục lục

- [PromptCraft Robotics là gì?](#-promptcraft-robotics-là-gì)
- [Bản chất và nguyên lý](#-bản-chất-và-nguyên-lý)
- [Kiến trúc tổng quát](#-kiến-trúc-tổng-quát)
- [Danh mục ví dụ](#-danh-mục-ví-dụ)
- [ChatGPT + AirSim](#-chatgpt--airsim)
- [Cách bắt đầu](#-cách-bắt-đầu)
- [Thiết kế prompt an toàn cho robot](#-thiết-kế-prompt-an-toàn-cho-robot)
- [Bài báo, video và trích dẫn](#-bài-báo-video-và-trích-dẫn)
- [Đóng góp](#-đóng-góp)
- [Giấy phép và ghi công](#-giấy-phép-và-ghi-công)

## 🧠 PromptCraft Robotics là gì?

**PromptCraft Robotics** là một kho ví dụ và môi trường thử nghiệm để nghiên cứu cách **mô hình ngôn ngữ lớn (LLM)** có thể nhận yêu cầu bằng ngôn ngữ tự nhiên, suy luận về nhiệm vụ robotics và sinh ra chuỗi lệnh hoặc mã điều khiển tương ứng.

Dự án gốc tập trung vào ChatGPT và cung cấp một môi trường mô phỏng dựa trên **Microsoft AirSim**, trong đó LLM không điều khiển trực tiếp phần cứng ở mức thấp mà được cấp một tập **hàm kỹ năng cấp cao** như cất cánh, hạ cánh, đọc vị trí, bay tới tọa độ hoặc đi theo quỹ đạo.

Điểm quan trọng của dự án không nằm ở việc “LLM tự lái robot”, mà ở lớp trung gian biến:

```text
Ý định của con người
        ↓
Ngôn ngữ tự nhiên
        ↓
Prompt + ngữ cảnh + ràng buộc
        ↓
LLM lập kế hoạch / sinh mã
        ↓
Tập hàm robotics được cho phép
        ↓
Wrapper / API mô phỏng
        ↓
Robot trong AirSim
```

## ⚙️ Bản chất và nguyên lý

LLM được sử dụng như một **bộ lập kế hoạch ngôn ngữ (language planner)**. Thay vì yêu cầu mô hình biết toàn bộ API AirSim, prompt cung cấp một “từ vựng hành động” giới hạn, ví dụ:

```python
aw.takeoff()
aw.land()
aw.get_drone_position()
aw.fly_to([x, y, z])
aw.fly_path(points)
aw.set_yaw(yaw)
aw.get_yaw()
aw.get_position(object_name)
```

Khi người dùng nói “bay lên cao thêm 10 mét”, mô hình phải ánh xạ ý định đó thành mã Python chỉ sử dụng các hàm được cho phép. Cách thiết kế này giúp giảm không gian hành động và làm cho kết quả dễ kiểm tra hơn so với việc để LLM tự do gọi toàn bộ API robotics.

### Chu trình xử lý

1. Người dùng nhập yêu cầu bằng ngôn ngữ tự nhiên.
2. `system prompt` quy định vai trò, phạm vi và các hàm được phép.
3. `task prompt` mô tả chi tiết API cấp cao, vật thể trong môi trường và quy ước trục tọa độ.
4. LLM sinh mã Python trong khối Markdown.
5. Chương trình tách đoạn mã Python từ phản hồi.
6. Mã được thực thi thông qua `AirSimWrapper`.
7. AirSim mô phỏng chuyển động của drone.

> ⚠️ **Lưu ý an toàn:** mẫu gốc có cơ chế tự động `exec()` đoạn mã do LLM sinh ra. Đây là cách tiếp cận phù hợp cho sandbox nghiên cứu nhưng **không nên áp dụng trực tiếp lên robot thật hoặc môi trường sản xuất** nếu chưa có lớp xác thực lệnh, giới hạn không gian, kiểm tra va chạm, nút dừng khẩn cấp và cơ chế human-in-the-loop.

## 🏗️ Kiến trúc tổng quát

```text
┌──────────────────────────────┐
│ Người dùng                   │
│ "Kiểm tra turbine số 1"     │
└──────────────┬───────────────┘
               │ tiếng Việt / ngôn ngữ tự nhiên
               ▼
┌──────────────────────────────┐
│ Prompt Layer                 │
│ - System prompt              │
│ - API kỹ năng cấp cao        │
│ - Quy tắc làm rõ             │
│ - Danh sách vật thể          │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ LLM                          │
│ - hiểu ý định                │
│ - lập kế hoạch               │
│ - sinh mã Python             │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ chatgpt_airsim.py            │
│ - quản lý hội thoại          │
│ - tách code block            │
│ - thực thi lệnh              │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ AirSimWrapper                │
│ Hàm robotics cấp cao         │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ Microsoft AirSim             │
│ Drone + môi trường mô phỏng  │
└──────────────────────────────┘
```

## 🧪 Danh mục ví dụ

### 🧍 Embodied Agent — tác tử hiện thân

- [Habitat: điều hướng tới vật thể theo vòng kín — ví dụ 1](examples/embodied_agents/visual_language_navigation_1.md)
- [Habitat: điều hướng tới vật thể theo vòng kín — ví dụ 2](examples/embodied_agents/visual_language_navigation_2.md)
- [AirSim: điều hướng tới vật thể bằng RGB-D](examples/embodied_agents/airsim_objectnavigation.md)

### 🚁 Aerial Robotics — robot bay

- [Robot thật: triển khai trên drone Tello](examples/aerial_robotics/tello_example.md) · [Video](https://youtu.be/i5wZJFb4dyA)
- [AirSim: kiểm tra turbine gió](examples/aerial_robotics/airsim_turbine_inspection.md) · [Video](https://youtu.be/38lA3U2J43w)
- [AirSim: kiểm tra tấm pin mặt trời](examples/aerial_robotics/airsim_solarpanel_inspection.md)
- [AirSim: tránh vật cản](examples/aerial_robotics/airsim_obstacleavoidance.md) · [Video](https://youtu.be/Vn6NapLlHPE)

### 🦾 Manipulation — thao tác robot

- [Robot thật: gắp, xếp chồng và tạo logo MSFT](examples/manipulation/pick_stack_msft_logo.md) · [Video](https://youtu.be/wLOChUtdqoA)
- [Các bài toán thao tác robot](examples/manipulation/manipulation_zeroshot.md)

### 🧭 Spatial-temporal reasoning — suy luận không gian–thời gian

- [Visual servoing với bóng rổ](examples/spatial_temporal_reasoning/visual_servoing_basketball.md)

## 🚁 ChatGPT + AirSim

Thư mục [`chatgpt_airsim/`](chatgpt_airsim/) chứa giao diện mẫu kết nối mô hình ngôn ngữ với drone trong AirSim.

Các thành phần chính:

| Thành phần | Vai trò |
|---|---|
| `chatgpt_airsim.py` | Điều phối hội thoại, gọi LLM, tách mã và gửi lệnh sang AirSim |
| `airsim_wrapper.py` | Bọc API AirSim thành các hàm robotics cấp cao |
| `prompts/airsim_basic.txt` | Mô tả kỹ năng, vật thể, quy ước tọa độ và quy tắc hỏi lại |
| `system_prompts/airsim_basic.txt` | Giới hạn vai trò và hành vi của LLM |
| `settings.json` | Cấu hình AirSim |
| `environment.yml` | Môi trường Python/Conda |

👉 Xem hướng dẫn chi tiết tại [`chatgpt_airsim/README.md`](chatgpt_airsim/README.md).

## 🚀 Cách bắt đầu

```bash
git clone https://github.com/Base27-CVNSS/PromptCraft-Robotics.git
cd PromptCraft-Robotics/chatgpt_airsim
conda env create -f environment.yml
conda activate chatgpt
pip install airsim
```

Sau đó cấu hình khóa API theo hướng dẫn trong tài liệu AirSim của repository và chạy môi trường mô phỏng trước khi khởi động:

```bash
python chatgpt_airsim.py
```

> ℹ️ Mã nguồn gốc được xây dựng với phiên bản OpenAI Python SDK/API tại thời điểm dự án được công bố. Nếu sử dụng SDK hiện hành, bạn có thể cần điều chỉnh phần gọi API nhưng nên giữ nguyên kiến trúc `prompt → LLM → code → wrapper → simulator` để dễ đối chiếu với nghiên cứu gốc.

## 🛡️ Thiết kế prompt an toàn cho robot

Khi chuyển từ mô phỏng sang robot thật, nên bổ sung tối thiểu:

- **Allowlist hành động:** chỉ cho phép gọi các hàm đã đăng ký.
- **Schema/AST validation:** phân tích mã trước khi thực thi thay vì chạy chuỗi tùy ý.
- **Geofence:** giới hạn vùng không gian robot được phép hoạt động.
- **Collision check:** kiểm tra quỹ đạo và khoảng cách an toàn.
- **Rate/velocity limit:** giới hạn tốc độ, gia tốc và tần suất lệnh.
- **Human-in-the-loop:** yêu cầu con người duyệt các hành động có rủi ro cao.
- **Emergency stop:** cơ chế dừng khẩn cấp độc lập với LLM.
- **Telemetry logging:** lưu prompt, phản hồi, lệnh và trạng thái robot để truy vết.

## 📄 Bài báo, video và trích dẫn

- **Bài viết:** [ChatGPT for Robotics](https://aka.ms/ChatGPT-Robotics)
- **Bài báo:** [ChatGPT for Robotics: Design Principles and Model Abilities](https://www.microsoft.com/en-us/research/uploads/prod/2023/02/ChatGPT___Robotics.pdf)
- **Video:** [ChatGPT for Robotics demo](https://youtu.be/NYd0QcZcS6Q)

Nếu sử dụng dự án trong nghiên cứu, hãy trích dẫn công trình gốc:

```bibtex
@techreport{vemprala2023chatgpt,
  author      = {Vemprala, Sai and Bonatti, Rogerio and Bucker, Arthur and Kapoor, Ashish},
  title       = {ChatGPT for Robotics: Design Principles and Model Abilities},
  institution = {Microsoft},
  year        = {2023},
  month       = {February},
  url         = {https://www.microsoft.com/en-us/research/publication/chatgpt-for-robotics-design-principles-and-model-abilities/},
  number      = {MSR-TR-2023-8}
}
```

## 🤝 Đóng góp

Bản Việt hóa hoan nghênh các đóng góp như:

- bổ sung prompt robotics bằng tiếng Việt;
- sửa thuật ngữ kỹ thuật hoặc tài liệu;
- thêm ví dụ AirSim/robotics;
- bổ sung lớp kiểm tra an toàn trước khi thực thi mã;
- thử nghiệm với các LLM khác trong khi vẫn giữ giao diện kỹ năng rõ ràng;
- cải thiện khả năng tái lập thí nghiệm.

Khi đóng góp, nên ghi rõ:

1. LLM/mô hình đã sử dụng;
2. prompt đầy đủ;
3. môi trường mô phỏng hoặc robot;
4. kết quả mong đợi và kết quả thực tế;
5. ảnh/video nếu có;
6. các giới hạn hoặc tình huống thất bại quan sát được.

## ⚖️ Giấy phép và ghi công

Dự án gốc được phát hành theo **MIT License**. Tệp [`LICENSE`](LICENSE) được giữ nguyên để bảo toàn thông tin pháp lý và bản quyền của upstream.

Bản Việt hóa:

- giữ nguyên lịch sử và nguồn gốc từ `microsoft/PromptCraft-Robotics`;
- không tuyên bố sở hữu các nhãn hiệu, logo hoặc tài sản của Microsoft;
- các nhãn hiệu của Microsoft và bên thứ ba tiếp tục tuân theo chính sách của chủ sở hữu tương ứng.

---

<p align="center">
  <strong>Prompt tốt không biến LLM thành bộ điều khiển an toàn.</strong><br>
  Giá trị của PromptCraft Robotics nằm ở việc biến ý định ngôn ngữ thành hành động robotics có cấu trúc, có thể kiểm tra và từng bước đưa vào một kiến trúc an toàn hơn.
</p>
