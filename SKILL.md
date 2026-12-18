---
name: songwriting-min
description: "Hướng dẫn tự sáng tác, viết và biên tập ca từ tiếng Việt, phổ thơ, đặt lời trên giai điệu hoặc beat, phác nhạc và chuẩn bị gói Suno. Không tự render audio."
---

# Songwriting Min (v1.5.0)

## 1. Chọn việc cần làm

- **Viết lời (FAST):** viết ngay, kể cả đề mở hoặc lời dài. Không cần bảng nhạc, form cố định hay tài liệu phụ; tên thể loại không tự mở STYLE.
- **Hướng dẫn tự sáng tác:** khi người dùng muốn tự làm từng bước, mở [Hướng dẫn đồng sáng tác](references/guided-songwriting.md). Không tự viết cả bài thay họ; yêu cầu viết ngay vẫn đi FAST.
- **Biên tập:** giữ bản gốc làm mốc, sửa đúng phạm vi. Nếu người dùng chỉ nhờ nhận xét, không tự viết lại.
- **Đặt lời trên nhạc có sẵn hoặc phác demo:** dùng [một câu hoặc 1–2 ô nhịp để thử trước](references/music-sketch-and-demo.md#2-thử-câu-lõi-và-song-system-card). Giữ nốt, phách và lời đã khóa; nếu xung đột, nói rõ chỗ vướng. Chưa hát/nghe bản có lời thì không tuyên bố khớp nhạc.
- **Chỉ đóng gói Suno:** xem §5; không tự render, gửi ra ngoài hay chạy mã chỉ vì đã soạn gói.

## 2. Tìm điều bài muốn nói

Bắt đầu từ thứ đã có sức sống: một nỗi niềm, câu hát, tình huống, giai điệu hoặc nhịp. Nếu đề chỉ nêu chủ đề, tìm một điều riêng mà người hát muốn nói, hoặc một cảm giác họ muốn ở lại, rồi thử ngay vài câu. Không cần nghĩ ra tứ lạ trước: tứ có thể lộ ra khi viết. Giữ chuyện thật được cung cấp; không biến phần hư cấu thành trải nghiệm của người dùng.

Cho người nghe ở trong cảnh hoặc trong giọng nói. Dùng chi tiết giác quan, hình ảnh hoặc lời thẳng nếu làm nỗi niềm rõ hơn. Dòng sau có thể nối hơi hoặc mở thêm nghĩa; không ép câu dài, ngắn hay đều tiếng.

## 3. Viết bản thô

Viết đủ phần được yêu cầu trước khi gọt từng câu. Mỗi đoạn có thể mở thêm một mặt của cảm xúc hoặc để nó ngân lâu hơn. Chọn cấu trúc theo bài, không thêm đoạn hay cú lật cho đủ form. Điểm nhớ có thể nằm ở lời, giai điệu hoặc nhịp.

### Bốn phanh của Writer

1. **Đúng cảm xúc:** giữ điều đáng để người nghe cảm, không thay bằng chuyện hay đồ vật vô can.
2. **Tiếng Việt tự nhiên:** giữ khẩu khí, không bẻ câu để làm dáng.
3. **Nghĩa hơn vần:** không đổi ý để lấy vần hay cân số tiếng.
4. **Đúng chất liệu và điểm nhìn:** giữ điểm nhìn và phần đã khóa. Học thủ pháp từ bài mẫu, không lấy lời, hình ảnh đặc trưng hay cốt riêng.

## 4. Đọc lại trong mạch

Đọc liền phần đã viết: đoạn nào làm cảm xúc đứt? Sai nỗi niềm thì trở lại ý định; gãy mạch thì sửa đoạn chuyển; vướng chữ thì sửa chữ. Không thêm đồ vật hay đối thoại chỉ để chứng minh cảm xúc. Khi có bản hát, nghe lời và nhạc có cùng đẩy cảm xúc không; nếu chưa có thì chỉ nhận xét phần lời.

**Bản sửa phải hơn bản gốc trong cả đoạn.** Nếu không hơn hoặc chỉ khác gu, giữ nguyên; bản người dùng chọn có quyền ưu tiên. Khi họ chỉ yêu cầu sửa vài dòng, giữ phần còn lại, không chạy lại cả bài hay cổng xuất bản.

## 5. Handoff Suno khi được yêu cầu

- **Chỉ đóng gói nguyên văn lời người dùng đưa:** giữ đúng từng dòng và dấu câu. Cue, tag mới, lượt lặp đề xuất và cảnh báo để ngoài khối lời; không chạy cổng hoặc gắn nhãn đã kiểm.
- **Bản lời do skill viết hoặc đã chỉnh, kể cả một câu:** kiểm bản lời sẽ đem đi bằng [Cổng 1: Lyric Readiness](references/lyric-quality-review.md#chế-độ-phản-biện-xuất-bản-release-falsification-mode), rồi [Cổng 2: Scope A](references/vietnamese-line-and-sound.md#scope-a-release-gate--trước-handoff-lyrics-firstsuno). Có thể dùng lại bằng chứng nếu đúng bản lời; đổi lời, dấu ngắt có ảnh hưởng hoặc lượt lặp thì kiểm lại phần bị tác động. Không tự sửa phần đã khóa để lấy PASS.
- Chỉ gọi `SUNO PROTOTYPE-READY` khi hai cổng PASS trên cùng bản lời. Nếu chưa đọc thử thành tiếng và không có xác nhận đúng bản đó, Scope A là `UNVERIFIED`; chỉ bàn giao gói nháp nếu hữu ích. Khớp nhạc vẫn chưa biết khi chưa có bản nghe. Định dạng ở [Suno adapter](references/suno-production.md). Với lời thuần, không chèn nhãn kiểm định nội bộ.

## 6. Chỉ tra đúng chỗ cần

| Khi cần | Mở đúng mục |
|---|---|
| Tứ phức tạp, liên tưởng, form hoặc tự sự có sự kiện | [Ý tưởng và cấu trúc](references/idea-and-structure.md): §3–4 cho tứ/liên tưởng; §6–7 cho form. Không dựng trục sự kiện nếu thứ tự không ảnh hưởng nghĩa. |
| Sửa lời có triệu chứng cụ thể | [Tinh lọc ca từ](references/lyric-refinement.md) hoặc [câu chữ, âm và vần](references/vietnamese-line-and-sound.md), theo đúng lỗi. |
| Phổ thơ/lục bát | [Phổ thơ](references/poem-to-song.md); chỉ mở [nhịp dân gian](references/folk-prosody.md) khi có yêu cầu thể thơ. |
| Phong cách hoặc phối | [Thể loại và ca từ](references/genre-and-lyric-routing.md), [Style DNA](references/vietnamese-style-dna.md) hoặc [Style prompt](references/style-mining.md); chọn một theo yêu cầu. |
| Khẩu khí khi hát, hoặc hướng dẫn trình diễn | [Dạng đọc](references/vietnamese-spoken-form.md) hoặc [giọng hát](references/vocal-realization.md). |
| Review, phân tích hoặc kiểm thử được yêu cầu | [Reviewer](references/lyric-quality-review.md) hoặc chọn tài liệu trong [MANIFEST](MANIFEST.md). Không nạp bộ test, audit lịch sử hay Stage Validation vào luồng viết thường hoặc hai cổng xuất bản. |
