# Dịch Sống — Live Translate EN ↔ VI (MVP)

Web app dịch hội thoại giọng nói Anh ↔ Việt trên hai điện thoại, lấy cảm hứng từ
demo của Quinn (@Quinn2992, 29/12/2026): mỗi người cầm một máy, giữ nút để nói
tiếng của mình, máy bên kia hiện bản dịch chữ lớn và tự đọc thành tiếng.

## Dùng thử

1. Máy 1 mở app, chọn ngôn ngữ của mình, bấm **Tạo phòng dịch mới**.
2. Bấm **Mời máy kia**, cho máy 2 quét QR (hoặc gửi link mời).
3. Máy 2 mở link, chọn ngôn ngữ còn lại, bấm **Vào phòng**.
4. Giữ nút lớn để nói, thả tay là gửi. Không nhận giọng được thì gõ chữ.

## Kiến trúc MVP (không máy chủ riêng, không API key)

- Giao diện tĩnh một file `index.html`, host GitHub Pages.
- Đồng bộ hai máy qua MQTT WebSocket công khai (EMQX/HiveMQ, client MQTT tự
  viết trong trang) và dự phòng ntfy.sh, bằng mã phòng ngẫu nhiên 6 ký tự;
  tin trùng bị loại theo mã tin.
- Nhận giọng: Web Speech API của trình duyệt; máy không có thì ghi âm rồi thử
  Whisper qua Hugging Face Inference (best effort), cuối cùng là gõ chữ.
- Dịch: Google Translate web endpoint, dự phòng MyMemory.
- Đọc bản dịch: speechSynthesis của máy nhận.

## Giới hạn đã biết

- Chất lượng nhận giọng tiếng Việt phụ thuộc trình duyệt/giọng vùng miền;
  Chrome Android thường tốt nhất, iPhone cần thử thật trên Safari.
- Hội thoại đi qua relay công khai ntfy.sh (ai có link/mã phòng đều vào được),
  không dùng cho thông tin nhạy cảm. Bản thật cần máy chủ riêng + API STT/TTS
  trả phí để ổn định giọng vùng miền, độ trễ và riêng tư.
- Cần internet ở cả hai máy.
