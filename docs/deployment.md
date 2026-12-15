# Hướng dẫn triển khai

Tài liệu này hướng dẫn dựng toàn bộ hệ thống từ đầu, trên **PC Windows** (để phát triển/chạy thử) hoặc **VPS Linux** (để chạy 24/7).

---

## 0. Chuẩn bị

### Tài khoản và API key

| Dịch vụ | Dùng cho | Bắt buộc |
|---|---|---|
| LLM (Anthropic / OpenAI / Google) | Agent viết + kiểm tra | Có |
| TTS (ElevenLabs / FPT.AI / Viettel AI / Google / Azure) | Giọng đọc tiếng Việt | Có |
| Telegram Bot (tạo qua @BotFather) | Thông báo kết quả / lỗi | Nên có |
| Tạo ảnh AI (Flux / Imagen / OpenAI…) | Ảnh mới mỗi ngày | Tuỳ chọn |
| YouTube / TikTok / Facebook API | Tự động đăng | Tuỳ chọn, để sau |

### Phần mềm

| | Windows | VPS Linux (Ubuntu 22.04+) |
|---|---|---|
| Git | git-scm.com | `sudo apt install git` |
| Docker | Docker Desktop (bật WSL2) | Docker Engine + Compose plugin |
| Cấu hình tối thiểu | 4 GB RAM trống, 20 GB ổ | 2 vCPU, 4 GB RAM, 40 GB SSD |

FFmpeg và Python **không cần cài trên máy**, vì chúng nằm sẵn trong container `renderer`.

---

## 1. Lấy mã nguồn và cấu hình

```bash
git clone https://github.com/duckmak14/zodiac-video-agent.git
cd zodiac-video-agent
cp .env.example .env
```

Mở `.env` và điền các giá trị. Ý nghĩa từng biến có trong [configuration.md](configuration.md). Tối thiểu cần:

```dotenv
TZ=Asia/Ho_Chi_Minh
N8N_ENCRYPTION_KEY=<chuỗi ngẫu nhiên 32+ ký tự>
LLM_PROVIDER=anthropic
LLM_API_KEY=...
TTS_PROVIDER=elevenlabs
TTS_API_KEY=...
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
```

Tạo `N8N_ENCRYPTION_KEY`:

```bash
openssl rand -hex 32          # Linux / Git Bash
```

> **Giữ kỹ `N8N_ENCRYPTION_KEY`.** n8n dùng key này để mã hoá mọi credential. Mất hoặc đổi key thì toàn bộ credential đã lưu sẽ không giải mã được.

---

## 2. Chuẩn bị tài nguyên

```
assets/
├── images/
│   ├── aries/        # 8–15 ảnh 1080x1920 cho Bạch Dương
│   ├── taurus/
│   └── ...           # đủ 12 thư mục, tên khớp với "id" trong config/signs.json
├── music/            # nhạc nền có giấy phép thương mại
├── fonts/            # font hỗ trợ tiếng Việt (vd. Be Vietnam Pro)
└── brand/            # logo, intro.mp4, outro.mp4 (tuỳ chọn)
```

- Ảnh nên có tỉ lệ **9:16, 1080×1920**. Ảnh lệch tỉ lệ sẽ bị renderer crop giữa.
- Kiểm tra `config/signs.json` có đủ 12 cung, với `id` khớp tên thư mục ảnh.

---

## 3. Khởi động dịch vụ

```bash
docker compose up -d
docker compose ps             # n8n và renderer đều phải ở trạng thái "running"
```

Kiểm tra renderer:

```bash
curl http://localhost:8000/health
```

Chạy thử render một cung. Bước này chưa cần n8n:

```bash
curl -X POST http://localhost:8000/render \
  -H "Content-Type: application/json" \
  -d '{"date":"2026-12-08","sign":"aries","sign_name":"Bạch Dương","script":"Xin chào Bạch Dương, đây là video thử nghiệm.","image_mode":"library","format":"9x16"}'
```

Nếu file `output/2026-12-08/aries.mp4` xuất hiện và phát được thì phần dựng video đã chạy ổn.

---

## 4. Cấu hình n8n

### 4.1 Tạo tài khoản

Mở http://localhost:5678 (trên VPS thì dùng domain của bạn, xem mục 6). Lần đầu vào, n8n sẽ yêu cầu tạo tài khoản owner.

### 4.2 Thêm credentials

Vào **Credentials → Add credential**:

| Credential | Loại trong n8n | Dùng ở node |
|---|---|---|
| `llm-main` | Anthropic / OpenAI / Google Gemini | AI Agent writer, reviewer |
| `telegram-bot` | Telegram API | Telegram |

Key của TTS **không cần nhập vào n8n**, vì renderer đọc trực tiếp từ `.env`.

### 4.3 Import workflow

**Workflows → Import from File**, lần lượt chọn:

1. `n8n/workflows/on-error.json`
2. `n8n/workflows/daily-zodiac.json`
3. `n8n/workflows/publish.json` (tạm để tắt)

Sau khi import, mở từng node có biểu tượng cảnh báo đỏ và chọn lại credential tương ứng.

### 4.4 Thiết lập lịch chạy

Trong workflow `daily-zodiac`, mở node **Schedule Trigger**:

- Trigger interval: `Days`
- Hour: `4`, Minute: `0`

Vào **Settings** của workflow:

- Timezone: `Asia/Ho_Chi_Minh`
- Error workflow: `on-error`
- Save execution progress: bật (để xem lại khi lỗi)

### 4.5 Chạy thử và bật

1. Bấm **Test workflow** và theo dõi từng node.
2. Kiểm tra thư mục `output/<hôm nay>/` có đủ 12 MP4, và Telegram nhận được tin báo.
3. Bật công tắc **Active** ở góc phải. Từ đây workflow tự chạy lúc 04:00 mỗi ngày.

---

## 5. Chạy trên PC Windows

Để hệ thống chạy được lúc 04:00, cần đảm bảo:

1. **Docker Desktop → Settings → General**: bật *Start Docker Desktop when you sign in*.
2. Các service trong `docker-compose.yml` có sẵn `restart: unless-stopped`, nên sẽ tự chạy lại khi Docker khởi động.
3. **Windows Settings → System → Power**: đặt *Sleep = Never* khi cắm điện, hoặc cấu hình Task Scheduler đánh thức máy lúc 03:55.
4. Tắt tự khởi động lại sau Windows Update vào khung 03:00–05:00 (*Active hours*).

> PC phù hợp cho giai đoạn thử nghiệm. Khi đã ổn định, nên chuyển lên VPS để không phụ thuộc vào việc máy có bật hay không.

---

## 6. Chạy trên VPS Linux

### 6.1 Cài Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker
```

### 6.2 Triển khai

```bash
git clone https://github.com/duckmak14/zodiac-video-agent.git
cd zodiac-video-agent
cp .env.example .env && nano .env
# copy assets/ từ máy cá nhân lên, ví dụ:
# scp -r assets/ user@vps:~/zodiac-video-agent/
docker compose up -d
```

### 6.3 Truy cập n8n an toàn

**Không mở thẳng cổng 5678 ra Internet.** Chọn một trong các cách sau:

- **SSH tunnel** (đơn giản nhất): `ssh -L 5678:localhost:5678 user@vps`, sau đó mở http://localhost:5678 trên máy bạn.
- **Domain + HTTPS**: đặt Caddy hoặc Nginx Proxy Manager phía trước, rồi đặt `N8N_HOST`, `N8N_PROTOCOL=https`, `WEBHOOK_URL` trong `.env`.

Tường lửa:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp    # chỉ khi dùng domain + HTTPS
sudo ufw enable
```

Renderer (cổng 8000) chỉ cần n8n gọi được qua mạng nội bộ Docker. Trong môi trường production, hãy bỏ dòng `ports` của service `renderer`.

---

## 7. Cập nhật phiên bản

```bash
git pull
docker compose pull           # cập nhật image n8n
docker compose up -d --build  # build lại renderer nếu code thay đổi
```

Sau khi sửa workflow trong giao diện n8n, **hãy export lại vào git**:

```bash
docker compose exec n8n n8n export:workflow --all --separate --pretty --output=/workflows/
git add n8n/workflows && git commit -m "Update n8n workflows"
```

---

## 8. Sao lưu

| Cần sao lưu | Cách |
|---|---|
| Workflow | Đã nằm trong git (`n8n/workflows/`) |
| Credentials + lịch sử chạy | Volume `n8n_data`, sao lưu bằng lệnh bên dưới |
| `.env` | Lưu ở nơi an toàn (trình quản lý mật khẩu), **không** đưa lên git |
| `assets/` | Google Drive / S3 |
| `data/history.jsonl` | Sao lưu hằng tuần |

```bash
docker run --rm -v zodiac-video-agent_n8n_data:/data -v $(pwd)/backup:/backup \
  alpine tar czf /backup/n8n_data_$(date +%F).tar.gz -C /data .
```

---

## 9. Checklist trước khi chạy thật

- [ ] `.env` đã điền đủ, và `.env` **không** xuất hiện trong `git status`
- [ ] `curl /health` của renderer trả về `ok`
- [ ] Render thử 1 cung: video có tiếng, phụ đề đúng dấu tiếng Việt, đúng 9:16
- [ ] Chạy thử workflow `daily-zodiac` thủ công: ra đủ 12/12 video
- [ ] Telegram nhận được tin báo thành công, và cả tin báo lỗi (thử bằng cách tạm sai API key)
- [ ] Timezone của workflow là `Asia/Ho_Chi_Minh`
- [ ] Máy chủ không ngủ hoặc tắt vào khung 04:00
- [ ] Nhạc nền, font và ảnh đều có giấy phép thương mại
