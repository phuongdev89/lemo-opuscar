# Video dạy toán: bộ quy tắc

Quy tắc cho phim **dạy toán** (mọi cấp: tiểu học, THCS, THPT, Olympic) làm bằng
thư viện này. **Chỉ đọc bộ quy tắc này khi yêu cầu là video dạy toán / giải
toán / có từ "toán" / làm cho kênh Toán**; phim chủ đề khác dùng quy trình
thường của thư viện và **không** đọc tài liệu này, **không** chèn logo kênh
Toán. Nguồn sư phạm gốc nằm trong [`docs/math/`](docs/math/) — quy tắc
dưới đây đã được chuyển thể cho quy trình Lemo (treatment → style → TTS →
render → mux, rồi cover, `upload.md` và đăng ký lịch đăng sau khi video hoàn
tất). Khi có mâu thuẫn, ưu tiên mục "Rà soát trước khi gọi TTS".

Vì là phim của người dùng (ngoài `styles/`), phim toán **không có credit
LemoLab**; watermark logo kênh Toán được chèn ở bước mux theo mục
"Logo / watermark kênh".

## Cấu trúc đầu ra bắt buộc

Áp dụng [PRODUCTION-EFFICIENCY.md](PRODUCTION-EFFICIENCY.md): chỉ dùng style
có sẵn, cấm code thêm style/biến thể; giữ đầy đủ lệnh và output thật, giới
hạn sửa công cụ, QA phần thay đổi và đo thời gian từng công đoạn. Quy tắc
này ưu tiên hơn ví dụ/demo về tạo style hoặc xây lại công cụ.

Áp dụng [OUTPUT-STRUCTURE.md](OUTPUT-STRUCTURE.md): root chỉ có `cover.png`,
`calendar.json`, một MP4 cuối, `preview.html`, `report.html`, `qa.html` và thư
mục con. Mọi đề/lời giải, treatment, HTML nguồn, script, audio, file dựng,
`upload.md`, manifest và bằng chứng QA nằm bên trong (mặc định `project/`).
Các ví dụ tên file bên dưới hiểu là file bên trong project/ trừ sáu file root.
report.html bắt buộc có lịch sử làm việc và tổng kết; qa.html có toàn bộ
trao đổi QA thật, kể cả các lần fail và cách xử lý, không chỉ verdict cuối.
Công cụ QA giữ từng lượt trong `qa/<id>/` cạnh manifest, gồm request (ảnh
tham chiếu bằng hash), response nhận được, manifest và result; JSON cạnh
manifest chỉ là snapshot mới nhất. Agent bổ sung lịch sử sửa, liên kết ảnh
và dựng hai trang báo cáo theo hợp đồng; không coi snapshot là lịch sử đủ.

QA áp dụng cho mọi loại phim theo [FILM-QA.md](FILM-QA.md); các yêu cầu dưới đây bổ sung riêng cho phim toán. Có thể dùng `tools/film_qa.py --film-type math` thay cho `tools/math_qa.py`, với cùng manifest và `.env.math` nạp cuối.

## Cấu hình riêng cho video toán

Cấu hình dịch vụ dùng chung nằm trong `.env` tại root repository. `.env.math`
chứa `OUTPUT_DIR` và có thể ghi đè riêng `AI_QA_REQUIRED`, `AI_QA_URL`,
`AI_QA_KEY`, `AI_QA_MODEL` cho QA Toán. File `.example` chỉ là mẫu, không
được công cụ đọc khi chạy. Không ghi key thật vào file mẫu.

Công cụ QA hợp nhất cấu hình theo từng key: biến môi trường → `.env` →
`.env.math` (file project ghi đè). Chỉ chuỗi `true` (không phân biệt hoa/thường)
bật QA. Thiếu cờ hoặc giá trị khác: bỏ qua hoàn toàn, không kiểm tra key,
không gọi API. Khi đã bật, thiếu cấu hình phải dừng, không fallback provider.

Công cụ core hiện đọc `.env` và không tự đọc `.env.math`; truyền đúng đường
 dẫn/thư mục đầu ra cho công cụ đang dùng. Không giả định biến QA được core xử lý.

## QA vision có điều kiện — bắt buộc khi AI_QA_REQUIRED=true

Agent áp dụng ba cổng bằng `tools/math_qa.py`, không lặp QA nội dung sau MP4:

0. **`style` — tham vấn QA ngay khi agent đề xuất/chọn style**, trước khi
   chốt hướng hình ảnh, tạo ảnh, TTS hoặc dựng hoạt cảnh. Gửi đề, lớp, chế độ,
   toàn văn `STYLE.md` và đề xuất của agent: lý do chọn, màu/nền/font, bố cục
   hình/công thức, cách hiện từng bước, nhịp chuyển động và vùng dành cho logo.
   QA góp ý cụ thể về mức phù hợp, invariants, độ đọc được, diễn giải sư phạm,
   chuyển động và vùng logo; không đợi ảnh mới bắt đầu trao đổi.
   Agent sửa các mục blocker/fix và gửi lại kế hoạch để đạt trước khi sản xuất;
   nếu người dùng đồng ý đổi style phải tham vấn lại. Suggestion không áp dụng phải ghi lý do.
   QA phải giữ lựa chọn style của người dùng và xét đặc tả đã áp dụng các
   override của phim. Nhạc, SFX, giọng và phụ đề lời thoại là cấu hình độc lập,
   kể cả khi STYLE.md gọi chúng là bất biến; bỏ chúng không làm mất style,
   không phải tạo biến thể và không được đánh blocker/fix chỉ vì bỏ chúng.
   Giữ bản sắc thị giác (ví dụ Crayon: sáp, vân giấy, nét tô và chuyển động vẽ tay).
   Nếu còn xung đột thị giác thực sự, agent nêu rõ để người dùng quyết định;
   QA không có quyền cho phép tự chuyển style. Đây là duyệt kế hoạch,
   không chứng nhận hình/audio thực tế. Lưu từng lượt và quyết định vào qa.html.

1. **`assets` — toàn bộ QA nội dung trước render MP4.** Gửi đề gốc, lời giải,
   lời thoại có timeline, tài nguyên và ảnh render trực tiếp bằng code của
   phim tại từng bước giải, lúc chữ hiện đầy đủ, trước/sau đổi bố cục và lúc
   công bố đáp án. Không chỉ kiểm tra ảnh rời mà bỏ qua cảnh đã dàn trang.
   Kiểm tra toán học, số/nhãn, minh họa, độ đọc được, tràn/chồng chữ, style,
   mức độ giải thích và lộ đáp án. Kiểm tra âm thanh/nhịp đọc từ WAV trước
   render, không chờ MP4. Sửa và duyệt xong mới render toàn bộ video.
   Mỗi ảnh phải có riêng sáu kiểm tra: `logo_overlap`, `readability`,
   `glyph_integrity` (dấu tiếng Việt, glyph thiếu/lỗi hoặc thay thế),
   `font_consistency` (trộn nét/font ngoài chủ đích trong cùng từ/vai trò chữ),
   `text_overlap` (chữ chạm/chồng chữ, hình, chấm, nét hoặc bị cắt mép),
   `delivery_cleanliness` (không lộ chữ/lớp debug, placeholder, ghi chú sản xuất).
   “Vẫn đọc được” không đủ để PASS khi còn các lỗi này. Khác font có chủ đích
   giữa tiêu đề, nhãn và công thức không tự động là lỗi. Gửi cả khung đầy đủ
   và crop nguyên độ phân giải cho vùng chữ nhỏ/cảnh đáp án; crop không thay
   thế kiểm toàn khung. Thiếu chi tiết phải ghi insufficient_evidence.
   Agent tự xem ảnh và giải quyết lỗi nhìn thấy dù model báo PASS. Sau QA,
   thay đổi nguồn/nội dung làm hết hiệu lực nghiệm thu phần liên quan;
   không ghi PASS cố định trong script báo cáo.
2. **`final` — sau MP4 kiểm tra vị trí logo và độ sạch bản giao trên toàn khung.** Công cụ tự trích
   khung hình từ MP4 sau mux theo timestamp của từng bố cục, gửi ảnh và ID/
   timestamp với prompt ngắn riêng. Không đọc/gửi lại đề, lời giải, lời thoại,
   không yêu cầu giải lại toán; kiểm toàn khung để phát hiện nội dung nội bộ bị lọt.
   Kiểm tra logo hiện đủ, nằm trong khung, không che nội dung và không lộ debug/placeholder. Sửa logo
   chỉ chạy lại cổng này; sửa nội dung quay lại QA assets phần bị thay đổi.

Manifest `qa-input-style.json` không cần ảnh, lời thoại hay audio. Sao chép
STYLE.md đã chọn vào thư mục phim làm bằng chứng; proposal.md chứa đề xuất
chi tiết nêu trên. Mọi đường dẫn tương đối với manifest:

```json
{
  "mode": "answer",
  "grade": "Lớp 5",
  "problem": "problem.md",
  "style": "style-spec.md",
  "proposal": "style-proposal.md"
}
```

Chạy `python tools/math_qa.py --manifest films/<phim>/project/qa-input-style.json --stage style`.
Kết quả `qa-style.json` có scope `style-consultation`, đủ sáu tiêu chí và
góp ý cụ thể. Cùng điều kiện bật/tắt, cấu hình, hash và quy tắc lưu lịch sử
như hai cổng còn lại. Khi QA tắt, agent tự chọn style và ghi rõ không gọi QA.

Manifest `qa-input-assets.json` (mọi đường dẫn tương đối với manifest):

```json
{
  "mode": "answer",
  "grade": "Lớp 2",
  "problem": "problem.md",
  "solution": "solution.md",
  "narration": "narration-timeline.md",
  "images": [
    {"path": "preview/scene-2.png", "timestamp": 12, "label": "Đọc đề"}
  ]
}
```

`problem.md` giữ nguyên đề; nếu có ảnh đề gốc thì đưa vào assets để đối chiếu
bản chép. Ảnh preview phải từ code và nội dung thực tế dùng cho render.
Manifest `qa-input-final.json` chỉ cần:

```json
{
  "video": "final.mp4",
  "images": [
    {"path": "scene-2", "timestamp": 12},
    {"path": "scene-3", "timestamp": 28}
  ]
}
```

Ở final, `path` là ID duy nhất, không cần có ảnh sẵn. Công cụ trích ảnh vào
`qa-extracted-final/` và lưu SHA-256 MP4 cùng các đầu vào. Không đưa cover
vào final. Cover sinh sau video theo quy tắc cover, kiểm tra riêng bằng
assets với một manifest chỉ chứa cover; không gửi lại ảnh các cảnh đã duyệt.
Việc sinh cover sau video không làm QA nội dung video phải chạy lại.

```powershell
python tools/math_qa.py --manifest films/<phim>/project/qa-input-assets.json --stage assets --dry-run
python tools/math_qa.py --manifest films/<phim>/project/qa-input-assets.json --stage assets
python tools/math_qa.py --manifest films/<phim>/project/qa-input-final.json --stage final
```

Báo cáo `qa-assets.json` / `qa-final.json` ghi cạnh manifest, có `scope` lần
lượt `content-and-layout` / `logo-and-delivery-cleanliness`. Mỗi batch (tối đa 40 ảnh) đặt trong
thư mục riêng và giữ nguồn cần thiết trong thư mục đó, không ghi đè báo cáo
batch khác; tất cả phải đạt. Không tự bỏ ảnh để giảm token. Chỉ gửi ảnh đại
diện cho từng bố cục/thay đổi có ý nghĩa, không gửi lặp frame giống hệt nhau.

Mã thoát: 0 = đạt hoặc QA tắt, 1 = không đạt/chưa đủ bằng chứng, 2 = lỗi.
Khi bật QA, chỉ qua cổng khi verdict=pass, đúng stage/scope và hash khớp đầu
vào hiện tại. Thiếu cấu hình/API lỗi/từ chối/chưa đủ bằng chứng đều chặn;
không retry job chưa rõ trạng thái hoặc đổi model ngầm. Khi QA tắt hoàn toàn
không gọi API. Đây là cổng do agent thực hiện; render/mux riêng không tự gọi.

### Quy tắc logo bắt buộc

- Logo che bất kỳ chữ nào là **blocker**, kể cả tên kênh/badge/header; áp
  dụng cả số, đơn vị, nhãn điểm, sơ đồ và vật thể đang dùng để giảng. Không
  đoán chữ sau logo rồi coi là đọc được; logo không được lấn vùng bài giảng.
- Mỗi ảnh final phải có `image_checks` đúng ID và hai mục `logo_overlap`, `delivery_cleanliness` chứa
  status/evidence cụ thể về vị trí và nội dung lân cận. Logo thiếu, cắt mép,
  che nội dung hoặc không phán đoán được đều không đạt. Final không yêu cầu
  `independent_solution` hay `readability` cho toàn khung.
- Assets vẫn yêu cầu kiểm tra độ đọc được toàn ảnh và logo nếu đã có trong
  preview. Không đòi preview trước mux phải có logo; final kiểm tra logo thật.
- Khi dời/thu logo: mux lại từ video sạch, không chèn đè lên bản đã có logo.
  Giữ bản cũ để đối chiếu. Mỗi bố cục cần ảnh final đại diện, không suy từ một
  cảnh rằng logo an toàn cho toàn phim. Không tuyên bố đã có kiểm tra giao
  bounding box bằng code: công cụ hiện chưa thu thập các box này tự động.

## Mặc định cố định cho mọi video Toán

Các yêu cầu sau ghi đè mặc định âm thanh/phong cách trong STYLE.md, DIRECTOR.md,
TECHNIQUE.md và demo. Nhạc, SFX và phụ đề lời thoại có thể tắt độc lập ở mọi
style; giữ style người dùng chọn, không tự thay bằng neon/Dark Keynote hay
style khác vì các mặc định này. Không hỏi lại ở mỗi phim, chỉ đổi khi người dùng
chỉ định rõ ngoại lệ cho phim đó.

- **Lời đọc tiếng Việt: Minh Quân Pro**, preset VieNeu-TTS v3 Turbo. Truyền
  chính xác `--voice "Minh Quân Pro"`; các dòng tiếng Việt trong `lines.json`
  phải dùng giọng này (hoặc không khai báo voice để nhận giá trị CLI). Không
  tự chuyển sang giọng nam khác, voice clone hoặc provider khác khi lỗi/thiếu preset.
- **Chỉ khi đọc đề bài bằng tiếng Anh mới dùng giọng tiếng Anh của Vbee.**
  Các phần còn lại giữ Minh Quân Pro (VieNeu-TTS), kể cả từ/cụm tiếng Anh
  trong lời giải thích hoặc đáp án. Không áp dụng Vbee cho mọi nội dung
  tiếng Anh. Tách lời dẫn tiếng Việt và phần đề tiếng Anh thành các đoạn
  audio riêng: lời dẫn dùng Minh Quân Pro, đề tiếng Anh dùng Vbee, rồi ghép
  liên tục. Đọc skill `vbee-tts` trước khi dùng, áp dụng quy tắc hợp nhất cấu
  hình của repo, ghi provider/giọng thực tế trong dữ liệu lời đọc và báo cáo,
  cập nhật timeline theo audio cuối. Nếu Vbee thiếu cấu hình hoặc không khả
  dụng khi cần đọc đề tiếng Anh, báo rõ blocker; không tự đổi provider.
  Đây là ngoại lệ duy nhất cho quy tắc giọng Minh Quân Pro mặc định.
- **Giải thích cặn kẽ và chậm rãi**: mỗi thao tác có lý do, có bước trung
  gian, diễn giải ký hiệu/đơn vị theo trình độ. Không rút gọn lời giải để ép
  thời lượng. Ngắt câu ngắn; chừa khoảng dừng để quan sát hình và suy nghĩ.
- **Tốc độ khởi điểm 0.90×** so với audio TTS gốc. Nghe thử và có thể giảm
  thêm khi cần rõ hơn; không tăng tốc để rút ngắn phim. Công cụ
  `core/tts/tts_vi.py` hiện đọc `--speed` cho cache nhưng chưa áp dụng vào
  audio; không coi truyền cờ này là đã làm chậm. Sinh WAV gốc rồi xử lý bằng
  FFmpeg `-af "atempo=0.90"` ra WAV mới (giữ cao độ), không ghi đè WAV gốc.
  Đo lại duration và word timing từ WAV đã làm chậm, thêm khoảng dừng ngoài
  lời đọc khi cần; timeline/render phải theo audio cuối. Không làm chậm lặp
  nhiều lần trên file đã xử lý.
- **Không nhạc nền, không hiệu ứng âm thanh** ở mọi cảnh, kể cả mở/kết,
  chuyển cảnh, tiếng viết/phấn, tiếng click, chime, whoosh, âm thanh đáp án.
  Bỏ bước tạo score/foley/SFX và mọi audio track từ demo; mix chỉ có lời đọc
  và khoảng lặng. Không sinh nhạc rồi chỉ giảm volume. Nghe MP4 cuối để xác
  nhận không sót track âm thanh phụ.
- **Cấm sử dụng tất cả các phong cách 3D nặng nề cho video Toán**:
  cấm tuyệt đối đề xuất hoặc sản xuất phim toán bằng các phong cách 3D WebGL/Three.js nặng nề,
  đặc biệt là nhóm chất liệu PBR, đổ bóng lớn, khúc xạ, tán xạ ánh sáng, DoF và sa bàn 3D phức tạp:
  `data-physical` (Data Physicalization), `glass` (Glass Product Render), `brick` (Brick Toy),
  `tilt-shift` (Tilt-Shift Miniature), `low-poly` (Low-poly Isometric Island), `white-model` (Projection on White Model),
  `lidar` (LiDAR Survey), `teardown` (Exploded Teardown).
  Lý do: các phong cách này được thiết kế cho GPU rời; trên môi trường máy chủ/headless không có GPU phần cứng,
  WebGL bị ép chạy giả lập phần mềm thuần CPU (Mesa llvmpipe) làm ngốn 100% CPU hàng giờ/hàng ngày,
  dễ crash/timeout và không khả thi cho quy trình sản xuất liên tục.
  Video Toán **chỉ được sử dụng các phong cách 2D, vector, canvas, SVG hoặc hoạt họa phẳng/bán phẳng nhẹ nhàng**
  (ví dụ: `crayon` Crayon Picture Book, `swiss-motion` Swiss Motion Graphics, `watercolor` Watercolor Brush,
  `blueprint` Blueprint, `isometric` Isometric Infographic, `midcentury` Mid-century Cartoon, `ukiyo-e` Ukiyo-e,
  `chinese-ink` Chinese Ink Wash, `urban-sketch` Urban Sketch...).
- **Mặc định không đề xuất bố cục giấy trắng hoặc bảng trắng** cho Toán: tránh
  `whiteboard` (Whiteboard Explainer), bố cục tờ giấy trắng/worksheet,
  trang vở trắng và slide nền trắng mô phỏng giấy/bảng trắng. Không đề xuất
  các hướng này khi tự chọn style. Lựa chọn rõ ràng của người dùng được ưu tiên;
  không tự đổi style đã chọn. Vân giấy ngà của Crayon hay chất liệu giấy nghệ
  thuật không tự động đồng nghĩa worksheet/bảng trắng: xét hình thực tế,
  độ đọc được và cách trình bày. Nêu xung đột thực sự để người dùng quyết định.

QA vision phải kiểm tra ảnh thật có vi phạm nền giấy/bảng trắng, bước giải
bị nhảy hoặc thiếu minh họa không. Giọng, độ chậm, nhạc và SFX cần agent
kiểm tra cấu hình, nguồn track và nghe audio cuối; vision không tự chứng
nhận những tiêu chí âm thanh này từ ảnh hay lời thoại dạng chữ.

## Trách nhiệm của agent

Agent đọc đề, **giải và kiểm chứng độc lập trước** khi viết kịch bản. Kiểm tra
bằng phép thay nghiệm, tính ngược, đơn vị, điều kiện xác định, từng trường
hợp. Khi thiếu dữ kiện, ảnh mờ hoặc chưa kiểm chứng được đáp án: báo rõ, không
dựng video khẳng định kết quả chưa có căn cứ. Trình bày **lời giải đầy đủ cho
người tạo** trong chat trước khi sản xuất; với chế độ hướng dẫn, phần này không
được lọt vào video.

## Xác định lớp trước khi giải

Nếu người dùng chưa nêu lớp/trình độ: phân tích từ đề (chủ đề, kiến thức tiên
quyết, loại phép toán, ký hiệu) rồi hỏi người dùng chọn lớp trong khoảng phù
hợp, đánh dấu lớp khuyến nghị kèm lý do ngắn. Không suy lớp từ độ lớn con số
hay tên file. Sau khi có lớp, điều chỉnh thuật ngữ, phương pháp và mức gợi ý
theo lớp đó; không khẳng định bài thuộc chương trình lớp cụ thể nếu chỉ suy đoán.

## Hai chế độ giải — hỏi trước khi làm

Trước khi giải, hỏi người dùng đúng hai lựa chọn:

| Chế độ | Cách dạy |
|---|---|
| **Giải ra đáp án** (`answer`) | Trình bày đủ bước và lý do, kiểm tra, công bố đáp án trước lời chúc |
| **Hướng dẫn và để ngỏ** (`guided`) | Giải thích phương pháp, các bước cần thiết; chừa lại đúng một bước suy luận/tính toán có ý nghĩa để người học tự làm; **không** công bố kết quả cuối |

Với `guided`: không phải giải hết rồi che con số cuối. Lời giải đầy đủ lưu
riêng trong `solution.md` của thư mục phim để kiểm chứng nội bộ; rà soát lời
đọc, phụ đề, tiêu đề, sơ đồ, công thức, lựa chọn trắc nghiệm để không lộ đáp
án ở bất kỳ đâu. Kết thúc bằng nhiệm vụ tự làm (`practice`) rồi lời chúc.

## Nguyên tắc sư phạm (từ docs/math)

1. **Giải thích lý do.** Nêu ý nghĩa và điều kiện của phép biến đổi quan trọng,
   không chỉ đọc công thức; mô tả vì sao chọn hướng giải này.
2. **Làm rõ ký hiệu.** Giải thích biến, đơn vị, quan hệ sơ đồ với công thức.
   Không suy ra tính chất chỉ vì hình trông đúng.
3. **Phù hợp kiến thức nền.** Chỉ dùng thuật ngữ/method người học của lớp đó
   theo được; nhắc kiến thức mới trước khi dùng; không dùng mẹo vượt cấp làm
   lời giải chính khi chưa giải thích cơ sở.
4. **Gợi ý vừa đủ.** Nhận diện dữ kiện → chọn hướng → gợi ý bước cụ thể; chọn
   mức gợi ý theo trình độ dự kiến.
5. **Xử lý hiểu lầm có mục đích.** Nếu có lỗi dễ gặp, chỉ rõ vì sao sai và cách
   sửa; không dùng lời chê.
6. **Chừa cơ hội suy nghĩ.** Mời người học tạm dừng video để tự làm; đặt câu
   hỏi cụ thể ("Vì sao cần trừ ở cả hai vế?") thay vì "Các em hiểu chưa?".
7. **Giữ mạch bài rõ.** Mỗi cảnh một ý chính; lời giảng khớp với công thức đang
   hiển thị; không thêm cảnh/hiệu ứng không giúp hiểu.

Minh họa (đồ vật, đường cắt, nhóm vật) phải xuất hiện ngay khi lời giảng dùng
đến; cue theo từng ý: hiện vật → tô/nhóm đang nói tới → cắt/tách theo lời đọc →
giữ kết quả để quan sát. Icon đúng với đề (sticker, cốc, cây…); khi nói cắt/tách
thì diễn hoạt đúng phần được lấy ra. Trong `guided`, minh họa không được lộ
bước quyết định hoặc đáp án.

## Lời đọc tiếng Việt

- Cố định **Minh Quân Pro** (VieNeu, theo mục mặc định ở trên), gọi người học là **các em /
  các con / các bạn nhỏ**.
- **Không bao giờ xưng hô ngôi thứ nhất khi nói về mình** — không "tôi", không
  "mình", không "thầy", không "cô", không bất kỳ cách tự xưng nào khác. Người
  giảng không tự nhắc đến chính mình; viết câu không cần chủ ngữ: "Trừ năm ở
  cả hai vế…", "Chào các em…", "Chúc các em học tốt…". Quy tắc này áp dụng cho
  **mọi lời thoại** (lời giảng, hook, đọc đề, check, practice, quảng cáo kênh,
  lời chúc) và **ghi đè** quy tắc xưng "thầy" trong `docs/math/voice-text-rules.md`.
- Xưng hô kiểu rủ cùng làm như **"Nào chúng ta cùng đi tìm lời giải"** là bình
  thường (nói chung, không nhân danh mình) và được dùng thoải mái.
- Viết số và ký hiệu thành chữ trong lời đọc: `2x + 5 = 17` → "hai nhân x cộng
  năm bằng mười bảy"; `1/2` → "một phần hai"; `30%` → "ba mươi phần trăm";
  `12 cm²` → "mười hai xăng ti mét vuông". Không đưa LaTeX vào `voiceText`.
- Không emoji, Markdown, URL trong lời đọc; kết thúc câu bằng dấu chấm/dấu hỏi.
- Text trên hình giữ chữ số, ký hiệu, icon — hai phần riêng biệt.

Bảng đổi đầy đủ: [`docs/math/voice-text-rules.md`](docs/math/voice-text-rules.md).

## Giải thích rõ ràng theo cấp học

- Luôn giải thích **rõ ràng, đầy đủ, phù hợp với cấp học** của người xem —
  **không nói vắn tắt**, không lướt qua bước nào "vì nhanh". Mỗi phép biến đổi
  quan trọng phải nêu được vì sao làm và điều kiện gì cho phép làm.
- Mức độ chi tiết theo lớp đã chọn: lớp nhỏ giải thích từng thao tác nhỏ bằng
  ngôn ngữ đời thường; lớp lớn có thể gọn hơn nhưng vẫn đủ lý do ở mỗi bước
  suy luận then chốt. Không bỏ bước trung gian vì "các em tự hiểu".
- Câu kiểm tra: người xem của lớp đó nghe một lần có thể theo được trọn vẹn
  mà không cần đoán bước bị nhảy qua.

## Phụ đề: luôn tắt

Video Toán **luôn luôn tắt phụ đề**: không xuất `.srt`, không vẽ phụ đề/caption
trong trang, không burn chữ lời thoại vào hình. Chữ trên màn hình chỉ là nội
dung bài giảng (đề, công thức, sơ đồ, tiêu đề bước) do style quy định, không
phải lời thoại. Quy tắc này ghi đè các bước subtitle trong `TECHNIQUE.md`.

## Cấu trúc video

Mở đầu bằng **hook là thử thách của chính bài toán**: chào ngắn → nhiệm vụ hôm
nay → điều kiện quan trọng → một câu hỏi khiến người học muốn thử. Không dùng
lời giới thiệu chung ("bài toán rất thú vị"), không tiết lộ đáp án.

Thứ tự cảnh: `introduction → problem (đọc nguyên văn đề) → strategy →
solution (mỗi cảnh một bước, đủ lý do) → check (cách tự kiểm tra) → answer
(chỉ ở chế độ answer) → closing (câu quảng cáo kênh, rồi lời chúc)`.

Với `guided`: `… → solution (chưa hoàn tất đáp án) → check → practice → closing`.

Không ép độ dài; không bỏ giả thiết, điều kiện xác định, trường hợp hay bước
kiểm tra. Kiểm tra chữ và thời gian đọc trên hình bằng
`node core/render/readcheck.mjs`.

## Logo / watermark kênh

Video làm cho **kênh Toán** phải được mux với `LEMO_LOGO=default` để chèn
watermark logo kênh ("Toán Olympic cùng con", file `core/assets/logo.png`):
góc trên bên trái theo mặc định, hoặc góc dưới bên phải qua `LEMO_LOGO_POS=br`;
đổi kích thước/độ mờ qua `LEMO_LOGO_SCALE` / `LEMO_LOGO_ALPHA`. Phim không
phải làm cho kênh Toán thì **không** chèn logo (để mặc định, không set
`LEMO_LOGO`). Không vẽ logo trong trang; logo chỉ nằm ở bước mux.

## Quảng cáo kênh

Trước lời chúc cuối, video cho kênh Toán phải đọc đúng câu quảng cáo kênh sau:
"Hãy Đăng ký kênh Toán Olympic cùng con để cùng nhau giải các bài toán khó
nhé." Không lặp nhiều lần trong một video, không đặt giữa bài giảng.

## Cover (thumbnail): sinh ảnh riêng, sau khi video hoàn tất

Sau khi mux xong, phim làm cho **kênh Toán** phải có ảnh cover `cover.png`
(ngang 16:9, 1280×720, dưới 2 MB) đặt cạnh file `.mp4` — thay cho `poster.jpg`
của phim thường. Cover là ảnh được **thiết kế riêng bằng công cụ sinh ảnh AI**, sinh **sau
khi video đã hoàn tất**: không cắt frame từ video, không chụp màn hình trang
phim, không lấy still từ phim làm cover.

Chuỗi skill bắt buộc: **image-generate → api-image → muse-image**, dùng chung
mọi loại phim. Đọc hướng dẫn skill hiện tại. image-generate gọi tool built-in trước;
khi không có/không khả dụng mới dùng api-image. api-image đọc cấu hình
`API_IMAGE_*` trong `.env`, tự quản lý gateway theo `API_IMAGE_PROVIDER`.
Không gọi lại api-image nếu image-generate đã chuyển sang nó.
Chỉ fallback sang muse-image sau khi API hết lựa chọn vì lỗi cho phép chuyển tầng.
Mọi skill đọc global trước, project ghi đè từng giá trị; thiếu cấu hình thì dừng và báo người dùng bổ sung, không chuyển tầng vì thiếu cấu hình.
Giữ nguyên prompt và yêu cầu ảnh. Lỗi đầu vào phải sửa; từ chối an toàn hoặc
job chưa rõ trạng thái phải dừng, không tự gửi lại. Hết tầng thì cover pending,
không thay bằng frame video. `.env.math` chứa thư mục đầu ra và cấu hình QA riêng nếu cần.

Agent phải gọi built-in trước. Khi đã xác minh built-in không có/không khả dụng,
có thể chạy fallback cho cover mới (không có ảnh tham chiếu):
```powershell
python tools/math_cover.py --prompt-file films/<ten-phim>/cover-prompt.txt --output films/<ten-phim>/cover.png --builtin-unavailable not-present
python tools/math_cover.py --dry-run
```
Chọn lý do thực tế, không dùng `not-present` khi tool có sẵn. Script không gọi
được tool built-in của host. `cover.result.json` ghi kết quả kỹ thuật;
agent vẫn phải xem ảnh và ghi skill/provider thực tế cùng lý do fallback trong upload.md.

### Hướng mỹ thuật và cách viết prompt cover

Mặc định theo hướng cover `k4-c11` mà chủ kênh đã chọn: hoạt hình 3D
sách truyện cao cấp kiểu Pixar, vui tươi, thân thiện với học sinh tiểu học.
Giữ chất tạo hình 3D cao cấp, biểu cảm tự nhiên khi có nhân vật, đạo cụ chính
nổi bật, cảnh có chiều sâu, ánh sáng mềm ấm và màu sắc tươi, hài hòa. Bảng màu
được chọn theo từng cảnh, không cố định san hô/mint/xanh trời/vàng. Đây là
định hướng mỹ thuật, không sao chép ảnh hay dùng phim đã sản xuất làm thư viện
tài nguyên.

**Nhân vật và bối cảnh theo đề bài, không theo ảnh mẫu.** Không có mascot,
robot, học sinh đeo kính, đảo bay hay phong cảnh mặc định. Đề nói bố con thì
minh họa bố con; đề có hai hoặc ba nhân vật thì giữ đúng số lượng, vai trò và
quan hệ cần thiết. Không tự thêm bạn đồng hành hoặc thay nhân vật trong đề
bằng robot. Với đề thuần số, có thể dùng đạo cụ/cảnh trực quan không có người;
chỉ thêm nhân vật khi hành động của họ giúp làm rõ hook. Chọn không gian phù
hợp nội dung (nhà, sân chơi, cửa hàng, thiên nhiên…), không lặp cảnh fantasy
vì ảnh mẫu đã dùng. Người dùng thích phong cách, không mặc định thích cùng
nhân vật hoặc phong cảnh trong mọi cover.

Cover có nhận diện riêng của kênh, độc lập với style của video. Không tự chuyển
cover thành Swiss typography, Art Deco, bảng công thức hoặc slide chỉ vì video
chọn style đó. Chỉ đổi hướng cover khi người dùng yêu cầu rõ ràng.

Trước khi sinh ảnh, nghĩ **ba ý tưởng hook khác nhau** từ chính đề toán; mỗi
ý tưởng gồm dữ kiện thật, câu hỏi cụ thể, nhân vật/hành động/đạo cụ/bối cảnh
và tiêu đề dự kiến. Chọn ý tưởng mạnh nhất, ghi lý do. Khi có nhân vật, họ cần tương tác
với thử thách (khám phá, chọn, ghép, so sánh…), không chỉ đứng cạnh bảng chữ.
Số chủ đạo và dấu hỏi được dùng làm điểm nhấn, nhưng không thay thế toàn bộ
ý tưởng. Không bịa dữ kiện, độ khó hoặc lời hứa để gây tò mò.

Viết prompt theo cấu trúc sau; được điều chỉnh lời văn, không bắt buộc chép
một mẫu cố định. Giữ các yêu cầu cốt lõi:

1. Thumbnail YouTube ngang 16:9 cho kênh “Toán Olympic cùng con”.
2. Hướng hoạt hình 3D; chọn nhân vật (nếu cần), biểu cảm và hành động theo
   nội dung đề. Không có nhân vật/bạn đồng hành mặc định.
3. Đạo cụ/số chủ đạo từ đề, quan hệ chưa được giải đáp; phân biệt trang trí
   với dữ kiện, không thêm điều kiện toán học.
4. Bối cảnh có chiều sâu, màu sáng vui, chất liệu và ánh sáng mềm ấm.
5. Tiêu đề tiếng Việt là **một câu hỏi gọn**, có thể kèm nhãn TIMO/lớp.
   Không ép giới hạn 3–5 từ. Không chép nguyên đề hay bảng dữ kiện; giữ điều
   kiện quyết định ý nghĩa câu hỏi khi cần, nhưng không nhồi mọi điều kiện
   lên ảnh. Nếu không thể rút gọn trung thành, đổi hook/hình minh họa.
6. Một điểm nhìn chính, dễ hiểu ở 320×180; chữ đúng dấu, tương phản tốt,
   cách mép an toàn; không đáp án, lời giải, công thức rối, khung worksheet,
   watermark, nhãn kỹ thuật, bounding box hoặc transform handles.

Ví dụ cấu trúc prompt (thay nội dung trong ngoặc bằng ý tưởng của bài):

```text
A vibrant, delightful premium 3D animated storybook math adventure thumbnail,
Pixar-style, for Vietnamese elementary school children, 16:9.
[Characters only if useful, matching the actual people, count, roles and
relationships in the problem; expressions and actions staging its specific
question. No default mascot or companion]. [Main props and key number, with
an unresolved relationship; no invented mathematical conditions].
[A coherent setting appropriate to this problem, with depth and a harmonious
bright palette chosen for this scene]. Beautiful soft warm lighting.
Warm, inviting, inspiring. Do not default to a robot or floating fantasy island.
One clear Vietnamese title reading '[concise faithful question]', optional
small TIMO/grade label. Clear composition and legible Vietnamese at 320x180.
No answer, solution, full problem statement, cluttered equations, worksheet
layout, watermark, production labels, bounding boxes or transform handles.
```

### QA cover riêng: bắt buộc khi AI_QA_REQUIRED=true

Sau khi sinh cover, gửi **đúng ảnh cover cuối** và một bản thu nhỏ 320×180
trong batch assets riêng, dùng manifest `"asset_kind": "cover"`; không gộp
cảnh bài giảng. Công cụ nạp toàn văn quy tắc cover của mục này vào yêu cầu QA.
QA phải kiểm cả hướng mỹ thuật và hook, không chỉ đúng đề/không lộ đáp án:

- Có đúng hướng hoạt hình 3D thân thiện, nhân vật biểu cảm, màu sắc/ánh sáng
  và cảnh có chiều sâu không? Không ép cover theo style của video.
- Nhân vật, số lượng, vai trò, quan hệ và bối cảnh có phù hợp đề không?
  Flag việc thay sai người trong đề hoặc thêm robot/bạn đồng hành không có
  vai trò. Không đòi học sinh, robot, đảo bay hay bảng màu cố định để đạt style;
  cảnh chỉ có đạo cụ vẫn hợp lệ khi làm rõ hook.
- Ở ảnh nhỏ, cảnh/hành động/đạo cụ và tiêu đề có gợi đúng thử thách cụ thể
  của bài không? Ảnh đẹp nhưng chỉ có chữ hoặc dấu hỏi chung chung chưa đạt.
- Không lộ đáp án, lời giải hoặc thêm/sửa dữ kiện. Tiêu đề rút gọn vẫn đúng
  nghĩa; không bắt chép toàn bộ đề để “đủ điều kiện”. Nếu hiểu sai thì đề xuất
  câu hỏi gọn hoặc đổi cách minh họa.
- Chữ đúng dấu, đọc được ở ảnh nhỏ, bố cục không chật; kiểm đủ sáu tiêu chí
  hình ảnh và toàn khung/góc/mép như assets QA.
- Batch cover không cần cảnh giảng hoặc bằng chứng đồng bộ narration;
  không trả insufficient_evidence chỉ vì thiếu các cảnh ngoài phạm vi cover.

Mỗi nhận xét cần bằng chứng từ ảnh thực tế. Prompt đúng không thay thế ảnh
đạt. Lưu request/response, verdict và hash **cover.png cuối cùng** trong
qa.html/coverage. Sửa, thay, crop hoặc ghi đè cover sau QA thì phải QA lại;
PASS của ảnh cũ, PASS cảnh video hoặc final MP4 không duyệt cover mới.
Lỗi vận hành QA phải dừng hỏi chủ theo FILM-QA.md. Không tự bỏ qua.

Ghi cuối `project/upload.md` mục “Cover”: ba ý tưởng, ý tưởng được chọn và lý
do, **nguyên văn prompt**, skill/gateway/model thực tế, lý do fallback,
đường dẫn và kết quả QA khớp hash ảnh giao. Khi QA tắt, ghi rõ tự kiểm,
không ghi AI QA PASS.

## Tiêu đề, mô tả, caption khi đăng (`upload.md`)

Làm cùng lúc với cover: viết file `project/upload.md` trong thư mục phim, tiếng Việt,
sẵn sàng copy-paste khi đăng. Mọi câu chữ bám **nội dung thật** của phim (đề,
`solution.md`); không bịa nguồn, số liệu, đáp án.

- **Tiêu đề (YouTube, tối đa 60 ký tự):** hook cụ thể từ chính bài toán,
  không lộ đáp án, không câu view giả. Ví dụ "Cắt sợi dây 84 m thành ba đoạn
  bằng nhau?" tốt hơn "Bài toán về dây hay".
- **Mô tả (YouTube):** mở bằng câu hook → **đề bài đầy đủ** (nếu đề gốc
  tiếng Anh: dẫn nguyên văn tiếng Anh, kèm bản dịch tiếng Việt trung thực;
  giữ mọi điều kiện, đơn vị) → dòng `Nguồn đề:` riêng, dễ tìm kiếm: tên đầy
  đủ kỳ thi/sách kèm viết tắt chính thức (nếu đã xác minh), năm, vòng thi,
  lớp, số câu — thiếu trường nào bỏ trường đó, không rõ thì ghi "nguồn chưa
  xác minh", không đoán tên đầy đủ từ viết tắt → nội dung video dạy gì
  (kiến thức, kỹ năng) → lời mời đăng ký (dùng câu quảng cáo kênh ở mục
  "Quảng cáo kênh") → hashtag. Mốc chương (nếu thêm) phải lấy từ thời lượng
  thật của cảnh (`events.json`), không ước lượng.
- **Caption (Facebook/TikTok):** viết **độc lập** với mô tả YouTube — hook
  diễn đạt khác đi, kèm câu mời bình luận; vẫn giữ nguyên văn đề bài và dòng
  `Nguồn đề:` đầy đủ dù caption vì thế dài hơn.
- **Hashtag:** ít và đúng chủ đề — luôn có `#ToanOlympicCungCon`, thêm
  hashtag chủ đề toán (phân số, hình học…) và lớp/độ tuổi đã chọn; không tag
  trending không liên quan, không bịa tên kỳ thi.
- **Không tự chèn link ngoài** (nguồn đề, Scribd…); người dùng tự thêm tay.
- **Không xưng ngôi thứ nhất** ở mọi câu chữ (không "tôi", "mình", "thầy",
  "cô") — đồng bộ với quy tắc lời đọc.
- **Không tiết lộ đáp án hay lời giải hoàn chỉnh** trong tiêu đề, hook, đề
  bài đăng kèm — áp dụng cho cả hai chế độ.

## Đăng ký vào lịch đăng (`calendar.json`)

**Đây là hợp đồng tích hợp với app lịch, không phải file đánh dấu hoàn tất.**
Không tự tạo schema rút gọn. Trước bàn giao phải kiểm đủ trường theo mẫu bên
dưới, không còn placeholder; `koc`, `youtube_title`, `youtube_description`,
`facebook_caption` phải có nội dung thực lấy từ `upload.md`. Không dùng
`channel`, `video_file`, `cover_file` thay cho `koc`, `video_meta.path`,
`cover_path`: app không coi chúng là các trường tương đương.
Kiểm `video_meta.path` và `cover_path` trỏ tới file tồn tại trong thư mục phim,
đối chiếu metadata với ffprobe của MP4 cuối sau lần mux gần nhất. Thiếu hoặc
sai bất kỳ mục nào là chưa hoàn tất bàn giao, dù JSON parse được. Ghi kết quả
kiểm và phạm vi trong report; chỉ kiểm file không được tuyên bố đã import hay
hiển thị thành công trên app. Không tự đổi ngày đăng hoặc ghi trạng thái đã
đăng thật khi sửa metadata. Giữ bản sao trước khi sửa calendar đã tồn tại.

Bước cuối, sau cover và `upload.md`: ghi `calendar.json` **ngay trong thư mục
phim**, cạnh file `.mp4` và `cover.png` — không tạo thư mục riêng, không copy
file đi đâu. Thư mục phim nằm trong `<OUTPUT_DIR>/`, nên:

- Nếu `OUTPUT_DIR` là thư mục do app lịch đăng quản trị (ví dụ
  `D:/Affiliate/02_Content_Production/Toán Olympic Cùng Con`), app quét
  filesystem sẽ **tự nhận thư mục phim thành một campaign trên lịch** — không
  cần đăng ký gì thêm.
- Với `OUTPUT_DIR` mặc định (`films/`), `calendar.json` vẫn luôn được ghi như
  một sản phẩm bàn giao: chuyển thư mục phim vào cây calendar sau bao lâu thì
  lịch tự có ngay.

**Mẫu bắt buộc để sao chép:** [`docs/templates/calendar.json`](docs/templates/calendar.json).
Agent phải đọc và sao chép tệp này vào `<film>/calendar.json`, rồi điền dữ liệu
thật; không tự nhớ schema, viết bản rút gọn hoặc chép từ một phim khác.
Nếu calendar đã tồn tại, sao lưu trong `project/` và bổ sung theo mẫu, giữ nguyên
ngày đăng, trạng thái và dữ liệu xuất bản thật đã có. Không ghi đè mù bằng mẫu.

Sau khi điền, bắt buộc kiểm:
- Có đủ toàn bộ khóa và kiểu dữ liệu của mẫu, kể cả các khóa trong `video_meta`;
  giữ các nhóm sản phẩm/quảng cáo mặc định nếu không dùng.
- Không còn chuỗi placeholder `<...>`; nội dung đăng bài không được trống.
- Tất cả thông số `video_meta` được đo từ MP4 cuối, không giữ số mẫu 0/24/1920/1080.
- Đường dẫn video/cover tương đối theo thư mục phim, nằm trong thư mục đó và tồn tại.
- Ghi bằng UTF-8 không BOM để app đọc bằng `encoding="utf-8"` được.

Tệp mẫu là nguồn chuẩn; ví dụ dưới đây phải đồng bộ với tệp mẫu khi thay đổi
hợp đồng. `calendar.json` ghi đúng mẫu sau (bám mẫu thật của app; nhóm trường quảng
cáo/sản phẩm giữ trống nguyên), với đường dẫn trỏ tới file thật trong thư mục
phim:

```json
{
  "id": "<yyyy-mm-dd>_<slug>",
  "title": "<tiêu đề YouTube>",
  "idea": "<tiêu đề YouTube>",
  "scheduled_date": "<yyyy-mm-dd>",
  "koc": "Toán Olympic Cùng Con",
  "product_url": "",
  "created_at": "<ISO 8601>",
  "published_at": null,
  "ai_status": "",
  "status": "SCHEDULED",
  "scheduled_time": "",
  "published_url": "",
  "item_ids": [],
  "video_meta": {
    "filename": "<tên-file-mp4>",
    "size": 0,
    "duration": 0,
    "width": 1920,
    "height": 1080,
    "codec": "h264",
    "fps": 24,
    "bitrate": 0,
    "path": "<tên-file-mp4>"
  },
  "cover_path": "cover.png",
  "tryon_photo_path": "",
  "link_placement": "none",
  "published_links": [],
  "product_urls": [],
  "product_photo_paths": [],
  "affiliate_in_caption": false,
  "products": [],
  "share_affiliate": false,
  "comment_image_path": "",
  "reference_url": "",
  "reference_platform": "",
  "reference_video_id": "",
  "bgm_source": "",
  "bgm_path": "",
  "bgm_warning": "",
  "posting_at": "",
  "tryon_photo_paths": [],
  "planned_outfit_count": 0,
  "youtube_title": "<tiêu đề YouTube>",
  "youtube_description": "<mô tả YouTube>",
  "facebook_caption": "<caption Facebook/TikTok>"
}
```

- `id` = tên thư mục phim; `title`, `idea`, `youtube_title`,
  `youtube_description`, `facebook_caption` copy nguyên văn từ `upload.md` —
  một nguồn nội dung duy nhất.
- `scheduled_date` là ngày đăng dự kiến: dùng ngày người dùng đã hẹn, không có
  thì dùng ngày hoàn tất phim (đổi ngày sau bằng kéo thả trong app).
- `status` để `SCHEDULED`; không tự điền `published_url`, `published_links`,
  `published_at` — app ghi các trường này sau khi đăng thật.
- `video_meta` đo bằng ffprobe từ file `.mp4` cuối (size, duration, codec,
  fps, bitrate), không ước lượng; `path` và `filename` là tên file `.mp4`
  thật trong thư mục phim.

## Rà soát trước khi gọi TTS

- Chỉ phần đọc đề bài bằng tiếng Anh dùng giọng tiếng Anh của Vbee; mọi phần còn lại dùng Minh Quân Pro, kể cả cụm tiếng Anh trong giải thích/đáp án?
- Đã bố trí lời đọc chậm, ngắt nghỉ và giải thích từng bước cặn kẽ?
- Đã bỏ toàn bộ nhạc/SFX của demo, chỉ giữ narration và khoảng lặng?
- Style và hình thực tế không phải giấy trắng, worksheet hay bảng trắng?

- Không còn cách xưng ngôi thứ nhất nào khi nói về mình (tôi, mình, thầy, cô…)
  trong lời thoại? "Chúng ta cùng…" thì được phép?
- Mỗi bước quan trọng được giải thích rõ ràng, đủ lý do, phù hợp cấp học —
  không có bước nào bị nói vắn tắt hay nhảy qua?
- Phụ đề đã tắt hoàn toàn (không `.srt`, không caption trong trang, không
  burn lời thoại vào hình)?
- Người học có đủ kiến thức nền cho cách giải đã chọn không?
- Các bước quan trọng có lý do, điều kiện đúng, thuật ngữ nhất quán không?
- Hình, lời đọc và công thức cùng diễn đạt một quan hệ toán học không?
- `answer`: lời giải đầy đủ, kết quả đã kiểm chứng, đáp án đúng yêu cầu đề?
- `guided`: phần tự làm có ý nghĩa và vừa sức; không lộ kết quả cuối qua bất
  kỳ kênh nào (lời đọc, phụ đề, hình, tiêu đề)?

Nguồn sư phạm: [`docs/math/math-pedagogy-rules.md`](docs/math/math-pedagogy-rules.md)
và các tài liệu gốc trong `docs/math/references/`.

### Không để lộ nội dung sản xuất trong bản giao

- Vùng logo lưu bằng tọa độ/metadata; lớp debug mặc định tắt và tắt khi xuất ảnh QA hoặc MP4. Không vẽ chữ “VÙNG LOGO AN TOÀN” vào hình giao.
- Assets và final bắt buộc kiểm `delivery_cleanliness` riêng từng ảnh: chữ debug, placeholder, khung safe-zone/căn chỉnh và ghi chú sản xuất xuất hiện là **blocker**, dù không chồng lấn. Không coi chúng là nội dung bài học cần bảo vệ khỏi logo. Phân biệt với nhãn và đường phụ có ý nghĩa sư phạm.
- Final dùng ảnh trích MP4 thật. Chỉ PASS logo không đủ qua cổng; cả logo và độ sạch phải PASS. Báo đúng phạm vi ảnh/timestamp, không tuyên bố toàn phim đã sạch từ mẫu ảnh hạn chế.
