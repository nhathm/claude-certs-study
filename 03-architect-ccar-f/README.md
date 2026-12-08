# Claude Certified Architect – Foundations (CCAR-F, trước là CCA-F)

_Trạng thái: chưa bắt đầu. Học sau Developer._

| | |
|---|---|
| Đối tượng | Solution architect thiết kế, xây hệ thống agent với Claude |
| Format | 60 câu, rút từ 4 trong 6 scenario |
| Thời gian | 120 phút |
| Điểm đậu | 720 / 1000 (thang 100–1000) |
| Giá | $125 (trước partner discount) |
| Hiệu lực | 12 tháng; gia hạn đúng hạn là bài đánh giá miễn phí |
| Exam guide | Bản 07/2026, tải trên Partner Academy (có task statements, câu mẫu, bài tập) |

> Đợt cập nhật 07/12/2026 **không** đổi đề CCAR-F (vẫn 60 câu, 5 domain).

## 5 domain

| # | Domain | Trọng số |
|---|---|---|
| D1 | Agentic Architecture & Orchestration | **27%** |
| D2 | Claude Code Configuration & Workflows | 20% |
| D3 | Prompt Engineering & Structured Output | 20% |
| D4 | Tool Design & MCP Integration | 18% |
| D5 | Context Management & Reliability | 15% |

## Plan sơ bộ (rút còn ~4 tuần vì API/MCP đã học ở Developer)

| Tuần | Trọng tâm | Học gì |
|---|---|---|
| 1 | Agentic Architecture (27%) | Agent SDK: agentic loop, `stop_reason`, subagents; pattern chaining, routing, parallelization, orchestration, fallback |
| 2 | Claude Code (20%) | Khoá *Claude Code in Action*: thứ bậc CLAUDE.md, settings/permissions, hooks, slash commands, subagents, skills, headless/CI |
| 3 | Context & Reliability (15%) + Structured Output (20%) | Prompt caching, context window, retry/error handling, structured output |
| 4 | Ôn + thi thử | Câu mẫu trong exam guide, ôn domain yếu |

Đề thiên về quyết định kiến trúc: luôn tự hỏi "tình huống X chọn pattern nào, vì sao".
