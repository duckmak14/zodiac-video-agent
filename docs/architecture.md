# Kiến trúc hệ thống

## 1. Tổng quan

```mermaid
flowchart TB
    subgraph Host["Máy chủ (PC Windows hoặc VPS)"]
        subgraph Docker["Docker Compose"]
            N8N["n8n<br/>bộ điều phối"]
            R["renderer<br/>FastAPI + FFmpeg"]
        end
        V[("Thư mục dữ liệu<br/>config / assets / output / logs")]
    end
    LLM["API LLM<br/>(Claude / GPT / Gemini)"]
    TTS["API TTS<br/>(ElevenLabs / FPT.AI / ...)"]
    IMG["API tạo ảnh<br/>(tuỳ chọn)"]
    TG["Telegram Bot<br/>thông báo"]
    SOC["Nền tảng đăng bài<br/>(YouTube / TikTok / Facebook)"]

    N8N -- HTTP --> R
    N8N --> LLM
    R --> TTS
    R --> IMG
    N8N --> TG
    N8N --> SOC
    N8N --- V
    R --- V
```

| Thành phần | Vai trò | Có phải agent AI? |
|---|---|---|
| **n8n** | Hẹn giờ, lặp 12 cung, truyền dữ liệu giữa các bước, thử lại khi lỗi, gửi thông báo | Không, chỉ điều phối |
| **Agent viết kịch bản** | Viết lời đọc cho từng cung dựa trên prompt mẫu và lịch sử các ngày trước | Có (node AI Agent trong n8n) |
| **Agent kiểm tra** | Đọc lại kịch bản: lỗi chính tả, trùng lặp, lời hứa hẹn quá đà, độ dài | Có (node AI Agent trong n8n) |
| **Renderer** | TTS → chọn/tạo ảnh → FFmpeg ghép video + phụ đề + nhạc nền | Không, là script |

> Vì sao tách renderer ra một service riêng?
> n8n chạy trong container và từ bản 2.0 tắt sẵn node *Execute Command*. Vì vậy việc gọi FFmpeg/Python được đóng gói thành một API HTTP nội bộ. n8n chỉ cần gọi `POST http://renderer:8000/render`. Cách này cũng dễ kiểm thử riêng và dễ thay đổi công cụ dựng video sau này.

## 2. Luồng chạy hằng ngày

| Giờ (Asia/Ho_Chi_Minh) | Việc |
|---|---|
| 04:00 | Schedule Trigger kích hoạt workflow `daily-zodiac` |
| 04:00–04:05 | Đọc `config/signs.json`, lấy dữ liệu chiêm tinh trong ngày (tuỳ chọn), lấy lịch sử 7 ngày gần nhất |
| 04:05–04:15 | Lặp 12 cung: agent viết, rồi agent kiểm tra (tối đa 2 lần viết lại) |
| 04:15–04:40 | Lặp 12 cung: gọi renderer, nhận đường dẫn MP4 |
| 04:40 | Ghi log và lịch sử, gửi Telegram "12/12 OK" kèm danh sách file |
| 07:00 / 12:00 / 19:00 | Workflow `publish` đăng video theo khung giờ (hoặc người duyệt đăng tay) |

## 3. Workflow n8n

### `daily-zodiac` (sản xuất)

```
Schedule Trigger (04:00)
 → Read config/signs.json
 → Set: date = hôm nay
 → Loop Over Items (12 cung, batch size = 1)
     → AI Agent "writer"     (system prompt: config/prompts/writer.md)
     → AI Agent "reviewer"   (system prompt: config/prompts/reviewer.md)
     → IF reviewer.pass == false → quay lại writer (tối đa 2 lần) → vẫn lỗi thì đánh dấu FAILED
     → HTTP Request POST http://renderer:8000/render
     → Append kết quả vào output/YYYY-MM-DD/manifest.json
 → Telegram: tóm tắt kết quả
Error Trigger (workflow con "on-error") → Telegram cảnh báo
```

### `publish` (đăng bài)

Chạy theo nhiều khung giờ trong ngày. Workflow đọc `manifest.json`, lấy các video có trạng thái `APPROVED` chưa đăng, gọi API của nền tảng, rồi cập nhật trạng thái thành `PUBLISHED`.

Giai đoạn đầu nên **tắt workflow này** và duyệt/đăng tay.

## 4. Hợp đồng API của renderer

`POST /render`

```json
{
  "date": "2026-12-08",
  "sign": "aries",
  "sign_name": "Bạch Dương",
  "script": "Hôm nay Bạch Dương ...",
  "voice_id": "vi-female-01",
  "image_mode": "library",
  "format": "9x16"
}
```

Phản hồi `200`:

```json
{
  "status": "ok",
  "video_path": "output/2026-12-08/aries.mp4",
  "audio_path": "output/2026-12-08/aries.mp3",
  "srt_path": "output/2026-12-08/aries.srt",
  "duration_sec": 52.4
}
```

Phản hồi lỗi: `4xx/5xx` với `{"status": "error", "stage": "tts|images|ffmpeg", "message": "..."}`. Trường `stage` giúp n8n biết bước nào hỏng để thử lại đúng chỗ.

`GET /health` trả về `{"status":"ok","ffmpeg":"<version>"}`, dùng để kiểm tra service còn sống.

## 5. Dữ liệu và lưu trữ

| Đường dẫn | Nội dung | Commit lên git? |
|---|---|---|
| `config/signs.json` | Danh sách 12 cung, thư mục ảnh, giọng đọc | Có |
| `config/prompts/*.md` | Prompt của agent | Có |
| `assets/` | Ảnh, nhạc, font | Chỉ file nhỏ; file nặng để trên Drive/S3 |
| `output/YYYY-MM-DD/` | MP4, MP3, SRT, `manifest.json` | Không |
| `data/history.jsonl` | Kịch bản các ngày trước (chống lặp) | Không |
| `logs/` | Log chạy | Không |
| `n8n/workflows/*.json` | Workflow đã export | Có (export sau mỗi lần sửa) |
