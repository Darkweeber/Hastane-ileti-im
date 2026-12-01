# 🏥 Hastane Yönetici Görüşme Talep Formu

Personel ve ziyaretçilerin **Başhekim** veya **İdari ve Mali İşler Müdürü** ile görüşme talebini tek sayfadan iletebildiği, sunucu gerektirmeyen (serverless) bir web formu.

Talepler, arka uç kodu yazmaya gerek kalmadan [FormSubmit](https://formsubmit.co) üzerinden doğrudan e-posta olarak iletilir.

<p align="center">
  <img src="docs/ekran-goruntusu.png" alt="Form ekran görüntüsü" width="560">
</p>

## ✨ Özellikler

- **Tek dosya, sıfır bağımlılık** — `index.html` herhangi bir statik sunucuda ya da kurum içi ağda (IIS, Apache, Nginx) çalışır
- **Arka uç gerektirmez** — gönderimler FormSubmit ile tablo biçiminde e-postaya düşer
- **HTML5 doğrulama** — zorunlu alanlar, e-posta ve telefon alan tipleri
- **Erişilebilir** — her alan etiketine bağlı (`label for`), tarayıcı otomatik doldurma desteği
- **Mobil uyumlu** — dar ekranlarda da tek sütun, rahat dokunma alanları
- **Kurumsal görünüm** — sade, kırmızı vurgulu tasarım

## 🚀 Kurulum

1. Depoyu klonlayın ya da `index.html` dosyasını indirin.
2. Formdaki `action` adresini talepleri alacak e-posta adresiyle değiştirin:
   ```html
   <form action="https://formsubmit.co/ORNEK@ADRES.COM" method="POST">
   ```
3. Formu bir kez gönderin ve FormSubmit'in gönderdiği **etkinleştirme e-postasını onaylayın**.
4. Dosyayı web sunucunuza ya da GitHub Pages / Netlify gibi bir statik barındırma servisine yükleyin.

## ⚙️ Yapılandırma

Davranış, formdaki gizli alanlarla ayarlanır:

| Alan | Varsayılan | Açıklama |
|------|------------|----------|
| `_subject` | `Yeni Yönetici Görüşme Talebi!` | Gelen e-postanın konu satırı |
| `_template` | `table` | E-postanın tablo düzeninde gelmesi |
| `_captcha` | `false` | Doğrulama adımı kapalı; spam alırsanız `true` yapın |
| `_next` | `https://saglik.gov.tr` | Gönderimden sonra yönlendirilecek sayfa |

Görüşülecek yönetici listesini değiştirmek için `<select name="Yonetici">` içindeki `<option>` satırlarını düzenlemeniz yeterlidir.

## 🧰 Teknolojiler

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![FormSubmit](https://img.shields.io/badge/FormSubmit-serverless-0A0A0A?style=flat-square)

## 👤 Geliştirici

**Berat Çağlar** — [@Darkweeber](https://github.com/Darkweeber)
