# Bài 2 · AI Fluency: khung 4D, 3 kiểu tương tác, Delegation

Checklist: 1.2.x, 1.3.x (D1); liên quan 2.4.x (D2), 6.4.x (D6).
Nguồn: khoá [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations), bài 1–3 và 6 (A closer look at Delegation). _Đồng bộ từ thread "học Claude cert & hỏi đáp", 24–25/11/2026._

## 1. Khung 4D là gì

- Do Prof. Rick Dakan (Ringling College) và Prof. Joseph Feller (University College Cork) xây dựng cùng Anthropic. Không gắn riêng với Claude, áp dụng được cho mọi AI.
- 4 năng lực của **con người** khi làm việc với AI (đo người dùng, không đo AI). Mục tiêu: dùng AI **effective, efficient, ethical, safe**.

Mỗi D có 3 khía cạnh. Nhớ 3 khía cạnh là nhớ luôn câu hỏi cần tự đặt:

| D | Khía cạnh | Câu hỏi tự đặt |
|---|---|---|
| **Delegation** | Problem awareness | Mục tiêu thật là gì? "Xong" trông thế nào? |
| | Platform awareness | AI/công cụ nào phù hợp, giới hạn ở đâu? |
| | Task delegation | Phần nào AI làm, mình làm, làm cùng? Automation / Augmentation / Agency? |
| **Description** | Product | Muốn nhận **cái gì**: format, độ dài, người đọc, giọng? |
| | Process | AI nên làm **thế nào**: bước, dữ liệu, điều cần tránh? |
| | Performance | AI nên **cư xử** ra sao: phản biện hay làm theo, ngắn hay kỹ? |
| **Discernment** | Product | Kết quả có đúng, đủ, có bịa không? |
| | Process | Lập luận có chặt, có nhảy cóc không? |
| | Performance | Cách AI tương tác có giúp được mình không? |
| **Diligence** | Creation | Có nên dùng AI cho việc này? Dữ liệu đưa vào có được phép? |
| | Transparency | Cần nói cho ai biết là có dùng AI? |
| | Deployment | Đã kiểm chứng chưa, có dám đứng tên chịu trách nhiệm? |

Description và Discernment **đối xứng** (Product / Process / Performance) → **vòng lặp Description ↔ Discernment**: sai ở trục nào thì sửa đúng phần mô tả của trục đó.

Gói 4 câu:
- Delegation: *Có nên giao, giao phần nào?*
- Description: *Đã nói rõ muốn gì, làm sao, cư xử thế nào chưa?*
- Discernment: *Kết quả có đáng tin không?*
- Diligence: *Tôi có dám đứng tên chịu trách nhiệm không?*

### ⚠️ Chỗ dễ nhầm nhất: Description vs Discernment

| | Thời điểm | Mẫu câu |
|---|---|---|
| Description | **Trước** khi AI làm | "Hãy làm X theo cách Y" |
| Discernment | **Sau** khi có output | "Nhận X, kiểm tra Y bằng Z" |

"Chia dàn ý trước khi viết", "phân chia mốc theo phiên bản" là **Process description**, không phải Discernment.

### Diligence: responsible · transparent · accountable

| Từ | Nghĩa | Ví dụ |
|---|---|---|
| Responsible | Cân nhắc có nên dùng AI, hệ quả với người khác | Không đưa code/dữ liệu khách hàng vào công cụ chưa được công ty cho phép |
| Transparent | Nói rõ AI đã tham gia khi cần | Ghi chú trong PR/tài liệu theo quy định team |
| Accountable | **Người** chịu trách nhiệm cuối cùng | Code AI viết crash production → người merge chịu |

Discernment = chất lượng output. Diligence = cách mình dùng AI có đúng đắn không.

## 2. Ba kiểu tương tác (phân biệt theo vai trò của người)

| Kiểu | Định nghĩa | Vai trò người | Câu nhớ |
|---|---|---|---|
| **Automation** | AI thực hiện một nhiệm vụ cụ thể theo chỉ dẫn | Người giao việc | AI làm **hộ** tôi |
| **Augmentation** | Người và AI cùng suy nghĩ, cùng làm qua nhiều lượt | Người cộng tác | AI làm **cùng** tôi |
| **Agency** | Người thiết lập kiến thức và hành vi để AI tự hoạt động độc lập, thường với người khác | Người thiết kế, không có mặt từng lần | AI làm **thay** tôi theo cách đã thiết lập |

Ví dụ: dịch file strings (Automation) · bàn kiến trúc hỗ trợ iPad (Augmentation) · bot trả lời câu hỏi của QA (Agency). Ví dụ AdAstra/Joe trong slide prompt structure là Agency.

Agency khác Automation: Automation là một việc cụ thể, kết quả về cho mình; Agency là thiết kế hành vi cho nhiều tình huống chưa biết trước, AI làm việc với người khác.

### Agency ≠ Agent

| | Agency | Agent |
|---|---|---|
| Là gì | Kiểu tương tác (góc nhìn người dùng) | Hệ thống kỹ thuật: dùng tool, tự quyết bước tiếp theo trong vòng lặp |

- Agency nhưng không phải agent: chatbot Joe chỉ trả lời chat, không có tool.
- Agent nhưng không phải Agency: dùng Claude Code sửa bug, ngồi theo dõi từng bước → Augmentation.
- *Agent là công cụ, Agency là cách dùng.* Workflow vs agent: xem `shared/agents-workflows.md`.

## 3. A closer look at Delegation (bài 6)

- **Nền tảng của Delegation không nằm ở AI mà ở chuyên môn của mình.** Người cộng tác với AI giỏi nhất là chuyên gia trong lĩnh vực trước, người giao việc cho AI sau.
- Delegation chủ yếu phục vụ **effective + efficient**; ethical + safe nghiêng về Diligence.
- Platform awareness không phải tìm "AI tốt nhất", mà biết điểm mạnh yếu từng lựa chọn; học tốt nhất bằng tự thử nghiệm.
- Mục tiêu không phải tự động hoá hết, mà chia việc để tận dụng thế mạnh hai bên.

Chia công việc theo bản chất:

| Loại việc | Gợi ý | Ví dụ iOS |
|---|---|---|
| Đơn giản nhưng tốn thời gian | Automation | Unit test boilerplate, dịch strings |
| Chưa chắc chắn, cần người cùng nghĩ | Augmentation | Chọn kiến trúc layout iPad/màn gập |
| Thiếu hiểu biết, cần thêm dữ liệu | AI hỗ trợ nghiên cứu + Discernment | Tìm hiểu API mới của iOS 27 |
| Cần phán đoán quan trọng | Giữ cho người | Quyết định release, cam kết với stakeholder |
| Tương tác lặp lại | Agent làm thay (Agency) | Bot trả lời câu hỏi thường gặp |

Dễ ra thi: dùng AI giỏi mà output vẫn kém vì không xác định rõ mục tiêu → thiếu **Problem awareness** (không phải lỗi prompt hay model).

## 4. Bài tập đã làm (có chấm)

### 4.1 Research project: báo cáo "Native Basket có cải thiện trải nghiệm không?"
Dữ liệu: review App Store, analytics checkout, crash log 6 tháng trước/sau; một số review có email/SĐT.

| D | Điểm | Nhận xét |
|---|---|---|
| Delegation | 🟢 | AI xử lý khối lượng, người kết luận. Chỉnh: việc **tính toán** giao AI/code; người đặt câu hỏi, chọn chỉ số trước và diễn giải |
| Description | 🟡 | Tách crash xuất hiện cả 2 giai đoạn, tách review không liên quan: tốt. Thiếu: câu hỏi nghiên cứu, người đọc, mốc release chính xác, tiêu chí phân loại review, "không đủ dữ liệu thì nói rõ" |
| Discernment | 🔴 | Viết "phân chia 2 mốc theo phiên bản" là Description. Đúng ra: kiểm ngẫu nhiên ~100 review AI đã phân loại, đối chiếu tổng số dòng, chạy lại code, tìm **confounder** (mùa sale, marketing, iOS update, release khác) — tương quan ≠ nhân quả |
| Diligence | 🟡 | Xoá PII đúng hướng nhưng **phải xoá trước khi đưa vào AI**. Thêm: ghi rõ phần AI phân loại + tỉ lệ sai; kết luận đúng mức vì ảnh hưởng quyết định migrate tiếp |

### 4.2 Creative project: truyện ngắn Sài Gòn 2045, giọng văn của chính mình
| D | Điểm | Nhận xét |
|---|---|---|
| Delegation | 🟡 | Ý tưởng hay (AI có sự bất tuân do lập trình viên can thiệp). Thiếu: **ai viết câu chữ**? Tự viết cảnh then chốt và nội tâm; làm cùng AI phần thế giới, nhân vật phụ, phản biện; giao AI tra cứu, kiểm mâu thuẫn, đặt tên |
| Description | 🟢 | Văn mẫu + bài post của chính mình làm ví dụ giọng văn. Thêm: chống rập khuôn (cấm trope quen, 3 phương án khác hẳn), Performance "phản biện nếu ý sáo rỗng" |
| Discernment | 🔴 | "Chia dàn ý trước khi viết" lại là Description (lặp lỗi bài 4.1). Ý "kiểm tra giọng văn" thì đúng. Thêm tiêu chí giữ/sửa/bỏ: phục vụ chủ đề? có xuất hiện trong 10 truyện AI khác không? mâu thuẫn quy tắc thế giới? đọc to có giống mình không? |
| Diligence | 🟡 | Giới hạn nội dung đúng hướng. Bỏ sót: nhân vật dựa trên người thật/công ty cũ có thể nhận ra; **ghi nhận AI** khi đăng blog/Facebook, ví dụ "Thế giới và nhân vật được phát triển cùng AI; toàn bộ câu chữ do tác giả viết và biên tập" |

Rút ra: (1) Description dặn trước, Discernment kiểm sau. (2) Diligence bắt đầu **trước** khi dùng AI. (3) Phân tích trước/sau luôn nghĩ tới confounder.

## 5. Bài tập còn nợ (bài 6)

**Analyze tasks with an AI assistant**: chọn một việc nhỏ có thật, **trò chuyện** với Claude (mở thread mới) theo 3 câu: tầm nhìn và kết quả tốt → các phần việc → phần nào cần chuyên môn/sáng tạo/phán đoán của mình → lập delegation plan. Kèm reflection bài 6.

## 3 câu tự kiểm tra

1. Trước khi bắt đầu, người dùng dặn AI "lập outline từng chương rồi mới viết". Đây là D nào?
2. Một công ty cấu hình chatbot có system prompt + knowledge để tự trả lời khách 24/7. Kiểu tương tác nào?
3. AI báo "rating tăng 0.4 sao sau release native, vậy native là nguyên nhân". Phản ứng Discernment tốt nhất?

<details><summary>Đáp án</summary>

1. **Description (Process)** — dặn trước khi AI làm.
2. **Agency** — người thiết kế hành vi, AI tự tương tác với người khác.
3. **Kiểm tra confounder** (mùa sale, marketing, release khác cùng kỳ) trước khi kết luận nhân quả.

</details>
