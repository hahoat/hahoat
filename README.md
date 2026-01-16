- 👋 Hi, I’m @hahoat
- 👀 I’m interested in ...
- 🌱 I’m currently learning ...
- 💞️ I’m looking to collaborate on ...
- 📫 How to reach me ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...

## Liên kết Google Maps với Qt Designer (Qt Widgets)

### Cách làm nhanh (khuyên dùng: QWebEngineView)
1. Cài module Qt WebEngine (nếu chưa có).
2. Kéo thả `QWebEngineView` vào form trong Qt Designer và đặt tên, ví dụ `mapView`.
3. Tạo API key Google Maps và bật **Maps JavaScript API** trong Google Cloud.
4. Tạo một file HTML nhúng bản đồ rồi load vào `QWebEngineView`.

### Ví dụ HTML (map.html)
```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <style>
      html, body, #map { height: 100%; margin: 0; padding: 0; }
    </style>
    <script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY"></script>
    <script>
      function initMap() {
        const center = { lat: 10.7769, lng: 106.7009 };
        const map = new google.maps.Map(document.getElementById("map"), {
          zoom: 14,
          center,
        });
        new google.maps.Marker({ position: center, map });
      }
      window.onload = initMap;
    </script>
  </head>
  <body>
    <div id="map"></div>
  </body>
</html>
```

### Ví dụ C++ (load HTML vào QWebEngineView)
```cpp
#include <QMainWindow>
#include <QWebEngineView>

// ... trong constructor của MainWindow sau khi setupUi
auto htmlPath = QUrl::fromLocalFile(QCoreApplication::applicationDirPath()
                                    + "/map.html");
ui->mapView->load(htmlPath);
```

### Ghi chú
- Nếu không muốn dùng API key công khai, có thể proxy dữ liệu bản đồ qua server riêng.
- Với Qt 6, class là `QWebEngineView` trong module `QtWebEngineWidgets`.

<!---
hahoat/hahoat is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
