<!-- vlc-disable: CAL001, DIA001 -->

# Glossary — engineering and product terms

Two tables. The first is machine-readable: `validate_copy.py` parses it, so every row is a
lint rule and adding a row needs no code change. The second is guidance the linter cannot
enforce.

An optional `Severity` column overrides the default. Use `error` for a calque no native
engineer would ever write, `warn` for one that is merely unidiomatic or context-dependent.

## Calques that mark machine translation

<!-- machine-readable: glossary -->

| EN | ❌ Calque | ✅ Native usage | Severity |
|---|---|---|---|
| commit | `cam kết` | `commit` | warn |
| deploy to production | `triển khai đến sản xuất` | `deploy lên production` | error |
| deploy to staging | `triển khai đến dàn dựng` | `deploy lên staging` | error |
| merge | `hợp nhất nhánh` | `merge` | error |
| bug | `con bọ` | `bug` | warn |
| message queue | `hàng đợi thông điệp` | `message queue` | error |
| sprint | `chạy nước rút` | `sprint` | error |
| backlog | `tồn đọng` | `backlog` | warn |
| roadmap | `bản đồ đường` | `lộ trình` | error |
| onboarding | `lên tàu` | `onboarding` | warn |
| empty state | `trạng thái trống` | `màn hình trống` | error |
| as a user | `như một người dùng` | `là người dùng` | error |
| pull request | `yêu cầu kéo` | `pull request` | error |
| rollback | `cuộn lại` | `rollback` | warn |
| hotfix | `sửa nóng` | `hotfix` | warn |
| endpoint | `điểm cuối` | `endpoint` | warn |
| timeout | `hết giờ` | `timeout` | warn |
| deadline | `hạn chót cuối cùng` | `deadline` | warn |
| stakeholder | `người nắm giữ cổ phần` | `stakeholder` | error |
| user story | `câu chuyện người dùng` | `user story` | error |
| release notes | `ghi chú phát hành` | `release notes` | warn |
| dark mode | `chế độ tối tăm` | `chế độ tối` | error |
| log in | `đăng nhập vào trong` | `đăng nhập` | error |
| sign out | `ký ra` | `đăng xuất` | error |
| refresh the page | `làm tươi trang` | `tải lại trang` | error |
| something went wrong | `cái gì đó đã đi sai` | `đã có lỗi xảy ra` | error |

## User-facing product strings

These are the strings a user reads. They get translated, and there are settled conventions —
do not invent new ones.

| EN | ✅ Vietnamese |
|---|---|
| Try again | `Thử lại` |
| Loading… | `Đang tải…` |
| Saving… | `Đang lưu…` |
| Saved | `Đã lưu` |
| Delete | `Xoá` |
| Cancel | `Huỷ` |
| Confirm | `Xác nhận` |
| Settings | `Cài đặt` |
| Sign in | `Đăng nhập` |
| Sign up | `Đăng ký` |
| Sign out | `Đăng xuất` |
| Forgot password | `Quên mật khẩu` |
| Search | `Tìm kiếm` |
| No results | `Không có kết quả` |
| Nothing here yet | `Chưa có gì ở đây` |
| Copy link | `Sao chép liên kết` |
| Download | `Tải xuống` |
| Upload | `Tải lên` |
| Permission required | `Cần cấp quyền` |
| Allow | `Cho phép` |
| Not now | `Để sau` |
| Learn more | `Tìm hiểu thêm` |
| What's new | `Có gì mới` |
| Fixed | `Đã sửa` |
| Improved | `Đã cải thiện` |
| Added | `Đã thêm` |

`Xoá`/`Huỷ` are written kiểu mới here to match the repo default. `Xóa`/`Hủy` are equally
correct — just do not mix the two styles inside one product.

## AI search, GEO and generated-report products

Products that measure what ChatGPT, Gemini or other AI assistants say about a business (GEO,
"AI visibility", AI SEO tools) have no settled Vietnamese yet, so each team invents its own and
then drifts: one screen says `nêu tên`, the next `gọi tên`, the email `nhắc đến`. Pick one term
per concept, write it down, and hold it in the UI, the generated report and the alert email.
The table is a tested starting point from a shipped product for Vietnamese small-business
owners.

| EN | ✅ Vietnamese | Notes |
|---|---|---|
| AI answer | `câu trả lời của AI` / `câu trả lời AI` | The short form only where space is tight |
| AI assistant / engine (ChatGPT, Gemini) | `công cụ AI` | Not `động cơ`, not `máy` |
| AI visibility | `độ hiện diện trên AI` | Not `hiển thị trên AI`, `mức độ xuất hiện` |
| GEO (generative engine optimization) | `GEO (tối ưu cho công cụ AI tạo sinh)` | Expand once, then `GEO` |
| mention / be mentioned | `nhắc tên` / `được nhắc tên` | Bare `nhắc bạn` also reads as "remind you"; `nêu tên` and `gọi tên` drift from it |
| recommend | `giới thiệu` | |
| competitor | `đối thủ` | The report's leader is `đối thủ dẫn đầu`, never `đứng đầu` or `hàng đầu` |
| cite / cited source | `trích dẫn` / `nguồn trích dẫn` | Not `dẫn nguồn` |
| source gap | `nguồn còn thiếu` | Not `khoảng trống nguồn tin` |
| snapshot (one-page summary) | `bản tóm tắt` | Not `ảnh chụp`, which is a photo |
| a check (one run, counted against a quota) | `lượt kiểm tra` | `Còn 2 lượt kiểm tra hôm nay` |
| a check, in time order | `lần kiểm tra` | Only with `đầu`, `trước`, `gần nhất`, `tới` |
| score as a share | `3/12 câu trả lời` | Not `3 trên 12`; `tỷ lệ` for the percentage |
| tracked brand | `thương hiệu đang theo dõi` | |
| Google Business Profile | `hồ sơ Google Maps` | What owners call it; add `(Google Business Profile)` once |
| directory / review site | `danh bạ` / `trang đánh giá` | Not `review` in UI copy |
| done-for-you service | `Làm giúp bạn` | Not `làm hộ`, which reads as a favour |
| white-label PDF | `PDF gắn logo riêng` | |
| Prepared by | `Đơn vị thực hiện:` | Never `thực hiện bởi` (passive calque, `CAL001`) |
| share link | `link chia sẻ` | Small-business owners say `gửi link`; legal prose may keep `đường dẫn` |

**Reports written from AI answers.** State what was observed, not what the AI "thinks":
`ChatGPT và Gemini nhắc tên X trong 3/12 câu trả lời`, not `AI đánh giá X thấp`. Never promise
the outcome a fix will have: `cam kết phần việc bàn giao, không cam kết AI sẽ nhắc tên bạn`.
A guarantee that an AI will recommend a business is an unprovable claim under the same
Luật Quảng cáo logic as a superlative.
