## Görev Planı ve Simülasyon Sonucu

### Waypoint sayısı
QGroundControl'ün Plan ekranında bir görev hazırladım. Görevde 1 Takeoff, 10 waypoint ve 1 Return komutu var. 

### İrtifa referansı
İrtifa referansı olarak "Relative To Launch" seçtim. Yani yükseklikler yerden değil, kalkış noktasından ölçülüyor. Takeoff irtifasını 50.0 metre yaptım. Waypoint irtifalarını da 50.0 metre olarak bıraktım.

### Gözlenen sonuç
Görevi Upload ile simülasyona (PX4 SITL) yükledim. Sonra Fly ekranına geçip Start Mission ile başlattım. Drone kalktı, waypointleri sırayla gezdi ve kalkış noktasına döndü.

### Geofence ve failsafe ayarları nerede
- **Geofence:** Plan ekranında sağ paneldeki **Fence** sekmesinden ayarlanıyor. Buradan uçuş alanı sınırı çizilebiliyor.
- **Failsafe:** Vehicle Setup → Safety sayfasından ayarlanıyor. Burada Return Home, düşük batarya ve bağlantı kaybı gibi acil durum davranışları seçiliyor.
