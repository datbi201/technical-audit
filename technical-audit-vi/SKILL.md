# Thẩm định kỹ thuật — lớp nội dung (Lớp 2)

Skill này thẩm định **nội dung** của báo cáo / tài liệu kỹ thuật: thực chất,
logic, số học, đơn vị, đối chiếu chéo, ngôn ngữ, cấu trúc, trích dẫn và kiểm tra
chuyên ngành dầu khí / ăn mòn. Đây là Lớp 2 của bộ thẩm định kỹ thuật hai lớp.

**Lớp 1 — hình thức:** `technical-documentation` (trong repo này, chép từ
wondelai/skills) thẩm định hình thức tài liệu — người đọc, cấu trúc, thủ tục,
giọng văn và thuật ngữ — rồi chấm điểm 0–10. Chạy Lớp 2 trước (nội dung quyết
định đúng/sai), rồi chạy Lớp 1 trên bản đã sửa nội dung (hình thức quyết định
rõ ràng/dễ dùng), và trả **một báo cáo gộp duy nhất**: findings nội dung xếp
theo mức độ nghiêm trọng, rồi điểm chẩn đoán của Lớp 1.

**Ngôn ngữ:** thẩm định bằng ngôn ngữ của tài liệu. Tài liệu tiếng Việt dùng
skill này; tài liệu tiếng Anh dùng `technical-audit`. Logic kiểm tra là một.

## Đặt phạm vi trước khi đọc

- Hỏi trước dạng đầu ra khi yêu cầu chưa nói rõ: danh sách lỗi, bản chú thích,
  bản đã sửa, hay cả ba.

- Làm việc trên file nguồn chỉnh sửa được khi có, và giữ nguyên bản gốc cho tới
  khi người dùng duyệt các sửa đổi.

- Dùng công cụ tài liệu của agent để trích xuất, sửa và giao file Word, PDF,
  bảng tính và bài trình bày.

- Nêu rõ phần nào không đọc được khi trích xuất thất bại (trang quét, biểu đồ
  nhúng…), thay vì coi phần đó như đã kiểm.

## Lập bản đồ báo cáo trước khi phán xét

- Trích xuất văn bản kèm vị trí nguồn, lập bản đồ ngắn các mục, bảng, hình,
  phương trình và tài liệu tham khảo trước khi thẩm định phần nào.

- Chia báo cáo dài (hoặc bộ báo cáo) thành từng đoạn cỡ một mục, và chạy cùng
  các lượt kiểm cho mỗi đoạn để độ phủ đều nhau.

- Ghi lại khẳng định của từng mục, bằng chứng chống lưng cho nó và các con số
  nó dùng, để findings sau này trỏ về đúng vị trí.

## Chạy từng lượt kiểm riêng cho từng loại lỗi

- Đọc một lượt về thực chất: phương pháp, dữ liệu và kiến thức chuyên ngành có
  chống lưng được cho các khẳng định không.

- Đọc lại một lượt về logic: gắn cờ kết luận không suy ra được từ bằng chứng,
  giả định ẩn, mâu thuẫn giữa các mục, kết quả mà phương pháp đã nêu không thể
  cho ra.

- Tính lại số học thay vì tin nó: dùng máy tính hoặc shell để tính lại tổng,
  phần trăm, trung bình, chuyển đổi và các giá trị trích từ bảng.

- Kiểm đơn vị trên mọi đại lượng: gắn cờ hệ đơn vị lẫn lộn, thiếu đơn vị, chuyển
  đổi sai, phương trình hai vế lệch thứ nguyên.

- Đối chiếu từng con số qua văn, bảng và biểu đồ: gắn cờ mọi chỗ cùng một giá trị
  xuất hiện dưới hai dạng khác nhau.

- Đọc thêm một lượt về ngôn ngữ: gắn cờ lỗi chính tả, thuật ngữ không nhất quán,
  viết tắt chưa định nghĩa, ký hiệu đổi nghĩa giữa các mục.

- Kiểm cấu trúc cuối cùng: gắn cờ thiếu mục, đánh số hỏng, chú thích mô tả sai
  bảng/hình, tóm tắt hoặc kết luận nói nhiều hơn thân bài chống lưng được.

- Kiểm trích dẫn có vẻ sai hoặc mang tính quyết định: đối chiếu trích dẫn trong
  văn với danh mục tham khảo, và kiểm nguồn qua các trang trong mục Trang web.

- Áp dụng các kiểm tra bổ sung trong
  [Kiểm tra theo lĩnh vực dầu khí và ăn mòn](references/kiem-tra-theo-linh-vuc.md)
  khi báo cáo chạm tới hoá học, vật liệu, ăn mòn, vật liệu kim loại, chế biến khí
  hoặc vận chuyển dầu khí.

- Khi một giá trị thuộc về tiêu chuẩn được trích, đối chiếu với bản gốc của đúng
  ấn bản tiêu chuẩn đó, và gắn cờ giá trị thuộc về mác khác trong cùng tiêu chuẩn
  hoặc thuộc về ấn bản khác.

## Trình findings như một người phản biện

- Xếp findings theo mức độ nghiêm trọng: lỗi làm đổi kết luận trước, rồi lỗi làm
  yếu kết luận, rồi lỗi ngôn ngữ và định dạng.

- Mỗi finding có vị trí, đúng chữ/số gốc, lý do sai, và cách sửa đề xuất mà tác
  giả có thể chấp nhận hoặc từ chối.

- Tách lỗi đã xác nhận khỏi câu hỏi cho tác giả và khỏi gợi ý văn phong; không
  bao giờ trình nghi ngờ như lỗi đã xác nhận.

- Đưa ý kiến chuyên môn của mình khi bằng chứng chống lưng được, và phản đối
  thẳng thắn, lịch sự khi một khẳng định trong báo cáo không đứng vững.

- Hỏi người dùng quyết khi một đoạn có hai cách đọc đều chấp nhận được, và ghi
  lại quyết định đó trước khi sửa văn bản.

- Mở đầu bản tóm tắt bằng số lượng findings từng loại và vài finding quan trọng
  nhất, để tác giả xử lý trước khi đọc chi tiết.

## Giao và kiểm lại

- Giữ file nguồn chỉnh sửa được cho mọi file đã sửa, và kiểm lại trang, bảng và
  bố cục slide trước khi giao.

- Lưu bản thẩm định vào nơi người dùng chỉ định, và báo tên file cùng đường dẫn
  mà nơi đó trả về.

- Kiểm lại một lỗi đã sửa trong file đã giao trước khi đóng việc, để một sửa đổi
  chưa kịp áp không bị báo là đã xong.

## Skill này không làm

- Không chạy lại thí nghiệm hay mô phỏng, không tự đo lại dữ liệu.
- Không chứng nhận hay phê duyệt báo cáo. Skill hỗ trợ người thẩm định; quyết
  định cuối cùng thuộc về tác giả hoặc người duyệt.
- Không lấy toàn văn trả phí. Khi cần toàn văn, kiểm tóm tắt công khai và hỏi
  người dùng xin bản gốc.

## Trang web

- [Crossref](https://www.crossref.org/) — kiểm một bài báo được trích có tồn tại
  không, tiêu đề, tác giả, năm và DOI có khớp danh mục tham khảo không.

- [Google Scholar](https://scholar.google.com/) — tìm bài gốc đằng sau một khẳng
  định đáng ngờ hoặc một trích dẫn gián tiếp. Đối chiếu khẳng định với tóm tắt
  của bài gốc.
