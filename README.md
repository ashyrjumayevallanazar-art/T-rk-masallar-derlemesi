# Masal Sandığı – Anadolu'dan Hikâyeler

Merhaba, ben Allanazar Ashyrjumayev. Bu projeyi Programlamaya Giriş dersinde hazırladım. Türk masallarını bir araya getirip sade, kolay okunabilen bir web sayfası oluşturmak istedim. Sitede sekiz masal bulunuyor. Her masalın ayrı kapak resmi var ve kullanıcılar istedikleri masalı seçip okuyabiliyor.

## Yeni ödevde ne yaptım?

Vize projemde HTML, CSS ve JavaScript kodlarının hepsi `index.html` dosyasının içindeydi. Hocamızın yeni yönergesinde bunları **üç farklı dosyaya ayırmamız** istendi.

Bunun için sayfanın HTML kısmını `index.html` içinde bıraktım. Renkleri, yazı tiplerini ve sayfanın görünümünü düzenleyen kodları `style.css` dosyasına; arama, masal açma ve diğer düğmelerin çalışmasını sağlayan kodları da `script.js` dosyasına taşıdım. Böylece kodları daha düzenli bir şekilde incelemek mümkün oldu.

## Projenin üç ana dosyası

- **index.html:** Sayfanın başlıkları, menüsü, masal kartlarının bulunduğu alan ve okuma penceresinin HTML yapısı.
- **style.css:** Sayfanın renkleri, yazı tipleri, kartların görünümü ve telefona uygun yerleşim.
- **script.js:** Masalların bilgileri, arama kutusu, filtreler, favoriler, okundu işareti ve okuma penceresinin çalışması.

Ayrıca şu an okuduğun **README.md** dosyası projenin açıklaması için var. Depoda önceki vize çalışmama ait **PDF raporu** ve **main.tex** dosyası da bulunuyor. Bunlar üç ana kod dosyasından ayrı.

HTML dosyasında CSS ve JavaScript bağlantılarını şu şekilde kullandım:

```html
<link rel="stylesheet" href="style.css">
<script src="script.js" defer></script>
```

İlk satır CSS dosyasını, ikinci satır JavaScript dosyasını sayfaya bağlıyor.

## Projeyi nasıl açabilirsiniz?

1. GitHub sayfasında **Code > Download ZIP** seçeneğine tıklayıp projeyi indirin.
2. ZIP dosyasını bilgisayarınızda bir klasöre çıkarın.
3. `index.html`, `style.css` ve `script.js` dosyalarının aynı klasörde olduğundan emin olun.
4. `index.html` dosyasına çift tıklayıp bir internet tarayıcısında açın.

Masal metinleri ve kapak resimleri dosyalarda kayıtlı olduğu için internet olmadan da okunabiliyor. Kaynak bağlantılarını açmak için ise internet gerekiyor.

## Sitede neler var?

Sitede sekiz Türk masalı bulunuyor: Dört Öğüt, Değirmenci ile Tilki, Fatmacık ile Yusufçuk, Keloğlan ve Altın Bülbül, Tuz Kadar Sevgi, Üç Turunçlar, Nardaniye Hanım ve Keloğlan Masalı (Bir Nohut).

Masalları arama kutusundan bulmak, türüne göre seçmek, favorilere eklemek ve okundu olarak işaretlemek mümkün. Ayrıca rastgele masal seçme düğmesi ve okuma sırasında yazıyı büyütüp küçültme seçenekleri var.

## Kodun çalışma mantığı

`script.js` dosyasında masallar `stories` adlı bir dizide tutuluyor. `visibleStories()` arama ve filtreye uygun masalları buluyor. `renderCards()` bunları sayfada kart olarak gösteriyor. Kullanıcı bir masala bastığında `openStory()` ve `showStory()` hikâyeyi açıyor.

Favoriler ve okundu işaretleri tarayıcının `localStorage` alanına kaydedilmeye çalışılıyor. Böylece üyelik oluşturmadan bu işaretler saklanabiliyor. `style.css` içindeki `@media` kuralları da sayfanın telefon ve bilgisayar ekranlarında farklı şekilde yerleşmesini sağlıyor.

Bu ödevde amacım sitenin özelliklerini değiştirmek değil, aynı projeyi hocamızın istediği gibi **harici CSS ve JavaScript dosyalarıyla** çalışır duruma getirmekti.

## Final projesi – Masalların kelime dünyası

Final çalışması için aynı Masal Sandığı sitesini geliştirmeye devam ediyorum. Sekiz masalın metinlerini **Google Colab'da Python ile analiz ettim**. Hangi kelimelerin en çok geçtiğini, masalların uzunluklarını, farklı kelime sayılarını ve masallardaki anahtar kelimeleri karşılaştırdım. Bu sonuçları sitenin **Masalların Kelime Dünyası** bölümüne ekledim.

Bu bölümde bir kelime görünümü, sık kullanılan kelimeleri gösteren çubuklar ve sekiz masalın uzunluk karşılaştırması bulunuyor. Ayrıca bir masal seçilince o masalın kelime sayısı ve otomatik seçilen anahtar kelimeleri görünüyor. İstenirse oradan doğrudan masalı okumak da mümkün.

Analiz işlemleri ve asıl grafik dosyaları **Google Colab'da** hazırlandı. Web sayfası analiz yapmıyor; Colab'dan çıkan sayıları kendi tasarımına uygun olarak gösteriyor. Kelime kökleri birleştirilmediği için “yol” ve “yolda” gibi sözcükler ayrı sayılıyor. Otomatik anahtar kelimeler arasında tek başına anlamı az olan ifadeler de bulunabilir.

İlgili dosyalar:
- `analiz/masal_analizi.ipynb` – Python kodlarım ve grafik üretme adımları
- `veriler/masallar.json` – Sekiz masalın metinleri
- `veriler/analiz_sonuclari.json` – Colab'dan çıkan gerçek analiz sonuçları
- `script.js` – Analiz sonuçlarının sayfada gösterilmesi

## Analizden çıkardığım sonuçlar

Google Colab'da sekiz masalı incelediğimde toplam **3.604 kelime** olduğunu gördüm. En uzun masal **Dört Öğüt (550 kelime)**, en kısa masal ise **Nardaniye Hanım (373 kelime)**. En çok geçen kelimeler arasında **küçük (26 kez)**, **varmış (23 kez)** ve **Keloğlan (19 kez)** var. “Varmış” gibi kelimeler masal anlatımında sık kullanıldığı için bunların üst sıralarda çıkmasını normal buldum.

Anahtar kelime tablosunda “öğüt”, “tilki”, “tuz”, “şehzade” gibi masallarla ilgili kelimeler yer alıyor. Fakat “nin” gibi anlamsız parçalar da çıktı; çünkü kullandığım analiz Türkçe ekleri ayırıp kelimelerin köklerini bulmuyor. Bu yüzden sonucu yorumlarken sadece kelime sayılarına bakmıyorum. Daha ayrıntılı açıklamaları Colab notebook'unun **9. bölümüne** ekledim.

## Final projesi – Masal kitapları keşfet

Masal metinlerini inceledikten sonra siteye bir de **Masal Kitapları Keşfet** bölümü ekledim. Çünkü sitemde sekiz masal var; bunları okuyan birinin başka masal kitaplarını da araştırabilmesini istedim.

Bu bölümde **Open Library API** kullanılıyor. Arama kutusuna bir kitap adı ya da konu yazınca JavaScript, aramaya `language:tur` filtresini ekleyerek Türkçe baskısı bulunan kitapları arıyor. `lang=tr` ayarı da Türkçe baskıları tercih etmesini sağlıyor. Ancak bazı kitapların başlığı arşivde özgün dilinde kayıtlı olabilir. API'den gelen kitap adını, yazarı, ilk yayımlanma yılını ve varsa kapak resmini kartlar hâlinde gösteriyor. Her kitabın Open Library sayfasına gitmek için bağlantısı da bulunuyor.

Örnek olarak “Türk masalları”, “Keloğlan”, “Nasreddin Hoca” ve “Anadolu masalları” aramalarını ekledim. Bunlar hazır kitap verileri değil, yalnızca arama önerileri. Kitapların bilgileri **arama sırasında API'den** geliyor. Bu nedenle internet bağlantısı gerekiyor. API yanıt vermezse veya arama sonucu bulunmazsa sayfada açıklayıcı bir mesaj görünüyor; kendi sekiz masalımız bundan etkilenmiyor.

Bu API'yi seçmemin nedeni, masal temamıza uygun kitapları arayabilmek. Aramayı özellikle Türkçe baskılara yönlendirdim; yine de Open Library'de her Türk masalı bulunmayabilir. `script.js` içinde arama isteği, gelen JSON verisinin okunması ve kitap kartlarının oluşturulması yer alıyor.

Kullandığım kaynaklar:
- Open Library Search API: https://openlibrary.org/dev/docs/api/search
- Open Library Covers API: https://openlibrary.org/dev/docs/api/covers

## Final projesi – Grafikler ve dosyalar

Özgün Colab kelime bulutu `grafikler/kelime_bulutu.png` adıyla yüklendiğinde web sayfası resmi doğrudan gösterecek; dosya henüz yüklenmemişse Colab sayılarına dayanan küçük bir kelime görünümü gösteriliyor.


Google Colab'da hazırladığım analiz sonuçlarını GitHub'da da kolayca bulunabilmesi için `grafikler/` klasöründe topladım. Burada kelime sıklığı, masal uzunlukları, farklı kelime sayıları ve kelime bulutunun **özet gösterimi** yer alıyor. İki CSV tablosunu da ekledim.

**Küçük bir not:** `grafikler/` içindeki SVG görselleri Colab'dan çıkan sayılarla hazırladım; Colab'da çizilen asıl PNG dosyalarının birebir aynısı değiller. Asıl PNG grafiklerini görmek veya yeniden üretmek için `analiz/masal_analizi.ipynb` dosyasını Google Colab'da çalıştırmak gerekiyor. Notebook'un sonundaki hücre bu görselleri ZIP olarak indiriyor.

Bu final çalışmasında yeni eklenen bölümler şunlar: masalların metin analizi, kelime karşılaştırmaları ve Türkçe masal kitapları için Open Library API araması. Sekiz masalın kendisi internet olmadan açılabilir; API'den kitap getirebilmek için internet gerekiyor.

## Masalların kaynakları

Masalların kaynak bağlantılarını web sitesinin **Kaynaklar** bölümüne ve önceki vize raporuna ekledim. Sitedeki metinler geleneksel masalların çocuklar için sadeleştirilmiş uyarlamalarıdır.

## Bağlantı

**GitHub deposu:** https://github.com/ashyrjumayevallanazar-art/T-rk-masallar-derlemesi

**Hazırlayan:** Allanazar Ashyrjumayev  
**Öğrenci no:** 86230057  
**Ders:** Programlamaya Giriş

