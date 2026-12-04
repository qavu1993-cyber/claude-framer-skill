# framer-draft-pages: a Claude Code skill for building Framer pages safely

[Tiếng Việt bên dưới](#tiếng-việt)

This skill lets Claude Code build new pages in your Framer site through the official Framer
MCP, without the risks: every page is a **Draft with noindex**, nothing is **ever published**,
existing pages and components are **never edited**, and missing facts become visible
**[TBC] placeholders** instead of invented copy.

I wrote it after building draft pages for a client's Framer site with Claude Code in
December 2026. These are the rules and lessons from that work, with every client detail removed.

## What it does

1. **Looks before it builds.** Lists pages, styles and components, and measures the site's
   spacing and type so new pages match.
2. **Builds one page at a time**, desktop first, then Tablet and Phone, with native Framer
   layers (no screenshots).
3. **Stops after each page** with a short report: sources, PROPOSED copy, [TBC] left.
4. **Runs a QA pass**: checks the change list so only the new drafts changed.
5. **Writes a handoff report** you can forward to the site owner.

**Many pages? Use subagents in parallel.** Once you approve the first page's look, Claude can
hand the other pages to subagents that build them at the same time, one page each. This saves
a lot of time on a big batch. The main session keeps Step 0, the shared `v2 /` components and
the final QA, so the agents never edit the same thing.

## Install

1. Connect the official Framer MCP to Claude Code. The server is
   `https://mcp.framer.com/mcp` (Streamable HTTP). In a terminal:

   ```
   claude mcp add --transport http --scope user framer https://mcp.framer.com/mcp
   ```

   Start Claude Code, type `/mcp`, pick `framer` and sign in to Framer in the browser to
   approve the connection. `claude mcp list` should then show Framer as connected. Start a new
   Claude Code session. Framer's guide:
   https://www.framer.com/help/articles/getting-started-with-framer-mcp/

2. Copy the `framer-draft-pages` folder into `~/.claude/skills/` (all projects) or into
   `.claude/skills/` of one project.

3. Fill in `framer-draft-pages/templates/brief.md` and send it to Claude Code with
   "build these pages in Framer".

## Good to know

- Claude still needs edit access to the project, and it can see every project your Framer
  account can see. Name the project in the brief.
- You (or the site owner) review the drafts and publish. The skill never does.

## Author

QuynhAnh Vu, Agentic Marketer: https://anhquynhvu.com

License: MIT.

---

## Tiếng Việt

Skill này giúp Claude Code dựng trang mới trên site Framer của bạn qua Framer MCP chính thức,
mà vẫn an toàn. Mọi trang đều là **bản nháp (Draft) và chặn Google index**. Skill **không bao
giờ bấm Publish**, **không sửa** trang hay component đang có. Chỗ nào thiếu thông tin thì để
**[TBC]** rõ ràng, không tự bịa nội dung.

Mình viết skill này sau khi dùng Claude Code dựng các trang nháp trên Framer cho một khách
hàng vào tháng 12/2026. Đây là các quy tắc và bài học từ dự án đó, đã bỏ hết thông tin
của khách hàng.

**Skill làm gì:**
1. Xem kỹ site trước khi dựng: danh sách trang, style, component, khoảng cách và cỡ chữ, để
   trang mới trông giống trang cũ.
2. Dựng từng trang một, máy tính trước rồi đến tablet và điện thoại, bằng layer Framer thật
   chứ không dán ảnh chụp.
3. Dừng sau mỗi trang để báo cáo: nguồn nội dung, chữ Claude tự đề xuất (PROPOSED), các ô [TBC].
4. Kiểm tra lần cuối: danh sách thay đổi chỉ được có các trang nháp mới.
5. Viết báo cáo bàn giao để bạn gửi cho chủ site.

**Nhiều trang thì chạy subagent song song.** Sau khi bạn duyệt giao diện trang đầu tiên,
Claude có thể giao các trang còn lại cho nhiều subagent dựng cùng lúc, mỗi agent một trang.
Cách này tiết kiệm được rất nhiều thời gian khi làm nhiều trang. Phiên chính vẫn giữ phần xem
site ban đầu, các component "v2 /" dùng chung và bước kiểm tra cuối, để các agent không sửa
chồng lên nhau.

**Cài đặt:** làm theo 3 bước ở phần tiếng Anh phía trên. Kết nối Framer MCP, chép thư mục
`framer-draft-pages` vào `~/.claude/skills/`, rồi điền file `templates/brief.md` và gửi cho
Claude Code.

Tác giả: QuynhAnh Vu, https://anhquynhvu.com
