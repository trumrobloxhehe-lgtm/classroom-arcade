# CLASSROOM ARCADE — Góc Trò Chơi Lớp Học

Bản website tĩnh đã chuẩn bị để triển khai bằng GitHub Pages. Trang chủ là `index.html`; ứng dụng trò chơi chạy trực tiếp tại `tro-choi.html`.

## Cấu trúc cần giữ nguyên

- `index.html` — trang giới thiệu, nút Chơi trực tuyến.
- `tro-choi.html` — ứng dụng 35 trò chơi (một file HTML tự chứa phần lớn tài nguyên).
- `classroom_hero.jpg` và `poster_goc_tro_choi_1920x1080.jpg` — ảnh minh họa và poster.
- `video_gioi_thieu_16s.mp4` — video teaser giới thiệu.
- `huong-dan.html` — hướng dẫn sử dụng.
- `goi-tinh-nang-va-dich-vu.html` — đề xuất tính năng/dịch vụ, chưa phải bảng giá chính thức.
- `quyen-rieng-tu.html` — ghi chú xử lý dữ liệu.
- `kich-ban-video-demo.md` — kịch bản quay demo thao tác thật.
- `.nojekyll` — yêu cầu Pages phục vụ nguyên trạng các tệp tĩnh.
- `.github/workflows/deploy.yml` — tự động triển khai website bằng GitHub Actions.

## Đưa website lên GitHub Pages

1. Tạo một repository mới trên GitHub, ví dụ `classroom-arcade`.
2. Giải nén gói ZIP này trên máy tính.
3. Mở thư mục vừa giải nén. Chọn **toàn bộ nội dung bên trong** (đừng chỉ tải ZIP và đừng upload thư mục cha bao ngoài).
4. Upload các tệp và thư mục đó vào **root** của repository. Kiểm tra `index.html` nằm ngay ở cấp đầu tiên của repository, cạnh `tro-choi.html`.
5. Commit thay đổi lên nhánh `main`.
6. Vào **Settings → Pages**.
7. Trong **Build and deployment → Source**, chọn **GitHub Actions**.
8. Workflow `.github/workflows/deploy.yml` sẽ tự động triển khai khi có commit lên `main`.
9. Mở **Actions** để kiểm tra workflow; sau khi hoàn tất, mở **Settings → Pages → Visit site**. Link trò chơi trực tiếp sẽ là `<URL-trang-chu>/tro-choi.html`.

Tài liệu chính thức: https://docs.github.com/en/pages/quickstart và https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Lưu ý trước khi công khai

- GitHub Pages là website công khai. Mã HTML, hình ảnh, âm thanh và video trong repository/site có thể được người khác xem hoặc tải xuống. Không upload danh sách lớp thật, ảnh học sinh, thông tin cá nhân, mật khẩu hay tệp riêng tư.
- Ứng dụng lưu bộ tên và bộ câu hỏi bằng `localStorage` trên trình duyệt và thiết bị hiện tại. Không có tài khoản, máy chủ lưu trữ hay đồng bộ đám mây. Dữ liệu ở bản `file://` không tự chuyển sang domain GitHub Pages.
- Camera/cảm biến cần quyền trình duyệt. Một số trò tải thư viện/mô hình từ CDN hoặc Google, nên các trò này cần Internet khi sử dụng.
- Không phải toàn bộ tài nguyên đã được xác minh giấy phép theo từng tệp nguồn. Đặc biệt cần đối chiếu gói Freesound và gói Kenney gốc trước khi cho phép phân phối/thương mại hóa rộng rãi. Việc host bản demo công khai cũng làm các tài nguyên nhúng có thể tải được.
- Video trên trang là teaser minh họa, không phải bản quay màn hình thao tác thật.
- Hãy chạy thử trên Chrome/Edge và kiểm tra các trò cần camera trước khi dùng trong lớp.

## Cập nhật phiên bản

Thay đúng tệp trong repository rồi commit. Giữ nguyên tên `tro-choi.html` và các thư mục `assets/`, `video/` để các liên kết tương đối tiếp tục hoạt động.
