# AI Fluency bài 9 · Effective prompting techniques

Checklist: 1.1.x, 1.4.x. Nguồn: [bài 9](https://academy.claude.com/courses/ai-fluency-framework-foundations/effective-prompting-techniques). Cấu trúc prompt chi tiết: `d1-prompting.md`, `d1-prompt-structure-8-parts.md`. _Thread "Học khoá AI Fluency cho CCAO-F", 10/12/2026._

## 6 kỹ thuật nền tảng ↔ 3P

| # | Kỹ thuật | Phục vụ | Dùng khi |
|---|---|---|---|
| 1 | Give context (muốn gì, vì sao, bối cảnh) | Product + Process | Luôn luôn |
| 2 | Show examples | Product | Tính từ mô tả không đủ (giọng văn, format lạ) |
| 3 | Specify constraints (format, độ dài) | Product | Output sai khuôn |
| 4 | Break into steps | Process | Việc nhiều tầng, dễ bỏ sót |
| 5 | Ask AI to think first | Process | Cần so sánh, cân nhắc, suy luận |
| 6 | Define role or tone | Performance | Cần góc nhìn chuyên môn hoặc cách giao tiếp riêng |

Khi kết quả chưa đạt: **nhờ chính AI sửa prompt** (dán prompt + output chưa ưng, hỏi sửa gì) — bài gọi là "secret weapon"; lặp vài lần là bình thường. Mẫu chung của prompt tốt: tổng quan task + format + ràng buộc + bối cảnh.

**Mẹo thi "lỗi X → sửa bằng gì":** giọng chung chung dù đã tả bằng tính từ → **ví dụ** · bỏ sót tiêu chí khi kết luận → **so sánh từng tiêu chí trước / think first** · bí không biết thiếu gì → **nhờ Claude góp ý prompt** · "this is very important", đổi model mạnh hơn, mở chat mới với prompt cũ → gần như luôn sai.

Áp vào prompt "tóm tắt D2" (bài 8): có context, constraints; thiếu example (1 dòng mẫu bảng), steps (liệt kê task statement trước), role (người ra đề CCAO-F). Chỉ thêm kỹ thuật nào giải quyết lỗi đang gặp.

## Quiz (3/3)

1. Taglines chung chung dù đã ghi "playful, confident" → **B đưa taglines mẫu đã duyệt** ✅ (role C nghe hợp lý nhưng không cho thấy giọng cụ thể)
2. Chọn vendor, bỏ sót phạt SLA → **A so sánh từng vendor theo từng tiêu chí trước khi kết luận** ✅
3. Sửa prompt 4 lần vẫn lệch, không biết thiếu gì → **C dán prompt + output, nhờ Claude góp ý** ✅
