# Hồ sơ Đồ án TheChaos (Project Chronicle & Agent Handoff Monograph)

> **Dành cho chủ dự án và mọi model / agent làm việc tiếp theo:**  
> Nếu bạn mới được kéo vào thư mục `/home/tuankiet/OpenBot/Shared/thechaos/` và tự hỏi *"đống script, 5 phiên bản JSONL, 2 bộ đánh giá, mấy cục adapter này rốt cuộc là cái gì và vì sao nó ra nông nỗi này?"* — hãy đọc hết tài liệu này trước khi sửa một dòng code nào. Mọi mốc thời gian, quyết định kiến trúc, giả định, thất bại, bản vá và con số bên dưới đều được đối chiếu trực tiếp từ log gốc và tệp JSON trong kho.

- **Tên dự án:** **TheChaos** — **Mô hình "khí quyển" (Atmosphere Model)** dự đoán khí quyển phản ứng và thái độ tự nhiên của cộng đồng người xem YouTube Việt Nam trước khi đăng nội dung
- **Chủ dự án:** Tuấn Kiệt
- **Đội ngũ tham gia:**
  - **Doctor:** Thiết kế bài toán, kiến trúc huấn luyện, đánh giá mô hình, gỡ lỗi VRAM/Colab.
  - **Doctor - Data:** Nghiên cứu nguồn, cào dữ liệu, kiểm định chất lượng 2 tầng (CPU-only), kiểm toán độ nhiễu bộ đánh giá, phát hành *Provenance Card* và *Phiếu Bàn Giao*.
  - **Echidna:** Phản biện độc lập số liệu Vòng 3, châm ngòi cho cuộc kiểm toán độ nhiễu và bước nhảy sang bộ đo **Eval v2**.
- **Thời điểm khởi tạo:** `15/12/2026 12:47` (giờ Việt Nam, `UTC+7`)
- **Mốc cập nhật hồ sơ này:** `17/12/2026 00:20` (giờ Việt Nam) — **Hoàn tất huấn luyện, kiểm định Eval v2, 2 phép thử mù thực chiến và đóng gói phát hành `Qwen3.5-9B (v5)`**, sẵn sàng tích hợp vào hệ thống đăng bài tự cải tiến.

---

## Mục lục

1. [Nguồn gốc ý tưởng & Bài toán cốt lõi](#1-nguồn-gốc-ý-tưởng--bài-toán-cốt-lõi)
2. [Hệ thống giả định & Luật bất di bất dịch](#2-hệ-thống-giả-định--luật-bất-di-bất-dịch)
3. [Hạ tầng phần cứng & Bản đồ kho lưu trữ](#3-hạ-tầng-phần-cứng--bản-đồ-kho-lưu-trữ)
4. [Dòng thời gian tổng quan (15–16/12/2026)](#4-dòng-thời-gian-tổng-quan-1516122026)
5. [Tiến hóa Dữ liệu qua 5 thế hệ (`Pilot -> v1 -> v2 -> v3 -> v4 -> v5`)](#5-tiến-hóa-dữ-liệu-qua-5-thế-hệ-pilot---v1---v2---v3---v4---v5)
6. [Cuộc khủng hoảng đo lường: Từ Eval v1 sang Eval v2](#6-cuộc-khủng-hoảng-đo-lường-từ-eval-v1-sang-eval-v2)
7. [Tiến hóa của Mô hình qua 4 phiên huấn luyện](#7-tiến-hóa-của-mô-hình-qua-4-phiên-huấn-luyện)
8. [Phép thử mù thực chiến (`EGPLBoSakkY`) & Trần trí tuệ của 1.7B](#8-phép-thử-mù-thực-chiến-egplbosakky--trần-trí-tuệ-của-17b)
9. [Nhật ký Thử sai — 7 Vấp ngã lớn & Bài học rút ra](#9-nhật-ký-thử-sai--7-vấp-ngã-lớn--bài-học-rút-ra)
10. [Sổ tay Bàn giao cho các Model / Agent về sau](#10-sổ-tay-bàn-giao-cho-các-model--agent-về-sau)

---

## 1. Nguồn gốc ý tưởng & Bài toán cốt lõi

### 1.1 Ý tưởng ban đầu (`15/12/2026 12:47`)
Dự án bắt đầu từ mong muốn rất cụ thể của chủ dự án:
> Huấn luyện một mô hình local mang tên **TheChaos** từ hàng chục đến hàng trăm nghìn bình luận thật của người dùng Việt Nam để **"thử lửa" một kịch bản/nội dung bất kỳ trước khi đăng**. Mô hình không đóng vai trợ lý lịch sự hay máy xả spam rác, mà phải bắt nhịp được thể loại và nội dung để phản ứng hỗn loạn một cách đời thường — khen, chê, cà khịa, hiểu nhầm 3 giây đầu, hoặc **im lặng hoàn toàn (`[KHONG_PHAN_HOI]`)** khi nội dung nhạt nhẽo đến mức người xem lướt qua không buồn để lại bình luận.

### 1.2 Khung bài toán học máy (Problem Formulation)
Để biến ý tưởng định tính đó thành bài toán học máy có thể huấn luyện và đo kiểm được cho marketing/sản xuất nội dung, dự án khóa thiết kế **đầu vào — đầu ra** như sau:

- **Đầu vào (`Input`) — Tuyệt đối chỉ chứa thứ tồn tại TRƯỚC KHI ĐĂNG:**
  - `[NEN_TANG]`: `youtube_shorts` hoặc `youtube_long`
  - `[NHOM]`: 1 trong 12 nhóm nội dung (hoặc `industry_story`)
  - `[CO_KENH]`: `nho` | `vua` | `lon`
  - `[TIEU_DE]`: tiêu đề video
  - `[NOI_DUNG]`: lời thoại/phụ đề (đã cắt chuẩn, tối đa 380 từ từ bản `v4` trở đi)
- **Đầu ra (`Output`) — Thứ mô hình phải dự đoán và sinh ra:**
  - Dòng 1: Nhãn mức nhiệt tương tác `[MUC_NHIET: nguoi | thuong | tranh_cai | viral]`
  - Dòng 2 trở đi: 1 trong 3 dạng phản ứng:
    1. Bình luận đơn lẻ của người xem thật.
    2. Chuỗi đối đáp ngắn 2–3 lượt ngăn cách bằng `↳` (học cách tranh luận/khịa nhau).
    3. Nhãn `[KHONG_PHAN_HOI]` đối với nội dung nguội/nhạt.
- **Cách suy luận (Crowd Simulation):** Thay vì bắt LLM tự viết 20 bình luận trong 1 lần trả lời (dễ trượt thành văn mẫu và sụp đa dạng), ta dạy theo cặp **1 kịch bản → 1 phản ứng**, rồi khi thử nghiệm gọi mô hình chạy **K lượt độc lập** (`K=10..20`) cho phần bình luận và **1 lượt đọc xác suất log-prob tất định** cho 4 nhãn mức nhiệt.

---

## 2. Hệ thống giả định & Luật bất di bất dịch

### 2.1 Sáu giả định nghiên cứu (Hypotheses)

| Mã | Giả định | Trạng thái kiểm chứng tính đến `16/12/2026` |
| :--- | :--- | :--- |
| **H1** | Lời thoại + tiêu đề trước khi đăng chứa đủ tín hiệu để phân biệt video dễ nguội (`nguoi`) với video có tương tác, không cần lượt xem hay độ nổi tiếng riêng của từng kênh. | **Được củng cố:** Mẫu 3 (`LFM3-1.7B`) đạt `Cold AUROC = 69,33%` toàn tập và **`83,92%`** trên 49 video thuộc 9 kênh hoàn toàn chưa từng thấy (Vault B). |
| **H2** | Chỉ cần cào JSON nhẹ (metadata + phụ đề + tối đa 50 bình luận, không giữ file video/âm thanh) là đủ xây kho dữ liệu lớn với chi phí ổ cứng rất nhỏ (~30–50 KB/video). | **Đã chứng minh:** `1.655` video + `33.909` bình luận thô chỉ tốn vài chục MB JSON, sạch hoàn toàn file âm thanh tạm. |
| **H3** | Huấn luyện 1 kịch bản → 1 phản ứng đơn/chuỗi giúp giữ được độ đa dạng cao (`>95%`) mà không bị văn mẫu AI hay lặp vòng. | **Đã chứng minh:** Mẫu 1 và Mẫu 3 đạt `100%` đúng khuôn, `96,5%–97,2%` đa dạng câu trên `K=20`, gần `0%` văn mẫu AI (`0,08%`). |
| **H4** | Không cần LLM sinh dữ liệu phụ trợ (0% Gemini distillation); lọc sạch rác bot/PII nhưng giữ nguyên teencode/cà khịa là đủ để mô hình bắt đúng giọng mạng Việt Nam. | **Đã chứng minh một phần:** Giọng điệu ngắn gọn tự nhiên đã ra, nhưng ở cỡ **1.7B**, khả năng hiểu sâu cốt truyện và văn hóa mạng bị đụng trần rõ rệt (phép thử mù `EGPLBoSakkY`). |
| **H5** | Có thể thử lửa nhanh bằng mô hình nhỏ (`LFM3-1.7B`) trên RTX 4060 8 GB để bắt lỗi dữ liệu và lỗi thang đo trước khi tốn compute thuê GPU cho `Qwen3.5-9B`. | **Đã chứng minh rất hiệu quả:** Nhờ chạy 3 vòng 1.7B miễn phí tại chỗ, dự án phát hiện được 6 nguồn nhiễu đo lường, lỗi shortcut thẻ `[MỞ ĐẦU]`, và bệnh phình nhãn `tranh_cai` trước khi đốt tiền Colab cho bản 9B. |
| **H6** | Nâng quy mô não từ `1.7B -> 9B` kết hợp bộ dữ liệu sạch nhãn `v5` sẽ giữ nguyên khả năng định nhiệt/chống tự tin sai đồng thời cải thiện mạnh độ bám nội dung khi sinh bình luận. | **Đang kiểm chứng trực tiếp:** `Qwen3.5-9B (v5)` đang chạy trên Colab Pro T4 (`Initial val_loss = 3,5363` thấp hơn hẳn mốc khởi điểm `4,61` của LFM3). |

### 2.2 Các luật bất di bất dịch (Non-Negotiable Invariants)
Mọi mô hình làm việc tiếp theo **tuyệt đối không được vi phạm** 6 luật sau:
1. **0% Gemini Distillation:** Không bao giờ dùng Gemini (hay bất kỳ LLM nào) để viết lại, tóm tắt, paraphrase hoặc sinh bình luận huấn luyện. 100% bình luận phải là `Human-Primary` khớp nguyên văn với kho `raw/`.
2. **0% Target Leakage:** Tuyệt đối không đưa `views`, `likes`, `comment_count`, `upload_date`, hay tên kênh cụ thể vào phần `Input` của mô hình.
3. **Cách ly cứng 3 kho kiểm thử:**
   - Không bao giờ đưa bất kỳ `video_id` nào trong `/run/media/tuankiet/DATA/TheChaos/isolated_test_vault/LOCKED_VIDEO_IDS.txt` (`64` video Vault A) vào `raw/` hay `train/val`.
   - Không bao giờ thay đổi ranh giới `114 / 8 / 9` kênh đã khóa trong `LOCKED_CHANNEL_SPLITS.json` (Vault B = 9 kênh ẩn).
   - Mọi so sánh mô hình về sau phải chấm trên đúng tệp đề đóng băng `/home/tuankiet/OpenBot/Shared/thechaos/reports/FROZEN_EVAL_V2_BENCHMARK.json` (`q65_train_only = 161.738,0`).
4. **An toàn ổ rời `vfat` (FAT32):** Kho `/run/media/tuankiet/DATA/TheChaos/` là phân vùng FAT32 — chỉ dùng tên file không dấu `[a-zA-Z0-9_-]`, không tạo symlink, không tạo file đơn lẻ `> 3,5 GB`.
5. **Quy trình bàn giao Doctor - Data:** Mọi tập dữ liệu mới đều phải đi qua kiểm định CPU-only, có *Phiếu Bàn Giao* và khớp mã băm `SHA-256` trước khi đưa vào train.
6. **Phối hợp GPU local:** Trước khi đụng GPU RTX 4060 trên máy, phải kiểm tra `nvidia-smi`, cổng `8098` và cơ chế khóa `flock` của các bot khác (Uroboros Eis lúc 23:00, Thẩm định cộng đồng lúc 8h/14h/22h).

---

## 3. Hạ tầng phần cứng & Bản đồ kho lưu trữ

### 3.1 Hạ tầng thực thi
- **Máy local:** CPU Intel Core i5-13500HX (14 nhân/20 luồng), 15 GiB RAM + 15 GiB Swap, GPU **NVIDIA RTX 4060 Laptop 8 GB VRAM** (8.188 MiB, CUDA 13.4.3). Dùng để cào dữ liệu, kiểm định CPU-only, train `LFM3-1.7B` BF16 LoRA (`~4,4 GB VRAM`) và chạy chấm điểm Eval v2 local.
- **Ổ cứng rời lưu dữ liệu lớn:** `/run/media/tuankiet/DATA/TheChaos/` (323 GiB trống, định dạng `vfat`).
- **Cloud huấn luyện bản 9B:** **Google Colab Pro** (quỹ `~196,26 CU`, điều khiển trực tiếp qua CLI `colab`). Phiên `Qwen3.5-9B` hiện chạy trên **Tesla T4 High-RAM** (`15 GB VRAM / 50 GB RAM`, `2,17 CU/giờ`) do `A100/G4/L4` kín slot (`503`) vào giờ cao điểm Mỹ.

### 3.2 Bản đồ hai thư mục chính

```text
/home/tuankiet/OpenBot/Shared/thechaos/           # Kho thiết kế, code, báo cáo (chia sẻ giữa các agent)
├── PROJECT_CHRONICLE.md                          # [TÀI LIỆU NÀY] Hồ sơ đồ án tổng hợp
├── PLAN.md                                       # Bản kế hoạch mở màn (15/12 13:01)
├── SPEC-THECHAOS.md                              # Quy chuẩn chất lượng, 12 nhóm kênh, 6 quy tắc vàng
├── EVAL_RUBRIC.md                                # Khung chấm điểm ban đầu (Eval v1)
├── channels/
│   ├── channels_100_verified.json                # 142 kênh sau rà soát (135 active + 7 quarantine; đã bỏ 3)
│   └── CHANNELS_100_REPORT.md                    # Bảng thống kê 12 nhóm kênh
├── scripts/
│   ├── fetch_batch.py                            # Script thử nghiệm lô 20 video đầu tiên
│   ├── discover_100_channels.py                  # Dựng & xác thực danh sách >100 kênh
│   ├── pull_videos_batch.py                      # Script kéo hàng loạt Đợt 1 & Đợt 2
│   ├── pull_isolated_test.py                     # Kéo riêng 64 video Vault A cách ly
│   ├── stance_vi.py                              # Bộ phân loại thái độ & mức nhiệt tiếng Việt (v1 & v2)
│   ├── build_dataset_preview.py                  # Dựng tập v1 -> v4
│   ├── build_dataset_v5.py                       # Dựng tập sạch v5 (chuẩn nhãn v2)
│   ├── audit_pilot.py / audit_batch1*.py / audit_batch2_v4.py / audit_batch2_v5.py
│   ├── train_lfm3_thechaos.py                    # Huấn luyện LFM3-1.7B BF16 LoRA trên RTX 4060
│   ├── eval_thechaos.py                          # [ĐÃ LỖI THỜI] Bộ chấm Eval v1 (nhiễu cao)
│   └── eval_thechaos_v2.py                       # [CHUẨN HIỆN TẠI] Bộ chấm Eval v2 (log-prob tất định)
├── colab/
│   ├── train_qwen35_thechaos.py                  # Huấn luyện Qwen3.5-9B (đã vá VRAM cho T4/L4/A100)
│   ├── blind_predict_colab.py                    # Chạy thử mù video ngoài kho trên Colab
│   ├── blind_prompt_EGPLBoSakkY.json             # Đầu vào đóng băng của phép thử mù EGPLBoSakkY
│   ├── run_colab_qwen9b.sh                       # [CŨ - v4] Đã tạm dừng trước khi chuyển sang v5
│   └── run_colab_qwen9b_v5.sh                    # [ĐANG CHẠY] Kịch bản trọn gói train + eval v2 + thử mù + tắt VM
└── reports/
    ├── PROVENANCE_CARD.md                        # Thẻ nguồn gốc & chứng nhận 0% Gemini (cập nhật tới v5)
    ├── data-research-v1.md                       # Nghiên cứu nguồn & lô thử 20 video
    ├── PILOT_AUDIT_REPORT.md                     # Báo cáo chặn lô Pilot 39 video (lỗi lặp VTT 98,7%)
    ├── BATCH1_AUDIT_REPORT.md / BATCH1_HANDOFF.md / BATCH1_HANDOFF_V2.md
    ├── BATCH2_HANDOFF_V4.md / BATCH2_HANDOFF_V5.md
    ├── eval_lfm3_r1_1600.json / eval_lfm3_r2_v3_6000.json / eval_lfm3_r3_v4.json
    ├── EVAL_AUDIT_REPORT.md                      # Báo cáo kiểm toán 6 nguồn nhiễu Eval v1 (Doctor - Data)
    ├── FROZEN_EVAL_V2_BENCHMARK.json             # [ĐÓNG BĂNG] 108 video + 24 cặp Vault C + q65=161.738
    └── eval_v2_fair_comparison_r1_r3.json        # Bảng chấm công bằng Eval v2 (Base vs R1 vs R3)

/run/media/tuankiet/DATA/TheChaos/                # Kho dữ liệu nặng & checkpoint trên ổ rời FAT32
├── raw/                                          # 1.655 file JSON gốc bất biến (131 kênh)
├── isolated_test_vault/                          # 64 video Vault A + MANIFEST_SHA256 + LOCKED_VIDEO_IDS + LOCKED_CHANNEL_SPLITS
├── clean/                                        # splits_v2/, splits_v3/, splits_v4/, splits_v5/ + file gộp từng đời
├── models/
│   ├── lfm3_1.7b_r1_1600/                        # Adapter Mẫu 1 (Vòng 1)
│   ├── lfm3_1.7b_r2_v3_6000/                     # Adapter Mẫu 2 (Vòng 2)
│   ├── lfm3_1.7b_r3_v4/                          # Adapter Mẫu 3 (Vòng 3)
│   └── qwen35_9b_v5/                             # Đích tải adapter Qwen3.5-9B (đang train trên Colab)
└── logs/                                         # Toàn bộ log kéo, train, eval và file trạng thái colab_qwen9b_v5.log
```

---

## 4. Dòng thời gian tổng quan (15–16/12/2026)

Toàn bộ quá trình từ lúc nảy ra ý tưởng tới khi chạy bản `Qwen3.5-9B (v5)` diễn ra liên tục trong **~14 giờ đồng hồ** (từ trưa 15/12 tới rạng sáng 16/12/2026), trải qua **5 đời dữ liệu**, **2 thế hệ bộ đo** và **4 phiên huấn luyện**:

```mermaid
flowchart TD
    T0["15/12 12:47 — Nảy ý tưởng TheChaos & lên PLAN.md"] --> T1["15:04–15:14 — Lô thử 20 video (5 kênh, 436 cmt)"]
    T1 --> T2["17:07–17:49 — SPEC v1.0, 145->135 kênh, Pilot 39 video"]
    T2 -->|Doctor-Data CHẶN: lặp VTT 98,7%| T3["17:53–18:52 — Kéo Đợt 1 (738 raw) -> dựng v1 (8.907 mẫu)"]
    T3 -->|Doctor-Data TẠM CHẶN: thiếu silence/thread| T4["19:04–19:14 — Khóa Vault A (64 video) & dựng v2 (9.403 mẫu)"]
    T4 --> R1["19:15–19:46 — Train LFM3 R1 (1.600 mẫu) & Eval v1: 51,23%"]
    R1 --> T5["19:48–19:51 — Dựng v3 (8.985 mẫu) + thêm header_weight=3.0"]
    T5 --> R2["20:24–21:35 — Train LFM3 R2 (6.000 mẫu) & Eval v1: 52,14%"]
    R2 -->|Lộ lỗi shortcut thẻ MỞ ĐẦU: Vault C tụt 33,3%| T6["22:24–22:57 — Kéo Đợt 2 (1.655 raw) -> dựng v4 (9.237 mẫu)"]
    T6 --> R3["22:58–00:29 — Train LFM3 R3 (8.173 mẫu) & Eval v1: 52,31%"]
    R3 --> AUD["16/12 00:40–00:50 — Echidna phản biện -> Doctor-Data kiểm toán Eval v1"]
    AUD -->|Dừng sớm phiên 9B v4| EV2["00:56–01:21 — Xây Eval v2 đóng băng & chấm lại Base vs R1 vs R3"]
    EV2 --> BLIND["01:25–01:28 — Thử mù EGPLBoSakkY -> Lộ trần 1.7B & lệch nóng v4"]
    BLIND --> V5["01:33–01:39 — Doctor-Data dựng tập sạch v5 (9.351 mẫu, nhãn v2)"]
    V5 --> OOM["01:45–01:50 — Chạy Qwen3.5-9B T4 -> OOM do ép FP32"]
    OOM -->|Vá VRAM: 15GB+ -> 8,37GB| Q9B["02:03–hiện tại — Qwen3.5-9B v5 đang chạy êm trên Colab T4 (step 50/519)"]
```

---

## 5. Tiến hóa Dữ liệu qua 5 thế hệ (`Pilot -> v1 -> v2 -> v3 -> v4 -> v5`)

### 5.1 Cơ cấu nguồn 12 nhóm kênh
Danh sách kênh được duyệt qua 2 giai đoạn từ `145` kênh xuống còn **`135` kênh `active`** (loại `3` kênh: `OneTV`, `HH VietSub`, `Z Top Movies`; cách ly `7` kênh có dấu hiệu AI-slop/không phù hợp):
- **6 hệ sinh thái nội dung ưu tiên:** `he_sinh_thai_dam_dao` (12), `he_sinh_thai_khon_nhu_cho` (10), `he_sinh_thai_phe_vien_tuong` (11), `kien_thuc_dai_vfact` (13), `phe_game_lore` (11), `phe_phim_dien_anh` (9).
- **5 nhóm kể chuyện mở rộng:** `lich_su_dia_chinh_tri` (12), `bi_an_trinh_tham_kinh_di` (13), `tam_ly_xa_hoi_podcast` (13), `cong_nghe_ai_khoa_hoc` (9), `kinh_te_tai_chinh_the_thao` (12).
- **1 nhóm ngành hàng kể chuyện (`industry_story`):** `nganh_hang_storytelling` (17).

*(Tổng 142 kênh trong `channels_100_verified.json` = 135 active + 7 quarantine; sau khi lọc video lỗi/rỗng/nguội giả, `v4` có 131 kênh và `v5` có 130 kênh.)*

### 5.2 Bảng tiến hóa 5 phiên bản dữ liệu

| Phiên bản | Kho `raw` / Video dùng | Tổng mẫu (`train/val/test`) | Silence (train) | Thread (train) | Phân bố nhiệt toàn tập (`nguoi / thuong / tranh_cai / viral`) | Thay đổi kỹ thuật chính & Trạng thái kiểm định |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Lô thử 20** | 20 video / 5 kênh | 436 cmt thô | — | 0 | — | Khảo sát `yt-dlp`. Phát hiện VTV24 tắt cmt, thiếu replies, rác `&gt;&gt;`. |
| **Pilot** | 39 video / 20 kênh | 1.079 preview | 0,6% | 2,2% | `3,1% / 14,8% / 24,4% / 57,7%` | **BỊ CHẶN:** `98,7%` lặp VTT cuộn (`dup5 > 0,2`), chưa split, lộ PII & AI-slop, Whisper `medium` sai nặng trên 1 clip. |
| **`v1`** | 738 raw / 735 video | 8.907 (`6.875 / 864 / 1.168`) | 3,43% (`3,05%` all) | 10,46% | `11,7% / 28,5% / 30,5% / 29,2%` | **TẠM CHẶN:** Hết lặp VTT cuộn, 0 rò rỉ split, 0 PII. Còn thiếu tỷ lệ silence/thread, 104 thread vỡ dòng, 1 mẫu `1.061` token, 52 mẫu chồng cửa sổ `±45s`. |
| **`v2`** | 738 raw / 737 video | 9.403 (`7.958* / 751 / 694`) | **9,39%** (lặp 3x) | 12,96% | `16,4% / 27,0% / 28,9% / 27,7%` | **ĐẠT (Train R1):** Khóa Vault A (64 video), chia kênh `114/8/9`, gộp dòng `↳`, chặn chồng VTT, `--max-words 430`. (`*7.460` unique + `498` upsampled). |
| **`v3`** | 738 raw / 737 video | 8.985 (`7.588* / 733 / 664`) | **10,64%** (lặp 3x) | 13,13% | `13,3% / 29,9% / 26,8% / 30,0%` | **Dùng cho R2:** Siết cap/video, mở rộng mẫu silence lên `296` unique (`807` dòng train). Vẫn giữ thẻ `[MỞ ĐẦU]/[ĐOẠN GIỮA]/[ĐOẠN KẾT]`. |
| **`v4`** | **1.655 raw** / 1.646 video | 9.237 (`8.173 / 763 / 301`) | **7,54%** (0% lặp) | **28,55%** | `16,5% / 26,7% / 31,2% / 25,6%` *(nóng 56,8%)* | **ĐẠT (Train R3):** Kéo thêm `917` video Đợt 2, khóa `LOCKED_CHANNEL_SPLITS.json`, bỏ lặp nhân tạo, `--max-per-video 8`, `--max-words 380`, **xóa thẻ `[MỞ ĐẦU]` thay bằng `...`**. |
| **`v5`** | **1.655 raw** / 1.615 video | **9.351** (`8.292 / 756 / 303`) | **6,19%** (0% lặp) | **28,62%** | **`11,7% / 46,1% / 14,0% / 28,2%`** *(nóng 42,2%)* | **ĐẠT (Train Qwen3.5-9B):** Dựng lại CPU-only trên raw cũ với nhãn sạch v2 (`q65=161.738`), bỏ `31` video nguội mới đăng `>20261208`, bỏ `2.183` câu đơn cụt (`<12` ký tự / `<3` từ), trần khen sáo rỗng `0,068%`, `0` mẫu vượt 1.024 token Qwen (`max=1.006`). |

---

## 6. Cuộc khủng hoảng đo lường: Từ Eval v1 sang Eval v2

Đây là **bước ngoặt quan trọng nhất về mặt phương pháp luận** của đồ án.

### 6.1 Chuyện gì đã xảy ra ở Eval v1?
Sau 3 vòng huấn luyện `LFM3-1.7B`, điểm tổng hợp (`Composite`) trên `eval_thechaos.py` (Eval v1) gần như giậm chân tại chỗ:
- **R1:** `51,23%` (`N=45`) → **R2:** `52,14%` (`N=60`) → **R3:** `52,31%` (`N=60`), chỉ nhích **`+1,08` điểm**.

Nhìn bảng điểm phẳng lỳ này, chủ dự án thấy nghi ngờ giống đoán bừa và **Echidna** gửi câu hỏi phản biện trực tiếp sang Doctor; ngay sau đó **Doctor - Data** chạy kiểm toán độc lập trên CPU ([EVAL_AUDIT_REPORT.md](file:///home/tuankiet/OpenBot/Shared/thechaos/reports/EVAL_AUDIT_REPORT.md)) và phanh phui **6 nguồn nhiễu chí mạng** trong Eval v1:
1. **Đo phân loại 4 nhãn bằng lấy mẫu ngẫu nhiên `K=10` (`T=0.85`):** Khiến `15/60` video (`25%`) bị hòa phiếu và phá hòa cứng theo thứ tự chữ cái (`nguoi > thuong > tranh_cai > viral`). Chỉ đổi hạt giống ngẫu nhiên trên *cùng một model R3* đã làm điểm Composite dao động **`±2,77` điểm**, `HeatExact` dao động **`±8,34` điểm** và `ColdScore` dao động **`±10,53` điểm**.
2. **Bỏ phí 48% kho test cách ly:** Chỉ chấm `40/64` video Vault A và `20/52` video Vault B (`N=60`, sai số 95% CI lên tới **`±6,09` điểm**).
3. **Công thức `brier_skill` sai chuẩn:** Viết `1 - BS` thay vì `1 - BS / BS_ref`, khiến một mô hình **đoán bừa đều `25/25/25/25`** tự nhận **`62,5%` CalScore** và **`49,60%` Composite** (chỉ kém R3 `2,71` điểm!).
4. **Lệch phân bố giữa tập train và đề chấm:** Ép `31,7%` video nguội kèm công thức gán `p_silent` cứng đẩy đáp án `khong_phan_hoi` lên `25,6%` — gấp **`3,4` lần** tập train (`7,5%`).
5. **Regex `stance_vi.py` dán nhầm cảm xúc cốt truyện thành tiêu cực/cà khịa:** Các từ như `tội nghiệp`, `khổ thân`, `nguy hiểm`, `lừa đảo`, `k nhảm` làm hơn nửa mẫu soi tay bị lật sai sang `tieu_cuc_ca_khia`, kéo theo lật sai nhãn video từ `thuong` thành `tranh_cai`. Cộng thêm 4 video Vault A mới đăng `12–14/12/2026` bị gán oan là `nguoi`.
6. **Đề thi trôi theo từng đợt cào + Vault C quá nhỏ:** `q65` trượt `276.529` (R1) → `216.155` (R2) → `171.049` (R3) khiến đáp án của chính cùng 1 video tự thay đổi giữa các vòng; Vault C chỉ có `6` cặp nên mô hình mù vẫn có `3,9%–6,2%` xác suất ăn may vượt cổng.

### 6.2 Thiết kế Eval v2 đóng băng (`eval_thechaos_v2.py` + `FROZEN_EVAL_V2_BENCHMARK.json`)
Toàn bộ 6 lỗ hổng trên đã được bịt kín vào rạng sáng `16/12/2026`:
- **Đọc log-prob tất định (0% nhiễu seed)** cho phân bố 4 mức nhiệt và toàn bộ **24 cặp Vault C** (tăng gấp 4 lần).
- **Chấm đủ 100% kho hợp lệ (`108` video):** `59` Vault A + `49` Vault B (`36` video nguội), đã loại các video nguội mới đăng sau `20261208`.
- **Khóa vĩnh viễn ngưỡng `q65_train_only = 161.738,0`** (chỉ tính trên kênh train) vào tệp JSON đóng băng.
- **Tách riêng `stance_sim` trên `61` video giàu bình luận (`>= 12` bình luận sạch)** với `K=20` lượt sinh, dùng bộ lọc thái độ v2 (tách từ đồng cảm cốt truyện và kiểm tra phủ định `k/ko/không`).
- **Dùng thước đo chuẩn:** `Macro-F1`, `Brier Skill Score (BSS)` chuẩn `0%` tại đoán bừa đều, và **`Cold AUROC`** (`50%` = tung đồng xu) độc lập ngưỡng cắt.

---

## 7. Tiến hóa của Mô hình qua 4 phiên huấn luyện

### 7.1 Bảng cấu hình & Nhật ký hội tụ

| Phiên bản | Model nền & Phần cứng | Tập dữ liệu | Siêu tham số lõi | Thời gian / Peak VRAM | `init_val_loss` → `best_val_loss` | Ghi chú hiện trạng |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **Mẫu 1 (`R1`)** | `LFM3-1.7B` (RTX 4060, BF16 LoRA) | `splits_v2` (cắt `1.600` mẫu) | `r=16, α=32, lr=2e-4, seq=1152` (`16,47M` params) | `18,1 phút` / `4,34 GB` | `4,5613 → 3,3480` | **Sụp nhãn nặng** (đoán `tranh_cai` 96,3%). |
| **Mẫu 2 (`R2`)** | `LFM3-1.7B` (RTX 4060, BF16 LoRA) | `splits_v3` (`6.000` mẫu) | `r=32, α=64, lr=1.8e-4, seq=1024, header_w=3.0` (`32,94M` params) | `65,9 phút` / `4,48 GB` | `4,6987 → 3,2010` | **Lỗi shortcut thẻ `[MỞ ĐẦU]`** + phán nguội tràn lan (`47,6%` trên video thường). |
| **Mẫu 3 (`R3`)** | `LFM3-1.7B` (RTX 4060, BF16 LoRA) | `splits_v4` (`8.173` mẫu full) | `r=16, α=32, lr=1.2e-4, drop=0.10, wd=0.05, seq=1200, header_w=1.5, balanced_loss, ls=0.05` | `85,1 phút` / `4,36 GB` | `4,6076 → 3,2216` | **Mốc tốt nhất của 1.7B.** Hết sụp nhãn, học được tín hiệu thật nhưng còn lệch nóng `v4` & đụng trần đọc hiểu 1.7B. |
| **Phiên 4 (`9B-v5`)** | `Qwen/Qwen3.5-9B` (Colab Pro T4 High-RAM, 4-bit QLoRA FP16; chấm local RTX 4060 8 GB) | `splits_v5` (`8.292` mẫu full) | `r=16, α=32, lr=1e-4, drop=0.10, wd=0.05, seq=1152, header_w=1.5, balanced_loss, ls=0.05`, `AdamW8bit`, `visual` đẩy CPU (`40,11M` params) | `519/519` steps (`~56s/step` T4) / **`8,43 GB`** (train), **`6,27 GB`** (eval 4060) | `3,5342 → 2,7764` *(best step 500; final step 519 = `2,7780`)* | **ĐÃ CHỐT PHÁT HÀNH (Mô hình "khí quyển").** Thắng áp đảo `1.7B` trên Eval v2 và 2 bài thử mù; đã sao lưu Drive & cài đủ 2 nhân tăng tốc local. |

### 7.2 Kết quả đối đầu công bằng trên bộ đề đóng băng Eval v2 (`108` video + `24` cặp Vault C)

*(Số liệu trích trực tiếp từ [eval_v2_fair_comparison_r1_r3.json](file:///home/tuankiet/OpenBot/Shared/thechaos/reports/eval_v2_fair_comparison_r1_r3.json) và [eval_v2_qwen35_9b_v5.json](file:///home/tuankiet/OpenBot/Shared/thechaos/reports/eval_v2_qwen35_9b_v5.json).)*

| Mô hình / Mốc so sánh | Heat Macro-F1 (%) | Brier Score (↓ tốt) | BSS vs Đoán bừa (%) | Cold AUROC Toàn tập (%) | Cold AUROC Vault B — Kênh lạ (%) | False Conf (%) | Vault C 24 cặp (%) | Đúng khuôn (%) | Stance Sim 61 video (%) | Đa dạng (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Đoán bừa đều (25%)** | 12,50 | 0,3750 | 0,00 | 50,00 | 50,00 | 0,00 | 0,00 | 100,00 | 56,20 | 0,00 |
| **Tỷ lệ tĩnh tập `v4`** | 5,37 | 0,3936 | -4,96 | 50,00 | 50,00 | 0,00 | 0,00 | 100,00 | 80,46 | 0,00 |
| **LFM3-1.7B Gốc (chưa train)** | 22,90 | 0,5711 | -52,30 | 47,99 | 75,29 | 9,26 | 87,50 | **0,00** | 79,61 | 87,32 |
| **Mẫu 1 (`R1`, 1.600 mẫu)** | **5,56** | 0,4308 | -14,88 | 57,41 | 61,37 | 0,00 | **8,33** | 100,00 | 83,56 | 97,23 |
| **Mẫu 3 (`R3`, 8.173 mẫu `v4`)** | 26,23 | 0,3823 | -1,95 *(B: +7,24)* | 69,33 | 83,92 | **0,93** | 95,83 | **100,00** | 79,23 | 96,55 |
| **Qwen3.5-9B (`v5`, step 500)** | **45,56** | **0,2964** | **+20,95** *(B: **+26,96**)* | **78,82** | **91,57** | **0,93** *(B: **0,00**)* | **100,00** *(24/24)* | **100,00** | 78,65 | 96,51 |

### 7.3 Giải mã 4 phát hiện then chốt từ bảng Eval v2
1. **Eval v2 lật tẩy hoàn toàn Mẫu 1:** Ở Eval v1, Mẫu 1 nhìn có vẻ ngang ngửa Mẫu 3 (`51,23%` vs `52,31%`), nhưng khi đo bằng log-prob tất định mới lộ ra Mẫu 1 bị **sụp nhãn hoàn toàn** (`96,3%` đoán `tranh_cai`, `0%` `nguoi`, `0%` `thuong`, Vault C rớt còn `8,33%`).
2. **Mẫu 3 học được tín hiệu thật, không học vẹt tên kênh:** Trên **Vault B (49 video từ 9 kênh hoàn toàn chưa từng xuất hiện trong tập train)**, Mẫu 3 đạt `Cold AUROC = 83,92%`, `Heat Macro-F1 = 35,96%`, `BSS vs đoán bừa = +7,24%` và `0,00%` tự tin sai nguy hiểm — vượt xa cả mốc đoán bừa lẫn bản gốc `LFM3` (`0%` đúng khuôn, `Brier = 0,5711` quá tự tin sai).
3. **Điểm trừ duy nhất kéo `BSS` toàn tập của Mẫu 3 xuống `-1,95%` là thiên kiến nóng từ tập `v4`:** Phân bố đoán của Mẫu 3 là `12,0% nguoi / 17,6% thuong / 33,3% tranh_cai / 37,0% viral` (`70,3%` nóng) so với thực tế đề sạch v2 là `33,3% / 39,8% / 12,0% / 14,8%` (`26,8%` nóng).
4. **Bước nhảy quyết định ở `Qwen3.5-9B (v5)`:** Kết hợp nhãn sạch `v5` và não `9B` đã phá vỡ hoàn toàn trần của `1.7B`:
   - `heat_exact` nhảy từ **`25,93%` → `56,48%`** (hơn gấp đôi), `heat_within1` đạt **`87,04%`**, `BSS vs uniform` lật từ âm sang **`+20,95%`** (`BSS vs prior = +14,57%`).
   - Trên **Vault B (kênh hoàn toàn lạ)**, `Cold AUROC` chạm **`91,57%`**, `heat_exact = 61,22%`, `false_conf = 0,00%`, và **Vault C đạt tuyệt đối `24/24` (`100%`)** (`mean_debate_delta = +0,377`, `mean_cold_delta = +0,519`).
   - Thiên hướng duy nhất còn lại là sự dè dặt ở nhãn `tranh_cai` (`4,6%` dự đoán vs `12,0%` thực tế; đẩy sang `thuong` `62,0%`), nên khi nối vào tầng Decision Model cần dùng **trọn vector xác suất 4 số `p_heat`** thay vì chỉ lấy `argmax`.

---

## 8. Phép thử mù thực chiến (`EGPLBoSakkY`) & Trần trí tuệ của 1.7B

Sau khi xem số liệu máy bench Eval v2, chủ dự án tự chọn ngẫu nhiên 1 video Shorts mới tinh ngoài toàn bộ kho dữ liệu để chấm trực tiếp bằng mắt thường:
- **Video:** `https://www.youtube.com/shorts/EGPLBoSakkY` (*"Anh bạn này đã hãm hại internet như thế nào?"*, kênh **Đàm Đạo Culture**, `74s`, đăng `15/12/2026`).
- **Điều kiện thử mù 100%:** Cả video lẫn kênh đều chưa từng tồn tại trong `raw/train/val/test`, mô hình tuyệt đối không thấy lượt xem hay bình luận thật.

### Kết quả của Mẫu 3 (`LFM3-1.7B r3_v4`)
- **Xác suất mức nhiệt (log-prob tất định):** `viral 48,03%` · `thuong 30,76%` · `tranh_cai 14,75%` · `nguoi 6,46%` (tổng có tương tác = `78,79%`). Khi đổi nhãn nhóm kênh sang `tong_hop`, xác suất `viral` chỉ dịch `1%` (`48,03% -> 47,04%`), xác nhận mô hình đọc kịch bản chứ không ăn gian theo tên nhóm. Dù tiêu đề chứa chữ *"hãm hại"*, mô hình không bị lừa thành drama (`tranh_cai` chỉ `14,75%`, `0/20` câu toxic).
- **Nhưng khi mở trọn 20 bình luận sinh ra (`K=20`), trần 1.7B lộ ra không thể chối cãi:**
  - Chỉ **4/20 câu** (`#2`, `#4`, `#8`, `#17`) bám trúng nhân vật `Devy` và trò đùa cuối clip (câu tốt nhất: *"Vậy anh em ko có phải là Devy không ?"*).
  - Khoảng **10/20 câu** bị trượt ngữ cảnh hoặc ngọng nghĩa tiếng Việt (tự bịa bắn súng, tưởng phim kinh dị, giảng đạo lừa đảo nơi công sở, viết câu vô nghĩa như *"con nén nào mà"*, *"Tày làm gì vậy?"*, *"Nhìn anh gân chúc anh sướng"*).
  - Cả **5/5** lượt gắn `[MUC_NHIET: tranh_cai]` lại sinh câu khen vui (*"Hay quá, cảm ơn anh ạ"*, *"Devy quá hay"*).
  - Một phần nhiễu đến từ phụ đề tự động YouTube nghe sai tên riêng (`Davie504 -> Devy`, `AnimeBassMe -> Anime B`, `bassist -> basit`, `Aizen -> Ien`), mà não `1.7B` quá mỏng tri thức văn hóa mạng nên không tự sửa ngữ cảnh nổi.

**Kết luận chiến lược từ bài thử mù 1.7B:** Hướng dự đoán **mức nhiệt & thái độ tổng quan** có tín hiệu thật và đáng đi tiếp, nhưng **1.7B không đủ tầm** để giữ mạch thái độ sạch. Từ đây dự án chính thức quyết định: **làm sạch nhãn sang `v5` và lên đời `Qwen3.5-9B` trên Colab Pro**, đồng thời giữ nguyên đầu vào `blind_prompt_EGPLBoSakkY.json` để chấm đối đầu 1-1.

### Kết quả đối đầu của `Qwen3.5-9B (v5)` trên 2 bài thử mù thực chiến (16/12/2026)

1. **Bài thử mù #1 — `EGPLBoSakkY` (*"Anh bạn này đã hãm hại internet như thế nào?"*, Đàm Đạo Culture):**
   - **Xác suất log-prob:** `thuong 43,34%` · `viral 37,51%` · `nguoi 9,97%` · `tranh_cai 9,18%` (đổi cụm kênh sang `tong_hop` vẫn giữ `viral 40,01%` + `thuong 36,31%`).
   - **20 lượt sinh (`0` slop, `0` loop, `5` chuỗi đối đáp `↳`):** Dù không có kiến thức lịch sử internet về `Davie504`, model không bị chữ *"hãm hại"* đánh lừa sang giọng phẫn nộ mà bắt trọn khí quyển **cà khịa vui, tò mò, hoài niệm tuổi thơ internet** (*"Nhớ lại cái kí ức tuổi thơ 😂😂 -> Mày 80 hay 70 á"*, *"6 năm rồi mà vẫn còn nhớ😅"*, *"Cái kết có hậu à ?😂 -> Nó sẽ ko bao giờ có hậu đâu"*).
   - **Đột phá nhận thức từ bài test này:** Chủ dự án chính thức định vị lại `TheChaos Qwen3.5-9B v5` là **mô hình "khí quyển" (Atmosphere Model)** — giá trị lớn nhất không phải giả vờ bình luận đúng kiến thức, mà là **phán đoán gần như chính xác thái độ và khí quyển đám đông từ những mẫu câu hoàn toàn chưa từng gặp**.

2. **Bài thử mù #2 — `YJYHTQ-LRrw` (*"Cuộc thi tìm người RẢNH NHẤT THẾ GIỚI đang diễn ra 🤣🤣#shorts"*, Khôn Như Chó, đăng `16/12/2026` — `0%` trong kho train/eval):**
   - **Dự đoán mù (`log-prob`):** **`viral 39,26%`** · `thuong 29,43%` · `nguoi 29,03%` · **`tranh_cai 2,28%`** (`0/20` lượt sinh rơi vào tranh cãi; câu greedy: *"Cứ tưởng là rảnh mà lại phải làm nhiều việc"*).
   - **Đối chiếu thực tế trên YouTube:** Mới đăng trong ngày đã đạt **`30.066` view**, `826` like, `25` bình luận và **`0` tranh cãi**. Khán giả thật cười đùa độ rảnh (`🐧`, `=))`) và tự hiến kế thêm thử thách (*tách Lego, tách electron, múc nước bằng que tăm*); bản `9B v5` dự đoán đúng cả giọng đùa độ rảnh (`🐧`), cả hành vi hiến kế thử thách (*"tách trứng Kinder"*), lẫn chi tiết `Rubik` ở đoạn cuối clip ([blind_predict_YJYHTQ-LRrw_qwen9b_v5.json](file:///home/tuankiet/OpenBot/Shared/thechaos/reports/blind_predict_YJYHTQ-LRrw_qwen9b_v5.json)).

---

## 9. Nhật ký Thử sai — 7 Vấp ngã lớn & Bài học rút ra

| # | Vấp ngã / Sự cố gặp phải | Nguyên nhân gốc | Cách đã khắc phục | Bài học cho các model sau |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Kênh tắt bình luận bị tưởng là video nguội** (Lô 20 video, VTV24 `4/4` video = 0 cmt) | Chỉ nhìn `comment_count == 0` mà không kiểm tra cờ bật/tắt bình luận. | Lọc loại video khóa bình luận trước khi gắn nhãn `[KHONG_PHAN_HOI]`. | Luôn phân biệt *"không ai thèm nói"* với *"chủ kênh khóa mồm"*. |
| **2** | **98,7% mẫu Pilot bị lặp phụ đề VTT cuộn** (`dup5 > 0,2`) + Whisper `medium` nghe sai nặng | Phụ đề tự động YouTube lặp chồng từng cụm từ khi cuộn dòng; `yt-dlp` giữ nguyên HTML `&gt;&gt;` và tag `[âm nhạc]`. | Viết thuật toán gộp đuôi–đầu lũy tích, giải mã `html.unescape`, xóa audio cue, chặn chồng cửa sổ `±45s` với hook, bỏ hẳn file Whisper chất lượng thấp. | Kiểm định `dup5` tự động trước khi tin bất kỳ transcript VTT nào. |
| **3** | **Mẫu 2 (`R2`) dính lỗi shortcut thẻ `[MỞ ĐẦU]` làm Vault C tụt xuống `33,3%`** | Train cắt `430` từ kèm thẻ `[MỞ ĐẦU]/[ĐOẠN GIỮA]/[ĐOẠN KẾT]`, nhưng bài đo cắt `340` từ và kịch bản ngắn Vault C không có thẻ `[MỞ ĐẦU]`, nên model hễ không thấy thẻ là phán `nguoi`. | Đồng bộ cứng `--max-words 380` ở cả train lẫn eval, xóa toàn bộ thẻ cấu trúc giả, thay bằng dấu ngắt tự nhiên `...`. | Pipeline tiền xử lý giữa train và eval phải dùng chung 1 hàm và 1 quy ước tuyệt đối. |
| **4** | **Mẫu 1 sụp nhãn + Mẫu 2 bị `header_weight=3.0` + `3x upsample` đẩy lệch `nguoi`** | Tập 1.600 mẫu quá nhỏ và nhãn chưa cân bằng; sang R2 lại chỉnh tạ quá tay (`header_weight=3.0` cộng hưởng `3x` lặp nhân tạo). | Sang R3 (`v4`): bỏ lặp nhân tạo (`0%`), hạ `header_weight=1.5`, bật `sample_balanced_loss=True` + `label_smoothing=0.05`. | Không bao giờ vừa upsample dữ liệu vừa nhân nặng trọng số loss cùng lúc mà không kiểm tra phân bố dự đoán. |
| **5** | **Bộ đo Eval v1 nhiễu lớn hơn mức cải thiện giữa các vòng** (`±2,77` seed, `±6,09` CI, đoán bừa ăn `49,6%`) | Đếm phiếu `K=10` thay vì log-prob, công thức `brier_skill` sai chuẩn, bỏ phí 48% kho test, `q65` trôi theo từng đợt cào, regex `stance_vi.py` hiểu nhầm cảm xúc cốt truyện. | Đóng băng **Eval v2** (`FROZEN_EVAL_V2_BENCHMARK.json`), chấm log-prob tất định 0% nhiễu, đủ `108` video + `24` cặp Vault C, lọc video nguội `<7` ngày. | Với nhãn phân loại đóng, **luôn đo log-prob tất định** và phải luôn có cột **Đoán bừa** & **Model Gốc** trong cùng bảng. |
| **6** | **Bệnh "đoán nóng quá tay" truyền từ tập `v4` sang Mẫu 3** (`70,3%` đoán nóng vs `26,8%` thực tế) | Nhãn `v4` vẫn dùng regex v1 làm `tranh_cai` phình lên `31,2%` (nóng `56,8%`). | Dựng tập **`v5`** bằng nhãn sạch v2 (hạ nóng về `42,2%`), loại `31` video nguội mới đăng và `2.183` bình luận đơn cụt. | Kiểm tra tương khớp phân bố nhãn `train` với bộ nhãn chuẩn `eval` trước khi train model lớn. |
| **7** | **`Qwen3.5-9B` tràn VRAM (OOM) ngay trước step 1 trên Colab T4 (`14,56 GB`)** | `prepare_model_for_kbit_training` tự ép bảng từ vựng `~248k` token (`embed_tokens`/`lm_head`) và cụm `visual` lên `float32` (+3,79 GiB ngoài dự tính). | Bỏ `prepare_model_for_kbit_training`, giữ `embed`/`lm_head` ở 16-bit, đẩy `model.model.visual` về CPU (`visual_trainable=0`), bật `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`. VRAM giảm từ OOM xuống **`8,37 GB`**. | Với model VLM bảng từ vựng lớn (họ Qwen3.5) train 4-bit QLoRA chỉ học text trên GPU 15–16 GB, **luôn đẩy nhánh `visual` sang CPU và không ép FP32 toàn cục** (đã lưu thành skill `toi-uu-vram-train-qlora`). |
| **8** | **Đứt mạng đúng lúc kéo gói `tar.gz` cuối từ Colab (`151/208 MB`) khiến VM tự tắt trước bước Eval** | Wi-Fi công cộng rớt kết nối giữa pha truyền tệp lớn cuối phiên; `trap cleanup EXIT` tắt VM để khóa Compute Units. | Không mất 1 bước train nào nhờ cơ chế **đồng bộ checkpoint nguyên tử mỗi 100 bước** về SSD; xác minh bản `step 500` đạt đúng kỷ lục `best_val = 2,7764` (`0` NaN/Inf, SHA-256 `9e25bf0dc8b28221`), đóng gói phát hành và chuyển toàn bộ Eval v2 + thử mù về chạy local miễn phí (`0 CU`) trên RTX 4060. | Không bao giờ để checkpoint nằm duy nhất trong `/content` tới cuối phiên Colab (đã lưu thành skill `train-colab-pro-an-toan-san-gpu`). |
| **9** | **Chấm Eval v2 local `108` video mất `~85 phút` do thiếu nhân tăng tốc kiến trúc lai Qwen3.5** | Môi trường `.venv-train` ban đầu thiếu `causal-conv1d` và `flash-linear-attention`, khiến PyTorch chạy nhánh fallback chậm hơn nhiều. | Sau khi chốt xong Eval v2, cài thành công `causal-conv1d==1.7.0`, `flash-linear-attention==0.6.1`, `einops==0.8.2` trên CUDA 13.4 BF16; kiểm thử thực tế trên `YJYHTQ-LRrw` hết sạch cảnh báo fallback và rút thời gian sinh `K=20` xuống **`49,5 giây`**. | Luôn cài sẵn `causal-conv1d` + `flash-linear-attention` trước khi đưa model họ Qwen3.5 vào vòng lặp chạy hàng loạt. |

---

## 10. Sổ tay Bàn giao cho Hệ thống Tự cải tiến & các Agent về sau

### 10.1 Trạng thái chốt hạ tại mốc `17/12/2026 00:20` (giờ VN)
- **Huấn luyện & Tài nguyên Colab:** Hoàn tất `519/519` bước, phát hành mốc tốt nhất **`step 500` (`best_val = 2,7764`)**. Toàn bộ phiên Colab đã tắt sạch (`0,00 CU/giờ`, quỹ còn **`167,16 CU`**).
- **Chạy local sẵn sàng trên RTX 4060 8 GB:** Nạp 4-bit NF4 + BF16 `lm_head` + `EmbedTrenCPU` tốn **`5,56 GB` VRAM** (đỉnh `6,27 GB`), đã cài đủ `causal-conv1d 1.7.0` + `flash-linear-attention 0.6.1` trong `/home/tuankiet/Projects/TuanKiet_memory/TrainModel_Short/.venv-train`.
- **Sao lưu ngoài máy:** Đã đẩy đầy đủ `qwen35_9b_v5_adapter.tar.gz` (`142 MiB`), `eval_v2_qwen35_9b_v5.json` và `blind_predict_EGPLBoSakkY_qwen9b_v5.json` lên thư mục Google Drive riêng tư `TheChaos-checkpoints`.

### 10.2 Tệp nào là Nguồn Sự Thật Hiện Hành (Source of Truth)?

| Hạng mục | Tệp chuẩn hiện tại (Dùng cái này) | Tệp cũ (Chỉ để tra cứu lịch sử, không tái sử dụng) |
| :--- | :--- | :--- |
| **Model Card & Hướng dẫn lắp hệ thống** | `MODEL_CARD_QWEN35_9B_V5.md` | — |
| **Adapter phát hành (step 500)** | `models_backup/qwen35_9b_v5/` (`adapter_model.safetensors`, `qwen35_9b_v5_adapter.tar.gz`) | `models_backup/qwen35_9b_v5/_step400_backup` |
| **Tập huấn luyện mới nhất** | `/run/media/tuankiet/DATA/TheChaos/clean/splits_v5/{train,val,test}.jsonl` | `splits_v2`, `splits_v3`, `splits_v4` |
| **Chứng từ & SHA-256 dữ liệu** | `reports/BATCH2_HANDOFF_V5.md` & `reports/PROVENANCE_CARD.md` | `BATCH1_HANDOFF*.md`, `BATCH2_HANDOFF_V4.md` |
| **Đề thi & Thước đo chuẩn** | `scripts/eval_thechaos_v2.py` + `reports/FROZEN_EVAL_V2_BENCHMARK.json` | `scripts/eval_thechaos.py`, `EVAL_RUBRIC.md` (v1) |
| **Báo cáo Eval v2 chính thức** | `reports/eval_v2_qwen35_9b_v5.json` & `reports/eval_v2_fair_comparison_r1_r3.json` | `eval_lfm3_r1_1600.json`, `eval_lfm3_r2_v3_6000.json`, `eval_lfm3_r3_v4.json` |
| **2 bài thử mù thực chiến** | `reports/blind_predict_EGPLBoSakkY_qwen9b_v5.json` & `reports/blind_predict_YJYHTQ-LRrw_qwen9b_v5.json` | — |
| **Runner suy luận local RTX 4060** | `scripts/run_local_eval_qwen9b_v5.py` | `colab/blind_predict_colab.py` |

### 10.3 Định hướng lắp vào Hệ thống Đăng bài Tự cải tiến (Next Phase)
1. **Nằm trong vòng lặp so sánh kịch bản A/B liên tục (không phải cổng chấm một lần sau khi viết xong):** Ngay sau khi Planner Agent có bản nháp kịch bản, **mô hình "khí quyển" (`TheChaos Qwen3.5-9B v5`)** tạo điểm so sánh A/B liên tục (từ vector 4 xác suất `p_heat`, `entropy`, tỷ lệ im lặng `[KHONG_PHAN_HOI]` và phổ thái độ) rồi trả ngược phản hồi ngay cho Planner sửa và sinh biến thể tiếp cho tới khi kịch bản bám đúng hướng chiến lược.
2. **Hiệu chuẩn bằng số liệu A/B thực tế:** Đối chiếu điểm so sánh A/B nội bộ từ mô hình "khí quyển" với kết quả thật sau 24–48h đăng bài (reach, giữ chân, tương tác, CTR) để hiệu chuẩn trọng số chọn kịch bản thắng cuộc.
3. **Vòng lặp tự cải tiến qua cập nhật Skill:** Mọi bài học từ các vòng đấu A/B và chênh lệch giữa dự đoán khí quyển với thực tế sẽ được chưng cất để cập nhật trực tiếp kho skill của Planner Agent, đồng thời tích lũy thành dữ liệu tinh chỉnh cho các đời TheChaos tiếp theo.
