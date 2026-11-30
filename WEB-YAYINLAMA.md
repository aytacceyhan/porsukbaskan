# Porsuk Başkan web uygulaması: yayınlama rehberi

`porsuk-baskan-web` klasörü, oyunun tek başına çalışan web sürümüdür. Bir web adresine yüklediğinde telefon, tablet, bilgisayar ve tarayıcısı olan her cihazdan açılır. Ana ekrana kurulabilir (uygulama gibi görünür) ve ilk açılıştan sonra internetsiz de çalışır.

## Adres almak: en kolay üç yol (hepsi ücretsiz planla yapılabilir)

**1) Netlify Drop (en hızlısı)**
1. https://app.netlify.com/drop adresini aç.
2. `porsuk-baskan-web` klasörünü sayfaya sürükle. Birkaç saniyede adres verir.
3. Hesapsız yüklemeler geçici olabilir; bağlantıyı kalıcı yapmak için ücretsiz hesap açıp siteyi hesabına bağla.

**2) GitHub Pages**
1. github.com'da hesap aç, **Public** bir depo oluştur (ücretsiz planda Pages genelde herkese açık depolar için çalışır).
2. `porsuk-baskan-web` klasörünün **içindeki** dosyaları depoya yükle (Add file > Upload files).
3. Settings > Pages > Branch: `main`, klasör `/ (root)` > Save. Bir dakika sonra adres `https://kullaniciadi.github.io/depoadi/` olur.

**3) Cloudflare Pages**
Workers & Pages bölümünden Pages projesi oluştur, "Upload assets" ile klasörü yükle. Menü adları zamanla değişebilir.

Üç hizmet de adresi otomatik **https** ile verir; kurulabilir uygulama ve çevrimdışı mod için bu gerekli. Planların koşulları değişebilir, yüklemeden önce kendi sayfalarına bak.

## Oyuncular nasıl kurar?
- **Android (Chrome):** menü (⋮) > **Uygulamayı yükle** veya **Ana ekrana ekle**.
- **iPhone / iPad (Safari):** Paylaş düğmesi > **Ana Ekrana Ekle**. Tam ekran deneyim için bu adım gerekli.
- **Windows / Mac (Chrome veya Edge):** adres çubuğunun sağındaki **yükle** simgesi.
- **Kurmadan:** adresi açıp doğrudan oynamak da olur.

Kontroller: telefonda ekrandaki düğmeler; bilgisayarda ok tuşları veya A/D, Boşluk ile zıpla, aşağı ok ile boruya gir, P/Esc duraklat, F tam ekran, menülerde Enter.

## Ortak skor tablosu (isteğe bağlı)
Varsayılan olarak skorlar her oyuncunun kendi cihazında kalır. Herkesin aynı tabloyu görmesi için:
1. https://console.firebase.google.com adresinde proje aç, **Realtime Database** oluştur.
2. Rules sekmesine `firebase-database.rules.json` dosyasının içeriğini yapıştır, Publish de.
3. Database adresini kopyala (`https://...-default-rtdb.firebaseio.com`).
4. `porsuk-baskan-web/config.js` dosyasını not defteriyle aç, `FB_URL: ''` içine adresi yaz, kaydet, klasörü yeniden yükle.
Adres `https://` ile başlamıyorsa oyun onu yok sayar. Oyun istemci tarafında çalıştığı için hile tamamen engellenemez; kurallar sadece saçma değerleri keser.

## Güncelleme
Yeni sürümde klasörü aynı yere yeniden yükle. Oyuncular internete bağlıyken açınca güncel sürümü alır.

## Dürüst notlar
- Chrome ile test ettim: dokunmatik telefon görünümü, masaüstü, kurulabilirlik denetimi ve internetsiz yenileme çalıştı. iPhone/Safari ve Firefox'ta gerçek cihazla denemedim.
- Çevrimdışı çalışma, oyunun bir kez internetle açılmasından sonra başlar.
- Web oyununun kodu tarayıcıda görünür; kopyalanmasını engelleyemezsin. Satış için Shopier'deki Windows paketi veya Google Play daha uygun, web sürümü paylaşım ve deneme için iyi.
