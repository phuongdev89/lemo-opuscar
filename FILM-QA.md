# QA cho mọi loại phim

## QA gặp sự cố: dừng và hỏi chủ

Quy tắc này ưu tiên hơn mọi hướng dẫn tự sửa lỗi/thử lại. Nếu QA timeout,
error, sập, tiến trình chết, đứt kết nối hoặc không trả được kết quả dùng
được, agent phải dừng sản xuất tại cổng hiện tại, giữ log và bằng chứng thật,
báo lỗi ngắn gọn rồi hỏi chủ chọn đúng ba hướng:

1. **Thử lại**: chỉ thực hiện sau khi chủ chọn; kiểm tra trạng thái job cũ
   trước, không gửi trùng job đang chạy hoặc chưa rõ trạng thái.
2. **Bỏ qua QA**: chỉ bỏ qua phạm vi chủ đã cho phép; ghi rõ waiver do chủ
   quyết định trong report.html và qa.html, không ghi PASS và không tự mở
   rộng quyền bỏ qua sang cổng/batch sau. Nếu phạm vi chưa rõ, hỏi lại.
3. **QA thủ công**: giữ nguyên các bước của QA tự động (style → assets theo
   batch → final trên MP4, cover riêng khi cần), cùng bằng chứng và checklist.
   Làm đến bước/batch nào gửi tài liệu/ảnh và các mục cần kiểm tra của bước
   đó cho chủ; dừng chờ chủ duyệt hoặc yêu cầu sửa rồi mới làm tiếp. Không
   gom tất cả thành một lần hỏi cuối, không tự duyệt thay chủ. Ghi nguyên
   quyết định thực tế và phạm vi duyệt trong qa.html.

Không có câu trả lời thì chưa được retry, đổi công cụ/provider/model hay
tiếp tục qua cổng. **Nghiêm cấm sửa `.env`, `.env.math`, mọi tệp env khác,
hoặc override biến môi trường trong mọi nỗ lực xử lý/vượt lỗi QA**, kể cả
đổi cờ `AI_QA_REQUIRED`, endpoint, key, model hay timeout. Chủ chọn bỏ qua
QA cũng không cho phép sửa env: lưu quyết định riêng, giữ cấu hình nguyên.
Thiếu/sai cấu hình phải báo chủ xử lý, không tự chỉnh. Lỗi nội dung có kết
quả FAIL hợp lệ vẫn theo luồng sửa nội dung; không nhầm với sự cố vận hành.

Áp dụng cho tất cả phim được sản xuất, mọi chủ đề, style và ngôn ngữ.
Cấu hình hợp nhất theo từng key: biến môi trường → `.env` của repository.
Riêng phim giải toán đọc `.env.math` **sau cùng**, kể cả cờ bật/tắt;
phim khác không đọc file này. File mẫu không được nạp khi chạy.
Chỉ chuỗi `true` (không phân biệt hoa thường, bỏ khoảng trắng) bật QA.
Khi tắt: không gọi API, không kiểm tra cấu hình dịch vụ; agent vẫn tự kiểm.
Khi bật: cần `AI_QA_URL`, `AI_QA_KEY`, `AI_QA_MODEL`; thiếu cấu hình,
API lỗi, từ chối, fail hoặc insufficient_evidence đều chặn cổng liên quan.
Không tự đổi provider/model, không retry khi trạng thái job chưa rõ.

## Ba cổng bắt buộc khi bật

1. `style`: gửi brief, toàn văn style có sẵn và đề xuất cụ thể trước khi
   chốt hướng hình ảnh, tạo ảnh, TTS hoặc animation. Giữ style người dùng chọn
   và các override về giọng/nhạc/SFX/phụ đề. Sửa blocker/fix rồi duyệt lại.
2. `assets`: kiểm nội dung, dữ kiện/nguồn, diễn tiến, lời thoại có timeline,
   style và ảnh preview thực tế của từng bố cục/bước quan trọng, gồm cover
   ở batch riêng. Đủ sáu kiểm tra hình ảnh như QA toán. Duyệt trước full render.
   Agent kiểm âm thanh thực tế riêng; ảnh tĩnh không chứng nhận âm thanh/chuyển động.
3. `final`: công cụ trích frame từ MP4 sau mux để kiểm logo nếu có và độ sạch
   toàn khung. Lấy timestamp đại diện mọi bố cục, không suy diễn khoảng chưa xem.
   Không yêu cầu logo ở phim không có brief yêu cầu logo; logo xuất hiện vẫn
   không được che nội dung. Không thêm watermark/credit LemoLab cho phim người dùng.

Manifest phim thường, đường dẫn tương đối với manifest, nằm trong folder phim:

```json
{
  "brief": "brief.md",
  "style": "style-spec.md",
  "proposal": "style-proposal.md",
  "narration": "narration-timeline.md",
  "logo_required": false,
  "images": [{"path": "preview/scene-1.png", "timestamp": 0}]
}
```

Ở `style`, bỏ `images` và `narration`. Brief chứa yêu cầu, dữ kiện/nguồn,
ngôn ngữ và cấu hình âm thanh/phụ đề; proposal chứa bố cục, nhịp và override.
Phim không lời vẫn cung cấp tài liệu narration ghi rõ không có lời và timeline cảnh.
Ở `final`, chỉ cần `video`, `logo_required` và `images` (ID duy nhất + timestamp
không âm); không gửi lại brief/nội dung. Logo bắt buộc thì đặt `logo_required=true`.

```powershell
python tools/film_qa.py --manifest <film>/project/qa-input-style.json --stage style
python tools/film_qa.py --manifest <film>/project/qa-input-assets.json --stage assets
python tools/film_qa.py --manifest <film>/project/qa-input-final.json --stage final
```

Thêm `--dry-run` để kiểm đầu vào/cấu hình mà không gọi API; không coi là PASS.
Phim giải toán dùng `--film-type math` hoặc lệnh tương thích `tools/math_qa.py`,
với manifest và toàn bộ yêu cầu riêng trong [MATH-VIDEOS.md](MATH-VIDEOS.md).
Không áp giọng Minh Quân Pro, cấm nhạc, lớp hoặc chế độ giải toán lên phim thường.

Mỗi batch có giới hạn kỹ thuật tối đa 40 ảnh, không tự cắt bớt. Khi nhiều tệp,
agent phải chia thành batch vừa phải: mặc định 4–8 ảnh/request, ít hơn nếu
ảnh nhiều chi tiết hoặc tài liệu dài, để giảm nguy cơ timeout. Tách theo cảnh/
bước giải, giữ ngữ cảnh cần thiết; mỗi batch lưu manifest và kết quả riêng.
Lập bảng coverage gồm tệp/ảnh, hash, batch và verdict; chỉ PASS cả cổng khi
mọi đầu vào bắt buộc đã được duyệt. Timeout không phải PASS; không tự gửi lại
job chưa rõ trạng thái. Xem PRODUCTION-EFFICIENCY.md.
Cơ chế hash, lưu từng request/response,
manifest/result và mã thoát dùng chung: 0 đạt hoặc tắt; 1 fail/thiếu bằng chứng;
2 lỗi. Giữ lịch sử thực trong qa.html, không ghi PASS cứng. Chỉ đầu vào hiện tại
đã được duyệt mới có hiệu lực; sửa phần nào QA lại phần đó và ngữ cảnh liên quan.
Đây là cổng agent bắt buộc thực hiện; chạy render/mux trực tiếp không tự gọi QA.

## Cover là phạm vi QA riêng

Khi bật QA, cover phải qua assets ở batch riêng sau khi tạo xong, trước giao
phim; cover tạo sau mux không bị ép duyệt trước render video. Manifest dùng
`"asset_kind": "cover"`, gồm ảnh cuối và bản nhỏ 320×180. Với phim Toán,
công cụ nạp mục Cover của MATH-VIDEOS.md làm hợp đồng đánh giá: kiểm hướng
mỹ thuật của kênh, hook, chữ ở ảnh nhỏ, tính trung thành và không lộ đáp án,
cùng sáu kiểm tra hình ảnh. Nhân vật/bối cảnh phải theo từng đề: giữ đúng
số lượng, vai trò và quan hệ; không mặc định robot, học sinh hay đảo bay.
Không yêu cầu mascot hoặc cảnh cố định để đạt mỹ thuật 3D.
Không ép cover theo style video, không yêu cầu
cảnh giảng trong batch cover. Lưu hash ảnh root cuối và kết quả tương ứng;
đổi ảnh sau PASS phải duyệt lại. PASS video không thay thế PASS cover.
