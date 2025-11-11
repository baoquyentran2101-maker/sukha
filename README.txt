CAFÉ SYNC — Next.js + Supabase (Realtime) — Netlify Ready
========================================================

1) Cấu hình ENV (tạo .env.local ở gốc):
---------------------------------------
NEXT_PUBLIC_SUPABASE_URL=<Project URL từ Supabase>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<Anon key từ Supabase>

2) Cài đặt & chạy local:
------------------------
npm i
npm run dev
# mở http://localhost:3000

3) Deploy Netlify (khuyến nghị kết nối GitHub):
-----------------------------------------------
- Push repo lên GitHub
- Netlify -> Add new site -> Import from Git
  Build command: npm run build
  Publish directory: .next
- Add ENV:
  NEXT_PUBLIC_SUPABASE_URL
  NEXT_PUBLIC_SUPABASE_ANON_KEY

(Đã kèm sẵn netlify.toml và plugin @netlify/plugin-nextjs.)

4) SQL tối giản (chạy trong Supabase -> SQL):
---------------------------------------------
- Dùng script schema tối giản bạn đã nhận ở hướng dẫn trước.
  (Không bật RLS để demo nhanh; khi cần bảo mật hãy bật RLS/Policy.)

5) Trang có sẵn:
----------------
- / (Khu & Bàn — demo Khu A, 8 bàn)
- /table/[id] (Order món, realtime)
- /history/today (Lịch sử thu tiền hôm nay)
- /menu (CRUD nhóm & món gọn nhẹ)
- /login (Magic link — nếu dùng Auth, cần bật trong Supabase)

Tips:
-----
- Nếu dùng Auth, thêm domain Netlify vào Supabase Auth (URL config).
- Mọi route đã tương thích Netlify nhờ @netlify/plugin-nextjs.
