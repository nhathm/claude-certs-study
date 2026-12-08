# Agent, workflow và các thay đổi API cần nhớ

Dùng chung cho Associate (D1, D3), Developer và Architect. _Đồng bộ từ thread "học Claude cert & hỏi đáp", 24/11/2026._

## Workflow vs Agent

| | Workflow | Agent |
|---|---|---|
| Ai quyết định các bước | Người viết sẵn: 1 → 2 → 3 | AI tự quyết bước tiếp theo dựa trên kết quả vừa nhận |
| Hợp khi | Quy trình cố định, cần ổn định, dễ đoán | Việc mở, không biết trước bao nhiêu bước |
| Ví dụ | Email → phân loại → gửi template | "Tìm nguyên nhân crash này và sửa" |

*Workflow: AI đi theo đường mình vẽ. Agent: AI tự tìm đường tới đích mình đặt.* Thực tế nhiều hệ thống là lai.

## Vòng lặp agent

```
Mục tiêu → AI nghĩ bước tiếp theo → gọi tool → nhận kết quả, đánh giá
              ▲                                         │
              └───────────── chưa xong ─────────────────┘
                                xong → trả kết quả
```

Ví dụ agent điều tra crash: đọc crash log → search codebase → nghi race condition → xem git blame/PR → viết fix, chạy test (fail thì tự quay lại) → tạo merge request.

## Cách kích hoạt (trigger)

| Trigger | Ví dụ |
|---|---|
| Tin nhắn chat | "@bot điều tra crash VGA-xxxx" trên Slack |
| Nút / API | Nút "Auto-investigate" trên Jira gọi API |
| Lịch | Mỗi đêm tổng hợp crash mới |
| Sự kiện (webhook) | MR mới trên GitLab → agent tự review |

## Agent ≠ Agency

Agency là kiểu tương tác trong khung 4D (AI làm thay theo cách người đã thiết lập); agent là hệ thống kỹ thuật. Chi tiết: `01-associate-ccao-f/lessons/d1-ai-fluency-4d.md` mục 2.

## Thay đổi API cần nhớ

- **Prefill bị bỏ từ Claude 4.6+**: request có message cuối là role `assistant` trả lỗi 400. Thay bằng structured outputs, chỉ dẫn trong system prompt, hoặc `output_config.format`. Migrate chỉ đổi model ID có thể hỏng ngay ở bước validate request. Nguồn: [Migration guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide).
- "Think step by step" trong prompt → nay dùng extended/adaptive thinking với tham số effort.
