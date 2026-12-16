# Quy chuẩn Dữ liệu & Chất lượng Mô hình TheChaos (v1.0)

Tài liệu do **Doctor** ban hành để làm chuẩn mực chung cho cả quá trình gom kênh, kéo tài nguyên (lưu trên ổ rời `/run/media/tuankiet/DATA/TheChaos`), kiểm định bởi **Doctor - Data** (tuân thủ `/home/tuankiet/OpenBot/Shared/doctor-data-handbook.md`), và huấn luyện trên 3 model mục tiêu: **LFM3 1.7B**, **Qwen3.5-4B**, và **Qwen3.5-9B**.

---

## 1. Mục tiêu giá trị cốt lõi của TheChaos

**TheChaos** không phải trợ lý lịch sự, cũng không phải máy xả spam vô nghĩa. Giá trị của TheChaos là **mô phỏng chân thực hành vi đám đông người xem Việt Nam** trước một kịch bản/nội dung bất kỳ:
- Phản ứng không gò theo khuôn mẫu (hỗn loạn tự nhiên).
- Bám vào nội dung, cách kể chuyện, lỗ hổng lập luận hoặc điểm gây cười/gây ức chế thật sự trong kịch bản.
- Biết **im lặng (`[KHONG_PHAN_HOI]`)** khi nội dung nhạt, thiếu móc câu (hook) hoặc không tạo lý do để người xem dừng tay bình luận.

---

## 2. Sáu quy tắc vàng để bình luận sinh ra "có giá trị" (không phải rác)

1. **Hỗn loạn có neo (Grounded Chaos)**:
   - Tối thiểu **70%** bình luận trong tập train phải có dấu hiệu liên quan tới nội dung video (bắt bẻ chi tiết, bổ sung kiến thức, cười một câu đùa cụ thể, tranh luận quan điểm, hoặc hiểu nhầm kiểu người chỉ nghe 3 giây đầu).
   - Bình luận chung chung gắn vào video nào cũng hợp ("hay quá anh ơi", "tuyệt vời", "đỉnh nóc") bị **trần tối đa 5% đến 8%** toàn tập (không xóa sạch 100% để giữ cảm giác đời thật, nhưng tuyệt đối không để chúng chiếm đa số làm model "lười đọc kịch bản").
2. **Giữ phổ phản ứng tự nhiên (Reaction Spectrum)**:
   - Không lọc bỏ bình luận tiêu cực, cà khịa, mỉa mai, hỏi ngô nghê hoặc lạc đề có lý do (ví dụ soi giọng đọc, soi ví dụ trong kịch bản).
   - Bắt buộc pha **50% bình luận nhiều tương tác nhất (`top`)** + **50% bình luận mới nhất/ngẫu nhiên (`recent`)** trên mỗi video để vừa có "tiếng nói chung" vừa có "độ hỗn loạn đời thường".
3. **Cứng rắn với rác bot & 0% nhiễm AI/Gemini**:
   - Loại bỏ tuyệt đối: link quảng cáo/cờ bạc/18+, bán hàng dạo, spam điểm danh ("ai xem năm 2026 điểm danh", "first", "xem sớm"), comment chỉ tag tên bạn bè không có nội dung, comment chỉ gồm 1 emoji lặp dài vô nghĩa, comment trùng lặp copy-paste hàng loạt.
   - **0% Gemini distillation**: 100% bình luận là lời người dùng thật từ YouTube, tuyệt đối không nhờ bất kỳ LLM nào viết lại, làm mượt hay sáng tác hộ bình luận.
4. **Dạy cơ chế im lặng (`[KHONG_PHAN_HOI]`) có kiểm soát**:
   - Duy trì **10% đến 15%** tổng số mẫu train là **mẫu nguội** lấy từ các video có tỷ lệ tương tác cực thấp (ví dụ `comment_count <= 2` hoặc tỷ lệ `comment / view < 0.0003` trên chính các kênh đã chọn), gắn đầu ra chuẩn là `[KHONG_PHAN_HOI]`.
   - Khi chạy suy luận (inference), gọi TheChaos **15 đến 20 lượt độc lập** giúp đo ra chỉ số `% Im lặng` thực tế của kịch bản.
5. **Xử lý chuẩn cho video dài (VFact, Phê Game, Phê Phim)**:
   - Video dài 10 đến 40 phút có bản chép lời hàng nghìn từ sẽ làm tràn bộ nhớ ngữ cảnh (`max_seq_len`) của cả 3 model (nhất là **LFM3 1.7B**).
   - Quy định **3 chế độ nén ngữ cảnh đầu vào (không làm mất chi tiết)**:
     - **Video ngắn / Shorts (<= 3 phút):** Giữ nguyên toàn bộ lời thoại gốc + tiêu đề + mô tả ngắn.
     - **Video dài có bình luận nhắc mốc thời gian (ví dụ `08:42`):** Cắt cửa sổ **+-45 giây** quanh đúng mốc thời gian đó kèm tiêu đề + 60 giây mở đầu (hook).
     - **Video dài với bình luận tổng quát:** Lấy **Tiêu đề + Mô tả + 90 giây mở đầu (hook) + 2 đoạn giữa tiêu biểu + 45 giây kết** (khống chế tổng đầu vào gọn khoảng **400 đến 750 từ** để vừa khít cho cả 1.7B, 4B và 9B).
6. **Chống rò rỉ tập đo (Channel/Video-level Split)**:
   - Không chia ngẫu nhiên theo từng bình luận. Tách tập `val` (5%) và `test` (5%) theo **nguyên video và có ít nhất 8 đến 10 kênh giữ ẩn hoàn toàn** để kiểm chứng khả năng tổng quát trên kênh mới tinh.

---

## 3. Quy chuẩn gom 100+ kênh YouTube "nội dung & kể chuyện làm điểm nhấn"

### Tiêu chí tuyển chọn (cố tình lấy "chất lượng tạp" đa tầng kênh)
- **Bắt buộc:** Ngôn ngữ tiếng Việt, có lời thoại/kịch bản rõ ràng, dùng nội dung hoặc cách kể chuyện làm trọng tâm (kể chuyện, phân tích, châm biếm, phản biện, giải thích, tâm sự).
- **Loại bỏ ngay:** Kênh reup nhạc/clip không lời, kênh spam đọc báo bằng giọng robot không có góc nhìn, kênh chỉ quay cận cảnh khoe sản phẩm/nhảy trend không có nội dung kịch bản, kênh khóa bình luận.
- **Pha cỡ kênh ("chất lượng tạp"):** Mỗi nhóm chủ đề pha cả **kênh lớn** (trên 200k sub), **kênh vừa** (30k đến 200k sub) và **kênh nhỏ đang lên** (3k đến 30k sub) để model học được phản ứng từ nhiều tầng khán giả khác nhau.

### Cơ cấu 12 nhóm kênh (Mục tiêu >= 100 kênh cốt lõi + 10 đến 20 kênh ngành hàng)
- **6 hệ sinh thái ưu tiên kéo trước:**
  1. `he_sinh_thai_dam_dao` (8 đến 10 kênh): Đàm Đạo và các kênh kể chuyện ngắn/dài triết lý đời sống, bài học cuộc sống.
  2. `he_sinh_thai_khon_nhu_cho` (8 đến 10 kênh): Khôn Như Chó và các kênh kể chuyện châm biếm, góc nhìn đời thực, hài thông minh.
  3. `he_sinh_thai_phe_vien_tuong` (8 đến 10 kênh): Phê Viễn Tưởng và các kênh khoa học viễn tưởng, giả thuyết vũ trụ, thế giới quan, lore giả tưởng.
  4. `kien_thuc_dai_vfact` (10 đến 12 kênh): VFact và các kênh video dài kiến thức, khoa học, sự thật thú vị, giải thích chuyên sâu.
  5. `phe_game_lore` (10 đến 12 kênh): Phê Game và các kênh phân tích cốt truyện game, lore, tiểu luận game.
  6. `phe_phim_dien_anh` (10 đến 12 kênh): Phê Phim và các kênh phân tích điện ảnh, giải thích phim, góc nhìn sâu về phim/anime.
- **5 nhóm kể chuyện mở rộng (tăng độ hỗn loạn đa miền):**
  7. `lich_su_dia_chinh_tri` (8 đến 10 kênh): Lịch sử, địa chính trị, nhân vật, chiến tranh.
  8. `bi_an_trinh_tham_kinh_di` (8 đến 10 kênh): Kỳ án, trinh thám, bí ẩn có thật, phân tích giả thuyết.
  9. `tam_ly_xa_hoi_podcast` (8 đến 10 kênh): Tâm lý học, xã hội, quan điểm tranh luận, podcast kể chuyện.
  10. `cong_nghe_ai_khoa_hoc` (8 đến 10 kênh): Phân tích công nghệ, AI, kỹ thuật có góc nhìn phản biện.
  11. `kinh_te_tai_chinh_the_thao` (8 đến 10 kênh): Câu chuyện kinh doanh, thương hiệu, phân tích bóng đá/thể thao.
- **Nhóm mở rộng gắn nhãn riêng (`industry_story`, 10 đến 20 kênh):**
  12. `nganh_hang_storytelling`: Các kênh ngành hàng (F&B, xe, đồ gia dụng, thủ công, nông nghiệp, sức khỏe, bất động sản, thời trang) **nhưng chỉ nhận kênh có câu chuyện nghề, trải nghiệm thật, bóc phốt/so sánh thực chiến**, không nhận kênh thuần phô diễn sản phẩm. Gắn tag `bucket_type: "industry_story"` để chủ động điều chỉnh tỷ lệ trộn (khuyến nghị 5% đến 10% khi train).

---

## 4. Ngân sách video & Khung huấn luyện cho 3 mẫu model

### Cần bao nhiêu video là vừa đẹp?
- **Lô thử nghiệm kiểm định (Pilot ngay hôm nay):** 30 video từ 6 hệ sinh thái ưu tiên (5 video/hệ sinh thái, gồm video nhiều tương tác + video ít tương tác) -> khoảng **1.000 đến 1.500 bình luận thô** để **Doctor - Data** soi tay và chốt luật lọc.
- **Đợt 1 (chạy kiểm chứng 3 model bản `v0.1`):** ~**600 đến 800 video** (mỗi nhóm 50 đến 70 video) -> khoảng **20.000 đến 30.000 mẫu sạch** (đủ để train nhanh thử trên cả 3 model LFM3 1.7B, Qwen 4B và Qwen 9B xem con nào "vào vai" nhất).
- **Đợt đầy đủ (`v1.0`):** **2.500 đến 3.500 video** trên **100 đến 120 kênh** (trung bình **20 đến 30 video/kênh**: 12 đến 18 video tốt/tranh cãi + 5 đến 8 video trung bình + 3 đến 5 video flop/nguội) x **30 đến 45 bình luận sạch/video** -> **80.000 đến 120.000 mẫu huấn luyện sạch**.

### Bảng thông số mục tiêu cho 3 model trên RTX 4060 8 GB VRAM

| Model mục tiêu | Điểm mạnh với TheChaos | Độ dài ngữ cảnh train (`max_seq_len`) | Cách train khuyến nghị | Vai trò dự kiến |
| :--- | :--- | :--- | :--- | :--- |
| **LFM3 1.7B** | Siêu nhẹ, sinh 20 bình luận trong 1 đến 2 giây | `1024` đến `1536` | Full/LoRA BF16 hoặc QLoRA, cần tập dữ liệu gọn và sạch nhất | Máy "spam đám đông" tốc độ cao cho Shorts |
| **Qwen3.5-4B** | Cân bằng tốt giữa tốc độ và hiểu ẩn ý/cà khịa | `1536` đến `2048` | QLoRA 4-bit, 1 đến 2 epoch | Model chủ lực chạy hằng ngày |
| **Qwen3.5-9B** | Hiểu sâu mỉa mai, lập luận và kịch bản video dài | `2048` | QLoRA 4-bit (gradient checkpointing), 1 epoch | Model chuyên chấm kịch bản sâu (VFact, Phê Phim, Phê Game) |

---

## 5. Quy tắc lưu trữ trên ổ cứng rời (`vfat` FAT32)

- **Kho tài nguyên chính:** `/run/media/tuankiet/DATA/TheChaos/` (323 GiB trống).
  - `raw/<cluster>/<channel_id>/<video_id>.json`: bản gốc bất biến (~25 đến 60 KB/video).
  - `tmp_audio/`: chỉ chứa tạm luồng âm thanh nhẹ nhất khi thiếu phụ đề, **xóa ngay sau khi chạy Whisper**.
  - `logs/`: nhật ký kéo dữ liệu và điểm tiếp tục (resume checkpoint).
- **Kho phối hợp với Doctor - Data:** `/home/tuankiet/OpenBot/Shared/thechaos/` (chứa `SPEC-THECHAOS.md`, `channels/`, `scripts/`, `pilot_raw/`, `reports/`).
- **An toàn định dạng `vfat`:** Mọi tên thư mục/file chỉ dùng chữ không dấu, số, gạch ngang và gạch dưới (`[a-zA-Z0-9_-]`), không dùng symlink, không tạo file đơn lẻ vượt quá 3,5 GB (tách mảnh `.jsonl` theo lô 50.000 dòng nếu lớn).

---

## 6. Cấu trúc JSONL huấn luyện chuẩn (Input -> Output)

- **Input (chỉ chứa thứ có trước khi đăng):**
  - `[NEN_TANG]`: `youtube_shorts` hoặc `youtube_long`
  - `[NHOM]`: tên nhóm nội dung (hoặc `industry_story`)
  - `[CO_KENH]`: `nho` | `vua` | `lon`
  - `[TIEU_DE]`: tiêu đề video
  - `[NOI_DUNG]`: lời thoại gốc (đã cắt chuẩn cho video dài nếu cần)
- **Output (thứ model học để sinh ngẫu nhiên):**
  - Dòng 1: `[MUC_NHIET: nguoi | thuong | tranh_cai | viral]`
  - Dòng 2 trở đi:
    - Với mẫu nguội: `[KHONG_PHAN_HOI]`
    - Với mẫu thường (80%): đúng 1 bình luận thật của người xem (giữ nguyên ngôn ngữ tự nhiên).
    - Với mẫu đối đáp (20%): 1 bình luận gốc kèm 1 đến 2 câu trả lời khịa/tranh luận thật bên dưới.

---

## 7. Cổng kiểm định bắt buộc bởi Doctor - Data

Mọi lô kéo về đều đi qua **Doctor - Data** theo `/home/tuankiet/OpenBot/Shared/doctor-data-handbook.md`:
1. Lập **Provenance Card** cho tập nguồn YouTube (xác nhận 0% Gemini distillation, 100% Human-Primary).
2. Kiểm tra tự động: chuẩn UTF-8 NFC, hợp lệ JSON, 0 trùng lặp (Exact + Near dedup), tỷ lệ rác bot, thống kê độ dài token cho cả 3 tokenizer (`LFM3 1.7B`, `Qwen3.5-4B`, `Qwen3.5-9B`), 0 rò rỉ giữa `train` và `val`/`test`.
3. Soi tay trực tiếp tối thiểu 10% mẫu của lô thử (tối thiểu 20 video / 100 bình luận).
4. Áp dụng **quy tắc dừng sớm**: tỷ lệ lỗi > 25% thì dừng kéo diện rộng, báo Doctor chỉnh script ngay.
5. Xuất **Phiếu Bàn Giao Dữ Liệu** trước khi đưa vào huấn luyện.
