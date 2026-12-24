# ZworldAdventure_Skills

Thư viện **skill cho AI agent** của Z-World Adventure, viết theo chuẩn mở [Agent Skills](https://agentskills.io) —
dùng được với Claude, ChatGPT, Gemini, Codex, Cursor, Copilot...

- Website: https://chaunnt.github.io/ZworldAdventure_Skills/ (bật GitHub Pages: Settings → Pages → Deploy from branch `main`, thư mục `/`)
- Cho AI: [`llms.txt`](llms.txt) · [`skills.json`](skills.json) · [`AGENTS.md`](AGENTS.md)

## Skill hiện có

<!-- SKILLS:START -->
| Skill | Danh mục | Tóm tắt |
|---|---|---|
| [`cach-viet-van-ban-hoc-tu-ban-nguoi-duyet-sua-chu-do`](skills/cach-viet-van-ban-hoc-tu-ban-nguoi-duyet-sua-chu-do/SKILL.md) | Cách viết văn bản | [Đơn lẻ] Học từ bản người duyệt sửa: tách chữ đỏ trong PDF, so diff cấp từ với bản gốc, quy chỗ sửa về nguyên tắc, cập nhật skill. |
| [`cach-viet-van-ban-nam-nguyen-tac-loi-van-gui-co-quan-nha-nuoc`](skills/cach-viet-van-ban-nam-nguyen-tac-loi-van-gui-co-quan-nha-nuoc/SKILL.md) | Cách viết văn bản | [Đơn lẻ] 5 nguyên tắc lời văn gửi cơ quan nhà nước: vị thế cầu thị, khẳng định có căn cứ, thuật ngữ pháp lý, ngôn ngữ ngân sách, câu đủ thành phần. |
| [`cach-viet-van-ban-quy-trinh-ho-so-de-xuat-gui-co-quan-nha-nuoc`](skills/cach-viet-van-ban-quy-trinh-ho-so-de-xuat-gui-co-quan-nha-nuoc/SKILL.md) | Cách viết văn bản | [Quy trình] Soạn, sửa bộ hồ sơ đề xuất gửi cơ quan nhà nước: khuôn cơ quan nhận, bố cục, căn cứ, phụ lục báo giá, tô vàng, phiên bản, rút kinh nghiệm. |
| [`cach-viet-van-ban-phuong-an-ky-thuat-du-an-html5-can-cu-phap-ly`](skills/cach-viet-van-ban-phuong-an-ky-thuat-du-an-html5-can-cu-phap-ly/SKILL.md) | Cách viết văn bản | [Đơn lẻ] Soạn bản trình bày phương án kỹ thuật dự án CNTT bằng HTML5 in A4: khung 11 mục, danh mục căn cứ pháp lý có mức kiểm tra, mã CC dẫn chiếu, 4 trang mẫu. |
| [`cach-viet-van-ban-catalogue-san-pham-html5-in-a4`](skills/cach-viet-van-ban-catalogue-san-pham-html5-in-a4/SKILL.md) | Cách viết văn bản | [Đơn lẻ] Soạn catalogue, brochure sản phẩm bằng HTML5 in A4: 2 màu vàng + xanh, chữ Be Vietnam Pro/Roboto, lề 18,5mm, thư viện khối và file mẫu. |
| [`cach-viet-van-ban-sua-file-word-to-vang-phan-sua-giu-mot-ban`](skills/cach-viet-van-ban-sua-file-word-to-vang-phan-sua-giu-mot-ban/SKILL.md) | Cách viết văn bản | [Đơn lẻ] Sửa .docx giữ định dạng, tô vàng chỗ sửa, soát bản in, lưu phiên bản mới vào thư mục dự thảo và xoá bản cũ ngay. |
| [`cach-viet-van-ban-the-thuc-van-ban-hanh-chinh-ndcp30-2020`](skills/cach-viet-van-ban-the-thuc-van-ban-hanh-chinh-ndcp30-2020/SKILL.md) | Cách viết văn bản | [Đơn lẻ] Checklist thể thức văn bản hành chính theo NĐ 30/2020/NĐ-CP: Kính gửi, Nơi nhận, ngày tháng, phụ lục, liệt kê, lề, cỡ chữ. |
| [`cach-viet-van-ban-quy-pham-phap-luat-ndcp78-2025`](skills/cach-viet-van-ban-quy-pham-phap-luat-ndcp78-2025/SKILL.md) | Cách viết văn bản | Thể thức, kỹ thuật trình bày văn bản QPPL theo NĐ 78/2025/NĐ-CP: cỡ chữ, vị trí, số ký hiệu, ký, nơi nhận, sơ đồ A4. |
| [`cach-viet-van-ban-skill-ai-da-nen-tang`](skills/cach-viet-van-ban-skill-ai-da-nen-tang/SKILL.md) | Cách viết văn bản | Quy chuẩn tạo skill đa nền tảng (Claude, ChatGPT, Gemini), chuyển tài liệu/PDF thành skill và đóng gói. |
| [`cach-to-chuc-cong-viec-chia-nho-viec-va-ghi-kinh-nghiem-skill`](skills/cach-to-chuc-cong-viec-chia-nho-viec-va-ghi-kinh-nghiem-skill/SKILL.md) | Cách tổ chức công việc | [Quy trình] Gốc của mọi việc: tra skill có sẵn, chia việc lớn thành skill đơn lẻ + skill quy trình, ghi kinh nghiệm lại vào repo. |
| [`cach-to-chuc-cong-viec-clone-push-repo-github-nong-an-toan`](skills/cach-to-chuc-cong-viec-clone-push-repo-github-nong-an-toan/SKILL.md) | Cách tổ chức công việc | [Đơn lẻ] Clone repo GitHub depth 3, kiểm tra public/private trước khi lưu data, commit + push an toàn từ bản clone nông. |
| [`cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash`](skills/cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash/SKILL.md) | Cách tổ chức công việc | [Đơn lẻ] Kết nối tài khoản qua connector Dịch vụ công: tạo link form chung, người dùng tự nhập, lấy credentialHash, gọi API bằng hash; không hỏi mật khẩu. |
| [`cach-quan-ly-du-lieu-luu-ket-qua-loc-va-du-lieu-tam`](skills/cach-quan-ly-du-lieu-luu-ket-qua-loc-va-du-lieu-tam/SKILL.md) | Cách quản lý dữ liệu | [Đơn lẻ] Lưu kết quả lọc vào 04_ket-qua-loc/ và data tạm vào 03_du-lieu-tam/ theo thư mục <ngày>_<mô-tả> kèm README. |
| [`cach-quan-ly-du-lieu-nhap-bo-du-lieu-vao-kho-kem-readme-chi-muc`](skills/cach-quan-ly-du-lieu-nhap-bo-du-lieu-vao-kho-kem-readme-chi-muc/SKILL.md) | Cách quản lý dữ liệu | [Đơn lẻ] Nhập file data vào kho private đúng thư mục: tạo README thư mục lá, cập nhật structure.json, build catalog.json, commit. |
| [`cach-quan-ly-du-lieu-quy-trinh-tim-kiem-loc-data-khach-hang`](skills/cach-quan-ly-du-lieu-quy-trinh-tim-kiem-loc-data-khach-hang/SKILL.md) | Cách quản lý dữ liệu | [Quy trình] Tìm/lọc data khách hàng: lấy kho data private → đọc chỉ mục → mở đúng file → lọc → lưu kết quả, không đi tìm lại. |
| [`cach-quan-ly-du-lieu-tra-cuu-chi-muc-truoc-khi-mo-file`](skills/cach-quan-ly-du-lieu-tra-cuu-chi-muc-truoc-khi-mo-file/SKILL.md) | Cách quản lý dữ liệu | [Đơn lẻ] Đọc catalog.json/structure.json để chọn đúng file, tìm giá trị bằng scripts/search.py; KHÔNG mở từng file để dò. |
| [`cach-quan-ly-du-lieu-doc-excel-danh-sach-doanh-nghiep`](skills/cach-quan-ly-du-lieu-doc-excel-danh-sach-doanh-nghiep/SKILL.md) | Cách quản lý dữ liệu | [Đơn lẻ] Đọc/lọc Excel DS doanh nghiệp kiểu cơ quan nhà nước: tìm dòng tiêu đề, MST dạng chuỗi, cột công thức ra None. |
| [`cach-kiem-tra-ke-toan-lay-so-lieu-misa-bang-credential-hash`](skills/cach-kiem-tra-ke-toan-lay-so-lieu-misa-bang-credential-hash/SKILL.md) | Cách kiểm tra kế toán | [Đơn lẻ] Lấy số MISA qua connector Dịch vụ công bằng credentialHash (bản mới, không mật khẩu): kết nối qua form chung, chọn đúng sổ, dashboard theo kỳ. |
| [`cach-kiem-tra-ke-toan-lay-so-lieu-misa-qua-connector-dvc`](skills/cach-kiem-tra-ke-toan-lay-so-lieu-misa-qua-connector-dvc/SKILL.md) | Cách kiểm tra kế toán | [Đơn lẻ] Lấy số MISA qua connector Dịch vụ công: login 2FA, chọn đúng database, gọi dashboard 2 lần, đọc item_code; bẫy nhầm sổ, không có tham số kỳ. |
| [`cach-kiem-tra-ke-toan-quy-trinh-soat-so-nhieu-nam-nhieu-database`](skills/cach-kiem-tra-ke-toan-quy-trinh-soat-so-nhieu-nam-nhieu-database/SKILL.md) | Cách kiểm tra kế toán | [Quy trình] Soát sổ kế toán nhiều năm, nhiều database: chạy thử nhỏ, chia phiên theo lịch, đối chiếu đầu/cuối kỳ liên sổ, truy tới tháng, chốt báo cáo rủi ro. |
| [`cach-tra-cuu-thong-tin-email-co-quan-nha-nuoc-34-tinh`](skills/cach-tra-cuu-thong-tin-email-co-quan-nha-nuoc-34-tinh/SKILL.md) | Cách tra cứu thông tin | [Đơn lẻ] Lập bảng email/SĐT cơ quan nhà nước 34 tỉnh: tìm danh sách tổng hợp trước, đọc footer cổng bằng WebFetch, chia 4 nhóm tỉnh chạy song song, ghi nguồn. |
| [`cach-lap-trinh-wrapper-airbnb-host-dang-nhap-vps-otp-gmail-gia`](skills/cach-lap-trinh-wrapper-airbnb-host-dang-nhap-vps-otp-gmail-gia/SKILL.md) | Cách lập trình | [Đơn lẻ] Airbnb host qua wrapper Dịch vụ công: đăng nhập trình duyệt VPS, OTP qua Gmail, nhập cookie hoặc fetchScript; xem, sửa giá, giá thông minh. |
| [`cach-lap-trinh-chon-cach-thao-tac-airbnb-api-chrome-may-ao`](skills/cach-lap-trinh-chon-cach-thao-tac-airbnb-api-chrome-may-ao/SKILL.md) | Cách lập trình | [Quy trình] Chọn cách thao tác Airbnb rẻ token nhất: form ủy quyền, API + đăng nhập server/máy ảo, trình duyệt desktop, cuối cùng máy ảo tay (Chrome tạm tắt). |
| [`cach-lap-trinh-wrapper-caprover-danh-sach-app-domain-repo-nhanh`](skills/cach-lap-trinh-wrapper-caprover-danh-sach-app-domain-repo-nhanh/SKILL.md) | Cách lập trình | [Đơn lẻ] Liệt kê app CapRover (tên, domain, repo, nhánh) qua wrapper Dịch vụ công bằng credentialHash; API v2 login + appDefinitions, bỏ secret. |
| [`cach-lap-trinh-quy-trinh-thong-ke-theo-tram-backend-va-web`](skills/cach-lap-trinh-quy-trinh-thong-ke-theo-tram-backend-va-web/SKILL.md) | Cách lập trình | [Quy trình] Tính năng qua 2 repo: xác định repo web, sửa backend + API advanceUser, tách tab con, bảng có lọc, build, mở 2 PR trỏ nhau. |
| [`cach-lap-trinh-them-api-advanceuser-gioi-han-du-lieu-theo-tram`](skills/cach-lap-trinh-them-api-advanceuser-gioi-han-du-lieu-theo-tram/SKILL.md) | Cách lập trình | [Đơn lẻ] Thêm API advanceUser lọc theo trạm đăng nhập: ép stationId ở manager, chặn bản ghi trạm khác, migrate cột stationId và điền lại dữ liệu cũ. |
| [`cach-lap-trinh-them-che-do-demo-mode-web-react-model-du-lieu-mau`](skills/cach-lap-trinh-them-che-do-demo-mode-web-react-model-du-lieu-mau/SKILL.md) | Cách lập trình | [Đơn lẻ] Thêm isDemoMode cho web React: model dữ liệu mẫu theo field frontend dùng, CommonApiResponseModel làm vỏ response, service trả bản gộp thay vì gọi API. |
| [`cach-lap-trinh-wrapper-vnetraffic-phat-nguoi-gplx-xe-bao-hiem`](skills/cach-lap-trinh-wrapper-vnetraffic-phat-nguoi-gplx-xe-bao-hiem/SKILL.md) | Cách lập trình | [Đơn lẻ] VNeTraffic qua wrapper Dịch vụ công: CCCD + mật khẩu (+ passcode) bằng credentialHash; phạt nguội, vi phạm, GPLX, xe, đăng kiểm, bảo hiểm; HTTP thẳng. |
| [`cach-lap-trinh-wrapper-zalo-bot-nhom-lay-tin-dinh-ky-va-tra-loi`](skills/cach-lap-trinh-wrapper-zalo-bot-nhom-lay-tin-dinh-ky-va-tra-loi/SKILL.md) | Cách lập trình | [Đơn lẻ] Zalo Bot qua wrapper Dịch vụ công: kết nối bot bằng credentialHash, tự nạp khi khởi động, getUpdates lưu nhóm ra file, đọc tin, trạng thái, trả lời. |
| [`cach-lap-trinh-wrapper-zalo-oa-dang-bai-broadcast-tin-nhan`](skills/cach-lap-trinh-wrapper-zalo-oa-dang-bai-broadcast-tin-nhan/SKILL.md) | Cách lập trình | [Đơn lẻ] Zalo OA qua wrapper Dịch vụ công: đăng bài có broadcastMode, list bài, hội thoại, chi tiết tin nhắn, trạng thái follow, gửi tin; gọi HTTP thẳng. |
<!-- SKILLS:END -->

## Cấu trúc

```
skills/<ten-skill>/        # nguồn: SKILL.md + references/ (+ scripts/); index.html là trang sinh tự động
categories.json            # khai báo danh mục
scripts/build_skills.py    # kiểm tra + đóng gói + sinh điều hướng (gọi scripts/sitegen.py)
dist/<ten-skill>/          # bản build: <ten>.zip (Claude), <ten>.prompt.md (ChatGPT, Gemini, model khác)
llms.txt, skills.json      # danh mục rút gọn cho LLM / máy đọc
index.html, huong-dan.html, danh-muc/   # website (SEO: sitemap.xml, robots.txt, JSON-LD, canonical)
AGENTS.md                  # hướng dẫn cho agent (CLAUDE.md, GEMINI.md trỏ về đây)
.claude-plugin/            # marketplace để cài bằng Claude Code
```

## Lớp điều hướng cho AI (tiết kiệm token)

`llms.txt` (1 dòng/skill) → `danh-muc/<slug>/llms.txt` (khi nhiều skill) → `skills/<ten>/SKILL.md` → `references/...`

## Import nhanh

- **Claude.ai**: Settings → Capabilities → Skills → Upload `dist/<ten>/<ten>.zip`.
- **Claude Code**: `/plugin marketplace add chaunnt/ZworldAdventure_Skills` → `/plugin install zworld-skills@zworld-skills`.
- **ChatGPT (Custom GPT/Project)**, **Gemini (Gem)**: upload `dist/<ten>/<ten>.prompt.md` vào Knowledge.
- **Codex / Gemini CLI / agent khác**: chép `skills/<ten>/` vào thư mục skills của công cụ, hoặc clone repo.

Chi tiết: [`huong-dan.html`](huong-dan.html), [`skills/cach-viet-van-ban-skill-ai-da-nen-tang/references/nen-tang.md`](skills/cach-viet-van-ban-skill-ai-da-nen-tang/references/nen-tang.md).

## Thêm skill mới

```bash
mkdir -p skills/<ten-skill> && cp skills/cach-viet-van-ban-skill-ai-da-nen-tang/assets/SKILL.template.md skills/<ten-skill>/SKILL.md
# điền nội dung, khai báo metadata.category (categories.json) và metadata.summary
python3 scripts/build_skills.py
```
