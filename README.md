# Bài học Pinyin — Bảng âm đầy đủ

Trang học phát âm tiếng Trung: bảng âm Pinyin đầy đủ (21 thanh mẫu × 37 vận mẫu = 407 âm tiết), bấm vào một ô để nghe cả 4 thanh điệu. Có phần giải thích thanh điệu, thanh mẫu, vận mẫu bằng tiếng Việt.

Xem trực tiếp: https://vinhnd2026.github.io/Pinyin/

## Cách hoạt động (1 file âm thanh duy nhất)

- Toàn bộ 1.245 bản ghi giọng nam được gộp thành **một file duy nhất** `audio/pinyin-all.mp3` (~6,4 MB, ~14 phút).
- Trang tải file này **một lần duy nhất** khi mở trang (có thanh tiến trình), giải mã bằng Web Audio API thành một AudioBuffer.
- Khi bấm vào một âm tiết, trang chỉ **cắt đúng đoạn cần nghe** trong buffer đó (dựa vào `audio/index.json`, dạng `{"ba1": {"start": 82.6914, "duration": 0.4441}}`) — không tải thêm file nào nữa.
- Nếu trình duyệt không giải mã được, trang tự chuyển sang chế độ dự phòng dùng thẻ `<audio>` và tua (`currentTime`) tới đoạn cần nghe.

## Lưu ý về bản ghi

- Bảng âm và giọng đọc gốc: [chinesehideout.com — Pinyin Sound Table](https://chinesehideout.com/pinyin/table.php).
- Trang gốc liệt kê 1.624 tên âm (407 âm tiết × 4 thanh), nhưng chỉ **1.245 file** thực sự tồn tại trên máy chủ gốc (379 âm còn lại trả về 404, cả giọng nam lẫn giọng nữ). Các thanh thiếu được đánh dấu bằng chấm mờ trong bảng; bấm vào ô vẫn nghe các thanh còn lại.
- Hiện chỉ có giọng nam. Có thể bổ sung giọng nữ sau theo cùng cách làm.

## File trong repo

| File | Nội dung |
|---|---|
| `index.html` | Trang bài học (tự chứa, không phụ thuộc CDN) |
| `audio/pinyin-all.mp3` | Toàn bộ bản ghi đã gộp (6,4 MB) |
| `audio/index.json` | Vị trí từng âm trong file gộp: `{tên: {start, duration}}` |
