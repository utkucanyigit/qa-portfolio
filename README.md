#  This is my Junior QA portfolio.

**Postman API Tests (ReqRes):**
- 11 requests covering GET, POST, PUT, DELETE
- 27 automated assertions (status codes, response time, body validation, negative cases)
- Includes successful and failed register/login scenarios
- Collection Runner results: 27/27 passed

**Bug Reports (Sauce Demo):**
- Manual testing on saucedemo.com
- 4 detailed bug reports with steps, expected vs actual results, and screenshots
- Issues found with problem_user (wrong product page, broken images, form issues, non-working Remove button)

How to run the Postman collection is explained below in Turkish.


# QA Portfolyo: Reqres API Testleri (Postman)

Postman ile hazırladığım API test koleksiyonu. Amacım API testinin temel mantığını (durum kodu, yanıt süresi, yanıt gövdesi doğrulaması, negatif testler) uygulamalı göstermek.

## Test edilen API

[ReqRes](https://reqres.in): test ve prototip amaçlı ücretsiz bir örnek (mock) API. Gerçek veri kaydetmez, bu yüzden POST/PUT/DELETE istekleri sadece örnek cevap döner.

## Kapsam

Koleksiyonda 11 istek ve 27 otomatik test var:

| # | İstek | Ne doğrulanıyor |
|---|---|---|
| 01 | GET kullanıcı listesi | 200, yanıt süresi, sayfa ve kullanıcı sayısı, id/email alanları |
| 02 | GET tek kullanıcı | 200, doğru id, email dolu |
| 03 | GET olmayan kullanıcı | 404 ve boş gövde (negatif test) |
| 04 | POST kullanıcı oluştur | 201, gönderilen verinin geri dönmesi, id ve createdAt |
| 05 | PUT kullanıcı güncelle | 200, güncel değer, updatedAt |
| 06 | DELETE kullanıcı sil | 204 ve boş gövde |
| 07 | POST kayıt (başarılı) | 200 ve token |
| 08 | POST kayıt (şifresiz) | 400 ve hata mesajı (negatif test) |
| 09 | POST giriş (başarılı) | 200 ve token |
| 10 | POST giriş (şifresiz) | 400 ve hata mesajı (negatif test) |
| 11 | GET gecikmeli yanıt | delay=3 ile yanıt süresinin 2,5 saniyeyi aşması |

## Nasıl çalıştırılır

1. `.json` dosyasını indir ve Postman'de **Import** et.
2. Koleksiyonun **Variables** sekmesine şu iki değişkeni ekle:
   - `baseUrl`: `https://reqres.in/api`
   - `apiKey`: reqres.in adresinden aldığın ücretsiz API anahtarı
3. Koleksiyonu **Run** ile çalıştır.

API anahtarım güvenlik nedeniyle dosyaya dahil edilmedi. Ücretsiz paketin günlük istek sınırı olduğu için koleksiyonu gün içinde çok kez çalıştırmamak gerekir.

## Sonuç

Son çalıştırmada 27 testin 27'si geçti, 0 hata.
![Runner sonucu 1](runner-sonuc-1.png.png).

![Runner sonucu 2](runner-sonuc-2.png.png)

## Kullanılan araçlar

Postman (Collection Runner, JavaScript ile assertion testleri), GitHub

## Öğrendiklerim

- Sunucunun ürettiği değerleri (id, tarih) testte sabit yazmak yerine alanın varlığını kontrol etmek
- Negatif testlerde hem durum kodunu hem hata mesajını doğrulamak
- Başarısız bir testte önce kendi isteğimi kontrol etmek: gecikme testim, adreste `?delay=3` parametresini unuttuğum için başarısız olmuştu

## Arayüz Testi ve Hata Raporları (Sauce Demo)

saucedemo.com üzerinde `standard_user` ile doğru akışı inceleyip `problem_user` ile aynı akışı tekrarladım ve farkları hata raporu olarak yazdım. 4 hata raporlandı: yanlış ürün sayfasının açılması, ürün görsellerinin hatalı olması, checkout formunda Last Name alanının First Name'i silmesi ve bazı ürünlerde Remove düğmesinin çalışmaması. Her raporda adımlar, beklenen sonuç, gerçekleşen sonuç ve ekran görüntüleri var.

[Hata raporları (PDF)](Hata-Raporlari-Sauce-Demo.pdf)


## Test Senaryoları (Manuel Test)

Sauce Demo giriş (login) ekranı için 8 test senaryosu yazdım ve çalıştırdım: geçerli ve geçersiz giriş, boş alanlar, kilitli kullanıcı, yavaş kullanıcı (performance_glitch_user), çıkış ve giriş yapmadan sayfaya erişme. Her senaryoda adımlar, beklenen sonuç, gerçekleşen sonuç ve durum var.

[Test senaryoları (Excel)](Test-Senaryolari-Sauce-Demo-Login.xlsx)
