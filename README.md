# LLM ile Sohbet Botu (YMH 219 - Ek Uygulama Ödevi 9)

Bu proje, **Fırat Üniversitesi Teknoloji Fakültesi Yazılım Mühendisliği** bölümü **YMH 219 Nesne Tabanlı Programlama** dersi kapsamında C# Windows Forms ve DevExpress bileşenleri kullanılarak geliştirilmiş bir sohbet botu (Chatbot) uygulamasıdır.

## Öğrenci Bilgileri
* **Ad Soyad:** Mohammed Moqbel Abduljalil Al Hemyari
* **Öğrenci No:** 240541605
* **Ders:** YMH 219 - Nesne Tabanlı Programlama

## Kullanılan Teknoloji ve Kütüphaneler
* **Dil ve Ortam:** C# (.NET Framework 4.7.2 - Windows Forms / Visual Studio)
* **Arayüz Bileşenleri:** DevExpress v25.2 (`SimpleButton`) ve standart Windows Forms kontrolleri
* **Altyapı Notu:** Bu sürüm yerel çalışan bir **LLM Chatbot simülasyonu** olarak yapılandırılmıştır; herhangi bir bulut tabanlı API anahtarı (`API Key`) gerektirmez.

## Kurulum ve Çalıştırma Adımları
1. Depodaki kaynak kodları bilgisayarınıza indirin veya klonlayın (`git clone`).
2. `LLM Chatbot.slnx` dosyasını Visual Studio ile açın.
3. Gerekli NuGet / DevExpress referanslarının yüklü olduğundan emin olun.
4. `F5` tuşuna basarak uygulamayı başlatın, metin kutusuna mesajınızı yazıp butona tıklayarak botla sohbet edin.

## Uygulamanın Temel Özellikleri
* **Etkileşimli Sohbet Arayüzü:** Kullanıcının yazdığı mesajları ve botun yanıtlarını anlık olarak listeleyen arayüz.
* **Konuşma Geçmişi (Sohbet Akışı):** Önceki mesaj ve yanıtlar oturum boyunca ekranda tutulur (`Siz:` / `Bot:`).
* **Temel Komut Yanıtları:** Selamlaşma (`merhaba`), tanıtım (`kimsin`) ve anlık sistem saati (`saat`) gibi girdilere anlamlı yanıtlar verir.
* **Güvenli Yapı:** Kaynak kodda herhangi bir gizli API anahtarı barındırmaz.

## Bilinen Sınırlamalar / Geliştirme Notları
* Uygulama şu an kural tabanlı yerel bir simülasyon olarak çalışmaktadır; gelecek sürümlerde **Ollama** veya bulut tabanlı bir LLM API'sine (`HttpClient` + `System.Text.Json`) bağlanabilir.
* Sohbet geçmişini yerel dosyaya kaydetme ve geçmişi temizleme özellikleri eklenebilir.

## Ekran Görüntüleri
![LLM Chatbot Ekran Görüntüsü 1](screenshot1.png%20(9).png)
![LLM Chatbot Ekran Görüntüsü 2](screenshot2.png%20(9).png)
