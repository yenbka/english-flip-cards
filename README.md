# English flip cards

Thẻ lật luyện tiếng Anh giao tiếp hằng ngày và công việc. Mặt trước là câu người bản xứ hay nói (câu hỏi hoặc câu nói bâng quơ), được đọc to tự động. Mặt sau là câu đáp tự nhiên, kèm nghĩa tiếng Việt.

Chạy trên Safari (iPhone, iPad, Mac), Chrome trên Android và mọi trình duyệt trên PC. Toàn bộ app nằm trong một file `index.html`, không cần cài đặt hay build.

## Tính năng

- Khoảng 100 thẻ có sẵn, dùng offline, chia 7 chủ đề: xã giao, đời sống, công việc, họp hành, du lịch, ăn uống và mua sắm, cảm xúc.
- Tự đọc câu hỏi khi sang thẻ mới. Có thể bật đọc cả câu trả lời khi lật thẻ.
- Chạm để lật thẻ, vuốt trái/phải để đổi thẻ. Trên PC dùng phím mũi tên và phím cách.
- Chỉnh tốc độ đọc, trộn thẻ, đánh dấu thẻ đã thuộc, ẩn thẻ đã thuộc.
- Tạo thêm thẻ bằng AI theo tình huống bạn gõ, dùng API key của Anthropic, OpenAI hoặc Gemini.

## Mở app

**Trên PC:** mở thẳng file `index.html` bằng trình duyệt.

**Trên điện thoại:** bật GitHub Pages (hướng dẫn bên dưới) rồi mở link `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

Muốn dùng như một app: trên iPhone, mở link bằng Safari, bấm nút Chia sẻ › "Thêm vào MH chính". Trên Android, mở bằng Chrome, bấm menu ⋮ › "Thêm vào màn hình chính".

## Đưa lên GitHub và bật GitHub Pages

1. Vào https://github.com/new, đặt tên repo (ví dụ `english-flip-cards`), chọn **Public**, bấm **Create repository**.
2. Trong repo mới, bấm **uploading an existing file**. Kéo thả tất cả các file trong thư mục này vào (cả file `.nojekyll` nếu thấy), rồi bấm **Commit changes**.
3. Vào **Settings › Pages**. Ở mục **Branch** chọn `main` và thư mục `/ (root)`, bấm **Save**.
4. Đợi 1–2 phút, link trang sẽ hiện ở đầu mục Pages.

GitHub Pages miễn phí chỉ dùng được với repo Public. Repo không chứa dữ liệu cá nhân nào. API key bạn nhập trong app chỉ lưu trong trình duyệt của bạn, không nằm trong repo.

## Giọng đọc tự nhiên hơn

App dùng giọng đọc có sẵn của thiết bị và tự chọn giọng hay nhất. Giọng tốt nhất theo từng nơi:

- **iPhone, iPad, Mac:** vào Cài đặt › Trợ năng › Nội dung được đọc › Giọng nói › English, tải giọng có chữ "Premium" hoặc "Enhanced" (ví dụ Ava, Zoe, Evan), rồi chọn giọng đó trong phần Cài đặt của app.
- **Windows:** dùng trình duyệt Microsoft Edge để có giọng "Natural" (Aria, Jenny).
- **Android:** Chrome dùng giọng Google, đã khá tự nhiên.
- **Giọng AI OpenAI:** trong Cài đặt của app, chọn nhà cung cấp OpenAI, dán API key, rồi chọn giọng đọc "Giọng AI OpenAI".

## Tạo thêm thẻ bằng AI

Mở **Cài đặt › Kết nối AI**, chọn nhà cung cấp, dán API key, có thể đổi tên model nếu muốn. Sau đó gõ tình huống ở mục "Tạo thêm thẻ bằng AI" và bấm **Tạo thẻ**.

| Nhà cung cấp | Model mặc định | Lấy API key |
|---|---|---|
| Anthropic | `claude-sonnet-5-5` | https://console.anthropic.com |
| OpenAI | `gpt-4o-mini` | https://platform.openai.com/api-keys |
| Google Gemini | `gemini-2.5-flash` | https://aistudio.google.com/apikey |

Thẻ AI tạo, các thẻ đã đánh dấu thuộc và cài đặt được lưu trong trình duyệt (localStorage), nên không đồng bộ giữa các thiết bị.

## Thêm thẻ có sẵn

Sửa mảng `RAW` trong `index.html`. Mỗi thẻ là một dòng:

```js
['work', "Câu người ta nói", "Câu đáp tự nhiên", "Nghĩa tiếng Việt câu nói", "Nghĩa tiếng Việt câu đáp"],
```

Mã chủ đề: `small`, `daily`, `work`, `meet`, `travel`, `food`, `feel`.

## Cấu trúc thư mục

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ app: giao diện, dữ liệu thẻ, giọng đọc, gọi AI |
| `manifest.webmanifest` | Thông tin để thêm app vào màn hình chính |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icon app |
| `.nojekyll` | Để GitHub Pages phục vụ file nguyên trạng |
