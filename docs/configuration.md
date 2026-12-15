# Cấu hình

## 1. Biến môi trường (`.env`)

### Chung

| Biến | Ví dụ | Ý nghĩa |
|---|---|---|
| `TZ` | `Asia/Ho_Chi_Minh` | Múi giờ cho container (log, tên thư mục ngày) |
| `DATA_DIR` | `./` | Thư mục gốc chứa `config/`, `assets/`, `output/`, `logs/` |

### n8n

| Biến | Ví dụ | Ý nghĩa |
|---|---|---|
| `N8N_ENCRYPTION_KEY` | `9f2c…` | Key mã hoá credential. **Không được đổi** sau khi đã tạo credential |
| `GENERIC_TIMEZONE` | `Asia/Ho_Chi_Minh` | Múi giờ mặc định cho Schedule Trigger |
| `N8N_HOST` | `n8n.example.com` | Domain (chỉ khi public qua HTTPS) |
| `N8N_PROTOCOL` | `https` | `http` khi chạy local |
| `WEBHOOK_URL` | `https://n8n.example.com/` | URL gốc cho webhook |
| `N8N_PORT` | `5678` | Cổng giao diện |

### LLM (dùng trong n8n, nhập qua giao diện Credentials)

| Biến | Ví dụ | Ý nghĩa |
|---|---|---|
| `LLM_PROVIDER` | `anthropic` / `openai` / `google` | Ghi chú nhà cung cấp đang dùng |
| `LLM_MODEL_WRITER` | tên model | Model cho agent viết |
| `LLM_MODEL_REVIEWER` | tên model | Model cho agent kiểm tra (có thể dùng model rẻ hơn) |
| `LLM_API_KEY` | `sk-…` | Nhập vào n8n Credentials; giữ trong `.env` chỉ để tham chiếu |

### Renderer

| Biến | Ví dụ | Ý nghĩa |
|---|---|---|
| `TTS_PROVIDER` | `elevenlabs` / `fpt` / `google` / `azure` | Dịch vụ giọng đọc |
| `TTS_API_KEY` | `…` | API key TTS |
| `TTS_VOICE_ID` | `…` | Giọng mặc định (có thể ghi đè theo từng cung trong `signs.json`) |
| `TTS_SPEED` | `1.0` | Tốc độ đọc |
| `IMAGE_MODE` | `library` / `ai` / `mixed` | `library`: lấy ảnh có sẵn trong `assets/images/<cung>/`; `ai`: tạo ảnh mới; `mixed`: kết hợp |
| `IMAGE_API_KEY` | `…` | Chỉ cần khi `IMAGE_MODE` là `ai` hoặc `mixed` |
| `IMAGES_PER_VIDEO` | `6` | Số ảnh trong mỗi video |
| `VIDEO_FORMAT` | `9x16` | `9x16` (1080×1920) hoặc `16x9` (1920×1080) |
| `VIDEO_FPS` | `30` | |
| `TRANSITION` | `kenburns` | `kenburns` / `crossfade` / `slide` |
| `MUSIC_VOLUME` | `0.12` | Âm lượng nhạc nền so với giọng đọc (0–1) |
| `SUBTITLE_FONT` | `assets/fonts/BeVietnamPro-Bold.ttf` | Font phụ đề, phải hỗ trợ tiếng Việt |
| `FFMPEG_PRESET` | `veryfast` | Tốc độ encode; `medium` cho chất lượng cao hơn nhưng chậm hơn |

### Thông báo và đăng bài

| Biến | Ví dụ | Ý nghĩa |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | `123456:ABC…` | Token lấy từ @BotFather |
| `TELEGRAM_CHAT_ID` | `123456789` | ID chat nhận tin báo |
| `PUBLISH_ENABLED` | `false` | Bật thì workflow `publish` mới đăng thật |
| `PUBLISH_SLOTS` | `07:00,12:00,19:00` | Các khung giờ đăng |

## 2. `config/signs.json`

```json
[
  {
    "id": "aries",
    "name": "Bạch Dương",
    "dates": "21/3 – 19/4",
    "element": "Lửa",
    "voice_id": null,
    "image_dir": "assets/images/aries",
    "hashtags": ["#bachduong", "#tuvi", "#cunghoangdao"]
  }
]
```

- `voice_id: null` nghĩa là dùng `TTS_VOICE_ID` mặc định.
- Thứ tự 12 cung trong file cũng là thứ tự render.

## 3. Prompt (`config/prompts/`)

| File | Dùng cho | Nội dung chính |
|---|---|---|
| `writer.md` | Agent viết | Giọng văn, cấu trúc (mở đầu, tình yêu, sự nghiệp, tài chính, sức khoẻ, con số/màu may mắn, lời khuyên), độ dài 120–180 từ, cấm lặp câu mở đầu của 7 ngày gần nhất |
| `reviewer.md` | Agent kiểm tra | Tiêu chí đạt/không đạt; trả về JSON `{"pass": bool, "issues": [...], "fixed_script": "..."}` |

Nguyên tắc khi sửa prompt:

- Sửa trong git rồi commit. Không sửa trực tiếp trong node n8n, để luôn có lịch sử thay đổi.
- Agent kiểm tra phải trả về **JSON hợp lệ** (bật *Require Specific Output Format* trong node AI Agent), để node IF đọc được trường `pass`.
- Luôn yêu cầu nội dung mang tính tham khảo, giải trí. Không khẳng định chắc chắn về tiền bạc, sức khoẻ hay may rủi.

## 4. Lịch chạy

| Muốn | Đổi ở đâu |
|---|---|
| Đổi giờ sản xuất | Node Schedule Trigger trong `daily-zodiac` |
| Đổi khung giờ đăng | `PUBLISH_SLOTS` + Schedule Trigger trong `publish` |
| Tạm dừng 1 ngày | Tắt công tắc Active của workflow `daily-zodiac` |
| Chạy lại 1 cung bị lỗi | Mở execution lỗi trong n8n → *Retry*, hoặc gọi `POST /render` thủ công |
