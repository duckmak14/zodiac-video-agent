# Zodiac Video Agent

Hệ thống tự động sản xuất **12 video tử vi 12 cung hoàng đạo mỗi ngày**: ảnh chuyển cảnh + giọng đọc tiếng Việt + phụ đề, xuất định dạng dọc 9:16 cho TikTok / Reels / Shorts.

## Cách hệ thống hoạt động

```mermaid
flowchart LR
    A[Schedule 04:00] --> B[Lặp 12 cung]
    B --> C[1. Agent viết kịch bản]
    C --> D[5. Agent kiểm tra]
    D -->|Đạt| E[Renderer: TTS + ảnh + FFmpeg]
    D -->|Không đạt| C
    E --> F[Lưu output + báo Telegram]
    F --> G[Đăng bài / hẹn giờ đăng]
```

- **n8n** là bộ điều phối: hẹn giờ, lặp 12 cung, gọi AI, gọi renderer, báo lỗi.
- **Renderer** là một service Python (FastAPI + FFmpeg) chạy trong Docker. Nó nhận kịch bản, tạo giọng đọc, ghép ảnh và trả về file MP4.
- Chỉ có **2 agent AI**: viết kịch bản và kiểm tra. Các bước còn lại là script.

Chi tiết xem [docs/architecture.md](docs/architecture.md).

## Chạy nhanh

```bash
git clone https://github.com/duckmak14/zodiac-video-agent.git
cd zodiac-video-agent
cp .env.example .env        # rồi điền API key vào .env
docker compose up -d        # khởi động n8n + renderer
```

Mở http://localhost:5678, import các workflow trong `n8n/workflows/`, gắn credentials, rồi bật workflow `daily-zodiac`.

Hướng dẫn đầy đủ: [docs/deployment.md](docs/deployment.md).

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [architecture.md](docs/architecture.md) | Kiến trúc, luồng dữ liệu, vai trò từng thành phần |
| [deployment.md](docs/deployment.md) | Cài đặt trên PC Windows hoặc VPS Linux, cấu hình workflow n8n |
| [configuration.md](docs/configuration.md) | Giải thích các biến trong `.env` và file cấu hình |
| [troubleshooting.md](docs/troubleshooting.md) | Lỗi thường gặp và cách xử lý |

## Cấu trúc thư mục

```
zodiac-video-agent/
├── docker-compose.yml
├── .env.example
├── config/
│   ├── signs.json            # 12 cung: tên, ngày, ảnh, giọng đọc
│   └── prompts/              # prompt cho agent viết & agent kiểm tra
├── renderer/                 # service Python dựng video
├── n8n/workflows/            # workflow n8n export dạng JSON
├── assets/                   # ảnh, nhạc nền, font, logo (không đưa file nặng lên git)
├── output/YYYY-MM-DD/        # video thành phẩm (không commit)
├── logs/                     # log chạy hằng ngày (không commit)
└── docs/
```

## Bảo mật

- **Không commit file `.env`**. Chỉ commit `.env.example`.
- Nếu lỡ đẩy key lên GitHub, hãy thu hồi (revoke) key đó ngay, sau đó mới xoá khỏi lịch sử git.
