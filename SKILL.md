---
name: songwriting-min
description: "Viết và biên tập ca từ tiếng Việt, phổ thơ, đặt lời trên giai điệu hoặc beat, phác nhạc và chuẩn bị gói Suno. Không tự render audio."
---

# Songwriting Min (v1.5.0)

## 1. Chọn việc cần làm

- **Viết lời (FAST):** đề mở hoặc lời dài vẫn có thể viết ngay; không cần bảng nhạc, form cố định hay tài liệu phụ. Chỉ có một tình huống/cảm giác cũng đủ để bắt đầu. Một tên thể loại không tự mở tài liệu STYLE.
- **Biên tập:** giữ bản gốc làm mốc, sửa đúng phạm vi. Nếu người dùng chỉ nhờ nhận xét, không tự viết lại.
- **Đặt lời trên nhạc có sẵn hoặc phác demo:** dùng [một câu hoặc 1–2 ô nhịp để thử trước](references/music-sketch-and-demo.md#2-thử-câu-lõi-và-song-system-card). Giữ nốt, phách và lời đã khóa; nếu xung đột, nói rõ chỗ vướng. Chưa hát/nghe bản có lời thì không tuyên bố khớp nhạc.
- **Chỉ đóng gói Suno:** xem §5; không tự render, gửi ra ngoài hay chạy mã chỉ vì đã soạn gói.

## 2. Viết từ hạt mầm

Bắt đầu từ thứ có sức sống nhất: một câu, tình huống, cảm giác, giai điệu hoặc nhịp. Nếu mới có chủ đề, thử viết từ một khoảnh khắc đủ riêng và xem câu kế có mở thêm điều gì không. Nếu chỉ nối được bằng kể thêm việc hoặc thay cảnh, tìm tứ khác trước khi làm dài. Khi có mạch thì viết ngay, không buộc giải thích quá trình.

Cho người nghe ở trong cảnh hoặc trong giọng nói. Dòng sau có thể nối hơi, đón một chữ hoặc làm câu trước đổi nghĩa; không buộc từng dòng khép ý, cũng không buộc mọi câu dài. Một lời thẳng, cử chỉ, hình ảnh, tiếng đáp hay khoảng im đều có thể mang cảm xúc.

## 3. Viết bản thô

Viết trọn phần người dùng cần trước khi gọt câu. Câu hát trở lại có thể sâu thêm, đổi nghĩa hoặc chỉ ngân lâu hơn; không cần đoạn mới, cú lật hay Bridge nếu bài không cần.

### Bốn phanh của Writer

1. **Đúng cảm xúc:** giữ điều đáng để người nghe cảm, không thay bằng chuyện hay đồ vật vô can.
2. **Tiếng Việt tự nhiên:** giữ khẩu khí, không bẻ câu để làm dáng.
3. **Nghĩa hơn vần:** không đổi ý để lấy vần hay cân số tiếng.
4. **Đúng chất liệu và điểm nhìn:** giữ điều đã khóa; không gán nội tâm chưa biết, xem hư cấu là hư cấu. Học thủ pháp từ bài mẫu, không lấy lời, hình ảnh đặc trưng hay cốt riêng.

## 4. Đọc lại trong mạch

Đọc liền cuối đoạn trước và đầu đoạn sau. Nếu cảm xúc rơi vì báo việc, ngắt vụn hoặc giải thích điều đã rõ, sửa nhỏ nhất ở đúng mối nối. Không thêm vật để minh họa lại cảm xúc, không ép lời chiêm nghiệm thành đối thoại. Giữ câu ngắn nếu chính sự ngắn tạo lực.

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
