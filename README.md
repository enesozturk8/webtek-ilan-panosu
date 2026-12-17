# Staj ve İş İlanı Panosu

Enes Öztürk  
Site: https://enesozturk8.github.io/webtek-ilan-panosu/

## Adımlar

**Adım 0:** GitHub'da `webtek-ilan-panosu` reposunu açıp bilgisayara çektim. Başta sadece başlıklı bir `index.html` atıp GitHub Pages'i açtım.

**Adım 1:** Sayfanın iskeletini `header`, `nav`, `main`, `section` ve `footer` etiketleriyle kurdum. İlanların geleceği kısma `#durum` ve `#ilanlar` ekledim.

**Adım 2:** Başvuru formu (`#basvuru`) için ad, e-posta, telefon, link, alan seçimi ve onay kutusu koydum. Telefonda 05 ile başlayan 11 hane kuralı için `pattern` kullandım. Form gönderilince sayfa yenilenmesin diye `form.js` yazıp `#basvuru-ileti` kısmına "Başvurunuz alındı." yazdırdım.

**Adım 3:** `stil.css` açıp renkleri CSS değişkenleriyle verdim. `:root` içine `--ton: 50` yazıp ana rengi buradan ürettim, başlık ve butonlarda kullandım.

**Adım 4:** İlan kartlarının telefonda tek sütun, geniş ekranda yan yana durması için CSS Grid kullandım.

**Adım 5:** `ilanlar.json` içine kendi uydurduğum 9 ve 10 numaralı iki ilan ekledim. `app.js` içinde `fetch` ile veriyi çekip hata kontrolünü doldurdum ve kartları JS ile sayfaya bastım. Yükleniyor, boş, hata ve veri durumlarını `#durum` üstünden ayarladım.

**Adım 6:** Listenin üstüne `#alan` seçimi ve `#arama` kutusu ekledim. İkisini birlikte çalışacak şekilde bağladım, Türkçe harf sorunu olmasın diye `toLocaleLowerCase("tr")` kullandım. Eşleşme olmazsa "Gösterilecek ilan yok." yazıyor.

**Adım 7:** Her karta `Listeme ekle` / `Listemden çıkar` butonu ve başlığın yanına sayaç (`#liste-sayisi`) koydum. Seçilen ilan id'lerini `localStorage`'da `basvuracaklarim` adıyla dizi olarak tuttum, sayfa yenilenince kaybolmuyor. Bozuk veri gelirse sayfa patlamasın diye `try/catch` ekledim.

**Adım 8:** `fetch` kısmını `veri.js` dosyasına taşıyıp `ilanlariGetir` diye export ettim. `app.js` içinden import edip `index.html`'deki script etiketini `type="module"` yaptım.

## Yapay Zekâ Kullanımı

Adımlarda takıldığım yerlerde, çıkan hataları anlamak için (örneğin `fetch` hata kontrolü, `localStorage` bozuk veri testi ve `type="module"` kullanımı) ve bu README'yi toparlarken Gemini kullandım. Kodları kendim ekleyip yerelde ve GitHub Pages'te tek tek test ettim.
