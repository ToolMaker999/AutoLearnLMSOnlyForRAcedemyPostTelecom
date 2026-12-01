# Rikkei LMS Auto Learner (v15.0.1)

Userscript hỗ trợ tự động học và hoàn thành các chặng bài học trên **Rikkei LMS** (`https://lms-student.rikkei.edu.vn/`) bằng AI chạy cục bộ qua **Ollama** (`qwen3.5:4b`), tối ưu tốc độ phản hồi và độ chính xác với **JSON Schema chuẩn Unicode NFC**.
---

## Tính năng chính

- **Video & PopUp-Quiz**:
  - Tự động phát video ở tốc độ `2.0x` và vô hiệu hóa phát hiện rời tab (`visibilitychange`, `blur`, `pagehide`).
  - Khi xuất hiện **Video PopUp-Quiz**: AI suy luận ngắn gọn và chọn đáp án theo chỉ số trong giới hạn **< 10 giây** (`9.5s`). Nếu quá 10 giây hoặc chọn sai, hệ thống đánh dấu loại trừ đáp án sai (giữ nguyên dấu tiếng Việt) và tự động chuyển sang chọn ngẫu nhiên các đáp án chưa thử cho đến khi đúng.
- **Bài đọc tự luận (TipTap) & Self-Test**:
  - Tự động mở khóa khung trả lời, giải Self-Test trong iframe (nếu có) và trả lời từng câu hỏi tự luận bằng **JSON Schema** bám sát trọng tâm.
  - Chống nhiễm chéo tài liệu giữa các bài học; tự lấy ngữ cảnh tên môn/tên bài khi bài đọc không có iframe.
  - Tự động quét và **làm lại toàn bộ câu dưới 70 điểm** (kể cả khi đang đứng ở tab câu đã đạt) dựa trên `Nhận xét` chấm bài cho tới khi đạt điều kiện mở khóa chặng tiếp theo.
- **Trắc nghiệm cuối bài**:
  - Hỗ trợ đủ 4 dạng: **Trắc nghiệm (1 hoặc nhiều đáp án)**, **Điền vào chỗ trống**, **Nối cặp**, **Sắp xếp thành câu**.
  - Ép **JSON Schema động** theo từng câu kết hợp chấm độ tự tin (`1–10`) để tăng tốc độ phản hồi và độ chính xác.
  - **Sổ đen kèm điểm số & chống lặp tuyệt đối**: lưu lại tổ hợp đáp án + điểm `%` các lần chưa đạt; nếu AI vô tình lặp lại tổ hợp cũ (ví dụ đạt `80%` = 4/5 câu đúng), script tự động đổi câu có độ tự tin thấp nhất để đảm bảo không nộp trùng.
- **Tự động chuyển chặng**:
  - Tự động bấm `Nộp bài đọc` / `Nộp lại để chấm`, `Nộp đáp án`, `Hoàn thành chặng`, `Hoàn thành bài học`, `Bài tiếp theo`.

---

## Yêu cầu trước khi cài đặt

1. **Trình duyệt**: Google Chrome, Microsoft Edge, Brave hoặc Firefox.
2. **Tiện ích chạy Userscript**: [Tampermonkey](https://www.tampermonkey.net/) (khuyên dùng) hoặc Violentmonkey.
3. **Ollama Local**: Cài đặt từ [ollama.com](https://ollama.com/) và tải sẵn model `qwen3.5:4b`.

---

## Hướng dẫn cài đặt & sử dụng

### Bước 1: Cài đặt Ollama và tải model AI

Mở **PowerShell** hoặc **Terminal** và chạy lệnh:

```powershell
ollama pull qwen3.5:4b
```

Kiểm tra Ollama đã chạy tại cổng mặc định `http://localhost:11434` bằng cách chạy:

```powershell
ollama list
```

> **Lưu ý**: Đảm bảo ứng dụng Ollama đang mở ở khay hệ thống (system tray) trong suốt quá trình học.

### Bước 2: Cài đặt Userscript vào Tampermonkey

1. Cài tiện ích **Tampermonkey** trên trình duyệt.
   - Trên Chrome/Edge mới: vào `chrome://extensions/` → bật **Developer mode (Chế độ cho nhà phát triển)** và bật quyền **Allow User Scripts** cho Tampermonkey nếu trình duyệt yêu cầu.
2. Nhấn vào biểu tượng **Tampermonkey** → chọn **Create a new script... (Tạo tập lệnh mới)**.
3. Xóa toàn bộ code mẫu mặc định trong khung soạn thảo.
4. Mở file `rikkei_lms_auto_learner.user.txt`, sao chép toàn bộ nội dung và dán vào Tampermonkey.
5. Nhấn `Ctrl + S` (hoặc **File → Save**) để lưu lại.

### Bước 3: Bắt đầu chạy trên Rikkei LMS

1. Mở trình duyệt và đăng nhập vào `https://lms-student.rikkei.edu.vn/`.
2. Truy cập vào bất kỳ bài học nào.
3. Nếu cài đặt thành công, góc trên bên phải màn hình sẽ hiện thông báo màu xanh:
   > **Rikkei LMS Auto Learner (Phan Legend v15.0.1)** — *Đã kết nối Ollama AI (`qwen3.5:4b`)*
   
   ![Thông báo xác nhận kết nối Ollama thành công]!(image-2.png)
4. Nếu Tampermonkey hiện hộp thoại hỏi quyền truy cập `localhost` (`Cross-Origin Request`), chọn **Always allow domain (Luôn cho phép)**.
5. Để yên tab trình duyệt chạy tự động qua từng chặng (**Video → Bài đọc → Trắc nghiệm → Bài tiếp theo**). Mở `F12 → Console` để theo dõi log kết nối và các bước tự động:

   ![Log xác nhận script đã kết nối Ollama](image-1.png)

---

## Tùy chỉnh nhanh (nếu cần)

Bạn có thể chỉnh các hằng số ngay đầu file `rikkei_lms_auto_learner.user.txt` (dòng `24–28`):

```javascript
var OLLAMA_MODEL = "qwen3.5:4b";   // Đổi sang model khác bạn đã pull trong Ollama
var VIDEO_SPEED = 2.0;             // Tốc độ phát video YouTube (mặc định 2.0x)
var TARGET_SCORE = 80;             // Ngưỡng điểm mục tiêu
var POPUP_AI_TIMEOUT_MS = 9500;    // Thời gian tối đa (ms) cho AI suy luận Video Popup-Quiz (< 10s)
```

---

## Xử lý sự cố thường gặp

- **Thông báo đỏ "Lỗi kết nối Ollama Local!"**:
  - Kiểm tra Ollama đã bật chưa (`http://localhost:11434/api/tags` mở được trên trình duyệt).
  - Kiểm tra bạn đã bấm **Always allow** khi Tampermonkey hỏi quyền kết nối `localhost`.
  - Kiểm tra đã tải đúng model `qwen3.5:4b` bằng `ollama list`.
- **Video tự tắt tiếng (mute)**:
  - Do chính sách Autoplay của trình duyệt chặn phát có tiếng khi chưa có tương tác. Chỉ cần click 1 lần vào trang, script sẽ tự mở lại tiếng.
- **Hết lượt làm bài trắc nghiệm**:
  - Khi LMS báo `Đã hết lượt làm bài`, script sẽ tự chờ `60 giây` rồi tải lại trang để thử tiếp.
- **Script không chạy trên trang bài học**:
  - Kiểm tra Tampermonkey đã bật script (`Enabled`) và URL thuộc `https://lms-student.rikkei.edu.vn/*`.
  - Tải lại trang (`F5`) sau khi lưu script.

   