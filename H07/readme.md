# YOLO11n vs YOLO26n: Drone Videosu Karşılaştırması

Aynı drone videosunda iki YOLO modelini (`yolo11n.pt` ve `yolo26n.pt`) çalıştırıp hızlarını ve kutu çıktılarını karşılaştırdım.

Video: https://github.com/ultralytics/assets/releases/download/v0.0.0/sahi.demo.video.mp4 İndirip `drone.mp4` adıyla kullandım.

## Sonuçlar

Cihaz: Intel Core i5-11320H, CPU 

| Model | ms/kare | FPS |
|---|---|---|
| YOLO11n | 55.521 | 18.011 |
| YOLO26n | 56.131 | 17.815 |

Gözle baktığımda:
- YOLO11n bazı karelerde sarı aracı `traffic light` olarak etiketledi ve birkaç aracı tek büyük `truck` kutusuna aldı. YOLO26n incelediğim karelerde `car` dedi, ama o da bazı araçları tek kutuda birleştirdi.
- İkisi de otoparktaki küçük araçların çoğunu kaçırdı.

## Çalıştırma

```bash
pip install ultralytics opencv-python
python model_karsilastir.py --video drone.mp4 --device cpu
```
