# Vietnamese Corpus Profile: Thống Kê Quần Thể & Độ Lệch Nhạc Việt

> **Nguồn nghiên cứu tham chiếu:** Dataset VietLyrics (*BatmanofZuhandArrgh/VietLyrics* - Nghiên cứu Automatic Lyrics Transcription cho âm nhạc Việt Nam).  
> **Quy mô khảo sát:** 647.1 giờ âm thanh; 8,440 ca khúc có phiên âm từng dòng; hơn 4,000 nghệ sĩ độc lập; trường metadata gồm: *song, title, genre, artist, token_count, wpm, duration_mins, songwriter attribution*.  
> 
> **NGUYÊN TẮC BẤT BIẾN:**  
> Dữ liệu thống kê quần thể chỉ dùng làm **Ưu tiên mềm (Soft Prior) & Kiểm tra độ hợp lý (Sanity Check)**.  
> Tuyệt đối **KHÔNG** dùng để tạo ra một *"bài hát trung bình mẫu"* (Average-Song Generator).  
> Tuyệt đối **KHÔNG** ép mọi ca khúc phải đạt đúng số phút hoặc số chữ trung bình.  
> Tuyệt đối **KHÔNG** nhúng kho lời bài hát bản quyền vào runtime của skill.

---

## 1. Đơn vị và giới hạn

- [Metadata VietLyrics](https://github.com/BatmanofZuhandArrgh/VietLyrics) định nghĩa `token_count` theo tokenizer Whisper, không phải số từ hay số âm tiết tiếng Việt. Không quy đổi trực tiếp giữa ba đơn vị.
- Dữ liệu được chọn cho nghiên cứu chép lời tự động, không đại diện chắc chắn cho mọi thể loại hay mọi cách hát. Các ngưỡng theo genre chỉ hợp lệ nếu lưu nguồn, phiên bản, cỡ mẫu và công thức có thể tái lập.
- Khi tính mật độ cho một bài cụ thể, ghi đơn vị, có tính đủ điệp khúc lặp không, và mẫu số là toàn track hay chỉ thời gian có giọng. Không so hai phép tính khác mẫu số.

## 2. Dùng trong sáng tác

Dùng dữ liệu chỉ để đặt câu hỏi, chẳng hạn đoạn nào dồn chữ so với nhịp/điểm hơi. Không ép một dải WPM, độ dài hay số từ cho thể loại; không có demo thì chỉ mô tả rủi ro trên văn bản.

## 3. Các Giới Hạn & Độ Lệch Của Dữ Liệu (Corpus Caveats & Biases)

Từ các phát hiện học thuật của nghiên cứu VietLyrics, hệ thống ghi nhận các cảnh báo sau:

### A. Sự bất tương thích của hệ thống phân loại phương Tây (Western Genre Ontology Mismatch)
- Nghiên cứu chỉ ra rằng việc ánh xạ các thể loại âm nhạc Việt Nam (từ ZingMP3 / nền tảng nội địa) sang 50 nhãn thể loại chuẩn phương Tây (MagnaTagATune) đạt độ tin cậy rất thấp.
- Âm nhạc Việt Nam có những dòng chảy đặc thù không thể nhét vừa vào khuôn khổ phương Tây: *Bolero Việt Nam, Nhạc Vàng, Ca khúc Trữ tình quê hương, Hát ru, Nhạc Trẻ biến thể...*
- **Hành động của Skill:** Luôn sử dụng **Vietnamese Genre DNA** (hệ thống lane nhạc Việt bản địa) thay vì cố ép qua lăng kính thể loại phương Tây.

### B. Phương ngữ & Vùng miền: Nhãn tham khảo, không phải sự thật tuyệt đối (Dialect Caveats)
- Các mô hình phân loại phương ngữ tự động (Bắc / Trung / Nam) trong các nghiên cứu thường chịu sự thiên lệch dữ liệu (dataset skew) và sai số nhận dạng.
- Nhiều ca khúc viết bằng từ ngữ phổ thông nhưng được thể hiện bởi nghệ sĩ miền Nam hoặc miền Trung, và ngược lại.
- **Hành động của Skill:**
  - Coi nhãn phương ngữ là thuộc tính phong cách tùy chọn (`optional stylistic flavor`), không coi là chân lý cố định.
  - Tuyệt đối **không tự tiện gán giọng Bắc/Trung/Nam** cho một ca khúc chỉ dựa trên tựa đề hoặc một vài từ vựng lẻ tẻ.

### C. Dữ liệu tác giả & Nghệ sĩ (Author / Artist Metadata)
- Thông tin tác giả và nghệ sĩ trong corpus được dùng cho mục đích:
  1. Nghiên cứu phong cách và thói quen nhả chữ;
  2. Phân tầng đánh giá chất lượng (stratified evaluation);
  3. Đối chiếu xu hướng thể loại qua các thời kỳ.
- Tuyệt đối **không dùng để sao chép ý tưởng, câu chữ hay phong cách độc quyền** của bất kỳ cá nhân nghệ sĩ nào vào bài viết mới.

---

## 4. Ứng Dụng Trong Quy Trình Sáng Tác (Runtime Integration)

1. **Khi nhận Open Brief:** Không nạp bảng Corpus Profile. Giữ Writer hoàn toàn tự do với Tứ và cảm xúc.
2. **Khi Thẩm Định Ca Từ (Reviewer Check):** Đối chiếu tổng số dòng và dung lượng từ với lane nhạc dự kiến:
   - Bài ballad quá nhiều chữ $\rightarrow$ nhắc nhở tinh gọn để tạo chỗ thở.
   - Bài dance quá dài dòng $\rightarrow$ nhắc nhở nén lại cho bắt nhịp groove.
3. **Khi Nghiên Cứu Benchmark:** Chỉ so số đo cùng định nghĩa và cùng mẫu số; dùng demo để xác nhận khả năng hát.
