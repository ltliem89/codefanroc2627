# Web quản lý FANROC 2026–2027 — Đội Thanh Hoả (Cyan Flames)

Web quản lý nội bộ cho đội Thanh Hoả (Cyan Flames), FPT School Hậu Giang, tham gia FPT Schools AI & Robotics Challenge 2026–2027.

## Đây là web tĩnh, không cần build, không cần Vite

Dự án chỉ gồm HTML/CSS/JavaScript thuần (`index.html` + `assets/`). Vercel chạy thẳng được, không cần cài đặt, không cần lệnh build, không cần framework.

## Cấu trúc

- `index.html` — toàn bộ web quản lý (8 nhánh: 0. Tập Lái 2D, 1. Cài Robot, 2. Luật & Điểm, 3. 12 Nhiệm vụ, 4. Drone Soccer, 5. Chiến thuật, 6. Xưởng Code, 7. Bot mẫu)
- `assets/` — ảnh, poster và chương trình mẫu (`.tb`) cho ThingBot-Sim
- `2.3. THIẾT BỊ & SÂN ĐẤU/` — tài liệu thiết bị, sân đấu, báo giá
- Các file `.pdf` / `.docx` / `.xlsx` ở thư mục gốc — kế hoạch tổ chức, công văn, theo dõi đăng ký

Nhánh 7 "Bot mẫu" là 3 robot thi đấu thật của đội (Mẫu A/B/C), khác với 7 Mẫu Robot học tập ở mục 1. Mỗi thẻ bot có ảnh mô hình 3D, giới thiệu và link tới web Vercel riêng của bot đó.

## Chạy thử trên máy

Mở trực tiếp file `index.html` bằng trình duyệt, hoặc chạy máy chủ tĩnh:

```bash
python3 -m http.server
```

## Deploy lên Vercel

Cách 1 — dùng lại project đã có (giữ nguyên địa chỉ https://fanroc-26-27.vercel.app/):

1. Mở Vercel Dashboard → team liem2 → project `fanroc-26-27` → Settings → Git → Connect Git Repository.
2. Chọn repo `ltliem89/codefanroc2627`, nhánh `main` rồi Deploy.
3. Từ đó về sau, mỗi lần đẩy code lên repo là web tự deploy bản mới.

Cách 2 — tạo project mới: Vercel Dashboard → Add New → Project → Import Git Repository `ltliem89/codefanroc2627` → Framework Preset: Other, Build Command: (để trống), Output Directory: (để trống) → Deploy.

## Liên kết

- Web live: https://fanroc-26-27.vercel.app/
- Bot Mẫu A: https://thingbot01.vercel.app
- Bot Mẫu B: https://fanroc-botclb.vercel.app
- Bot Mẫu C: https://fanroc-bot3.vercel.app
