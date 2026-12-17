# dot-cli

Giao task cho **ChatGPT Dot** (personal agent của OpenAI) từ terminal/script, không cần mở app.

Dùng cùng API nội bộ mà Codex CLI gọi cho `/dot` (xem `codex-rs/tui/src/dot/transport.rs` trong [openai/codex](https://github.com/openai/codex)). Chỉ cần Python 3 stdlib.

> ⚠️ API nội bộ, chưa công bố — OpenAI có thể đổi bất cứ lúc nào.

## Yêu cầu
- Tài khoản ChatGPT có Dot.
- [Codex CLI](https://github.com/openai/codex) đã `codex login` bằng tài khoản đó (`~/.codex/auth.json` có `auth_mode: chatgpt`).

## Cài
```sh
curl -fsSL https://raw.githubusercontent.com/turler/dot-cli/main/dot -o ~/.local/bin/dot
chmod +x ~/.local/bin/dot
```

## Dùng
```sh
dot info                          # Dot chính + room id
dot tail -n 10                    # tin gần nhất
dot send "task..." --wait         # gửi và chờ Dot trả lời (mặc định 1800s)
dot send "..." --reply-to MSG_ID  # trả lời trong thread
dot wait --after MSG_ID           # chờ tin mới của Dot sau MSG_ID
```

Env: `DOT_ROOM` (ghi đè room), `CODEX_HOME`, `DOT_BASE` (mặc định `https://chatgpt.com/backend-api`).

Tin gửi qua CLI hiện chung room với giao diện Dot trong app ChatGPT.

## Ghi chú
- Token hết hạn → mở `codex` một lần để refresh (script chưa tự refresh).
- `limit` của `/messages` tối đa 32.
- Dot thường trả lời xác nhận ngay, báo cáo kết quả ở tin sau → dùng `dot wait --after <id>`.

## API
Base `https://chatgpt.com/backend-api`, header `Authorization: Bearer <access_token>`, `ChatGPT-Account-Id: <account_id>`.

| Method | Path | |
|---|---|---|
| GET | `/tbo/primary` | Dot chính, `selection.messaging_room_id` |
| GET | `/tbo?limit=25` | danh sách Dot |
| GET | `/messaging/rooms/{room}/messages?limit=≤32&after=&before=` | tin nhắn |
| POST | `/messaging/rooms/{room}/messages` | `{"content":{"text":..,"attachments":[]},"request_id":U,"idempotency_token":U}` |
| POST | `/messaging/rooms/{room}/live` | SSE realtime |
