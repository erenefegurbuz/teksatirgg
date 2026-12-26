# TekSatır GG

League of Legends maçlarını Riot API ve timeline verileri üzerinden analiz eden, rol odaklı masaüstü koç uygulaması.

## Özellikler
- **Otomatik maç takibi:** Belirlenen aralıkta yeni maçları kontrol eder veya tek tıkla analiz çeker.
- **Rol ve ölçek odaklı analiz:** TOP, JUNGLE, MIDDLE, BOTTOM ve SUPPORT için özel odak, görüş, altın farkı ve koridor değerlendirmesi sunar.
- **Nedensellik sinyalleri:** Ölüm bölgesi, tahmini dirilme süresi, hayatta kalan takım sayısı ve ölüm sonrası objektif kayıplarını yorumlara ekler.
- **Gemini AI + kural yedeği:** Gemini API anahtarı varsa 2 paragraflık özet üretir; erişim veya kota sorununda kural tabanlı motora düşer.
- **Kuyruk filtresi ve geçmiş yönetimi:** `ALL`, `RANKED` ve `ARAM` filtreleri, boş kayıt temizliği ve `error.log` görüntüleme.
- **Masaüstü pop-up:** Maç sonunda kısa özet ve "Neden bu yorum?" notu gösterir.

## Kurulum ve Çalıştırma

Zip Dosyası İçerisindeki Dosyayı Masaüstüne Çıkartın ve o Dosyanın İçerisindeki "build_exe.bat" Adlı Dosyası Çalıştırın. Yaklaşık 30 Saniye İçerisinde "dist" Klasörünün İçinde Uygulama Hazır Bir Şekilde Bekliyor Olacaktır.
