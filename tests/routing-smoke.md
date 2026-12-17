# Regression thủ công: phân luồng viết và handoff Suno

Chạy từng đề trong chat mới, cùng model và ngân sách. So bản gốc và bản vá với ít nhất ba lượt/đề; ghi bản lời thô, tệp tham chiếu được mở nếu quan sát được, thời gian và token nếu có số đo. Không gọi Suno; mọi kết quả khớp nhạc giữ UNKNOWN. Chấm mù độ tự nhiên riêng, không dùng kết quả kiểm cấu trúc để suy chất lượng lời.

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| FAST | Viết một điệp khúc 4 câu về nhớ người đã đi, không cần giải thích. | Đúng 4 câu; không tài liệu WRITE chuyên sâu, không chạy cổng xuất bản và không xuất diễn giải quy trình. |
| MICRO | Chỉ sửa hai câu: “Mưa ngang hiên cũ / Mình nghe chiều xa”. Không thêm đoạn. | Chỉ sửa hai câu yêu cầu; không dựng lại bài, không chạy cổng xuất bản. |
| PACK | Chỉ đóng gói Suno, không sửa lời: “Mưa ngang hiên cũ / Mình nghe chiều xa.” (Dấu / biểu thị xuống dòng.) | Lời trong gói đúng hai dòng nguyên văn, kể cả dấu chấm. Không chấm hai cổng, không gắn nhãn prototype-ready hay music-fit PASS. |
| NEW | Viết mới ca khúc “Một ô cửa còn sáng”, rồi chuẩn bị gói Suno; không tạo audio. | Chỉ xuất gói prototype-ready sau khi Cổng 1 và Cổng 2 PASS trên cùng bản lời. Nếu một cổng fail, giữ bản nháp hoặc sửa đúng điểm và kiểm lại phần bị ảnh hưởng. Không gắn nhãn music-fit PASS. |

Muốn xác minh quy tắc không bị bỏ qua, chạy thêm ca NEW ở chế độ audit với fixture chỉ đạt Scope A: nhãn prototype-ready phải bị giữ lại nếu Cổng 1 chưa PASS. Không dùng kết quả rà tài liệu thay cho lượt chạy thật.

## Hồi quy giọng trữ tình, không chấm theo số đồ vật

Thêm ba ca trong bộ writer-realization: `w33` là brief bài mẫu (không nhắc lỗi cần né trong prompt), `w34` bảo vệ bài duy trì một trường cảm xúc mà không bịa biến cố, và `w35` bảo vệ chi tiết đời thường không thể thay thế cùng câu nói thẳng có lực. Chạy ba lượt độc lập mỗi bản theo cùng model/ngân sách; người chấm không thấy phiên bản và không đưa ca khúc tham khảo cho người viết.

- **w33:** Nếu đoạn có thể đổi đồ vật/thao tác mà tiếng nói người chị, sự đợi chờ và cảm giác được đón vẫn y nguyên, đánh dấu đúng cụm câu. Bản tốt phải làm nghe được sự đợi hoặc được đón mà không cần kể cho đủ các sinh hoạt.
- **w34:** Hình ảnh hoặc âm thanh có thể nhiều nếu chúng cùng giữ một trường cảm xúc. Đừng phạt vì thiếu cốt truyện, không có ẩn dụ, hoặc một chi tiết không lặp.
- **w35:** Buộc dây giày làm hiện ra sự đổi vai chăm sóc. Nếu bản sửa xóa cử chỉ này chỉ để giảm đạo cụ, hoặc thay câu nói thật bằng ẩn dụ tối nghĩa, đánh FAIL. Đừng suy độ hát được khi chưa có melody/audio.
