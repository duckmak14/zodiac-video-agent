# Xử lý sự cố

## Cách điều tra chung

1. **Telegram**: tin báo lỗi từ workflow `on-error` cho biết workflow, node và thông báo lỗi.
2. **n8n → Executions**: mở lượt chạy lỗi để xem dữ liệu vào/ra của từng node.
3. **Log renderer**: `docker compose logs renderer --tail 200`
4. **Log n8n**: `docker compose logs n8n --tail 200`

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Workflow không chạy lúc 04:00 | Workflow chưa bật Active; máy ngủ hoặc tắt; Docker chưa khởi động | Bật Active; kiểm tra mục 5 trong `deployment.md`; `docker compose ps` |
| Chạy sai giờ (lệch 7 tiếng) | Timezone đang là UTC | Đặt `GENERIC_TIMEZONE` và Timezone trong Settings của workflow thành `Asia/Ho_Chi_Minh` |
| `Credentials could not be decrypted` | `N8N_ENCRYPTION_KEY` đã bị đổi | Khôi phục key cũ từ bản sao lưu `.env`; nếu không còn thì phải tạo lại toàn bộ credential |
| n8n báo `ECONNREFUSED renderer:8000` | Renderer chưa chạy hoặc bị crash | `docker compose up -d renderer`; xem log renderer |
| Renderer trả `stage: tts`, mã 401/403 | TTS key sai hoặc hết hạn | Kiểm tra `TTS_API_KEY`, rồi `docker compose up -d renderer` để nạp lại `.env` |
| Renderer trả `stage: tts`, mã 429 | Vượt giới hạn tốc độ gọi API | Giảm số lượng gọi song song (batch size = 1); thêm *Wait* 2–5 giây giữa các cung |
| `stage: images`: không tìm thấy ảnh | Tên thư mục ảnh không khớp `id` trong `signs.json` | Đổi tên thư mục hoặc sửa `image_dir` |
| `stage: ffmpeg` | File ảnh hỏng; font không tồn tại; hết dung lượng ổ | Xem log renderer; kiểm tra `df -h`; kiểm tra đường dẫn `SUBTITLE_FONT` |
| Phụ đề bị lỗi dấu tiếng Việt | Font không hỗ trợ tiếng Việt | Dùng font như Be Vietnam Pro hoặc Roboto bản đầy đủ |
| Phụ đề lệch với giọng đọc | TTS không trả mốc thời gian | Bật căn chỉnh bằng Whisper trong renderer, hoặc chọn TTS có hỗ trợ timestamp |
| Agent kiểm tra luôn trả "không đạt" | Prompt quá khắt khe; JSON trả về sai định dạng | Xem `issues` trong execution; nới tiêu chí trong `reviewer.md`; bật output parser |
| Nội dung các ngày giống nhau | Không đưa lịch sử vào prompt; temperature thấp | Kiểm tra `data/history.jsonl` có được ghi không; tăng temperature lên 0.8–1.0 |
| Video ra nhưng không có tiếng | Ghép sai luồng audio; file MP3 rỗng | Mở `output/.../<cung>.mp3` để nghe thử; xem log ffmpeg |
| Ổ đĩa đầy dần | `output/` không được dọn | Thêm bước xoá output cũ hơn 14 ngày vào cuối workflow |

## Chạy lại thủ công

Chạy lại cả ngày: mở workflow `daily-zodiac` → **Test workflow**.

Chạy lại một cung:

```bash
curl -X POST http://localhost:8000/render \
  -H "Content-Type: application/json" \
  -d @output/2026-12-08/aries.request.json
```

(Renderer lưu sẵn body request của mỗi cung thành `<cung>.request.json` để tiện chạy lại.)

## Khi lỡ đẩy API key lên GitHub

1. **Thu hồi key ngay** trên trang quản lý của nhà cung cấp, rồi tạo key mới.
2. Cập nhật key mới vào `.env` và n8n Credentials.
3. Xoá key khỏi lịch sử git (`git filter-repo` hoặc BFG), rồi force push.
4. Kiểm tra `.gitignore` đã có `.env`.

Chỉ xoá khỏi lịch sử git là **không đủ**, vì key có thể đã bị quét ngay sau khi push.
