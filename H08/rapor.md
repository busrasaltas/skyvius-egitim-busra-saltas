## Sınıf tanımı
0: araba. Binek otomobiller ve kamyonet dahildir. Otobüs dahil değildir.
Yarısı görünen ya da kısmen kapanan arabalarda yalnızca görünen kısım kutulandı.

## Görüntü sayıları ve bölme
| Küme | Video bölümü | Görüntü |
|---|---|---|
| train | ilk bölüm | 10 |
| val | orta bölüm | 4 |
| test | son bölüm | 2 |

## Koordinat hesabı
Görüntü: ucus1_000015.jpg (1920 x 1080)
YOLO satırı: 0 0.503824 0.657014 0.042836 0.046528

- sınıf = 0
- x_merkez = 0.503824 x 1920 = 967.3 piksel
- y_merkez = 0.657014 x 1080 = 709.6 piksel
- genişlik = 0.042836 x 1920 = 82.2 piksel
- yükseklik = 0.046528 x 1080 = 50.3 piksel

Sol üst köşe = (967.3 - 82.2/2, 709.6 - 50.3/2) = (926.2, 684.5)
Sağ alt köşe = (967.3 + 82.2/2, 709.6 + 50.3/2) = (1008.4, 734.8)

## Arka plan görüntüleri
Nesne içermeyen 2 görüntü eklendi (train: 1, val: 1). Her görüntünün
aynı adlı boş bir .txt etiket dosyası vardır:
images/train/arkaplan_01.jpg ↔ labels/train/arkaplan_01.txt (boş)
Bunlar modelin arka planı araba sanmasını azaltmaya yardımcı olur.
