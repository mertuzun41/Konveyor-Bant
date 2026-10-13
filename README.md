**Türkçe** | [English](README.en.md)

# Görüntü İşleme Tabanlı Konveyör Bant Sistemi

Jetson Orin Nano üzerinde çalışan görüntü işleme modeliyle nesnelerin sınıflandırıldığı ve ESP32-S3 kontrollü servo mekanizmalarıyla fiziksel olarak ayrıştırıldığı prototip.

**Durum:** Prototip tamamlandı ve işlevsel testleri yapıldı. Bu depoda demo videosu yayımlanmıştır.

## Çalışma Prensibi

1. Kamera, konveyör üzerindeki nesnenin görüntüsünü alır.
2. Jetson Orin Nano nesneyi cam, plastik, metal veya diğer olarak sınıflandırır.
3. Sınıf bilgisi UART üzerinden ESP32-S3'e aktarılır.
4. ESP32-S3 ilgili servoyu tetikler; nesne uygun bölmeye yönlendirilir.
5. Diğer sınıfında servo tetiklenmez ve nesne bant üzerinde ilerler.

## Sistem Bileşenleri

| Birim | Görev |
|---|---|
| Jetson Orin Nano ve kamera | Görüntü işleme ve sınıf üretimi |
| ESP32-S3 | UART mesajlarının işlenmesi ve eyleyici kontrolü |
| Üç servo mekanizması | Cam, plastik ve metal yönlendirmesi |
| 12 V, 30 RPM redüktörlü DC motor | Konveyör hareketi |
| 3D yazıcıyla üretilen gövde | Mekanik taşıma ve yerleşim |

Görüntü işleme modeli YOLO tabanlıdır. Model sürümü, eğitim verisi ve ağırlıkları bu depoda yayımlanmamıştır.

## Haberleşme ve Kontrol

UART mesajları: `CAM`, `PLASTIK`, `METAL`, `DIGER`.

ESP32-S3 tarafında UART için GPIO1 ve GPIO3, servolar için GPIO10, GPIO11 ve GPIO12 kullanılmıştır. TX-RX bağlantıları çaprazdır. Servo hareketi yaklaşık 45° olacak şekilde düzenlenmiş; bekleme süreleri nesnenin algılama noktasından ayrıştırma mekanizmasına ulaşma süresine göre ayarlanmıştır.

## Test Kapsamı

Prototipte UART mesajlarının alınması, yalnızca ilgili servonun tetiklenmesi, servoların başlangıç konumuna dönmesi ve sınıflandırma ile mekanik hareketin zaman uyumu kontrol edilmiştir.

Sayısal sınıflandırma doğruluğu, veri kümesi büyüklüğü, işlem hızı ve nesne başına ayrıştırma süresi bu depoda yayımlanmamıştır.

## Kişisel Katkım

Elektronik kontrol, gömülü yazılım ve sistem entegrasyonu çalışmalarında görev aldım. Jetson Orin Nano, ESP32-S3, servolar ve konveyör motoru arasındaki bağlantıları oluşturdum. UART mesajlarının alınması, sınıfa göre servo kontrolü ve zamanlama yazılımını geliştirdim; veri alımı ve tetikleme sorunlarını analiz ettim.

Konveyör gövdesi ve mekanik yönlendirme mekanizmaları ekip çalışmasıyla geliştirilmiştir.

## Demo Videosu

- [Videoyu Google Drive'da görüntüle](https://drive.google.com/file/d/1qUov9pwTNbksjieNlt11IqZle5tGBnqP/view?usp=sharing)
- [Depodaki video dosyası](WhatsApp%20Video%202026-06-11%20at%2021.11.43.mp4)

## Depoda Yayımlananlar

Demo videosu bulunur. ESP32 kontrol kodu, Jetson uygulaması, model ağırlıkları ve mekanik kaynak dosyalar mevcut depoda yer almamaktadır.

[Mert Uzun - Proje Portfolyosu](https://github.com/mertuzun41/Projeler) | [LinkedIn](https://www.linkedin.com/in/mert-uzun-b74459308)

