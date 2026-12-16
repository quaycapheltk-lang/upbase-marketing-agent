# Upbase Marketing Strategy Agent

Dự án xây dựng hệ thống **AI Agent tự động lập kế hoạch, đo khí quyển nội dung, tùy biến mẫu ảnh, đăng bài và tự cải tiến** dựa trên chiến lược marketing tổng thể.

> **Trạng thái:** `v0.2` — Đã hoàn tất kiến trúc tổng thể và tích hợp bộ hồ sơ **mô hình "khí quyển" (`TheChaos Qwen3.5-9B v5`)** phục vụ vòng lặp chấm trước khi đăng, đánh giá A/B và tự cập nhật skill.

---

## 1. Mục tiêu
Thay vì chỉ dùng automation thụ động (đọc từng dòng có sẵn từ Google Sheet để đăng), hệ thống hướng tới mô hình **Agent chủ động và tự cải tiến theo chiến lược**:
- Hiểu mục tiêu chiến dịch (nhận diện, bán hàng, tệp khách, tần suất).
- Tự đề xuất nhiều biến thể kịch bản/caption và đưa ngay vào **vòng lặp so sánh A/B liên tục với mô hình "khí quyển" (`TheChaos Qwen3.5-9B v5`)** để tinh chỉnh liên tục cho tới khi khớp hướng chiến lược, thay vì viết xong một mạch rồi mới chấm.
- Tự động chỉnh sửa/biến thể mẫu ảnh phù hợp từng bài đăng sau khi đã chốt kịch bản thắng cuộc.
- Giữ chốt chặn an toàn **Human-in-the-loop** (duyệt trước khi đăng) và vòng lặp đọc lại số liệu thực tế sau 24–48h để **tự cập nhật skill** và hiệu chuẩn cách so sánh A/B.

---

## 2. Sơ đồ kiến trúc hệ thống tự cải tiến

```mermaid
flowchart TD
    S["1. Chiến lược & Kho Skill\n(Mục tiêu, tệp khách, bộ nhận diện, skill đã học)"] --> P["2. Planner Agent\n(Sinh biến thể kịch bản / caption A vs B)"]
    P --> ATM["3. Mô hình 'Khí quyển' (TheChaos Qwen3.5-9B v5)\n(Tạo điểm so sánh A/B liên tục: p_heat, entropy, thái độ)"]
    ATM -- "Chưa đạt hướng chiến lược:\nphản hồi điểm yếu để sửa & đấu A/B tiếp" --> P
    ATM -- "Chốt kịch bản thắng cuộc" --> E["4. Creative / Image-Edit Agent\n(Tự edit mẫu ảnh, thêm text/CTA, tạo biến thể)"]
    A["Kho tài nguyên gốc\n(Ảnh sản phẩm thật, template, video 1080p)"] --> E
    E --> Q["5. Hàng đợi duyệt (Google Sheet / DB)\nTrạng thái: Nháp + nhật ký đấu A/B khí quyển"]
    Q --> H{"6. Mentor / Người duyệt\nChuyển sang Đã duyệt?"}
    H -- "Chưa duyệt" --> Q
    H -- "Đã duyệt & Đến giờ" --> PUB["7. Publisher Agent\n(Đăng lên Fanpage / Kênh)"]
    PUB -- "Thành công" --> OK["Cập nhật: Đã đăng + Link bài"]
    PUB -- "Lỗi" --> ERR["Cập nhật: Lỗi + Ghi lý do & Cảnh báo"]
    OK --> AN["8. Analytics & A/B Thực tế\n(Đọc Reach, Tương tác sau 24-48h)"]
    AN -- "Cập nhật Skill & hiệu chuẩn bộ chấm A/B" --> S
```

---

## 3. Mô hình "Khí quyển" (`TheChaos Qwen3.5-9B v5`)

Mô hình local chạy trên **RTX 4060 8 GB VRAM** (`5,56 GB` khi nạp, đỉnh `6,27 GB`, đã có `causal-conv1d` + `flash-linear-attention`), nằm ngay trong **vòng lặp tạo và so sánh kịch bản A/B liên tục** để ép kịch bản tự cải thiện theo đúng hướng chiến lược trước khi bước sang khâu dựng hình/duyệt:
- **Eval v2 (`108` video + `24` cặp đối chứng):** `heat_exact = 56,48%`, `heat_within1 = 87,04%`, `Cold AUROC = 78,82%` (riêng kênh lạ Vault B: **`91,57%`**), `Vault C = 24/24 (100%)`.
- **Tài liệu chi tiết:**
  - [Model Card & Hướng dẫn tích hợp Python](docs/thechaos/MODEL_CARD_QWEN35_9B_V5.md)
  - [Hồ sơ Đồ án TheChaos (Project Chronicle)](docs/thechaos/PROJECT_CHRONICLE.md)
  - [Đặc tả kỹ thuật gốc (SPEC-THECHAOS)](docs/thechaos/SPEC-THECHAOS.md)

---

## 4. Bài toán Agent tự edit mẫu ảnh (Image-Edit Agent)

Một trong những hướng mở rộng trọng tâm của hệ thống là cho phép Agent **tự động chỉnh sửa và biến thể mẫu ảnh** thay vì dùng mãi ảnh tĩnh có sẵn:

| Khía cạnh | Đánh giá |
|---|---|
| **Chi phí giai đoạn đầu** | Cao hơn luồng đăng thuần túy: tốn công chuẩn hóa bộ nhận diện (logo, font, vị trí sản phẩm), chi phí API/GPU cho việc chỉnh sửa ảnh và thời gian kiểm thử để không làm méo bao bì sản phẩm thật. |
| **Giá trị dài hạn** | Rất linh hoạt: dễ dàng tạo nhiều biến thể hình ảnh cho cùng một sản phẩm (đổi nền, đổi thông điệp, đổi tỷ lệ khung hình theo từng kênh), giảm nhàm chán cho người xem (ad fatigue) và mở rộng quy mô đăng bài nhanh. |

### Lộ trình thử nghiệm đề xuất (2 pha)
1. **Pha 1 - An toàn & Tiết kiệm (Template-based):** Agent giữ nguyên ảnh sản phẩm gốc, tự động ghép vào khung mẫu (template) và thay đổi chữ/tiêu đề/CTA theo từng bài (ít rủi ro sai lệch sản phẩm, chi phí thấp).
2. **Pha 2 - Linh hoạt & Đa dạng (AI Image Editing):** Agent tự động thay bối cảnh, phối lại bố cục hoặc tạo biến thể sáng tạo dựa trên ảnh tham chiếu đã khóa sản phẩm.

---

## 5. Cấu trúc dự án

```text
upbase-marketing-agent/
├── README.md                                  # Tổng quan, sơ đồ hệ thống tự cải tiến & liên kết tài liệu
├── .gitignore                                 # Cấu hình loại trừ file tạm / bí mật
└── docs/
    └── thechaos/
        ├── MODEL_CARD_QWEN35_9B_V5.md         # Model Card & code tích hợp mô hình "khí quyển" trên RTX 4060
        ├── PROJECT_CHRONICLE.md               # Hồ sơ đồ án đầy đủ (dữ liệu v1-v5, Eval v2, 2 bài thử mù, bài học)
        └── SPEC-THECHAOS.md                   # Đặc tả kỹ thuật ban đầu của bài toán TheChaos
```
