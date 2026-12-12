# Acomos — bản phát hành

**Acomos** (AI Commerce OS) là bộ máy tự động sáng tạo nội dung cho thương mại điện tử: nhận thông tin sản phẩm và bối cảnh thị trường, **tự sinh prompt → tạo ảnh/video mockup trên Gemini → chờ người duyệt QC → tự đăng lên Facebook (Feed, Reels) và TikTok** theo lịch, không cần thao tác tay giữa các bước.

Repo này chứa các bản phát hành dành cho **máy runner** — máy thực hiện việc tạo ảnh/video và đăng bài. Phần máy chủ (Backend, Web Portal QC) do đội vận hành triển khai riêng.

## Thành phần trong mỗi bản phát hành

| File | Dùng cho | Mô tả |
|---|---|---|
| `acomos-browser-darwin-arm64.zip` | macOS Apple Silicon | **Acomos.app** — trình duyệt đóng gói sẵn, cài một lần là chạy |
| `acomos-browser-darwin-amd64.zip` | macOS Intel | Như trên |
| `acomos-runner-<os>-<arch>` | macOS, Linux, Windows | AI Runner: daemon sinh prompt, caption, hashtag qua các AI CLI/API |
| `native-agent-<os>-<arch>` | macOS, Linux | Agent điều khiển chuột/bàn phím, clipboard, hộp thoại chọn file của hệ điều hành |
| `SHA256SUMS` | — | Mã băm SHA-256 của mọi file để kiểm tra tính toàn vẹn |

Bản macOS được ký bằng Developer ID và notarize bởi Apple.

## Acomos.app

Acomos.app gói đủ ba thứ cần để một máy Mac chạy vai trò **Gemini Runner** (tạo ảnh/video) và **Publisher** (đăng bài):

```
Acomos.app/Contents/
  MacOS/acomos-launcher       mở trình duyệt với cấu hình Acomos
  Helpers/native-agent        điều khiển thao tác hệ điều hành
  Resources/extension/        extension Acomos (acomos-ext)
  Frameworks/Chromium.app     Chromium (bản snapshot chính thức, giấy phép BSD)
```

Mỗi lần mở app, launcher tự đăng ký native-agent với trình duyệt rồi mở Chromium với extension Acomos đã nạp sẵn, dùng **profile riêng** tại `~/Library/Application Support/Acomos/Profile` — không đụng tới Chrome hay Chromium bạn đang dùng hằng ngày.

### Cài đặt

1. Tải `acomos-browser-darwin-arm64.zip` (Apple Silicon) hoặc `acomos-browser-darwin-amd64.zip` (Intel), kiểm tra mã băm:
   ```bash
   shasum -a 256 -c SHA256SUMS --ignore-missing
   ```
2. Giải nén, chép `Acomos.app` vào `/Applications` rồi mở app.
3. Trong cửa sổ Chromium vừa mở, vào trang **Options** của extension Acomos, nhập **backend URL** và **runner token** do đội vận hành cấp. Token chỉ lưu trong profile của app, không nằm trong bản cài.
4. Vào **System Settings → Privacy & Security → Accessibility**, bật quyền cho **Chromium** (và cho `native-agent` nếu macOS hỏi riêng). Quyền này cho phép native-agent di chuột, gõ phím và chọn file khi đăng bài.
5. Đăng nhập các tài khoản sẽ dùng: gemini.google.com, Meta Business Suite, TikTok.

Có thể chuyển `Acomos.app` sang thư mục khác bất cứ lúc nào: lần mở sau launcher tự cập nhật đường dẫn.

### Lưu ý

- Chromium trong app **không tự cập nhật**; phiên bản trình duyệt chỉ đổi khi có bản Acomos.app mới.
- Bản Chromium này không có codec H.264/AAC. Việc tải video lên không bị ảnh hưởng, nhưng phần xem trước video trên một số trang (Reels, TikTok) có thể không phát.
- Trên Windows chưa có Acomos.app; trên Linux, máy runner dùng image worker (Xvfb + Chromium + extension + native-agent) do đội vận hành cung cấp.

## acomos-runner

Daemon một tiến trình, kết nối Backend qua MCP để nhận job, sinh `prompt`, `caption`, `hashtags` bằng AI CLI (`gemini`, `claude`, `codex`, `agy`) hoặc API, rồi gửi kết quả lại.

```bash
chmod +x acomos-runner-darwin-arm64
export ACOMOS_BACKEND_URL=https://<backend-của-bạn>
export ACOMOS_RUNNER_TOKEN=<token kind ai_runner>   # chỉ đọc từ biến môi trường
./acomos-runner-darwin-arm64
```

Runner cũng mở một server cục bộ trên `127.0.0.1:17890` (MCP proxy cho AI CLI, và bộ đệm file dùng chung với extension khi bật `ACOMOS_LOCAL_BRIDGE=true`).

## native-agent (cài riêng, không dùng Acomos.app)

Chỉ cần khi chạy extension Acomos trên Chrome/Chromium tự cài thay vì Acomos.app:

```bash
chmod +x native-agent-darwin-arm64
./native-agent-darwin-arm64 install --extension-id chjnoeninlofmkhnphdpblcmpknnakac
# thêm --browser chromium nếu dùng Chromium thay vì Google Chrome
```

Sau đó bật quyền Accessibility cho trình duyệt như bước 4 ở trên.

## Kênh phát hành

- Tag `v<x.y.z>` — bản phát hành chính thức; tag có hậu tố (`v0.4.0-rc.1`) là bản thử.
- `cli-main`, `cli-dev` — pre-release dựng tự động từ nhánh tương ứng, có thể thay đổi bất cứ lúc nào.

## Giấy phép bên thứ ba

Chromium được phân phối theo giấy phép BSD của dự án Chromium; bản giấy phép đi kèm trong `Acomos.app/Contents/Resources/chromium-LICENSE`.
