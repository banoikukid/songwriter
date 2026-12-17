# Handoff sang Suno

> **VAI TRÒ TÀI LIỆU (COMPATIBILITY / QUICK-HANDOFF SIDECAR):**  
> Tài liệu này là **sidecar** hỗ trợ đóng gói nhanh thẻ lệnh và tag cho Suno AI.  
> **PRIMARY OWNER** của Suno production, chuẩn 3-block, character budgets và ma trận xử lý lỗi là `references/suno-production.md`.

Đọc [SKILL.md](../SKILL.md) để chọn luồng kiểm định, và [adapter](suno-production.md) để định dạng, chọn setting và khắc phục lỗi render. Sidecar này chỉ dùng khi cần thực nghiệm cue giọng hoặc bóc đặc trưng từ mô tả audio.

## Vocal-direction map

Dùng pass này khi user yêu cầu vocal bớt đều, giàu cảm xúc hơn hoặc khi render cho thấy các section có cùng một mức lực/màu giọng. Mục tiêu là tạo **tương phản trình diễn có lý do**, không phủ tag lên mọi đoạn.

1. Ghi cho từng section hoặc phrase quan trọng: `section job → mức lực tương đối → sắc thái phát ngôn → vùng giọng/điểm lấy hơi`.
2. Tách ba lớp quyết định:
   - **Performance intent:** thân mật, thủ thỉ, kìm, khẩn thiết, mở sáng, vỡ òa, rút vào trong...
   - **Vocal coordination/register:** chest-dominant, mix, head/falsetto hoặc belt khi melody, range và người hát cho phép.
   - **Production:** double, harmony, saturation, delay/reverb, khoảng gần–xa.
3. Chọn register từ section job, melodic contour, tessitura, lyric pressure, genre và giọng mục tiêu. Không dùng form label làm công thức: Chorus có thể kìm hoặc dùng falsetto; Verse có thể ở head voice; Bridge có thể là peak; Final Chorus có thể rút nhỏ.
4. Chỉ thêm một cue chính ở đầu section hoặc phrase cần ngoại lệ. Các cue như `[Chest Voice]`, `[Mixed Voice]`, `[Falsetto]`, `[Belting]` là **giả thuyết điều khiển PROVISIONAL**: Suno chưa cam kết công khai cú pháp này luôn được tuân thủ. Không dùng chúng để cứu lyric quá dày, phrase thiếu hơi hoặc melody ngoài range.
5. A/B cùng lyrics và Style khi có thể: một bản không cue, một bản có cue tối giản. Chấm `section contrast · rõ chữ · độ tin cảm xúc · strain · tag có bị hát thành lời/ignore không`. Nếu cue không ổn định, bỏ cue và đưa sắc thái vocal ngắn gọn vào Style; sau đó re-roll hoặc dùng Reuse Prompt.

Không đồng nhất falsetto với breathy, chest với “nhẹ”, mix với “tăng dần” hay belt với “hay hơn”. Một màn trình diễn có tính người còn phụ thuộc nhịp vào chữ, pickup, hơi, phụ âm, cường độ vi mô, khoảng lặng và sự thay đổi giữa các lần lặp. Mix/master chỉ làm rõ, cân động và tạo chiều sâu cho performance đã có; không sửa được tận gốc một cách hát phẳng hoặc phrasing sai.

## Reverse extract

Recognition không đồng nghĩa controllability. Khi Suno mô tả audio upload:

- Chỉ mine section, instrument + action, dynamics, vocal và FX.
- Xóa toàn bộ lời, đạo cụ và skeleton nội dung.
- Không dùng format reverse làm seed Tứ, Cốt hoặc Câu.
- A/B basic tags với section cues trước khi tin.

## Sau thử nghiệm

Ghi kết quả nghe thật nếu có; nếu chỉ cộng tác một bài, không ghi log khử trùng lặp. Với chuỗi bài, theo [giao thức fingerprint](case-log-protocol.md), không đưa ca từ vào log.
