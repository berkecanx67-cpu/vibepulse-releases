<div align="center">

<img src="assets/icon.png" width="104" alt="VibePulse ikonu" />

# VibePulse

**Windows için yerel performans paneli.**
Proje klasörünüzü seçin; statik kod kurallarını çalıştırın, uygun derleme çıktısı varsa Lighthouse lab ölçümü ekleyin ve raporunuzu PDF veya Markdown olarak alın.

[![Son sürüm](https://img.shields.io/github/v/release/berkecanx67-cpu/vibepulse-releases?label=s%C3%BCr%C3%BCm&color=7c6cff)](https://github.com/berkecanx67-cpu/vibepulse-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-56e0c4)](#sistem-gereksinimleri)
[![Web](https://img.shields.io/badge/web-aivibepulse.online-ff8fc7)](https://aivibepulse.online)

[İndir](#indirme) · [Özellikler](#öne-çıkan-özellikler) · [Fiyatlandırma](#fiyatlandırma) · [Sık sorulanlar](#sık-sorulan-sorular) · [İletişim](#destek-ve-iletişim)

</div>

---

## VibePulse nedir?

VibePulse, Windows 10/11 üzerinde çalışan bir masaüstü performans aracıdır. Bilgisayarınızdaki proje klasörlerini statik olarak analiz eder; uygun bir derleme çıktısı ve kurulu Chrome, Edge veya Brave varsa gerçek bir Lighthouse lab ölçümü ekler. Sonuçları anlaşılır bulgulara, trend karşılaştırmalarına ve dışa aktarılabilir raporlara dönüştürür.

- **Yerel öncelikli:** Proje dosyalarınız, kaynak kodunuz ve rapor içeriğiniz cihazınızdan dışarı gönderilmez.
- **Dürüst ölçüm:** Ölçüm yapılamıyorsa skor uydurulmaz; bulgular yalnızca statik analize dayanır.
- **Türkçe ve İngilizce:** Arayüz, hata mesajları, bildirimler ve raporlar seçtiğiniz dili izler.

## İndirme

En güncel sürümü **[Releases](https://github.com/berkecanx67-cpu/vibepulse-releases/releases/latest)** sayfasından indirebilirsiniz.

| Dosya | Açıklama |
| --- | --- |
| `VibePulse-Setup-<sürüm>.exe` | Önerilen kurulum. Başlat menüsü ve masaüstü kısayolu oluşturur. |
| `VibePulse-Portable-<sürüm>.exe` | Kurulum gerektirmeyen taşınabilir sürüm. |
| `VibePulse-Setup-<sürüm>.exe.blockmap` | Otomatik güncellemeler için fark dosyası. |
| `latest.yml` | Uygulamanın otomatik güncelleme denetiminde kullandığı sürüm bildirimi. |
| `SHA256SUMS.txt` | İndirilen dosyaların SHA-256 doğrulama özetleri. |

> [!NOTE]
> Bu sürümler **imzasızdır**. Windows SmartScreen ilk çalıştırmada “Bilinmeyen yayıncı” uyarısı gösterebilir; “Daha fazla bilgi” → “Yine de çalıştır” ile devam edebilirsiniz. Dosya bütünlüğünü `SHA256SUMS.txt` ile doğrulayabilirsiniz.

### Kurulum notları

1. Setup dosyasını çalıştırın; kurulum yönetici izni istemeden (kullanıcı başına) tamamlanır.
2. İlk açılışta “Yenilikler” penceresi bir kez gösterilir; **Başla** ile kapatabilirsiniz.
3. Deneme taramasıyla başlayın veya elinizdeki `VP-XXXX-XXXX-XXXX-XXXX` lisans anahtarını **Abonelik** ekranından etkinleştirin.
4. Ayarlar → **Yasal ve Hakkında** bölümünden güncellemeleri denetleyebilirsiniz.

## Öne çıkan özellikler

- **15 statik kod kuralı:** Bağımlılıklar, görseller, render engelleyen kaynaklar, fontlar, DOM boyutu, CSS/JS ağırlığı ve daha fazlası; derleme veya tarayıcı olmadan da çalışır.
- **Yerel Lighthouse lab ölçümü:** Derleme çıktısı 127.0.0.1 üzerinde geçici olarak sunulur ve kurulu Chrome, Edge veya Brave headless olarak çalıştırılır.
- **Uygulanabilir bulgular:** Her bulgu ilgili dosya veya paketi, önem derecesini, açıklamasını ve önerilen sonraki adımı gösterir.
- **Raporlar sizin kalır:** Tarama geçmişi, trend grafikleri, regresyon uyarıları; **PDF** ve **Markdown** dışa aktarma doğrudan rapor klasörünüze kaydedilir.
- **Dashboard:** Kayıtlı projeler, tarama sayısı, son lab skorları ve son raporlar tek ekranda.
- **Erişilebilirlik:** Klavye ile gezinme (`Ctrl+K`, `Ctrl+,`, `Ctrl+1…5`), odak yönetimi, `Esc` ile kapatma ve yüksek karşıtlık desteği.
- **Güvenlik:** Üretimde CSP, oturum izinlerinin reddi, kaynağı doğrulanmış IPC, ASAR bütünlük doğrulaması ve Electron fuse’ları etkindir.
- **Otomatik güncelleme:** Uygulama GitHub Releases kanalını denetler, indirir ve “Yeniden başlat ve kur” ile güncellemeyi uygular.

## Fiyatlandırma

Aynı analiz motoru iki planda da mevcut. Cihaz başına **bir ücretsiz deneme taraması** vardır.

| Plan | Aylık | Yıllık | Aylık tarama hakkı | Cihaz |
| --- | ---: | ---: | ---: | ---: |
| **Plus** | 15 USD | 150 USD | 20 | 2 |
| **Pro** | 30 USD | 300 USD | 500 | 3 |

- Ödemeler **Paddle** (merchant of record) tarafından güvenli ödeme sayfası üzerinden işlenir; kart bilgileriniz VibePulse tarafından görülmez ve saklanmaz.
- Fiyatlar ABD dolarıdır; vergiler ve varsa döviz dönüşümü Paddle ödeme sayfasında gösterilir.
- Abonelikler, iptal edilene kadar otomatik yenilenir; iptal ve iade koşulları için [İade Politikası](https://aivibepulse.online/refund) sayfasına bakabilirsiniz.
- Güncel fiyat ve plan karşılaştırması: **[aivibepulse.online/pricing](https://aivibepulse.online/pricing)**

## Sistem gereksinimleri

- Windows 10 veya Windows 11 (x64)
- Lighthouse lab ölçümü için kurulu **Chrome, Edge veya Brave** (statik analiz için zorunlu değildir)
- Lisans etkinleştirme, abonelik doğrulama ve satın alma için internet bağlantısı

## Sık sorulan sorular

<details>
<summary><strong>VibePulse kaynak kodu nerede?</strong></summary>
<p>Bu depo yalnızca yayınlanan sürümleri ve indirme dosyalarını barındırır. Kaynak kod ayrı ve özeldir.</p>
</details>

<details>
<summary><strong>Skorlar neden bazen boş görünüyor?</strong></summary>
<p>Lighthouse lab ölçümü için sunulabilir bir derleme çıktısı ve kurulu bir Chromium tabanlı tarayıcı gerekir. Bunlar yoksa VibePulse skor uydurmaz; yalnızca statik bulguları gösterir ve durumu açıkça belirtir.</p>
</details>

<details>
<summary><strong>Proje dosyalarım yükleniyor mu?</strong></summary>
<p>Hayır. Tarama tamamen bilgisayarınızda çalışır; kaynak kodunuz ve rapor içeriğiniz lisans sunucusuna veya başka bir sunucuya gönderilmez. Yalnızca lisans, cihaz, deneme ve kota doğrulaması için sınırlı veriler lisans sunucusuna iletilir.</p>
</details>

<details>
<summary><strong>Deneme taraması nasıl çalışır?</strong></summary>
<p>Cihaz başına bir kez ücretsiz tarama yapabilirsiniz. Deneme hakkı cihazınıza bağlı olarak lisans sunucusunda kaydedilir; uygulama verilerini sıfırlamak veya yeniden kurmak deneme hakkını yenilemez.</p>
</details>

<details>
<summary><strong>Aboneliği nasıl iptal ederim?</strong></summary>
<p>Paddle makbuz e-postanızdaki bağlantıyı veya Paddle müşteri portalını kullanabilir ya da <a href="mailto:Berkecanx67@gmail.com">Berkecanx67@gmail.com</a> adresine yazabilirsiniz. İptal, sonraki yenileme ücretlerini durdurur; mevcut dönem sonuna kadar erişim devam eder.</p>
</details>

<details>
<summary><strong>Otomatik güncellemeler nasıl doğrulanır?</strong></summary>
<p>Güncelleme bildirimi ve bütünlük doğrulaması <code>latest.yml</code> içindeki SHA-512 özetiyle yapılır. Bu sürümler imzasız olduğu için yayıncı imzası doğrulanmaz.</p>
</details>

## Yasal ve gizlilik

VibePulse bağımsız bir masaüstü aracıdır; herhangi bir üçüncü taraf hizmetin resmi ürünü değildir.

- [Kullanım Şartları](https://aivibepulse.online/terms)
- [Gizlilik Politikası](https://aivibepulse.online/privacy)
- [İade Politikası](https://aivibepulse.online/refund)
- [Web sitesi](https://aivibepulse.online)

## Destek ve iletişim

- Web: **[aivibepulse.online](https://aivibepulse.online)**
- E-posta: **[Berkecanx67@gmail.com](mailto:Berkecanx67@gmail.com)**
- Sürüm notları: **[Releases](https://github.com/berkecanx67-cpu/vibepulse-releases/releases)**
- Lisans ve fatura soruları: Paddle makbuzunuzdaki destek bağlantısı veya yukarıdaki e-posta adresi

Hata bildirirken VibePulse sürümünü, Windows sürümünüzü ve hata mesajını eklemeniz süreci hızlandırır.

<div align="center">

**vibePulse** · Antalya, Türkiye

</div>
