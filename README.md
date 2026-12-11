# Clipboard Manager for Windows

> This package is for end users. You only need `Clipboard.exe` and this `README.md` file.

## English

WinClipManager is a lightweight Windows clipboard history application built with Python and Tkinter. It stores copied text and images, provides a Windows-style floating clipboard panel, and runs in the background from the system tray.

### Features

- Clipboard history for copied text and images.
- One-click paste into the window that previously had focus.
- Pin items so they remain after restarting Windows.
- Delete individual items or clear all unpinned items.
- Search clipboard history.
- Screenshot-folder monitoring for newly created screenshots.
- Settings menu with screenshot-folder selection and always-on-top mode.
- Custom global hotkey for opening Clipboard.
- System-tray mode: closing the panel hides it instead of exiting the application.
- Startup with Windows.
- Uninstall option from the tray menu.
- DPI awareness for sharper text on scaled Windows displays.

### Run the application

```text
Double-click Clipboard.exe
```

The application starts in the system tray. The first launch opens the Clipboard panel; later Windows logins normally start it in the background.

### Default hotkey

The default global hotkey is:

```text
Ctrl + Shift + V
```

The hotkey can be changed from Settings → Keyboard shortcut. The value is saved in `hotkey.json`.

### Data and configuration

- `pinned_clipboard.json`: pinned clipboard entries.
- `pinned_images/`: image files created only when a clipboard image is pinned.
- `screenshot_folder.json`: selected screenshot folder.
- `hotkey.json`: custom global hotkey.
- `pos.json`: last window position.
- `install_manifest.json`: files created by the application and used by Uninstall.

Unpinned clipboard entries are kept only during the current application session. Screenshot files remain in the screenshot folder selected by the user and are not deleted by the application.

### Tray menu

- **Open Clipboard**: show the clipboard panel.
- **Uninstall**: remove the Windows Startup shortcut and files recorded in the installation manifest.
- **Exit**: stop the application completely.

---

## Tiếng Việt

> Gói này dành cho người dùng cuối. Bạn chỉ cần `Clipboard.exe` và file `README.md` này.

WinClipManager là ứng dụng quản lý lịch sử Clipboard cho Windows, được xây dựng bằng Python và Tkinter. Ứng dụng lưu chữ và ảnh đã sao chép, cung cấp giao diện Clipboard nổi giống Windows và chạy ngầm dưới khay hệ thống.

### Tính năng

- Lưu lịch sử chữ và ảnh đã sao chép.
- Bấm một lần để dán vào cửa sổ trước đó đang có focus.
- Ghim mục để giữ lại sau khi khởi động lại Windows.
- Xóa từng mục hoặc xóa toàn bộ mục chưa ghim.
- Tìm kiếm trong lịch sử Clipboard.
- Theo dõi thư mục screenshot để nhận ảnh chụp mới.
- Menu Settings cho phép chọn thư mục screenshot và bật/tắt luôn trên cùng.
- Tùy chỉnh phím tắt toàn cục để mở Clipboard.
- Chạy dưới khay hệ thống; đóng panel chỉ ẩn ứng dụng thay vì thoát hẳn.
- Tự khởi động cùng Windows.
- Có tùy chọn gỡ cài đặt trong menu tray.
- Hỗ trợ DPI awareness để chữ sắc nét hơn khi Windows dùng scaling.

### Chạy ứng dụng

```text
Nhấp đúp vào Clipboard.exe
```

Ứng dụng sẽ chạy dưới khay hệ thống. Lần đầu cửa sổ Clipboard sẽ mở; những lần đăng nhập Windows sau ứng dụng thường sẽ chạy ngầm.

### Phím tắt mặc định

Phím tắt toàn cục mặc định là:

```text
Ctrl + Shift + V
```

Có thể đổi phím tắt trong Settings → Keyboard shortcut. Cấu hình được lưu trong `hotkey.json`.

### Dữ liệu và cấu hình

- `pinned_clipboard.json`: các mục Clipboard đã ghim.
- `pinned_images/`: ảnh chỉ được tạo khi ảnh Clipboard được ghim.
- `screenshot_folder.json`: thư mục screenshot đã chọn.
- `hotkey.json`: phím tắt toàn cục.
- `pos.json`: vị trí cuối cùng của cửa sổ.
- `install_manifest.json`: danh sách file ứng dụng tạo, dùng cho chức năng Uninstall.

Các mục không ghim chỉ tồn tại trong phiên chạy hiện tại. Ảnh screenshot vẫn nằm trong thư mục screenshot do người dùng chọn và không bị ứng dụng xóa.

### Menu tray

- **Open Clipboard**: mở panel Clipboard.
- **Uninstall**: gỡ shortcut Startup và các file được ghi trong manifest cài đặt.
- **Exit**: thoát hoàn toàn khỏi ứng dụng.
