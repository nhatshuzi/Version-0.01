# Delta Force Loot Intel (Android)

Dự án Android WebView đóng gói giao diện tra cứu từ `app/src/main/assets/index.html`.

## Xuất APK
1. Cài Android Studio bản ổn định và Android SDK Platform 35.
2. Mở thư mục `DeltaForceAndroidProject` bằng Android Studio.
3. Chờ Gradle Sync hoàn tất.
4. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug nằm tại `app/build/outputs/apk/debug/app-debug.apk`.

## Ghi chú dữ liệu
- Danh sách vật phẩm, vị trí, giá và tỉ lệ được giữ từ HTML gốc.
- Tỉ lệ trong dữ liệu gốc chưa có nguồn xác minh độc lập; ứng dụng đã gắn cảnh báo để tránh hiểu là số liệu chính thức.
- Tailwind CDN, Google Fonts và ảnh vật phẩm cần Internet để tải đầy đủ. Chức năng tìm kiếm/lọc và dữ liệu cơ bản nằm trong ứng dụng.
