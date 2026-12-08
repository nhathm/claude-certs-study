# Claude Certified Associate – Foundations (CCAO-F)

| | |
|---|---|
| Đối tượng | Người dùng Claude cho công việc hằng ngày |
| Format | **70 câu** (60 tính điểm + 10 không tính điểm, không được báo câu nào), trắc nghiệm một đáp án và nhiều đáp án, scenario-based |
| Thời gian | 120 phút (~1 phút 43 giây/câu) |
| Điểm đậu | 720 / 1000 |
| Giá | $99 |
| Hiệu lực | 12 tháng |
| Exam guide | **v1.1, hiệu lực từ 07/12/2026**, tải trên Partner Academy (chọn bản "Effective December 7, 2026") |

> ⚠️ Đề đổi từ **07/12/2026**: 60 → 70 câu, 7 → 6 domain, trọng số mới, 3 câu mẫu đều mới (mô tả một lỗi hoặc ràng buộc rồi hỏi cách xử lý). Thời gian, điểm đậu, giá giữ nguyên. Thông tin dưới đây lấy từ nguồn bên thứ ba (timolabs.dev, preporato.com) kiểm tra 08/12; **đối chiếu PDF chính thức**.

## 6 domain và trọng số (từ 07/12/2026)

| # | Domain | Trọng số | Kỹ năng chính (theo nguồn bên thứ ba) |
|---|---|---|---|
| D1 | Task Definition and Prompting | 15% | Prompt đủ role, context, task, format; chia deliverable lớn thành prompt theo giai đoạn có checkpoint; chẩn đoán output yếu → sửa tiếp, làm lại hay đổi cách |
| D2 | Output Evaluation and Quality Control | **20%** | Phân loại output (dùng ngay / cần sửa / cần người sửa); kiểm trích dẫn và chi tiết; mức review theo hậu quả và nội bộ/bên ngoài; chọn format output (inline, artifact, structured data, kết quả chạy code, Skill document) |
| D3 | Capability, Model, and Context Selection | 15% | Chọn tổ hợp capability; model tier + effort level; xem, sửa, xoá memory, khi nào dùng incognito |
| D4 | Workflow Design and Integration | **18%** | Từ yêu cầu → nghiên cứu có trích dẫn → phân tích → kế hoạch; gắn nhãn bước AI-executed / human-retained / human-reviewed; workflow đồng nghiệp tiếp quản được; giải thích năng lực và giới hạn cho stakeholder |
| D5 | Configuration and Knowledge Management | 15% | Đặt yêu cầu vào instructions, knowledge hay Skill; upload hay connector; instructions cố định; truy nguyên chất lượng giảm (instructions, knowledge cũ, phiên bản Skill, memory) |
| D6 | Responsible Use, Data Protection, and Governance | **17%** | Phân loại use case: phù hợp / phù hợp nếu có safeguard / không phù hợp; de-identify trước khi upload, memory controls; phân biệt policy gap và training gap |

### Đối chiếu với guide cũ (v1.0, 07/2026, hiệu lực đến 06/12/2026)

| Cũ | % | Mới | % |
|---|---|---|---|
| D1 Prompting and Task Execution | 14 | D1 Task Definition and Prompting | 15 |
| D2 Output Evaluation and Validation | 21 | D2 Output Evaluation and Quality Control | 20 |
| D3 Product and Model Selection | 12 | D3 Capability, Model, and Context Selection | 15 |
| D4 Workflow Integration and Solution Design | 16 | D4 Workflow Design and Integration | 18 |
| D5 Configuration and Knowledge Management | 12 | D5 Configuration and Knowledge Management | 15 |
| D6 Governance, Risk, and Responsible Use | 15 | D6 Responsible Use, Data Protection, and Governance | 17 |
| D7 Troubleshooting and Optimization | 10 | Bỏ; chia vào D1 (chẩn đoán prompt) và D5 (cấu hình xuống cấp) | – |

## Khung 4D (AI Fluency) ánh xạ vào domain

| D | Nghĩa | Domain |
|---|---|---|
| Delegation | Quyết định giao gì cho AI | D1, D4 (nhãn AI-executed / human-retained / human-reviewed) |
| Description | Mô tả cho AI hiểu (Product / Process / Performance) | D1 |
| Discernment | Đánh giá output (Product / Process / Performance) | D2 |
| Diligence | Chịu trách nhiệm (Creation / Transparency / Deployment) | D6 (và mức review theo hậu quả ở D2) |

Đề thi kiểm tra phán đoán tình huống ("cách **tốt nhất** là gì"), không kiểm tra nhớ tính năng.
