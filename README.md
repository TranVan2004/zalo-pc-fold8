# Zalo PC WebView cho Galaxy Z Fold 8

## Cách build file APK tự động bằng GitHub Actions (không cần cài Android Studio)
1. Tạo 1 repository mới trên GitHub (chọn **Private** hoặc **Public** đều được).
2. Giải nén file zip này và đẩy toàn bộ thư mục bên trong (bao gồm cả thư mục ẩn `.github`) lên repository đó.
3. Trên GitHub, bấm vào tab **Actions**.
4. Chọn workflow **Build Zalo PC APK** đang chạy (chờ khoảng 2–3 phút để hiện dấu tick xanh).
5. Bấm vào bản build vừa xong -> cuộn xuống mục **Artifacts** -> bấm tải **ZaloPC-ZFold8-APK** về, giải nén lấy file `app-debug.apk` cài lên Z Fold 8.
