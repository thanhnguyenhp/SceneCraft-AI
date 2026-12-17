# Cài SceneCraft AI từ mã nguồn (Windows)

Bản GitHub và ZIP chứa mã nguồn, cấu hình mẫu và một số asset mẫu. Chúng không chứa tài khoản, cơ sở dữ liệu, ảnh/video của người dùng, môi trường Python/Node hoặc trọng số mô hình 3D. Các thành phần này được tạo hoặc cài riêng trên máy triển khai.

## 1. Chuẩn bị

- Python 3.14 x64 cho Backend và Local Agent; Node.js 24 và npm; PostgreSQL; Google Chrome.
- FFmpeg được cài qua `imageio-ffmpeg` trong `backend/requirements.txt`. Nếu dùng FFmpeg ngoài, đặt `SCENECRAFT_FFMPEG` trỏ tới `ffmpeg.exe`.
- Nếu cần dựng mesh 3D cục bộ, cài thêm Python 3.11 x64 và đọc `scenecraft_true3d_mesh/README.md`. Trọng số mô hình và thư viện có dung lượng nhiều GB, được tải ở bước thiết lập engine.
- Codex CLI hoặc OpenAI API Key chỉ cần khi sử dụng luồng AI tương ứng. Đăng nhập Muse trong cửa sổ Chrome riêng sau khi ứng dụng chạy.

## 2. Cài thư viện

Mở **CMD** tại thư mục gốc của dự án. Nếu giải nén ở ổ E, dùng:

```cmd
cd /d E:\SceneCraft-AI
py -3.14 -m venv backend\.venv
backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
cd frontend
npm ci
cd ..
```

## 3. Cấu hình PostgreSQL và Backend

Trong PostgreSQL, tạo một role có quyền đăng nhập và một database do role đó sở hữu. Ví dụ tên role là `scenecraft_app`, database là `scenecraft_db`. Điền đúng tên và mật khẩu của role vào `backend\.env`:

```cmd
copy backend\.env.example backend\.env
backend\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(48))"
```

Thay `POSTGRES_PASSWORD`, `SECRET_KEY` và các giá trị môi trường khác trong `backend\.env`. Dòng lệnh thứ hai chỉ tạo một khóa ngẫu nhiên để bạn dán vào `SECRET_KEY`; không đưa tệp `.env` lên GitHub.

Chạy migration và tạo tài khoản Admin đầu tiên:

```cmd
cd backend
.venv\Scripts\python.exe -m alembic upgrade head
.venv\Scripts\python.exe -m app.cli.bootstrap_admin
cd ..
```

## 4. Chạy ứng dụng

```cmd
start_scenecraft.bat
```

Mở `http://127.0.0.1:5173/`. Backend chạy tại `127.0.0.1:8000`, Local Agent tại `127.0.0.1:8765`. Nếu dùng Device ID, chạy `setup_device.bat` rồi nhập `PUBLIC_KEY` vào trang **Thiết bị của tôi**.

## 5. Engine mesh 3D (tùy chọn)

Làm theo `scenecraft_true3d_mesh/README.md` để cài TripoSR và trọng số. Bản nguồn không kèm tệp kiểm thử nhị phân trong `scenecraft_true3d_mesh/test/` (`REFERENCE_PUMP.png`, `TEST_MESH.glb`, `TEST_SILENT_12S.wav`); các tệp đó là đầu ra/đầu vào kiểm thử cục bộ. Có thể dùng ảnh tham chiếu và Voice/SRT của riêng bạn để kiểm thử sau khi cài engine.

## Dữ liệu cần sao lưu riêng khi chuyển máy

- PostgreSQL database chứa tài khoản, license, dự án và metadata.
- `backend/storage/` chứa media, asset, HTML và video xuất.
- `%LOCALAPPDATA%\SceneCraftAI\` chứa cấu hình Local Agent, Device ID và hồ sơ Chrome Muse. Phiên Muse có thể phải đăng nhập lại trên máy mới.

Không công khai các bản sao lưu này hoặc khóa API. Bản GitHub/ZIP là bản **mã nguồn triển khai**, không phải bản sao đầy đủ dữ liệu của máy đang chạy.
