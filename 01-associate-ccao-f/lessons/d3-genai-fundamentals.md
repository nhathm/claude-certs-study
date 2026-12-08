# Bài 3 · Generative AI: nền tảng, năng lực và giới hạn

Checklist: 3.3.x (D3); liên quan 2.2.x (D2), 7.1.x (D7), 1.3.2 platform awareness.
Nguồn: AI Fluency bài 4 "Generative AI fundamentals" (Drew Bent) và bài 5 "Capabilities & limitations"; bản đọc web: [What is Generative AI](https://www.anthropic.com/ai-fluency/deep-dive-1-what-is-generative-ai). _Đồng bộ từ thread "học Claude cert & hỏi đáp", 25/11/2026._

## 1. Generative AI và LLM

| AI truyền thống | Generative AI |
|---|---|
| Phân tích, phân loại dữ liệu có sẵn (spam / không spam) | Tạo nội dung mới (viết email mới) |

LLM: **Language** (dự đoán và tạo ngôn ngữ) + **Large** (hàng tỷ tham số).

## 2. Ba yếu tố tạo nên LLM hiện nay

Transformer (2017) + dữ liệu số khổng lồ + sức tính toán (GPU, TPU, cluster) → **scaling laws** (lớn hơn, nhiều dữ liệu hơn, nhiều compute hơn → tốt hơn một cách dự đoán được) → **emergent capabilities** (năng lực không ai lập trình trực tiếp, ví dụ suy luận từng bước).

## 3. Huấn luyện

| Giai đoạn | Làm gì |
|---|---|
| Pre-training | Dự đoán token tiếp theo trên hàng tỷ văn bản → "bản đồ" ngôn ngữ và kiến thức |
| Fine-tuning | Làm theo chỉ dẫn, hữu ích, tránh nội dung độc hại; human feedback + reinforcement learning (helpful, honest, harmless) |
| Deployment | Người dùng tương tác qua prompt |

Model **tạo ra** văn bản, không tra cứu database có sẵn → gốc của hallucination. Dữ liệu huấn luyện không được lưu lại, cái lưu là tham số.

## 4. Ba đặc điểm làm GenAI mạnh

1. Học từ lượng thông tin khổng lồ khi huấn luyện
2. **In-context learning**: thích nghi với việc mới qua chỉ dẫn/ví dụ trong prompt, **không** huấn luyện lại
3. Emergent capabilities

### In-context learning chỉ sống trong context window

- Trong một thread: đưa ví dụ → Claude bắt chước ngay. Hết thread là mất. Tham số model **không đổi**; model không học từ cuộc chat của mình.
- Claude "nhớ" qua thread là nhờ **tính năng app**: Memory, Project knowledge/instructions, search past chats — tất cả đều **chèn lại thông tin vào context**.
- Câu hay ra thi: "Model có học từ cuộc trò chuyện của bạn không?" → Không.

## 5. AI có "suy nghĩ" không?

- Cơ chế: dự đoán token tiếp theo, lặp lại.
- Nhưng không chỉ "ghép chữ theo xác suất": nghiên cứu interpretability của Anthropic thấy suy luận nhiều bước bên trong (Dallas → Texas → Austin), lên kế hoạch trước (chọn vần trước khi viết dòng thơ), khái niệm dùng chung giữa các ngôn ngữ.
- AI không nghĩ giống người; có thật sự "hiểu" hay không vẫn là câu hỏi mở.
- Extended thinking: viết quá trình suy nghĩ ra trước khi trả lời → tốt hơn với bài khó.
- Hệ quả 4D: nghĩ "chỉ ghép chữ" → giao việc quá ít (Delegation yếu); nghĩ "như người" → tin quá mức (Discernment yếu).

## 6. Năng lực và giới hạn (bài 5)

| ✅ Làm tốt | ❌ Hạn chế | Khắc phục |
|---|---|---|
| Đa năng với ngôn ngữ | Knowledge cutoff | Web search |
| Chuyển việc không cần huấn luyện lại | Hallucination: sai mà tự tin (dữ liệu không được fact-check + ghép nối sai) | Discernment, RAG, yêu cầu trích nguồn |
| Nhớ ngữ cảnh trong cùng hội thoại | Context window giới hạn, vượt thì mất phần cũ | Tóm tắt, mở thread mới, chia nhỏ tài liệu |
| Dùng tool: search, file, ứng dụng khác | Non-deterministic: cùng câu hỏi khác câu trả lời | Prompt có cấu trúc + ví dụ; temperature thấp |
| | Suy luận phức tạp nhiều bước (từng yếu) | Model reasoning / extended thinking |
| | Không truy cập dữ liệu riêng | Tool, connector, MCP |

- **Temperature**: thấp → ổn định; cao → sáng tạo. Brainstorm cần đa dạng; app phân loại hàng nghìn ticket cần ổn định.
- Thiếu dữ liệu không có nghĩa là model kém: "đồng nghiệp giỏi nhưng không vào được database công ty".
- Người: tư duy phản biện, phán đoán, sáng tạo, giám sát đạo đức. AI: tốc độ, quy mô, nhận diện mẫu.

## 7. Reflection (đã làm, có góp ý)

1. **Hiểu cách huấn luyện thay đổi cách làm việc với AI thế nào?** Rio: AI tốt với kiến thức chuẩn, sáng tạo còn yếu → Description phải kỹ, có vòng đánh giá. 🟡 Sửa: "AI chắc chắn làm tốt mảng học thuật" ngược với bài 5 — học thuật là nơi hallucination nguy hiểm nhất (bịa trích dẫn, số liệu). AI brainstorm tốt, yếu ở rập khuôn và không có gu riêng. Viết lại: *AI giỏi kiến thức phổ biến và tạo nhiều phương án, nhưng mọi sự thật cụ thể phải kiểm chứng.*
2. **Vấn đề đạo đức?** Rio: kiến thức càng ngách càng dễ sai, cần review. 🟢 Bổ sung: bias (dữ liệu lệch tiếng Anh/phương Tây), trách nhiệm khi AI sai, phụ thuộc quá mức làm mai một kỹ năng, quyền riêng tư dữ liệu.

## 3 câu tự kiểm tra

1. Đưa Claude 3 ví dụ format ở thread A, rồi mở thread B (không bật memory/project). Claude có dùng format đó không? Vì sao?
2. App phân loại ticket cho kết quả lúc thế này lúc thế khác. Giới hạn nào và xử lý ra sao?
3. Model rất mạnh không trả lời được crash rate tuần này của app. Nguyên nhân khả dĩ nhất?

<details><summary>Đáp án</summary>

1. Không. In-context learning chỉ trong context window; tham số không đổi.
2. Non-determinism → prompt có cấu trúc, ví dụ mẫu, giảm temperature.
3. Thiếu quyền truy cập nguồn dữ liệu/tool (crash analytics), không phải model kém.

</details>
