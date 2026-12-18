# Audit và đánh giá skill

Tài liệu này là router audit, không phải runtime sáng tác. Chỉ mở khi user yêu cầu kiểm tra/tối ưu skill, có failure artifact rõ, cần A/B với baseline/model khác hoặc cần đối chiếu corpus/thị trường.

Dùng audit cycle và release discipline bên dưới khi thay rule, chạy forward-test hoặc quyết định promotion/revert. Đọc `stage-validation-loop.md` khi cần định vị lỗi xuyên tầng.

## 1. Nguyên tắc lõi

- Định nghĩa mục tiêu, artifact và tiêu chí thành công **trước** khi xem bản mới.
- Đánh giá đúng thứ user sẽ nhận: Tứ/card, lyric sheet, rough demo, Suno render hay full-production candidate.
- Chấm từng tầng bằng artifact của chính tầng đó. Một arm thắng ở Tứ/Cốt/Song System chưa được tính là thắng lyric; một writer-pass lỗi cũng chưa đủ bác bỏ kiến trúc định hướng nếu lỗi xuất hiện sau handoff. Khi cần so quy trình, ghi riêng `direction quality`, `writer realization` và `music/render realization` trước verdict tổng.
- Ưu tiên outcome; trace chỉ dùng để tìm tầng sinh lỗi. Không bắt một đường thao tác cứng nếu nhiều đường đều cho kết quả hợp lệ.
- Tách kiểm tra “có làm được điều khó mới không” khỏi “có làm hỏng điều từng làm được không”.
- Một case phát hiện lỗi được phép giúp sửa rule, nhưng không được tự làm bằng chứng rằng rule đã tổng quát hóa.
- Đo **activation burden**, không chỉ độ dài tài liệu: bao nhiêu gate, field và sweep được buộc chạy trước khi model được viết? Rule buộc đặt tên nhiều trường phân tích có thể rò chính giọng phân tích ấy vào lyric.
- Khi một chuỗi patch làm đầu ra ngày càng đúng checklist nhưng lạnh/gượng hơn, ưu tiên xóa, hạ cấp thành diagnostic hoặc định tuyến theo triệu chứng trước khi thêm rule mới.
- Không dùng điểm tổng hợp để che hard fail như sai nghĩa, payoff vô quyền, ép vần, đạo cụ không provenance hoặc music-fit chưa được nghe.
- Model không tự chứng nhận “chạm”, “tươi”, “hit” hay “siêu phẩm”. Tai người giữ quyền ở cảm xúc, tự nhiên, nhớ hook và nghe–hát.

## 2. Bốn nguồn bằng chứng tách biệt

1. **Incident/live:** raw artifact và verdict người dùng. Dùng phát hiện failure và tạo test candidate; không đủ để promotion.
2. **Capability suite:** ca khó hoặc hành vi mới đang cần nâng. Có thể còn tỷ lệ fail cao.
3. **Regression suite:** ca đã từng pass hoặc failure đã sửa; giữ ổn định để bắt backslide.
4. **Sealed holdout:** brief mới, không mở khi viết rule hay sinh arm; chỉ dùng ở release gate.

Session state (theo `references/case-log-protocol.md`) là recent-memory và nguồn incident, **không phải** eval suite. Corpus nổi tiếng là nguồn prior/phản-ví-dụ, **không phải** đáp án mẫu.

## 3. Cấp độ bằng chứng

- **Quarantined:** insight có thể đúng nhưng cơ chế, công thức hoặc nguồn có nguy cơ gây học thuộc/gây hại.
- **Provisional:** bắt từ artifact thật và có failure hypothesis, nhưng mới pass case sửa lỗi.
- **Candidate:** thắng capability A/B trên nhiều ca độc lập, grader đủ rõ; chưa mở sealed holdout.
- **Validated:** pass sealed holdout, không gây regression đáng kể ở các lane liên quan và có xác nhận tai người cho trục chủ quan.

“Validated” luôn gắn với scope, artifact và lane; không có rule validated cho mọi thể loại chỉ vì thắng Vpop ballad.

## 4. Audit cycle tối thiểu

1. **Freeze:** ghi version baseline, mục tiêu user, artifact, lane và failure symptom bằng chữ trung tính.
2. **Locate:** tìm tầng sớm nhất gây lỗi; phân biệt rule thiếu, rule có nhưng route hụt, grader sai hay brief mơ hồ.
3. **Design:** chọn capability + regression + holdout phù hợp; có cả ca rule phải bắn và ca rule không được bắn.
4. **Run clean:** mỗi arm ở fresh context/trial; chỉ đưa brief và material task-local, không đưa corpus, chẩn đoán, expected answer hay intended fix.
5. **Grade:** chạy hard invariants trước; sau đó rubric từng trục, blind pairwise và nghe artifact nếu claim liên quan âm nhạc.
6. **Inspect:** đọc raw output/trace và false positive; sửa eval nếu task hoặc grader phạt một đáp án hợp lệ.
7. **Patch low:** sửa ở tầng thấp nhất đủ giải quyết lỗi; ưu tiên xóa/hạ cấp/route theo triệu chứng trước thêm blanket rule.
8. **Release:** promotion chỉ khi candidate thắng đúng trục, sealed holdout pass và regression không thua theo hard gate.

### Harness context sạch (Giao thức đánh giá độc lập)

Quy trình forward-test chuẩn cho nhà phát triển khi audit skill:

- mỗi case × trial mở một context/sandbox sạch hoàn toàn riêng biệt;
- generator chỉ thấy snapshot skill và brief của đúng case;
- raw output được ghi lại trước khi chấm;
- grader chạy ở sandbox khác, chỉ thấy raw output, user brief, rubric và output schema; không thấy skill, chẩn đoán hay intended fix;
- deterministic scan chỉ là diagnostic nhanh, không thay semantic grader;
- chạy ít nhất ba trial độc lập để loại trừ tính ngẫu nhiên của LLM.

Không dùng output sinh và verdict trong cùng một session để làm bằng chứng promotion. Không đưa tên failure đang điều tra vào generator prompt; tiêu chí đó chỉ thuộc grader rubric.

## 5. A/B và grader stack

### A/B hợp lệ

- Cùng brief, material, model/harness và budget; chỉ thay một cụm rule hoặc một stage.
- Randomize/ẩn nhãn A–B; nếu model judge, đảo thứ tự để dò position bias.
- So raw artifact, không kèm lời biện hộ của arm.
- Với sinh mở, chạy nhiều trial; claim về độ ổn định cần ít nhất ba lượt độc lập mỗi case, hoặc phải ghi rõ `single-trial`.
- Ghi win/loss/tie, hard fail, trade-off và độ chắc của verdict; không chỉ giữ ví dụ thắng.

### Grader theo thứ tự

1. **Deterministic/hard gate:** format, section thiếu, contradiction, provenance, referent, scope A/B, marker hứa quá khả năng.
2. **Rubric một trục:** đúng brief, central intent, arc/payoff, tự nhiên, hook recall, prosody/music-fit. Cho phép `UNKNOWN` khi artifact không đủ.
3. **Blind pairwise:** người nghe hoặc judge chọn trên đúng một câu hỏi; không hỏi chung “bài nào hay hơn” khi cần biết nguyên nhân.
4. **Human/audio gate:** bắt buộc cho cảm xúc, singability, phát âm, flow, hook recall và production-fit.

Model judge chỉ là proxy. Phải hiệu chỉnh định kỳ với verdict người thật; khi lệch, tin raw artifact + người nghe và sửa rubric.

## 6. Corpus protocol

- Chọn mẫu đúng genre × mood × register, báo cỡ mẫu và tín hiệu đại diện/thành công.
- Chẩn phân bố chức năng: semantic skeleton, breadth, arc behavior, line role, hook stack, rhyme/prosody mode và production behavior nếu có audio.
- Tìm phản-ví-dụ cho cả hai chiều: khi một thủ pháp xuất hiện và khi nó vắng mặt mà bài vẫn thành công.
- Không suy lyric từ cốt MV; không lấy hook, đạo cụ, câu, skeleton đơn lẻ hoặc trope nổi tiếng làm seed.
- Sau khi distill prior, đóng corpus rồi mới chạy generation trong fresh context.
- Sample nhỏ chỉ tạo hypothesis; corpus không chứng minh một rule gây ra thành công thương mại.

Các audit chuyên biệt hiện có: `tu-corpus-audit-2026-07-18.md`, `cot-corpus-audit-2026-07-18.md`, `line-corpus-audit-2026-07-18.md`, `sound-rhyme-prosody-audit-2026-07-18.md`, `emotional-field-audit-2026-07-22.md`, `legacy-reference-audit-2026-07-18.md`, `b6-baseline-audit-2026-07-18.md`, `expert-process-audit-2026-07-18.md` và `audit-process-audit-2026-07-18.md`.

## 7. Audit động cơ liên tưởng từ bài mẫu

Chỉ chạy khi user yêu cầu học/đối chiếu reference hoặc failure cho thấy Tứ thắng nhưng nguồn liên tưởng nông. Chọn mẫu khác **cơ chế sinh nghĩa**, không gom nhiều bài cùng trope; luôn có negative control là một bài hay nhờ lời trực tiếp, declaration, groove/hook hoặc tự sự mà không cần hệ ảnh sâu.

Với mỗi mẫu, trích ở cấp chức năng:

`hạt nhân · nguồn sức căng · nguồn kết dính · cầu giữa các miền · cách nghĩa trở lại/biến đổi · scale/payoff · music/form implication`

Kiểm bằng bốn câu hỏi:

1. Điều gì thật sự giữ bài lại với nhau nếu bỏ danh từ/hình ảnh nổi bật?
2. Các liên tưởng xa được nối bằng quan hệ cảm xúc, văn hóa, nhân quả, cú pháp hay chỉ bằng từ gần nghĩa?
3. Một neo/refrain/tình thế trở lại có thêm nghĩa gì?
4. Sức mạnh nằm ở engine liên tưởng hay ở một lane khác mà skill không được ép thành hình tượng?

Chỉ rút quy trình tổng quát sau khi có ít nhất ba dạng đối chứng khác cơ chế. Đóng reference trước generation; không chuyển tên bài, lyric, hook, đạo cụ, tình tiết đặc trưng, bộ ảnh hoặc skeleton riêng sang arm mới. Forward-test phải dùng brief mới và kiểm cả hai chiều: route phải bắn khi liên tưởng cần sinh bài, và phải `N/A` khi direct/narrative đã đủ.

### Ba ca đối chiếu: học thao tác, không lấy vật liệu

| Nguồn đối chiếu | Cách đọc của audit | Điều có thể chuyển sang bài mới |
|---|---|---|
| [Giấc mơ trưa, trao đổi với hai tác giả](https://danviet.vn/tranh-cai-loi-goc-bai-hat-giac-mo-trua-bi-hat-sai-nhac-si-nguyen-vinh-tien-va-giang-son--ai-dung-ai-sai-d1385068.html) | Khi chủ thể ngoài người hát mang chuyển động, cảnh có thể đổi trạng thái mà vẫn thuộc cùng không gian cảm xúc; đây không phải thay các hình ảnh đồng nghĩa. Giai điệu có trước và tác giả lời cân cách phát âm khi đặt chữ. | Với bài lắng: thử biến góc nghe/nhìn hoặc vai của cùng một cảm giác ở câu kế; không lấy nguyên hệ ảnh. Có melody người dùng cung cấp thì dùng đường melody-first sẵn có. |
| [Bà tôi, phỏng vấn Nguyễn Vĩnh Tiến](https://vnexpress.net/nguyen-vinh-tien-bay-giua-kien-truc-nhac-va-tho-1884982.html) | Một việc chăm sóc cụ thể được nhìn ở tầm cảm nhận của đứa trẻ. Sự mở rộng quy mô bộc lộ quan hệ chứ không tô cho sự vật sang hơn. | Sau một cử chỉ, thử viết người trong cuộc bỗng cảm thế giới khác đi thế nào, không thêm bản kê cử chỉ. |
| [Sau lời từ khước, bản lời chính thức](https://www.youtube.com/watch?v=Ta6yfXa2mDY) | Có thể khước từ ở hành động mà chưa thôi muốn dõi theo. Độ căng đến từ hai điều cùng thật, không cần chuỗi đạo cụ để chứng minh. | Với lời trực diện: để người hát nói điều có thể nói; cho một câu sau hoặc lần trở lại của hook làm lộ điều chưa buông được. Không buộc phải có twist. |

Các nhận định là cách đọc thủ pháp, không phải tuyên bố đây là công thức của tác giả hay nguyên nhân bài được yêu thích. Chỉ chuyển thao tác trừu tượng vào FAST. Khi thử bài mới, không đưa tên nghệ sĩ, lời, hình tượng đặc trưng hay cấu trúc của mẫu vào ngữ cảnh viết.

### Đối chiếu skill GitHub: nguyên tắc dùng lại

- [melodic-software/songwriting co-write](https://github.com/melodic-software/claude-code-plugins/blob/main/plugins/songwriting/skills/co-write/SKILL.md): kiểm vị trí trên giai điệu đã khóa trước khi đánh giá một phương án lời. Mượn thứ tự này khi nhạc cố định; không lấy rubric, script kiểm tra hoặc bảng hỏi của plugin vào FAST.
- [SJY051/music-composition](https://github.com/SJY051/music-composition/blob/main/SKILL.md): đưa ra một ví dụ cụ thể có thể chơi. Áp dụng bằng một đoạn nhạc–lời ngắn trước khi mô tả phối cả bài.
- [jtydhr88/music-composition-skills](https://github.com/jtydhr88/music-composition-skills): một bản mô tả dùng chung giữa lời và phối, phần đã khóa không bị bên sau ghi đè. Giữ ý tưởng này dưới dạng thẻ nhỏ; không nhập ARR-SPEC, cài plugin, bộ tạo MIDI hay bộ tài liệu chuyên ngành.
- [NuNaught/suno-songwriting-skill](https://github.com/NuNaught/suno-songwriting-skill/blob/main/suno-songwriting/SKILL.md): phân biệt phác thảo và gói sản xuất là hữu ích, nhưng không áp cổng hỏi duyệt trước mỗi lần viết lời. Luồng Suno của Songwriter giữ nguyên.

Đây là ghi chú so sánh, không phải tài liệu đọc trong phiên sáng tác. Không nhúng mã, văn bản hay câu lệnh của repo tham chiếu trong skill.

## 8. Session memory và release discipline

Chỉ đọc fingerprint gần nhất trong session state (theo `references/case-log-protocol.md`) khi đang sinh một chuỗi ca, retest regression hoặc có dấu hiệu convergence. Một ca độc lập không tải lịch sử lỗi vào generation packet mặc định. Không đọc verdict/câu cũ để làm seed; không chép lại lyric đầy đủ.

Chỉ cập nhật fingerprint cấu trúc cho chuỗi bài theo [case-log](case-log-protocol.md). Bằng chứng và verdict benchmark thuộc hồ sơ kiểm thử riêng được phép lưu; không đưa câu hát, cốt chi tiết hay dữ liệu người dùng vào fingerprint.

Trước khi đưa rule vào runtime:

1. Có failure hypothesis và stage owner.
2. Có ca positive lẫn negative; case sửa lỗi không nằm trong holdout.
3. Baseline/version được đóng băng; arm chỉ khác một biến hợp lý.
4. Capability tăng; regression không có hard fail mới.
5. Sealed holdout pass; claim âm nhạc có artifact nghe được.
6. Ghi scope, trade-off, bằng chứng và điều kiện revert.

Revert hoặc thu hẹp scope nếu rule tạo hard fail mới, bắn oan lặp lại, làm giảm tự nhiên/cảm xúc ở lane ngoài mục tiêu, hoặc chỉ thắng khi evaluator biết chẩn đoán.

Không khôi phục apparatus đã demote chỉ vì một ví dụ thắng.

---

## 9. Bộ Thẩm Định Chuyên Sâu Nhạc Việt (Vietnamese Songwriting Benchmark Suite)

Khi thẩm định hoặc forward-test năng lực sáng tác tiếng Việt chuyên sâu, đánh giá qua 6 lăng kính độc lập (không gộp thành một điểm số trung bình duy nhất):

| Lăng kính thẩm định (Benchmark Lens) | Câu hỏi cốt lõi (Core Diagnostic Question) | Tiêu chuẩn đạt (Passing Standard) |
|---|---|---|
| **1. Vietnamese Naturalness** | *Có giống tiếng Việt mà người Việt thực sự hát không?* | Không dịch ngữ (translationese), không đảo ngữ gượng gạo vì vần, đúng khẩu khí tự nhiên của ngữ vực. |
| **2. Lyric-vs-Prose** | *Đây là bài hát (song lyric) thực thụ hay chỉ là văn xuôi xuống dòng?* | Có nhịp thở âm nhạc, độ nén thẩm mỹ cao, không giải thích dài dòng hay chứa đầy liên từ nối văn xuôi. |
| **3. Emotional Compression** | *Có thể cắt 20–30% câu chữ mà cảm xúc và ý niệm vẫn nguyên vẹn không?* | Nếu cắt được mà không mất mát gì $\rightarrow$ bài đang thừa bối cảnh hoặc dư thừa giải thích; cần nén chặt hơn. |
| **4. Singing Fit** | *Có câu nào quá dài, khó lấy hơi, nuốt chữ hoặc cấn dấu thanh khi hát không?* | Nhịp thở tự nhiên, khẩu hình thoải mái, không dồn ứ phụ âm tắc (`MOUTHFUL-LINE`), không ngắt nhịp xé nghĩa (`AWKWARD-BREATH`). |
| **5. Spoken Form** | *Chữ số, tên riêng, từ mượn ngoại lai, từ viết tắt có rủi ro đọc sai khi hát không?* | Kiểm tra `SPOKEN-FORM-RISK`; có chú thích phát âm phù hợp cho Suno/ca sĩ mà không làm bẩn bản lyric chính thức. |
| **6. Genre Fit** | *Từ vựng, mật độ câu và cách giải phóng hook có tương thích với soundscape lane đã chọn không?* | Phù hợp với Style DNA của thể loại (ví dụ: Ballad có chỗ ngân; Pop có hook nảy; Indie có không gian thoáng; Rap có flow chặt chẽ). |

---

## 10. Vietnamese Lyric Bench (Metadata-Only Benchmark Protocol)

Để đo đạc và hiệu chuẩn năng lực của skill đối với âm nhạc Việt Nam mà không vi phạm bản quyền:

- **Nguyên tắc bản quyền tối thượng:** Tuyệt đối **không lưu trữ hoặc nhúng toàn văn lời bài hát có bản quyền** vào repository hay runtime.
- **Nguồn dữ liệu kiểm chuẩn:** Chỉ lưu trữ metadata nghiên cứu (dựa trên VietLyrics hoặc tổng hợp độc lập), các ví dụ biến đổi ngắn do dự án tự sáng tác, lời ca synthetic do AI test sinh ra, hoặc ca từ do chính người dùng sở hữu.
- **Lược đồ Metadata Benchmark (Metadata-Only Schema):**
  ```json
  {
    "song_id": "VN_BENCH_001",
    "genre": "Vietnamese emotional ballad",
    "artist": "Anonymous / Public Artist",
    "duration_seconds": 276,
    "token_count": 395,
    "wpm": 85.8,
    "dialect": "Southern (Stylistic label)",
    "gender": "Female",
    "source": "VietLyrics Research Index"
  }
  ```
- **Ứng dụng:** Dùng làm tập dữ liệu đối sánh mật độ từ ngữ (token density), tốc độ hát (WPM) và kiểm thử năng lực thích ứng thể loại của các phiên bản nâng cấp skill.

