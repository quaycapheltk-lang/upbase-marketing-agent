# Upbase Marketing Strategy Agent

Dự án thử nghiệm xây dựng hệ thống **AI Agent tự động lập kế hoạch, tùy biến mẫu ảnh và đăng bài** dựa trên chiến lược marketing tổng thể.

> **Trạng thái:** Khởi tạo dự án trống (v0.1 - Kiến trúc & Sơ đồ ý tưởng).

---

## 1. Mục tiêu
Thay vì chỉ dùng automation thụ động (đọc từng dòng có sẵn từ Google Sheet để đăng), hệ thống hướng tới mô hình **Agent chủ động theo chiến lược**:
- Hiểu mục tiêu chiến dịch (nhận diện, bán hàng, tệp khách, tần suất).
- Tự đề xuất nội dung (caption, góc tiếp cận) và **tự động chỉnh sửa/biến thể mẫu ảnh** phù hợp từng bài đăng.
- Vẫn giữ chốt chặn an toàn **Human-in-the-loop** (duyệt trước khi đăng) và vòng lặp đọc lại số liệu để tối ưu nội dung sau.

---

## 2. Sơ đồ kiến trúc cơ bản

```mermaid
flowchart TD
    S["1. Chiến lược chung\n(Mục tiêu, sản phẩm, tệp khách, tần suất, bộ nhận diện)"] --> P["2. Planner Agent\n(Lập lịch, chọn góc tiếp cận, viết caption)"]
    A["Kho tài nguyên gốc\n(Ảnh sản phẩm thật, template, video 1080p)"] --> E["3. Creative / Image-Edit Agent\n(Tự edit mẫu ảnh, thêm text/CTA, tạo biến thể theo bài)"]
    P --> E
    E --> Q["4. Hàng đợi duyệt (Google Sheet / DB)\nTrạng thái: Nháp"]
    Q --> H{"5. Mentor / Người duyệt\nChuyển sang Đã duyệt?"}
    H -- "Chưa duyệt" --> Q
    H -- "Đã duyệt & Đến giờ" --> PUB["6. Publisher Agent\n(Đăng lên Fanpage / Kênh)"]
    PUB -- "Thành công" --> OK["Cập nhật: Đã đăng + Link bài"]
    PUB -- "Lỗi" --> ERR["Cập nhật: Lỗi + Ghi lý do & Cảnh báo"]
    OK --> AN["7. Analytics Agent\n(Đọc Reach, Tương tác sau 24-48h)"]
    AN --> S
```

---

## 3. Bài toán Agent tự edit mẫu ảnh (Image-Edit Agent)

Một trong những hướng mở rộng trọng tâm của hệ thống là cho phép Agent **tự động chỉnh sửa và biến thể mẫu ảnh** thay vì dùng mãi ảnh tĩnh có sẵn:

| Khía cạnh | Đánh giá |
|---|---|
| **Chi phí giai đoạn đầu** | Cao hơn luồng đăng thuần túy: tốn công chuẩn hóa bộ nhận diện (logo, font, vị trí sản phẩm), chi phí API/GPU cho việc chỉnh sửa ảnh và thời gian kiểm thử để không làm méo bao bì sản phẩm thật. |
| **Giá trị dài hạn** | Rất linh hoạt: dễ dàng tạo nhiều biến thể hình ảnh cho cùng một sản phẩm (đổi nền, đổi thông điệp, đổi tỷ lệ khung hình theo từng kênh), giảm nhàm chán cho người xem (ad fatigue) và mở rộng quy mô đăng bài nhanh. |

### Lộ trình thử nghiệm đề xuất (2 pha)
1. **Pha 1 - An toàn & Tiết kiệm (Template-based):** Agent giữ nguyên ảnh sản phẩm gốc, tự động ghép vào khung mẫu (template) và thay đổi chữ/tiêu đề/CTA theo từng bài (ít rủi ro sai lệch sản phẩm, chi phí thấp).
2. **Pha 2 - Linh hoạt & Đa dạng (AI Image Editing):** Agent tự động thay bối cảnh, phối lại bố cục hoặc tạo biến thể sáng tạo dựa trên ảnh tham chiếu đã khóa sản phẩm.

---

## 4. Cấu trúc dự án dự kiến

```text
upbase-marketing-agent/
├── README.md          # Tài liệu tổng quan & sơ đồ kiến trúc
└── .gitignore         # Cấu hình loại trừ file tạm / bí mật
```
