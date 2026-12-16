# TheChaos Qwen3.5-9B v5 — Mô Hình "Khí Quyển" (Model Card & Tài Liệu Tích Hợp)

> **Tóm tắt nhanh:** `TheChaos Qwen3.5-9B v5` là **mô hình "khí quyển" (Atmosphere Model)** dạng LoRA adapter (`40,1M` tham số, `153 MiB`) trên nền `Qwen/Qwen3.5-9B`, dùng để đo khí quyển phản ứng và thái độ đám đông YouTube Việt Nam từ kịch bản/phụ đề trước khi đăng. Model chạy ổn định trên **RTX 4060 8 GB VRAM** (~`5,56 GB` khi nạp, đỉnh `6,27 GB` khi sinh song song) với đủ 2 nhân tăng tốc `causal-conv1d` + `flash-linear-attention` (`49,5s` cho `K=20` lượt sinh).

---

## 1. Bản chất & Vai trò trong hệ thống

Model này **không** phải mô hình "chỉ báo" cứng nhắc hay chuyên gia kiến thức đi phân tích đúng/sai sự thật. Giá trị cốt lõi của nó là **mô hình "khí quyển" (Atmosphere Model)**: đọc nhịp điệu, cách đặt vấn đề và cấu trúc câu chữ của kịch bản để phán đoán **mức nhiệt tương tác** và **khí quyển thái độ người xem**, kể cả khi kịch bản nhắc tới chủ đề hoặc kênh hoàn toàn mới.

```mermaid
flowchart LR
    A["Biến thể kịch bản A / B\n(từ Planner theo chiến lược)"] --> B["Mô hình 'Khí quyển'\n(TheChaos Qwen3.5-9B v5)"]
    B --> C["Nhánh 1: Log-prob (p_heat + entropy)"]
    B --> D["Nhánh 2: Rollout (K = 10..20 phổ thái độ)"]
    C --> G["Tạo điểm so sánh A/B liên tục\ntheo hướng chiến lược"]
    D --> G
    G -- "Sửa & sinh biến thể tiếp" --> A
    G -- "Chốt kịch bản thắng cuộc" --> H["Dựng hình / Hàng đợi duyệt"]
```

- **Phần đáng tin để đưa vào Decision Model:** Phân phối xác suất mức nhiệt (`p_heat`), độ phân vân (`heat_entropy_bits`), tỷ lệ im lặng (`[KHONG_PHAN_HOI]`), tỷ lệ tạo chuỗi đáp lời (`↳`), và phân bố thái độ qua `K` lượt sinh.
- **Phần nên xem là nhiễu bề mặt:** Danh từ riêng hoặc chi tiết kiến thức nền mà model tự điền vào bình luận khi kịch bản không cung cấp đủ bối cảnh.

---

## 2. Vị trí tệp & Thông tin phát hành

| Hạng mục | Giá trị |
| :--- | :--- |
| **Tên model phát hành** | `TheChaos-Qwen3.5-9B-v5` |
| **Model nền (Base)** | `Qwen/Qwen3.5-9B` (local: `/home/tuankiet/Models/Qwen3.5-9B`) |
| **Thư mục adapter chính thức** | `/home/tuankiet/OpenBot/Shared/thechaos/models_backup/qwen35_9b_v5/` |
| **Trọng số adapter** | `adapter_model.safetensors` (`160.492.456 bytes` / `153 MiB`, SHA-256 prefix `9e25bf0dc8b28221`, `0` NaN/Inf) |
| **Gói nén sao lưu** | `qwen35_9b_v5_adapter.tar.gz` (`148.722.281 bytes` / `142 MiB`, đã đồng bộ lên Drive riêng tư `TheChaos-checkpoints`) |
| **Mốc checkpoint phát hành** | **Step `500`** (`best_val = 2,7764`; train chạy đủ `519/519` bước, `init_val = 3,5342 -> final_val = 2,7780`) |
| **Cấu hình LoRA** | `r = 16`, `lora_alpha = 32`, `lora_dropout = 0.1`, `40.108.032` tham số trên 10 module (`q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj`, `in_proj_qkv`, `in_proj_z`, `out_proj`) |
| **Kho dữ liệu huấn luyện** | `8.292` mẫu (`1.615` video từ `130` kênh YouTube VN, `1 epoch`, batch hiệu dụng `16`) |
| **Script tham chiếu chạy thật** | `/home/tuankiet/OpenBot/Shared/thechaos/scripts/run_local_eval_qwen9b_v5.py` |

---

## 3. Kết quả kiểm định (Eval v2 — Đóng băng 108 video + 24 cặp đối chứng)

Toàn bộ kết quả dưới đây được đo trực tiếp trên **RTX 4060 8 GB** (4-bit NF4 + BF16 `lm_head` + `EmbedTrenCPU`), nguồn: `/home/tuankiet/OpenBot/Shared/thechaos/reports/eval_v2_qwen35_9b_v5.json` và `/home/tuankiet/OpenBot/Shared/thechaos/reports/eval_v2_fair_comparison_r1_r3.json`.

### 3.1. So sánh tổng thể (`108` video Vault A + B và `24` cặp Vault C)

| Chỉ số | Qwen3.5-9B v5 | LFM3-1.7B R3 | Đoán đều (25%) | Tỷ lệ nền (prior) | Ý nghĩa |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Đoán đúng mức nhiệt (`heat_exact`)** | **56,48%** | 25,93% | 33,33% | 12,04% | Tăng hơn gấp đôi so với bản 1.7B |
| **Lệch tối đa 1 bậc (`heat_within1`)** | **87,04%** | 65,74% | 73,15% | 66,67% | Hầu như không đoán trật khung nhiệt |
| **Macro-F1 mức nhiệt** | **45,56%** | 26,23% | 12,50% | 5,37% | Cân bằng tốt hơn trên cả 4 lớp |
| **Brier Skill vs Uniform (`bss_uniform`)** | **+20,95%** | -1,95% | 0,00% | -4,96% | Xác suất đầu ra có giá trị dự báo thực |
| **Brier Skill vs Prior (`bss_prior`)** | **+14,57%** | -10,19% | -8,08% | -13,44% | Vượt xa mẹo đoán theo phân phối nền |
| **Phát hiện video nguội (`cold_auroc`)** | **78,82%** | 69,33% | 50,00% | 50,00% | Tách video dễ flop rất mạnh |
| **Tự tin sai (`false_conf`)** | **0,93%** | 0,93% | 0,00% | 0,00% | Gần như không báo ảo mức tin cậy cao |
| **Đối chứng kịch bản (`Vault C`, 24 cặp)** | **100,0% (24/24)** | 95,83% | 0,00% | 0,00% | `mean_debate_delta = +0,377`, `mean_cold_delta = +0,519` |
| **Tương đồng thái độ (`stance_sim_rich`)** | **78,65%** | 79,23% | 56,20% | 80,46% | Sát ngưỡng phân phối thực |
| **Đúng định dạng / Lặp vòng (`slop/loop`)** | **100% / 0,0%** | 100% / 0,08% | — | — | Sạch tuyệt đối, độ đa dạng `96,51%` |

### 3.2. Khả năng tổng quát hóa sang kênh hoàn toàn mới (`Vault B`, `49` video)

- `heat_exact`: **`61,22%`** (`heat_within1`: **`89,80%`**)
- `cold_auroc`: **`91,57%`** (CI95: `81,99% – 99,55%`)
- `bss_vs_prior`: **`+25,97%`**, `false_conf`: **`0,0%`**

Điểm Vault B cao hơn cả Vault A cho thấy model học được **quy luật kích thích phản ứng từ văn bản**, không bị học vẹt tên kênh.

### 3.3. Kiểm chứng mù thực chiến trên 2 video mới ngoài kho dữ liệu
- **`EGPLBoSakkY`** (*Đàm Đạo Culture*, không có kiến thức nền về nhân vật): `thuong 43,3%`, `viral 37,5%`, `nguoi 10,0%`, `tranh_cai 9,2%`; bắt đúng khí quyển cà khịa nhẹ & hoài niệm internet, không bị từ *"hãm hại"* đánh lừa sang drama.
- **`YJYHTQ-LRrw`** (*Khôn Như Chó*, đăng mới `16/12/2026`, `30.066` view trong ngày, `0` tranh cãi): dự đoán **`viral 39,26%`**, `thuong 29,43%`, `nguoi 29,03%`, **`tranh_cai 2,28%`** (`0/20` lượt sinh tranh cãi); bắt trúng cả giọng đùa độ rảnh (`🐧`), hành vi hiến kế thêm thử thách lẫn chi tiết `Rubik` ở đoạn cuối. Tốc độ thực đo sau khi cài 2 nhân tăng tốc: nạp `14,3s`, sinh `K=20` lượt mất **`49,5 giây`**.

---

## 4. Môi trường chạy & Yêu cầu phần cứng

- **Môi trường Python đã cài sẵn đầy đủ nhân tăng tốc:**
  `/home/tuankiet/Projects/TuanKiet_memory/TrainModel_Short/.venv-train/bin/python3`
- **Phiên bản đã xác minh:**
  `Python 3.12.14` · `PyTorch 2.15.0+cu134` · `CUDA 13.4` · `transformers 5.23.0` · `peft 0.21.3` · `bitsandbytes 0.50.2` · `flash-linear-attention 0.6.1` · `causal-conv1d 1.7.0`
- **Tài nguyên máy:**
  - **VRAM:** `5,56 GB` khi nạp xong, đỉnh `6,27 GB` khi sinh batch `4` (thoải mái trên RTX 4060 `8 GB`).
  - **RAM hệ thống:** cần khoảng `4–6 GB` trống để giữ bảng `embed_tokens` trên CPU và bộ đệm nạp trọng số.

---

## 5. Chuẩn đầu vào (Prompt Contract)

**Bắt buộc dùng đúng `SYSTEM_PROMPT`, cấu trúc thẻ đầu vào, và tắt chế độ thinking (`enable_thinking=False`)** để phân phối xác suất giữ đúng chuẩn đã kiểm định.

### 5.1. System Prompt nguyên văn
```text
Bạn là TheChaos — mô hình giả lập phản ứng tự nhiên của cộng đồng người xem YouTube Việt Nam dựa trên kịch bản/phụ đề video trước khi đăng. Hãy dự đoán mức độ tương tác thực tế ([MUC_NHIET: nguoi | thuong | tranh_cai | viral]) và sinh đúng một phản hồi khả dĩ của người xem (tích cực, trung lập, cà khịa/tranh cãi, chuỗi đối đáp ngắn, hoặc [KHONG_PHAN_HOI] nếu nội dung nhạt).
```

### 5.2. Cấu trúc User Prompt
```text
[NEN_TANG] youtube_shorts
[THOI_LUONG] ngan_duoi_90s
[NHOM] <ten_nhom_noi_dung_hoac_tong_hop>
[CO_KENH] <nho | vua | lon>
[TIEU_DE] <tieu_de_video>
[NOI_DUNG]
<kich_ban_hoac_phu_de_video>
```

> **Gợi ý khi chấm kịch bản mới chưa thuộc cụm kênh nào:** có thể điền `[NHOM] tong_hop` và `[CO_KENH] vua` (trong bài thử mù `EGPLBoSakkY`, đổi cụm sang chung vẫn giữ cùng xu hướng xác suất `viral + thuong > 76%`).

### 5.3. Định dạng đầu ra (Output Contract)
Mọi lượt sinh hợp lệ luôn mở đầu bằng dòng nhãn nhiệt, theo sau là một phản hồi hoặc thẻ im lặng:
```text
[MUC_NHIET: nguoi | thuong | tranh_cai | viral]
<nội dung bình luận, có thể kèm chuỗi đáp lời bắt đầu bằng "  ↳ ", hoặc [KHONG_PHAN_HOI]>
```

---

## 6. Hướng dẫn tích hợp nhanh (Python)

### 6.1. Lưu ý kỹ thuật quan trọng khi nạp adapter
Adapter v5 được huấn luyện trên toàn khối `Qwen3.5-9B` (có nhánh thị giác `visual`), nên tên khóa bên trong `adapter_model.safetensors` mang tiền tố `base_model.model.model.language_model.`. Khi nạp bằng `AutoModelForCausalLM` (chỉ nạp phần văn bản để tiết kiệm VRAM cho GPU 8 GB), cần đổi tiền tố đó thành `base_model.model.model.` trước khi gọi `PeftModel.from_pretrained`.

### 6.2. Đoạn mã mẫu chạy trực tiếp trên RTX 4060 8 GB

```python
import json, math, os, shutil
import torch
import torch.nn as nn
import torch.nn.functional as F
from accelerate.hooks import remove_hook_from_module
from peft import PeftModel
from safetensors import safe_open
from safetensors.torch import save_file
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

MODEL_DIR = "/home/tuankiet/Models/Qwen3.5-9B"
SRC_ADAPTER = "/home/tuankiet/OpenBot/Shared/thechaos/models_backup/qwen35_9b_v5"
CAUSAL_ADAPTER = "/tmp/qwen35_9b_v5_causal_adapter"

SYSTEM_PROMPT = (
    "Bạn là TheChaos — mô hình giả lập phản ứng tự nhiên của cộng đồng người xem YouTube Việt Nam "
    "dựa trên kịch bản/phụ đề video trước khi đăng. Hãy dự đoán mức độ tương tác thực tế "
    "([MUC_NHIET: nguoi | thuong | tranh_cai | viral]) và sinh đúng một phản hồi khả dĩ của người xem "
    "(tích cực, trung lập, cà khịa/tranh cãi, chuỗi đối đáp ngắn, hoặc [KHONG_PHAN_HOI] nếu nội dung nhạt)."
)
HEAT_TIERS = ["nguoi", "thuong", "tranh_cai", "viral"]


class EmbedTrenCPU(nn.Module):
    def __init__(self, weight: torch.Tensor):
        super().__init__()
        self.weight = weight

    def forward(self, ids: torch.Tensor) -> torch.Tensor:
        return F.embedding(ids.cpu(), self.weight).to(ids.device, non_blocking=True)


def _read_base_tensor(model_dir: str, suffix: str) -> torch.Tensor:
    idx = json.load(open(os.path.join(model_dir, "model.safetensors.index.json")))["weight_map"]
    keys = [k for k in idx if k.endswith(suffix) and "visual" not in k and "mtp" not in k]
    assert len(keys) == 1, keys
    with safe_open(os.path.join(model_dir, idx[keys[0]]), "pt") as f:
        return f.get_tensor(keys[0])


def _prepare_causal_adapter(src: str, dst: str) -> str:
    os.makedirs(dst, exist_ok=True)
    shutil.copy2(os.path.join(src, "adapter_config.json"), os.path.join(dst, "adapter_config.json"))
    remapped = {}
    with safe_open(os.path.join(src, "adapter_model.safetensors"), "pt") as f:
        for k in f.keys():
            remapped[k.replace("base_model.model.model.language_model.", "base_model.model.model.")] = f.get_tensor(k)
    save_file(remapped, os.path.join(dst, "adapter_model.safetensors"))
    return dst


def load_thechaos():
    tok = AutoTokenizer.from_pretrained(MODEL_DIR, trust_remote_code=True)
    if tok.pad_token_id is None:
        tok.pad_token_id = tok.eos_token_id

    qcfg = BitsAndBytesConfig(
        load_in_4bit=True,
        bnb_4bit_quant_type="nf4",
        bnb_4bit_compute_dtype=torch.bfloat16,
        bnb_4bit_use_double_quant=True,
        llm_int8_enable_fp32_cpu_offload=True,
        llm_int8_skip_modules=["lm_head", "embed_tokens"],
    )
    dm = {
        "model.embed_tokens": "cpu",
        "model.layers": 0,
        "model.norm": 0,
        "model.rotary_emb": 0,
        "lm_head": "cpu",
    }
    base = AutoModelForCausalLM.from_pretrained(
        MODEL_DIR, quantization_config=qcfg, device_map=dm, dtype=torch.bfloat16
    )
    remove_hook_from_module(base, recurse=True)
    del base.hf_device_map

    base.model.embed_tokens = EmbedTrenCPU(
        _read_base_tensor(MODEL_DIR, "embed_tokens.weight").to(torch.bfloat16).contiguous()
    )
    w = _read_base_tensor(MODEL_DIR, "lm_head.weight").to(torch.bfloat16)
    head = nn.Linear(w.shape[1], w.shape[0], bias=False, dtype=torch.bfloat16)
    head.weight = nn.Parameter(w, requires_grad=False)
    base.lm_head = head.cuda()
    del w
    torch.cuda.empty_cache()

    model = PeftModel.from_pretrained(base, _prepare_causal_adapter(SRC_ADAPTER, CAUSAL_ADAPTER))
    model.eval()
    return model, tok


@torch.no_grad()
def predict_heat_probs(model, tok, prompt_input: str) -> dict[str, float]:
    """Chế độ 1 (nhanh, xác định): lấy phân phối xác suất nội tại trên 4 mức nhiệt."""
    msgs = [{"role": "system", "content": SYSTEM_PROMPT}, {"role": "user", "content": prompt_input}]
    prompt_txt = tok.apply_chat_template(msgs, tokenize=False, add_generation_prompt=True, enable_thinking=False)
    prefix_txt = prompt_txt + "[MUC_NHIET:"
    prefix_ids = tok(prefix_txt, add_special_tokens=False)["input_ids"]
    plen = len(prefix_ids)

    cand_seqs, cand_lens = [], []
    for h in HEAT_TIERS:
        full_ids = tok(prefix_txt + f" {h}]\n", add_special_tokens=False)["input_ids"]
        if full_ids[:plen] == prefix_ids:
            cand_seqs.append(full_ids)
            cand_lens.append(len(full_ids) - plen)
        else:
            suf = tok(f" {h}]\n", add_special_tokens=False)["input_ids"]
            cand_seqs.append(prefix_ids + suf)
            cand_lens.append(len(suf))

    pad_id = tok.pad_token_id
    max_l = max(len(s) for s in cand_seqs)
    ids = torch.tensor([s + [pad_id] * (max_l - len(s)) for s in cand_seqs], device="cuda")
    att = torch.tensor([[1] * len(s) + [0] * (max_l - len(s)) for s in cand_seqs], device="cuda")

    base_lm = model.base_model.model
    with torch.amp.autocast("cuda", dtype=torch.bfloat16):
        hidden = base_lm.model(input_ids=ids, attention_mask=att, use_cache=False).last_hidden_state
        tail_logits = base_lm.lm_head(hidden[:, plen - 1 : max_l - 1, :]).float()
    tail_logp = F.log_softmax(tail_logits, dim=-1)

    raw_ll = [
        sum(tail_logp[i, off, cand_seqs[i][plen + off]].item() for off in range(slen))
        for i, slen in enumerate(cand_lens)
    ]
    m_ll = max(raw_ll)
    exps = [math.exp(x - m_ll) for x in raw_ll]
    z = sum(exps)
    return {h: round(exps[i] / z, 4) for i, h in enumerate(HEAT_TIERS)}
```

### 6.3. Tham số khuyến nghị cho Chế độ 2 (Sinh phổ thái độ `K = 10..20`)
- `do_sample=True`, `temperature=0.85`, `top_p=0.92`, `repetition_penalty=1.08`, `max_new_tokens=80`, `batch_size=4` (tự hạ xuống `2` hoặc `1` nếu kịch bản dài hơn `1.500` token).
- Với 2 nhân tăng tốc `causal-conv1d` và `flash-linear-attention` đã cài trong `.venv-train`, tốc độ suy luận sẽ nhanh hơn rõ rệt so với đợt benchmark trước khi cài.

---

## 7. Giới hạn cần biết khi vận hành

1. **Thiên hướng dè dặt ở nhãn `tranh_cai`:** Trên tập đánh giá, model dự đoán tỷ lệ nhãn `thuong` cao hơn thực tế (`62,0%` vs `39,8%`) và khá thận trọng khi gắn nhãn `tranh_cai` (`4,6%` vs `12,0%`). Vì vậy, ở tầng Decision Model nên dùng **toàn bộ vector xác suất `p_heat` (4 số liên tục)** thay vì chỉ lấy nhãn `argmax`.
2. **Không dùng để kiểm chứng sự thật:** Model chỉ đánh giá sức kích thích và thái độ phản hồi từ câu chữ kịch bản; các chi tiết thực tế hoặc tên nhân vật nó tự sinh ra trong phần bình luận không có giá trị kiến thức.
3. **Phạm vi dữ liệu:** Được huấn luyện trên kịch bản/phụ đề YouTube tiếng Việt; chưa có đầu vào hình ảnh (thumbnail/video frame) và không phản ánh biến động thuật toán phân phối của YouTube theo thời điểm đăng.
