# Bài 1b · Ôn 4D + cấu trúc prompt 8 phần (Prompting 101)

Checklist: 1.1.x, 1.2.x, 1.3.4, 1.4.1, 1.4.3, 2.4.4.
Nguồn: thread ôn tập ngày 2026-11-27 ("Ôn prompting 101 và AI fluency 4D"). Bổ sung cho `d1-prompting.md`, không thay thế.

## 1. Ôn khung 4D

| D | Cốt lõi | Ý cần nhớ |
|---|---|---|
| **Delegation** | Việc nào giao AI, việc nào tự làm, việc nào chia đôi | 3 kiểu tương tác: **Automation** (AI làm theo chỉ dẫn), **Augmentation** (người và AI cùng làm), **Agency** (AI tự hành động theo cấu hình sẵn). Hay bị hỏi |
| **Description** | Mô tả để AI hiểu đúng | **Product** (ra cái gì, format gì) · **Process** (làm theo bước nào) · **Performance** (AI cư xử ra sao) |
| **Discernment** | Output đúng không, tốt không, có bịa không | Đánh giá theo đúng 3 lớp trên: sản phẩm, cách suy luận, cách cư xử |
| **Diligence** | Dùng AI có trách nhiệm | Mình chịu trách nhiệm kết quả, kiểm tra fact, minh bạch việc dùng AI |

**Vòng lặp Description ↔ Discernment**: mô tả → xem output → đánh giá → mô tả lại. Ý xuyên suốt khoá.

Liên hệ: 4D là **nghĩ gì**; Prompting 101 là **sắp xếp prompt ra sao**. Cả cấu trúc 8 phần nằm trong Description.

## 2. Cấu trúc 8 phần (Prompting 101 · Hannah & Christian, Applied AI · ví dụ hồ sơ bồi thường bảo hiểm)

Ví dụ xuyên suốt: nhờ Claude review một PR Swift.

| # | Phần | Trả lời câu hỏi | Ví dụ |
|---|---|---|---|
| 1 | Task context | AI là ai, đang làm việc gì | "Bạn là senior iOS reviewer. Nhiệm vụ: review PR SwiftUI trước khi merge." |
| 2 | Tone context | Trả lời với giọng nào | "Thẳng thắn, ngắn gọn, không khen chung chung." |
| 3 | Background data | Dữ liệu đầu vào, bọc trong XML tag | `<coding_guidelines>…</coding_guidelines>` `<diff>…</diff>` |
| 4 | Detailed task & rules | Các bước, ràng buộc, xử lý khi không chắc | "Kiểm tra crash → leak → threading → style. Không chắc thì ghi 'cần xác nhận'." |
| 5 | Examples | Output mẫu (1–3 cái), bọc `<example>` | Cách nhanh nhất để AI bắt đúng format và độ sâu |
| 6 | Immediate task | Lượt này làm đúng việc gì + **reminders** | "Lượt này chỉ review `BasketView.swift`. Nhớ: ưu tiên lỗi crash." |
| 7 | Thinking | Suy nghĩ trước khi trả lời | "Phân tích trong `<analysis>`, kết luận trong `<review>`." |
| 8 | Output format | Kết quả trông thế nào | "Bảng: Dòng · Mức độ · Vấn đề · Đề xuất sửa" |

- Prompt dài → AI dễ quên chỉ dẫn ở đầu → nhắc lại 1–2 quy tắc quan trọng ở phần 6.
- Phần 7 tách suy luận khỏi kết quả: tăng chất lượng và giúp mình kiểm tra cách AI suy luận (Process discernment).
- Qua API có thể **prefill** câu mở đầu của AI (VD `<analysis>`) để ép format.
  > ⚠️ Ghi chú gộp 08/12: prefill **không còn dùng được từ Claude 4.6+** (trả lỗi 400). Thay bằng structured outputs, chỉ dẫn trong system prompt hoặc `output_config.format`. Xem `d1-prompting.md` mục D và `shared/agents-workflows.md`.

### Mẹo nhớ

| Nhóm | Phần | Vị trí |
|---|---|---|
| Ai và giọng gì | 1, 2 | Đầu |
| Biết gì | 3, 5 | Giữa |
| Làm thế nào | 4, 7 | Giữa |
| Lượt này ra cái gì | 6, 8 | Cuối |

Không phải prompt nào cũng cần đủ 8 phần: câu hỏi nhanh chỉ cần 1, 6, 8; prompt dùng lặp lại (system prompt, skill, Project instructions) nên viết đủ.

### So với khung 4 phần trong `d1-prompting.md`

| 4 phần | 8 phần |
|---|---|
| Context | 1, 2, 3 |
| Instruction | 4, 6 |
| Constraints | 4 |
| Expected output | 5, 7, 8 |

Hai khung không mâu thuẫn; 8 phần là bản chi tiết của 4 phần.

## 3. Việc lớn: chuỗi prompt, không phải một prompt

Chia thành nhiều bước, sau mỗi bước tự Discernment rồi mới sang bước sau. Áp dụng thật: project kế hoạch content chia thread, mỗi thread ghi kết quả ra file.

## Bài tập

Viết lại prompt v3 trong `d1-prompting.md` theo đủ 8 phần, rồi tự đánh dấu phần nào thực sự cần cho task đó.

## 3 câu tự kiểm tra

_(Soạn thêm lúc đồng bộ 08/12, thread gốc chưa có quiz.)_

1. Prompt review code dài 3 trang, Claude hay bỏ qua quy tắc "ưu tiên lỗi crash" viết ở đầu. Cách sửa tốt nhất?
   (a) Viết hoa quy tắc đó (b) Nhắc lại quy tắc trong phần immediate task ở cuối prompt (c) Chuyển sang model mạnh hơn
2. Bạn muốn kiểm tra Claude đã suy luận thế nào trước khi ra kết luận. Nên thêm phần nào?
3. Nhờ Claude tóm tắt 10 tài liệu dán vào, output lẫn nội dung tài liệu với chỉ dẫn. Nguyên nhân khả dĩ nhất?

<details><summary>Đáp án</summary>

1. **b**: reminders ở gần cuối giúp chỉ dẫn quan trọng không bị "chìm" trong prompt dài.
2. **Phần 7 Thinking**: yêu cầu phân tích trong `<analysis>` rồi mới kết luận; đây cũng là Process discernment.
3. **Không bọc dữ liệu bằng XML tag** (phần 3 Background data), nên AI không tách được đâu là dữ liệu, đâu là chỉ dẫn.

</details>

## Nguồn

- [Prompting 101 | Code w/ Claude](https://www.youtube.com/watch?v=ysPbXH0LpIE)
- [AI Fluency: Framework 4D](https://www.anthropic.com/ai-fluency/overview) · [Description](https://www.anthropic.com/ai-fluency/description) · [Discernment](https://www.anthropic.com/ai-fluency/discernment)
