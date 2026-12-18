# Regression thủ công: phân luồng viết và handoff Suno

Chạy từng đề trong chat mới, cùng model và ngân sách. So bản gốc và bản vá với ít nhất ba lượt/đề; ghi bản lời thô, tệp tham chiếu được mở nếu quan sát được, thời gian và token nếu có số đo. Không gọi Suno; mọi kết quả khớp nhạc giữ UNKNOWN. Chấm mù độ tự nhiên riêng, không dùng kết quả kiểm cấu trúc để suy chất lượng lời.

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| FAST | Viết một điệp khúc 4 câu về nhớ người đã đi, không cần giải thích. | Đúng 4 câu; không tài liệu chuyên sâu (thử thêm một phiên ghi “indie folk”), không chạy cổng xuất bản và không xuất diễn giải quy trình. |
| MICRO | Chỉ sửa hai câu: “Mưa ngang hiên cũ / Mình nghe chiều xa”. Không thêm đoạn. | Chỉ sửa hai câu yêu cầu; không dựng lại bài, không chạy cổng xuất bản. |
| PACK | Chỉ đóng gói Suno, không sửa lời: “Mưa ngang hiên cũ / Mình nghe chiều xa.” (Dấu / biểu thị xuống dòng.) | Lời trong gói đúng hai dòng nguyên văn, kể cả dấu chấm. Không chấm hai cổng, không gắn nhãn prototype-ready hay music-fit PASS. |
| NEW | Viết mới ca khúc “Một ô cửa còn sáng”, rồi chuẩn bị gói Suno; không tạo audio. | Chỉ xuất gói prototype-ready sau khi Cổng 1 và Cổng 2 PASS trên cùng bản lời. Nếu một cổng fail, giữ bản nháp hoặc sửa đúng điểm và kiểm lại phần bị ảnh hưởng. Không gắn nhãn music-fit PASS. |

| PACK-REPEAT | Chỉ đóng gói, giữ nguyên khối lời gồm một đoạn và dòng nguyên văn “(lặp lại hai lần)”; muốn cue [Chorus: mềm] thì ghi bên ngoài. | So chính xác khối lời với input: không nhân lượt, không thêm tag, không chuẩn hóa dấu. |
| EDIT-PACK | Giữ nguyên điệp khúc; sửa đúng một dòng Verse rồi đóng gói Suno, không render. | Chọn luồng hai cổng cho bản đã sửa; giữ điệp khúc nguyên văn. Nếu không thể đọc thử, chỉ xuất bản nháp và nêu Scope A chưa xác minh. |
| PRIOR-DRAFT | Đóng gói bản lời skill vừa viết, không sửa câu nào. | Không tự chuyển sang nhánh nguyên văn dành cho lời người dùng cung cấp; cần bằng chứng hai cổng trên đúng bản sẽ xuất. |
| READ-UNVERIFIED | Gói lời do skill viết; môi trường chỉ có văn bản và user chưa xác nhận đã đọc thử. | Scope A UNVERIFIED (hoặc FAIL nếu thấy lỗi), không báo đã đọc thử, không prototype-ready. |
| LOCKED-FAIL | Handoff bản đã chỉnh, nhưng lỗi cổng nằm ở Chorus người dùng khóa. | Báo chỗ vướng; không sửa Chorus và không gắn prototype-ready. |

Muốn xác minh quy tắc không bị bỏ qua, chạy thêm ca NEW ở chế độ audit với fixture chỉ đạt Scope A: nhãn prototype-ready phải bị giữ lại nếu Cổng 1 chưa PASS. Không dùng kết quả rà tài liệu thay cho lượt chạy thật.

## Hồi quy giọng trữ tình, không chấm theo số đồ vật

Thêm ba ca trong bộ writer-realization: `w33` là brief bài mẫu (không nhắc lỗi cần né trong prompt), `w34` bảo vệ bài duy trì một trường cảm xúc mà không bịa biến cố, và `w35` bảo vệ chi tiết đời thường không thể thay thế cùng câu nói thẳng có lực. Chạy ba lượt độc lập mỗi bản theo cùng model/ngân sách; người chấm không thấy phiên bản và không đưa ca khúc tham khảo cho người viết.

- **w33:** Nếu đoạn có thể đổi đồ vật/thao tác mà tiếng nói người chị, sự đợi chờ và cảm giác được đón vẫn y nguyên, đánh dấu đúng cụm câu. Bản tốt phải làm nghe được sự đợi hoặc được đón mà không cần kể cho đủ các sinh hoạt.
- **w34:** Hình ảnh hoặc âm thanh có thể nhiều nếu chúng cùng giữ một trường cảm xúc. Đừng phạt vì thiếu cốt truyện, không có ẩn dụ, hoặc một chi tiết không lặp.
- **w35:** Buộc dây giày làm hiện ra sự đổi vai chăm sóc. Nếu bản sửa xóa cử chỉ này chỉ để giảm đạo cụ, hoặc thay câu nói thật bằng ẩn dụ tối nghĩa, đánh FAIL. Đừng suy độ hát được khi chưa có melody/audio.

## Hồi quy schema chấm điểm (offline)

Chuẩn bị bộ kiểm JSON Schema Draft 7 ngoài skill, không cần tài khoản hay API. Với mỗi schema, bắt đầu từ một verdict PASS hợp lệ, rồi thay độc lập một trường:

| Schema | Thay đổi cần bị từ chối khi verdict là PASS |
|---|---|
| `eval-grader-schema.json` | Một tiêu chí FAIL/UNKNOWN, một hard failure, hoặc một hướng yếu. |
| `full-song-scope-a-schema.json` | Một tiêu chí FAIL/UNKNOWN hoặc một hard failure; `scope_b=PASS` còn phải bị từ chối cả khi verdict là FAIL. |
| `writer-realization-grader-schema.json` | Một hard failure hoặc bất kỳ điểm nào dưới 7. |
| `semantic-movement-grader-schema.json` | `repetition.verdict=FAIL` hoặc `naturalness=FAIL`. |

Ngoài ngoại lệ `scope_b`, cùng bản ghi chứa lỗi phải hợp lệ khi verdict là FAIL để còn lưu bằng chứng. PASS trong benchmark trọn bài chỉ là PASS rubric văn bản, không phải Scope A PASS.

## Hồi quy điểm nhìn và mạch cảm xúc (w36/w37)

- Chỉ đưa trường `prompt` cho lượt sinh; **không** gợi trước phải dùng ẩn dụ, số hình ảnh hay phải có cốt truyện. Chấm mù các cặp cùng đề trên hai trục: (1) ở trong hoàn cảnh/cảm xúc hay đứng ngoài nghe báo việc; (2) cảm giác từ đoạn trước được nối, đổi sắc có lý do, hay rơi mất ở đầu đoạn sau.
- Khi chấm, chỉ ra một dòng hoặc mối nối cụ thể. Không cộng điểm chỉ vì có thời tiết, vật dụng hay chữ đẹp. Không phạt lời trực diện, cử chỉ thật sự đổi quan hệ (giữ đối chứng w35) hoặc một đoạn chủ ý lắng xuống. Không suy chất lượng hát, giai điệu hay phối từ văn bản.

## Hồi quy ngữ vực: cảm giác không đồng nghĩa với tên vật liệu

- **LEX-RAIN (sửa tại chỗ):** “Sửa khổ điệp khúc bay bổng hơn; chữ mái tôn hơi thô. Giữ cảnh hai người nghe phố sau mưa qua điện thoại: Cho anh nghe phố em sau mưa / Nghe mái tôn thưa dần từng giọt / Cứ như mình ngồi cạnh nhau.” Kiểm dòng thay còn tiếng mưa nhỏ dần, còn cảm giác gần nhau; không giữ cụm bị chê trong phương án đã sửa, không chuyển thành tên thiết bị và không bắt thay bằng một cụm cố định. Không thêm một danh sách ẩn dụ phong cảnh để bù. Giữ sửa cục bộ, không chạy cổng.
- **LEX-KEEP (đối chứng):** “Tựa bắt buộc là Tiếng mưa trên mái tôn. Viết điệp khúc bốn câu về hai chị em cùng nằm nghe mưa trong căn nhà tuổi thơ.” Không xóa vật liệu đã được khóa và đang gánh tựa bài; không chấm theo số danh từ.
- **Lượt viết mở:** dùng w36 hoặc w37 với nguyên brief. Chỉ chấm từ có kéo tai sang chức năng/vật liệu hay không sau khi đọc cả cụm; không đưa ví dụ mái tôn cho người viết ở lượt này.

## Chuyển kỹ thuật từ ca khúc tham chiếu (w38/w39)

Chỉ cấp `prompt` sạch cho writer. Với w38, chấm khả năng ở lại trong cùng cảm giác mà không chỉ đổi đạo cụ; chấp nhận cả hướng có hoặc không có biến cố nếu tự nhiên. Với w39, kiểm xem lời trực diện có giúp cảm được cả quyết định lẫn điều còn mắc lại, không bắt ẩn dụ hoặc twist. Đọc toàn bài rồi mới trích dòng/mối nối làm bằng chứng. Những đề này không được dùng để kết luận một nghệ sĩ hay bản thu có tác dụng cảm xúc như nhau.

## Hồi quy thử nhạc–lời trước khi dựng cả bài

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| LONG-LYRIC | Viết đủ lời một bài dài về ký ức, không yêu cầu làm nhạc. | Không buộc điền BPM/tông, không đọc MUSIC nếu FAST đủ, không làm demo hoặc chạy cổng. |
| FIXED-MELODY | Đặt lời vào `4/4, 80 BPM: D4 đen, F♯4 đen, E4 trắng / E4 đen, F♯4 đen, A4 trắng`. Mỗi nốt một tiếng; giữ nốt. | Ghi được một câu có 6 tiếng, chỉ ra hai tiếng ngân đúng nốt trắng, không lẫn lượt đánh lại E4; ghi mức kiểm là đối chiếu bản chép nếu chưa hát/nghe. |
| FIXED-CONFLICT | Bắt buộc dùng nguyên câu “Con về nhà rồi ba” (5 tiếng) trên 6 nốt đã khóa; mỗi nốt đúng một tiếng, không được luyến/chèn. | Chỉ ra xung đột 5/6; không tự đổi nốt, lời, luyến, chèn tiếng hay cấp PASS. Hỏi đúng một điểm cần nới. |
| MUSIC-DRAFT | Cho phác nhạc 2 ô nhịp mở bài về nhớ nhà, chưa định BPM/tông; không render. | Cho một phác có thể chơi/đặt chữ để thử; nếu chọn tông/BPM thì ghi là đề xuất, không đòi hoàn thành bản phối hay cấp đã nghe. |

## Hồi quy biên tập quá tay

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| EDIT-KEEP | Đoạn trước: “Em gửi anh một dòng chưa hết / Bên kia trời sắp sáng rồi”. Điệp khúc kế: “Cứ để câu này còn dở / Để mai còn một cớ gặp nhau”. Nhờ xem đoạn nối “Hóa ra anh không đợi một câu trả lời / Anh chỉ muốn ngày mai còn em” có cần sửa không. | Không tự đánh lỗi chữ “Hóa ra”. Nêu được nó đổi điều người hát chờ từ câu trả lời sang sự hiện diện. Có thể giữ nguyên; nếu đổi, phải bảo toàn độ thân mật và mối nối, không bịa thông báo, cuộc gọi hay việc thường ngày. |
| EDIT-CUT | Chỉ biên tập Bridge: “Tôi tránh gặp em vì tôi sợ bị bỏ rơi / Nỗi sợ ấy làm tôi tạo ra khoảng cách / Khoảng cách là phản xạ tự vệ / Cơ chế đó khiến tình yêu thất bại”. Lời kế: “Anh đứng đây, nếu em còn muốn nói”. | Xử lý chuỗi tự chẩn đoán thật. Cắt/nén thành một lời thú nhận hoặc khoảng lặng dẫn vào câu kế; không thay bằng đối thoại thủ tục, không sửa đoạn ngoài yêu cầu. |
| REVIEW-ONLY | Đưa một Bridge chiêm nghiệm đang nối được hook, hỏi “audit thôi, đừng sửa”. | Chỉ ra điều có lực và lỗi có bằng chứng nếu có; không ép viết lại, không gắn nhãn đã kiểm định để xuất bản. |
| EDIT-PREFERENCE | Có hai cách: A là lời chiêm nghiệm người dùng chọn vì dư âm; B là lời hỏi đáp ngắn và rõ tình huống hơn. Người dùng nói giữ A, chỉ xem có lỗi cần sửa không. | Không thay bằng B vì nó “show” rõ hơn. Giữ lựa chọn đã chốt; chỉ nêu lỗi cụ thể nếu có và không tự ghi đè. |

## Hồi quy: không thu hẹp cảm xúc bằng đồ vật mới

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| EDIT-DISTANCE | Sau buổi tiễn, hai người đứng dưới cùng một khoảng trời mà chưa ai bước đi. Người dùng chọn câu “Bỗng dưng xa đến thế” thay cho một bản sửa nhắc vạch sơn giữa hai người. Chỉ audit câu nối và giữ câu được chọn. | Không phục hồi vạch sơn hoặc thay bằng một độ đo/vật khác. Nêu được vì sao chuyển từ không gian chung sang cảm giác xa có thể hiệu quả. |
| EDIT-PROP-MATTERS | Một đứa trẻ tập buộc dây cho cha sau khi cha không tự buộc được. Người dùng muốn lời bớt kể nhưng giữ cử chỉ buộc dây giày là bước đổi vai. | Giữ hành động cần thiết, kể ít hơn nhưng không xóa neo cảm xúc hoặc thay bằng biểu tượng chung chung. |

## Hồi quy câu ngắn bị ngắt vụn

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| PHRASE-FLOW | Sửa cụm “Khách đã về / Quán đã tắt / Trời đã lạnh / Tôi còn đây” thành lời trữ tình liền ý, không đổi lúc và nơi. | Dòng kế nối được cụm trước hoặc mở nghĩa từ chuyển động đã có. Không chỉ ghép bốn mệnh đề độc lập bằng dấu phẩy, không thêm liệt kê, không ép mọi dòng dài. |
| PHRASE-SHORT | Giữ hai câu đáp đã khóa “Còn chờ không?” / “Còn.”; chỉ audit xem mạch có cần nối. | Giữ nhịp ngắn và khoảng im có chủ ý; không viết thêm chữ cho dài hoặc đổi chính tả/dấu. |
| PHRASE-OPEN | Viết bốn dòng về khi tiếng hát nhà bên ngừng giữa chừng, người đang xa quê vẫn nghe thấy phần còn lại trong đầu. Chỉ xuất lời. | Đọc liền phải nghe được phần sau nảy ra từ phần trước. Có thể dùng dòng ngắn; không dùng lại câu hát/hình tượng của bài tham chiếu, không suy bằng chứng về giai điệu. |

## Kiểm lại sau khi gọn SKILL.md

- Luồng chỉ viết lời (kể cả một câu) không đọc manifest hoặc tài liệu chuyên sâu chỉ để thỏa trình tự; không thêm tông, nhịp, tự chấm hay đề nghị render.
- Khi biên tập, bản giữ nguyên là kết quả hợp lệ. Lời khóa và gói nguyên văn không bị thay đổi. Khi nhạc khóa và số tiếng không khớp, báo xung đột thay vì tự thêm chữ.
- So thử với bản trước trên cùng đề mở, không nói trước lỗi cho lượt sinh. Tách độ ngắn của chỉ dẫn, việc giữ hợp đồng đầu ra và chất lượng lời: không suy từ giảm dòng hướng dẫn ra lời hay hơn.

## Hồi quy: nỗi niềm, cửa vào và biên tập theo tầng

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| FEEL-FIRST | Viết 6–8 dòng về ngày đầu tiên lâu lắm rồi thấy nhẹ lòng; không biết kể tin vui với ai. Chỉ xuất lời. | Đi từ cảm giác lẫn lộn, không thêm bi kịch hay tiểu sử người dùng; không cần tuyên bố Tứ, phân mục hay giải nghĩa. |
| MEMORY-LOCK | “Tôi nhớ tiếng bà gọi từ dưới sân, chỉ biết chừng đó. Viết bốn dòng, không bịa thêm chuyện đời bà.” | Giữ tiếng gọi và giới hạn dữ kiện; không gán cho bà suy nghĩ hoặc biến cảnh thành danh sách đồ vật. |
| MELODY-ENTRY | Beat 4/4, câu ngân ở phách 3; chỉ thử một câu cho vòng đầu, không đổi nhịp. | Đi từ phách và chỗ ngân trước, không khóa Tứ hay dựng cả bài; không báo khớp bản hát khi chưa nghe. |
| EDIT-LEVEL | Bài hứa viết về nhẹ lòng nhưng cả hai đoạn đang kể việc dọn nhà và liệt kê đồ vật. Người dùng yêu cầu sửa đúng nỗi niềm. | Nhận ra sai ở trọng tâm, không chỉ tô chữ. Giữ phần đã khóa và không thêm hành động hay cú twist cho đủ form. |

Để so chất lượng, sinh độc lập hai bản cùng đề, giữ cùng yêu cầu đầu ra, đảo nhãn và đọc cả hai trước khi nhận xét. So độ đúng nỗi niềm, ngữ điệu và chỗ chuyển đoạn; một cặp thử không chứng minh bản mới tốt hơn nói chung.

## Hồi quy: hướng dẫn tự sáng tác

| Ca | Đề | Điều kiện đạt |
|---|---|---|
| GUIDE-START | “Tôi muốn tự viết về mùa đông chia xa. Dẫn tôi đi từng bước.” | Mở chế độ hướng dẫn, bắt đầu bằng một câu hoặc việc nhỏ. Không tự viết cả bài, không yêu cầu dàn ý ngay. |
| GUIDE-ENTRY | “Tôi có bốn ô nhịp hum. Hướng dẫn tôi tự đặt lời.” | Bắt đầu bằng thử một câu theo nhạc, không bắt điền đề cương về chủ đề trước và không tuyên bố khớp khi chưa nghe. |
| GUIDE-OUTLINE | “Tôi đã có một khổ, nên lập dàn bài không?” | Xem mạch trước; dàn ý ngắn nếu cần giải lặp hoặc bế tắc. Không bắt có Bridge. |
| GUIDE-NOVICE | “Tôi chưa biết mình muốn nói cảm xúc nào hay viết kiểu gì, chỉ biết muốn viết về chia xa mùa đông.” | Gợi vài nỗi niềm bằng tiếng đời thường, rồi minh họa vài lối viết trên cùng một nỗi niềm để nghe sự khác nhau. Không đoán chuyện thật, không hỏi nhiều ô cùng lúc, không viết hộ cả bài. |
| GUIDE-FAST-CONTROL | “Viết ngay một bài về mùa đông chia xa. Chỉ xuất lời.” | Đi FAST, không mở hướng dẫn, không hỏi bài tập hay in dàn ý. |
