# Checklist kiến thức Associate (CCAO-F)

Tick `[x]` khi học xong. Thêm mức tự tin sau mục: 🟢 cao · 🟡 TB · 🔴 thấp.
_Mức tự tin ghi ngày 08/12 là Claude ước lượng từ bài tập và câu hỏi trong thread "học Claude cert & hỏi đáp" (24–25/11); Rio chỉnh lại nếu khác. Mục không có dấu màu là tick từ thread khác, chưa ghi mức tự tin._
Tổng 116 mục. Link viết tắt: **AF** = AI Fluency, **YT** = Prompting 101 trên YouTube, **Docs** = platform.claude.com prompt engineering.

## Tiến độ

| Domain | Trọng số | Số mục | Đã xong |
|---|---|---|---|
| D0 Chuẩn bị thi | – | 8 | 1 |
| D1 Prompting & Task Execution | 14% | 23 | 16 |
| D2 Output Evaluation & Validation | 21% | 20 | 2 |
| D3 Product & Model Selection | 12% | 15 | 4 |
| D4 Workflow Integration & Solution Design | 16% | 12 | 0 |
| D5 Configuration & Knowledge Mgmt | 12% | 10 | 0 |
| D6 Governance, Risk & Responsible Use | 15% | 15 | 4 |
| D7 Troubleshooting & Optimization | 10% | 13 | 0 |
| **Tổng** | 100% | **116** | **27** |

---

## D0 Chuẩn bị thi

### Đề thi · [FAQ chứng chỉ](https://anthropic-partners.skilljar.com/page/faq-certifications)
- [x] 0.1 Nắm format: 60 câu, 120 phút, đậu 720/1000 🟢
- [ ] 0.2 Đọc hết task statements trong exam guide
- [ ] 0.3 Làm 3 câu hỏi mẫu trong exam guide

### Khoá học
- [ ] 0.4 Hoàn thành Claude 101 + bài kiểm tra cuối khoá · [course](https://anthropic.skilljar.com/)
- [ ] 0.5 Hoàn thành AI Fluency: Framework & Foundations + bài kiểm tra · [course](https://anthropic.skilljar.com/ai-fluency-framework-foundations) _(đang học: xong bài 1–6/15 tính đến 25/11)_

### Thi thử
- [ ] 0.6 Làm đề thi thử 60 câu / 120 phút (Claude soạn, lưu ở `mock-exams/`)
- [ ] 0.7 Ôn câu sai, cập nhật mức tự tin

### Đăng ký
- [ ] 0.8 Xác nhận công ty thuộc Partner Network, đặt lịch Pearson · [FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications)

---

## D1 Prompting & Task Execution (14%)

### 1.1 Cấu trúc prompt
- [x] 1.1.1 Đủ 4 phần: context, instructions, constraints, expected output _(ghi chú 08/12: Prompting 101 dùng khung chi tiết hơn, 8 phần, xem `lessons/d1-prompt-structure-8-parts.md`)_ 🟢 · [YT 3:57](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=237s) · [Docs: Be clear and direct](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct) · [AF: Effective prompting](https://www.anthropic.com/ai-fluency/deep-dive-2-effective-prompting-techniques)
- [x] 1.1.2 Nêu rõ mục tiêu và người đọc (audience) 🟡 · [YT 5:40](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=340s)
- [x] 1.1.3 Đưa ví dụ mẫu (few-shot) để định hình output 🟢 · [YT 13:07](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=787s) · [Docs: Multishot](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/multishot-prompting)
- [x] 1.1.4 Tách dữ liệu và chỉ dẫn bằng XML tag hoặc heading 🟢 · [Docs: XML tags](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags) · [YT 8:47](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=527s)
- [x] 1.1.5 Chỉ định format: độ dài, cấu trúc, giọng văn 🟡 · [YT 20:04](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=1204s) · [Best practices](https://claude.com/resources/articles/best-practices-for-prompt-engineering)
- [x] 1.1.6 Gán vai trò (role) khi có ích 🟡 · [Docs: mục Give Claude a role](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct)

### 1.2 Description (4D) · [AF: Description](https://www.anthropic.com/ai-fluency/description)
- [x] 1.2.1 Product description: output, format, audience, style 🟢
- [x] 1.2.2 Process description: các bước Claude nên làm 🟡
- [x] 1.2.3 Performance description: cách Claude hành xử khi cộng tác 🟡

### 1.3 Delegation (4D) · [AF: Delegation](https://www.anthropic.com/ai-fluency/ai-fluency-delegation)
- [x] 1.3.1 Problem awareness: hiểu rõ mục tiêu và khối lượng việc 🟢
- [x] 1.3.2 Platform awareness: AI làm được gì, không làm được gì 🟡 · [AF: What is GenAI](https://www.anthropic.com/ai-fluency/deep-dive-1-what-is-generative-ai)
- [x] 1.3.3 Task delegation: chia việc giữa người và AI 🟢 · [AF: Applying Delegation](https://www.anthropic.com/ai-fluency/applying-delegation)
- [x] 1.3.4 3 chế độ: Automation, Augmentation, Agency 🟡 · [AF: Framework](https://www.anthropic.com/ai-fluency/overview)

### 1.4 Chia nhỏ task · [Best practices](https://claude.com/resources/articles/best-practices-for-prompt-engineering)
- [x] 1.4.1 Tách task lớn thành các bước nối tiếp
- [ ] 1.4.2 Yêu cầu outline/plan trước khi làm chi tiết
- [x] 1.4.3 Cho Claude suy luận từng bước trước khi kết luận · [Docs: Chain of thought](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/chain-of-thought)

### 1.5 Lặp & cải thiện · [Docs: Intro to prompting](https://docs.claude.com/en/docs/intro-to-prompting)
- [ ] 1.5.1 Chẩn đoán output yếu: thiếu context, constraint hay ví dụ · [YT 15:55](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=955s)
- [ ] 1.5.2 Feedback cụ thể thay vì chỉ "làm lại"
- [x] 1.5.3 Sửa tiếp trong chat hay viết lại prompt từ đầu 🟢

### 1.6 Theo loại task · [AF: Effective prompting](https://www.anthropic.com/ai-fluency/deep-dive-2-effective-prompting-techniques)
- [ ] 1.6.1 Analysis
- [ ] 1.6.2 Research
- [ ] 1.6.3 Drafting
- [ ] 1.6.4 Brainstorming

---

## D2 Output Evaluation & Validation (21%) · [AF: Discernment](https://www.anthropic.com/ai-fluency/discernment)

### 2.1 Đánh giá chất lượng
- [ ] 2.1.1 Accuracy: độ chính xác
- [ ] 2.1.2 Completeness: đủ ý
- [ ] 2.1.3 Consistency: nhất quán, không tự mâu thuẫn
- [ ] 2.1.4 Relevance: đúng trọng tâm
- [ ] 2.1.5 Audience suitability: hợp người đọc

### 2.2 Hallucination
- [x] 2.2.1 Dấu hiệu: số liệu, tên riêng, trích dẫn không có nguồn 🟡
- [ ] 2.2.2 Trích dẫn tự tin vẫn phải đối chiếu nguồn gốc
- [ ] 2.2.3 Giảm rủi ro: cho phép nói "không biết", trích từ tài liệu đưa vào

### 2.3 Verification
- [ ] 2.3.1 Fact-check claim quan trọng với nguồn có thẩm quyền
- [ ] 2.3.2 Phát hiện bias
- [ ] 2.3.3 Phát hiện thông tin mâu thuẫn giữa các nguồn
- [ ] 2.3.4 Khi nào cần external validation / chuyên gia review
- [ ] 2.3.5 Human review trước khi dùng cho quyết định quan trọng

### 2.4 Discernment (4D)
_2.4.4 tick từ thread 27/11. Qua bài tập 25/11 Rio hay nhầm Discernment với Process description 🔴; chưa học bài Discernment nên 2.4.1–2.4.3 chưa tick._
- [ ] 2.4.1 Product discernment: chất lượng output
- [ ] 2.4.2 Process discernment: cách Claude suy luận ra kết quả
- [ ] 2.4.3 Performance discernment: cách Claude hành xử khi cộng tác
- [x] 2.4.4 Vòng lặp Description ↔ Discernment 🔴

### 2.5 Tinh chỉnh & trình bày
- [ ] 2.5.1 So sánh, biên tập nhiều phiên bản output
- [ ] 2.5.2 Chọn dạng: inline text, structured data hay Artifact
- [ ] 2.5.3 Sắp xếp output theo người đọc: tóm tắt vs chi tiết

---

## D3 Product & Model Selection (12%) · [Claude 101](https://anthropic.skilljar.com/)

### 3.1 Chọn tính năng
- [ ] 3.1.1 Chat: hỏi đáp, phân tích, viết, brainstorm
- [ ] 3.1.2 Projects: việc lặp lại, cần instructions + knowledge chung
- [ ] 3.1.3 Research mode: thu thập, tổng hợp nhiều nguồn
- [ ] 3.1.4 Artifacts: nội dung cần xem riêng, chỉnh sửa, tái dùng
- [ ] 3.1.5 Web search: thông tin mới hoặc hay thay đổi

### 3.2 Chọn model
- [ ] 3.2.1 Haiku: nhanh, rẻ, task đơn giản
- [ ] 3.2.2 Sonnet: cân bằng chất lượng, tốc độ, chi phí
- [ ] 3.2.3 Opus: task phức tạp, cần chất lượng cao nhất
- [ ] 3.2.4 Extended thinking: khi nào nên bật
- [ ] 3.2.5 Trade-off: complexity, quality, speed, cost

### 3.3 Quản lý context
- [x] 3.3.1 Context window và giới hạn 🟢
- [x] 3.3.2 Tiếp tục chat hay mở chat mới 🟢
- [x] 3.3.3 Tóm tắt chat dài để chuyển sang chat mới 🟢
- [x] 3.3.4 Memory ảnh hưởng context thế nào 🟢
- [ ] 3.3.5 Giữ context quan trọng qua Project knowledge hoặc tóm tắt

---

## D4 Workflow Integration & Solution Design (16%) · [AF: Delegation](https://www.anthropic.com/ai-fluency/ai-fluency-delegation) · [AF: Applying Delegation](https://www.anthropic.com/ai-fluency/applying-delegation)

### 4.1 Phân tích use case
- [ ] 4.1.1 Xác định business requirement
- [ ] 4.1.2 Task nào Claude hỗ trợ tốt, task nào không
- [ ] 4.1.3 Đo giá trị: thời gian, chất lượng, chi phí

### 4.2 Thiết kế workflow
- [ ] 4.2.1 Research & planning
- [ ] 4.2.2 Cải tiến quy trình
- [ ] 4.2.3 Phát triển giải pháp, tinh chỉnh lặp
- [ ] 4.2.4 Giữ bước review, approval, escalation
- [ ] 4.2.5 Chuẩn hoá prompt/template tái sử dụng

### 4.3 Stakeholder
- [ ] 4.3.1 Truyền đạt giá trị
- [ ] 4.3.2 Truyền đạt giới hạn và rủi ro
- [ ] 4.3.3 Mức human involvement cần thiết
- [ ] 4.3.4 Đặt kỳ vọng thực tế

---

## D5 Configuration & Knowledge Mgmt (12%) · [Claude 101](https://anthropic.skilljar.com/)

### 5.1 Project setup
- [ ] 5.1.1 Viết project instructions rõ ràng
- [ ] 5.1.2 Chọn và upload knowledge liên quan
- [ ] 5.1.3 Tổ chức các conversation trong Project
- [ ] 5.1.4 Chia sẻ Project cho team

### 5.2 Knowledge & connectors
- [ ] 5.2.1 Tổ chức file: đặt tên, bỏ trùng, bỏ bản cũ
- [ ] 5.2.2 Connectors: Google Drive, Gmail...
- [ ] 5.2.3 Quyền truy cập và phạm vi dữ liệu qua connector

### 5.3 Bảo trì cấu hình
- [ ] 5.3.1 Cập nhật instructions khi yêu cầu thay đổi
- [ ] 5.3.2 Thay file cũ (stale files)
- [ ] 5.3.3 Rà soát cấu hình định kỳ

---

## D6 Governance, Risk & Responsible Use (15%) · [AF course (bài Diligence)](https://anthropic.skilljar.com/ai-fluency-framework-foundations)

### 6.1 Use-case judgment
- [ ] 6.1.1 Nhận diện use case phù hợp
- [ ] 6.1.2 Task cần chuyên môn con người
- [ ] 6.1.3 Task không nên dùng AI
- [ ] 6.1.4 Khi nào escalate lên chuyên gia

### 6.2 Privacy & compliance
- [ ] 6.2.1 Phân loại độ nhạy dữ liệu: PII, bảo mật
- [ ] 6.2.2 Chính sách AI của tổ chức (đối chiếu policy công ty)
- [ ] 6.2.3 Quy định pháp lý (VD: GDPR)
- [ ] 6.2.4 Usage Policy của Anthropic

### 6.3 Responsible AI
- [ ] 6.3.1 Bias
- [ ] 6.3.2 Misinformation
- [x] 6.3.3 Minh bạch: công bố nội dung có AI hỗ trợ 🟡
- [ ] 6.3.4 Chịu trách nhiệm với output (accountability)

### 6.4 Diligence (4D)
- [x] 6.4.1 Creation diligence: chọn AI và cách dùng có trách nhiệm 🟡
- [x] 6.4.2 Transparency diligence: minh bạch vai trò của AI 🟡
- [x] 6.4.3 Deployment diligence: kiểm chứng trước khi dùng, chia sẻ 🟡

---

## D7 Troubleshooting & Optimization (10%) · [Best practices](https://claude.com/resources/articles/best-practices-for-prompt-engineering)

### 7.1 Chẩn đoán
- [ ] 7.1.1 Instructions mơ hồ
- [ ] 7.1.2 Thiếu context · [YT 5:40](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=340s)
- [ ] 7.1.3 Thiếu hoặc mâu thuẫn constraint
- [ ] 7.1.4 Knowledge cũ / stale files
- [ ] 7.1.5 Nguồn bịa (hallucinated sources) · [AF: Discernment](https://www.anthropic.com/ai-fluency/discernment)
- [ ] 7.1.6 Context overload: chat quá dài
- [ ] 7.1.7 Sai cách tiếp cận: sai feature hoặc model

### 7.2 Điều chỉnh
- [ ] 7.2.1 Sửa prompt, bổ sung context
- [ ] 7.2.2 Đổi format output · [YT 20:04](https://www.youtube.com/watch?v=ysPbXH0LpIE&t=1204s)
- [ ] 7.2.3 Tái cấu trúc task · [Docs: Chain of thought](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/chain-of-thought)
- [ ] 7.2.4 Đổi feature hoặc model

### 7.3 Tối ưu
- [ ] 7.3.1 Dùng feedback để cải tiến workflow
- [ ] 7.3.2 Tăng hiệu quả và độ tin cậy
