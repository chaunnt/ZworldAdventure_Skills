---
name: cach-lap-trinh-quy-trinh-chuan-bi-nop-danh-ba-connector-anthropic
description: Quy trình rà và sửa một MCP server để nộp danh bạ connector của Anthropic (claude.ai/directory/manage) - tách tool đọc/ghi, annotation, mô tả trung tính, OAuth, cầu nối API, soạn hồ sơ nộp. Dùng khi chủ connector muốn đăng ký làm nhà cung cấp MCP trên Claude.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: quy-trinh
  uses: "cach-lap-trinh-oauth-mcp-connector-claude-dcr-cimd-pkce, cach-lap-trinh-cau-noi-swagger-thanh-mcp-khong-viet-wrapper, cach-to-chuc-cong-viec-clone-push-repo-github-nong-an-toan"
  summary: "[Quy trình] Chuẩn bị nộp danh bạ connector Anthropic: tách call_api đọc/ghi/xoá, title + hint, tên ≤64, mô tả trung tính, OAuth, ẩn API chuyển tiền, test, PR, hồ sơ nộp."
  keywords: "Anthropic connector directory, nộp connector, review criteria, readOnlyHint, destructiveHint, title, tách tool đọc ghi, prompt injection, test account, privacy policy"
---

# Quy trình chuẩn bị nộp danh bạ connector của Anthropic

Tài liệu gốc: https://claude.com/docs/connectors/building/review-criteria và .../submission

1. **Rà tool thực sự lộ ra** (gọi `tools/list` ở endpoint mà người dùng sẽ thêm, không chỉ đọc code). Ghi lại: tool nào nhận `method` (vừa GET vừa POST là bị từ chối), tool thiếu `title` / hint, tên > 64 ký tự, mô tả có câu dặn Claude cách hành xử ("LUÔN gọi...", "phải hỏi xác nhận...", "làm theo agentGuideline").
2. **Tách tool gọi API chung** thành `call_api_read` (readOnlyHint true), `call_api_write`, `call_api_delete` (destructiveHint true), **bỏ tham số method**: server tự lấy method của endpoint theo path. Tra cứu trả `callTool` để agent biết dùng tool nào; gọi sai nhóm trả mã lỗi kèm `expectedTool`. Route khai báo được `mcpAction` để ghi đè cách phân loại theo tên. Sau khi tách, in danh sách endpoint theo nhóm để chủ repo soát (tên tiếng Việt như `layDanhSach`, `xemChiTiet` cũng là đọc).
3. **Mô tả tool** chỉ nói tool làm gì; tool nhận path/body tự do phải có **tên hoặc link tài liệu API đích**. Hướng dẫn xác nhận dựa vào annotation, không viết trong mô tả.
4. **Tool theo module**: tên ≤ 64 ký tự (tiền tố cắt + hash), `title` từ dòng đầu mô tả, annotation theo nhóm.
5. **OAuth** theo skill `cach-lap-trinh-oauth-mcp-connector-claude-dcr-cimd-pkce`. Giữ kết nối apikey cũ cho chủ server. Kết nối OAuth chỉ mở phần dữ liệu thuộc tài khoản đăng nhập.
6. **API của hệ thống khác** theo skill `cach-lap-trinh-cau-noi-swagger-thanh-mcp-khong-viet-wrapper`. Ẩn nhóm API chuyển tiền, tạo ảnh / video / audio bằng AI (danh bạ không nhận). Cân nhắc ẩn nhóm dữ liệu nhạy cảm.
7. **Test** cục bộ (không có node_modules thì chạy spec bằng node:test, giả SDK MCP bằng require stub), sửa test cũ theo tên tool mới, **mở PR, không merge** khi main tự deploy; chủ repo merge.
8. **Sau deploy**: thêm connector tuỳ chỉnh trong Claude, gọi thử từng tool (hoặc MCP Inspector).
9. **Hồ sơ nộp** (chủ connector tự bấm nộp): URL https universal, domain khớp thương hiệu dịch vụ; listing (tên ≤100, one-liner ≤200, mô tả ≤2.000, 1-5 danh mục, link tài liệu công khai, privacy policy, email hỗ trợ, icon, slug cố định); use cases; công ty; Authentication = OAuth (DCR/CIMD, không cần client secret); Data handling (API first-party hay proxy); **tài khoản test có dữ liệu thật** nhập trên cổng; 7 mục compliance.
