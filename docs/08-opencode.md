# 08 — Dùng OpenCode với mô hình miễn phí thay cho Claude Code

OpenCode là tác nhân AI mã nguồn mở (giấy phép MIT), chạy trên máy bạn và dùng được nhiều mô hình khác nhau. Trong OpenCode có sẵn một số mô hình **miễn phí**, ví dụ DeepSeek, nên bạn không cần gói Claude trả phí. Bộ khởi động chạy nguyên vẹn với OpenCode: vẫn các script `doctor`, `dump`, `check`, `apply`, vẫn Tasks và Git. Chỉ phần trợ lý AI là khác.

Hướng dẫn này dựa trên tài liệu workshop nội bộ của 1C Vietnam *"Bắt đầu dùng AI trong 1C"* (đã thử trên Windows 11, VS Code 1.150, OpenCode 2.5.1). Cập nhật lần cuối: 18/12/2026.

| | VS Code + Claude Code | VS Code + OpenCode |
|---|---|---|
| Mô hình | Claude (gói trả phí) | Mô hình miễn phí của OpenCode, hoặc khóa API của bạn |
| File hướng dẫn cho AI | `CLAUDE.md` | `AGENTS.md` (đã có sẵn trong repo) |
| Chỗ đặt skill | `.claude/skills/` | OpenCode tự đọc cả `.claude/skills/` và `.agents/skills/`, nên `install-skill` không cần đổi |
| Quyền chạy lệnh của AI | `.claude/settings.json` (đặt sẵn) | OpenCode hỏi bạn từng lệnh, bạn tự duyệt |
| Giao diện trong VS Code | Extension chính thức của Anthropic | Extension **cộng đồng** *OpenCode Client for VS Code* (Studio Visioneo), không phải của nhóm OpenCode |

## 0. Đọc trước: dữ liệu của bạn đi đâu

- Mọi thứ bạn hỏi, mọi tệp bạn đính kèm và mọi tệp AI đọc được đều **được gửi tới máy chủ của nhà cung cấp mô hình**. Chỉ dùng code học tập hoặc code mà bạn được phép gửi ra ngoài. **Không** dùng code hay dữ liệu của khách hàng thật.
- Danh sách mô hình miễn phí do OpenCode quản lý và thay đổi thường xuyên. Phần lớn chỉ miễn phí trong một thời gian. Điều khoản dữ liệu cũng khác nhau giữa các mô hình: tại ngày 18/12/2026, trang Zen của OpenCode ghi rằng nhà cung cấp mô hình *DeepSeek V4.1 Flash 1214 Free* không lưu dữ liệu và không dùng dữ liệu để huấn luyện, nhưng một số mô hình miễn phí khác (ví dụ *Big Pickle*) có thể dùng dữ liệu thu thập được để cải thiện mô hình. Đọc mục *Privacy* tại https://opencode.ai/docs/zen trước khi chọn mô hình.
- Không dán mật khẩu, khóa API hay chuỗi kết nối vào khung chat.

## 1. Cài đặt (Windows)

1. Cài platform 1C:Enterprise, Git và VS Code như bước 1–3 của [01 — Cài đặt](01-cai-dat.md). Có thể bỏ qua extension Claude Code.
2. Tải **OpenCode cho Windows x64** dạng ZIP từ trang phát hành của OpenCode (https://github.com/anomalyco/opencode/releases), giữ nguyên tên `opencode-windows-x64.zip` trong thư mục *Downloads*. Workshop của công ty đã thử với bản **2.5.1**. Bản mới hơn thường vẫn dùng được, nhưng nếu gặp lỗi lạ thì quay về 2.5.1.
3. Mở PowerShell (`Win + R` → `powershell`), chạy:

   ```powershell
   Expand-Archive "$HOME\Downloads\opencode-windows-x64.zip" "$HOME\.opencode\bin"
   & "$HOME\.opencode\bin\opencode.exe" --version
   ```

   **Kiểm tra:** hiện số phiên bản, ví dụ `opencode v2.5.1`.
4. Trong VS Code, mở Extensions (`Ctrl+Shift+X`), dán `@id:studiovisioneo.opencode-client-for-vs-code`, kiểm tra nhà phát hành là **Studio Visioneo**, bấm **Install**. Đóng hẳn VS Code rồi mở lại.

macOS: chọn bản OpenCode phù hợp với máy trên trang phát hành và làm theo hướng dẫn cài của OpenCode. Hướng dẫn này chưa được thử trên macOS.

## 2. Nối dự án với 1C

Giống hệt bản dùng Claude Code: làm phần nối dự án trong [01 — Cài đặt](01-cai-dat.md) gồm `doctor` → sửa `1c.env` → tạo infobase → `dump` → cài skill bằng `install-skill`. Skill được cài vào `.claude/skills/` và `.agents/skills/`; OpenCode đọc được cả hai.

## 3. Mở OpenCode và chọn mô hình

1. `Ctrl+Shift+P` → **OpenCode: Open**. Nếu được hỏi *Server URL*, để trống để OpenCode chạy trên máy bạn.
2. Bấm **New session**. Bấm tên mô hình dưới ô nhập, trong nhóm **OpenCode Free** chọn một mô hình có nhãn **Free** (ví dụ DeepSeek).
3. Bên cạnh tên mô hình có hai chế độ:
   - **Plan**: AI chỉ đọc, phân tích và lập kế hoạch, không sửa tệp dự án. Dùng khi hỏi, đọc code, tìm lỗi.
   - **Build**: AI được sửa tệp và chạy lệnh. Chỉ chuyển sang Build khi bạn đã đọc và đồng ý với kế hoạch.

   Plan **không** chặn hoàn toàn lệnh terminal: AI vẫn có thể xin chạy lệnh. Hãy đọc kỹ từng yêu cầu cấp quyền.
4. Câu đầu tiên nên gõ (ở chế độ Plan):
   > Đọc AGENTS.md, rồi cho biết cấu hình trong src/cf có những document nào. Không thay đổi gì.

## 4. Duyệt quyền chạy lệnh

OpenCode không đọc `.claude/settings.json`. Mỗi khi AI xin chạy lệnh, OpenCode hiện yêu cầu để bạn duyệt. Chọn cho phép **từng lần**, không chọn cho phép vĩnh viễn.

- Duyệt thoải mái: đọc tệp, tìm kiếm, `doctor`, `check`, `dump`.
- Đọc kỹ trước khi duyệt: `apply`, `restore-dt`, `git commit`, `git push`, mọi lệnh xóa hay ghi đè tệp, mọi lệnh tải hoặc cài phần mềm.
- Từ chối: lệnh đọc `1c.env`, lệnh làm việc ngoài thư mục dự án, lệnh đổi thiết lập toàn máy.

Quy tắc "không đọc `1c.env`" trong `AGENTS.md` chỉ là lời dặn. Đừng dùng mật khẩu thật của bạn cho infobase bài tập.

## 5. Hỏi và gỡ lỗi

Như [03 — Gỡ lỗi cùng Claude](03-go-loi-cung-claude.md): gửi nguyên văn lỗi, thao tác vừa làm và kết quả mong đợi. Breakpoint vẫn đặt trong Designer. Đối chiếu mọi câu trả lời với code thật: mở tệp bằng `Ctrl+P`, nhảy tới dòng bằng `Ctrl+G`. Tên method, property mà AI đưa ra cần kiểm tra trong Syntax assistant.

## 6. Mở rộng (cho Intern Dev và đối tác)

Tài liệu workshop còn hướng dẫn thêm bộ quy tắc 1C (`comol/ai_rules_1c`), bộ skill 1C (`Nikolay-Shirokov/cc-1c-skills`, nhánh `port-opencode`), EDT MCP, 1C:Workmate và TestPilot. Các bộ này hướng tới dự án thật, phần lớn viết bằng tiếng Nga và mặc định yêu cầu AI trả lời bằng tiếng Nga.

**Không cài các bộ này vào dự án học tập này.** Chúng thay đổi `AGENTS.md`, thêm hàng trăm tệp quy tắc và có thể làm AI bỏ qua quy tắc của skill gia sư. Hãy thử chúng trong một thư mục riêng, theo hướng dẫn của giảng viên.

## 7. Lỗi thường gặp

| Thấy | Cách xử lý |
|---|---|
| `OpenCode 2 is not installed` | Chạy `Test-Path "$HOME\.opencode\bin\opencode.exe"`, phải ra `True`. Nếu thừa một cấp thư mục trong `bin`, chuyển tệp ra đúng chỗ. Đóng hẳn VS Code rồi mở lại. Xem *View → Output → OpenCode* |
| Bấm vào lại mở khung Copilot | `Ctrl+Shift+P` → **OpenCode: Open**; kiểm tra đã cài đúng extension của Studio Visioneo |
| Không còn mô hình nhãn Free | Danh sách miễn phí đã thay đổi. Chọn mô hình miễn phí khác, hoặc dùng khóa API riêng, hoặc quay lại Claude Code |
| AI trả lời chung chung, không hỏi lộ trình | Mở phiên mới; nhắc: *"Dùng skill 1c-dev-mentor-student trong .claude/skills."* Chạy `doctor` để xem skill đã cài chưa |
| AI trả lời bằng tiếng Nga hoặc tiếng Anh | Nhắc *"Trả lời bằng tiếng Việt."* Kiểm tra bạn không cài bộ quy tắc khác vào dự án (mục 6) |
| AI tự sửa tệp `.xml` hoặc nhiều tệp | Từ chối thay đổi; nhắc *"Chỉ sửa file .bsl, theo AGENTS.md"*; trả tệp về bằng *Source Control → Discard Changes* |
| Thanh trên báo *Restricted Mode* | `Ctrl+Shift+P` → **Workspaces: Manage Workspace Trust** → **Trust** sau khi kiểm tra thư mục |
