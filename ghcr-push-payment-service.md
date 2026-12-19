# Hướng dẫn & Nhật ký đẩy `payment-service:1.0.0` lên GitHub Container Registry (GHCR)

> Thay `<github-username>` bằng username GitHub cá nhân **viết thường toàn bộ** (GHCR bắt buộc namespace lowercase).
> **Không** lưu Personal Access Token (PAT) thật vào file này hoặc commit lên Git.

## 1. Tạo Personal Access Token (PAT) trên GitHub

- Đường dẫn: **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**
- **Note:** `ghcr-quickbite-payment`
- **Expiration:** chọn thời hạn ngắn hợp lý (ví dụ: `7 days` hoặc `30 days`)
- **Scopes (quyền tối thiểu):**
  - `write:packages` *(tự động kéo theo `read:packages`)* — cho phép push/pull image trên `ghcr.io`
  - *(Chỉ thêm `delete:packages` nếu bạn muốn xóa package sau này)*
- Sao chép token ngay sau khi tạo (`ghp_...`).

---

## 2. Các lệnh CLI thực hiện (Windows PowerShell)

```powershell
# Bước 1: Chuyển vào thư mục repo QuickBite
cd D:\Rikei\Module_05\QuickBite

# Bước 2: Build file JAR cho payment-service
# (Do máy cục bộ chỉ cài JDK 17 trong khi payment-service yêu cầu Java 21,
#  có thể dùng container JDK 21 tạm để build JAR mà không cần cài thêm JDK trên Windows)
docker run --rm -v "${PWD}\payment-service:/app" -w /app eclipse-temurin:21-jdk-alpine sh -c "chmod +x ./gradlew && ./gradlew bootJar"

# Kiểm tra file JAR đã tạo
Get-ChildItem .\payment-service\build\libs\*.jar

# Bước 3: Xác thực Docker với GHCR bằng PAT (đọc token qua Read-Host để không lưu lịch sử lệnh)
$CR_PAT = Read-Host "Nhap GitHub PAT" -AsSecureString
$BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($CR_PAT)
$PLAIN_PAT = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)
$PLAIN_PAT | docker login ghcr.io -u <github-username> --password-stdin
Remove-Variable PLAIN_PAT, CR_PAT, BSTR

# Bước 4: Build image cục bộ và gắn tag đúng namespace GHCR (chữ thường toàn bộ)
docker build -t ghcr.io/<github-username>/payment-service:1.0.0 .\payment-service

# (Hoặc nếu đã build image trước đó với tên khác, gắn thêm tag bằng lệnh:)
# docker tag payment-service:1.0.0 ghcr.io/<github-username>/payment-service:1.0.0

# Bước 5: Đẩy image lên GitHub Container Registry
docker push ghcr.io/<github-username>/payment-service:1.0.0

# Bước 6: Kiểm tra lại image cục bộ (tùy chọn)
docker images ghcr.io/<github-username>/payment-service
```

---

## 3. Các lệnh CLI tương đương trên Linux / macOS / Git Bash

```bash
cd /path/to/QuickBite

# Build JAR bằng JDK 21 (hoặc chạy trực tiếp ./gradlew bootJar nếu đã có JDK 21)
docker run --rm -v "$(pwd)/payment-service:/app" -w /app eclipse-temurin:21-jdk-alpine sh -c "chmod +x ./gradlew && ./gradlew bootJar"

# Đăng nhập GHCR bằng biến môi trường CR_PAT (không echo token ra màn hình)
read -s -p "Nhap GitHub PAT: " CR_PAT && echo
echo "$CR_PAT" | docker login ghcr.io -u <github-username> --password-stdin
unset CR_PAT

# Build & tag đúng chuẩn GHCR
docker build -t ghcr.io/<github-username>/payment-service:1.0.0 ./payment-service

# Push lên GHCR
docker push ghcr.io/<github-username>/payment-service:1.0.0
```

---

## 4. Thông tin xác nhận nộp bài (điền sau khi push thành công)

- **GitHub Username:** `<github-username>`
- **Image URI:** `ghcr.io/<github-username>/payment-service:1.0.0`
- **Package URL:** `https://github.com/users/<github-username>/packages/container/package/payment-service`
- **Ảnh chụp màn hình:** Đính kèm ảnh giao diện tab **Packages** trên Profile GitHub hiển thị `payment-service` với tag `1.0.0`.
