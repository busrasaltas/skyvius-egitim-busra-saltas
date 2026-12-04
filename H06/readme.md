# H06 – HSV Maskeleme ile Kırmızı Kareyi Bulma

## Kullanılan HSV aralıkları
- Aralık 1: (0, 120, 70) – (10, 255, 255)
- Aralık 2: (170, 120, 70) – (180, 255, 255)

## Seçilen renk
Kırmızı. Mavi kare maskeye girmedi, çerçevelenmedi.

## Sonuç
-maske.png dosyasında kırmızı kare beyaz, mavi kare ve zemin siyah çıktı.
-sonuc.jpg dosyasında yeşil çerçeve sadece kırmızı kareyi çevreliyor.
-Kontur alanı 500 pikselden küçük olanlar elendi, approxPolyDP 4 köşe
bulduğu için kare dikdörtgen olarak kabul edildi. 

## Hata / sınır gözlemi
HSV aralığında doygunluk (S) alt sınırını 120'den 200'e çıkardığım için ışık farklarından dolayı doygunluğu 200'ün altında kalan pikseller elendi. Bu da maskede kopukluk ve eksikliğe yol açarak konturlamanın düzgün oluşmasını engelledi.
