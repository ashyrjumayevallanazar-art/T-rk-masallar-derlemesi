# Masal Sandığı – Anadolu'dan Hikâyeler

Merhaba, ben Allanazar Ashyrjumayev. Programlamaya Giriş dersindeki vize projemde **Masal Sandığı** adında bir web sitesi hazırladım. Sitede sekiz Türk masalı bulunuyor. Masalları okumak, aramak, favorilere eklemek ve okundu olarak işaretlemek mümkün.

Final projesinde aynı site üzerinden devam ettim. Bu kez masalların metinlerini Python ile inceledim ve siteye kitap arama özelliği ekledim.

## Projedeki dosyalar

- `index.html`: Web sayfasının HTML bölümü.
- `style.css`: Renkler, yazı tipleri, kartlar ve telefon ekranına uyum.
- `script.js`: Masalların listesi, arama ve favori işlemleri, analiz sonuçlarının gösterilmesi, kitap arama API'si.
- `analiz/masal_analizi.ipynb`: Google Colab'da kullandığım Python kodları.
- `veriler/masallar.json`: Sitedeki sekiz masalın metinleri.
- `veriler/analiz_sonuclari.json`: Colab'da elde ettiğim sayılar.
- `grafikler/`: Google Colab'da oluşturduğum dört özgün PNG grafik ve analiz tabloları.
- `README.md`: Projemi anlattığım bu dosya.

Depoda önceki vize çalışmamın PDF raporu ve `main.tex` dosyası da var.

## Siteyi nasıl açabilirsiniz?

GitHub sayfasındaki **Code → Download ZIP** seçeneğiyle dosyaları indirin. ZIP'i klasöre çıkardıktan sonra `index.html` dosyasını tarayıcıda açın. HTML, CSS ve JavaScript dosyalarının aynı klasörde bulunması gerekiyor.

Sekiz masalı internet olmadan da okuyabilirsiniz. Fakat kitap arama bölümü Open Library'ye bağlandığı için internet gerekiyor.

## Final projesinde yaptığım metin analizi

Sitemdeki sekiz masalı Google Colab'da açtım. Python ile kelimeleri saydım, her masalda geçen farklı kelime sayısını hesapladım ve en sık kullanılan kelimeleri buldum.

Ardından masalları birbirleriyle karşılaştırdım. Anahtar kelimeleri belirlemek için **TF-IDF**, grafikler için **Matplotlib**, kelime bulutu için de **WordCloud** kullandım.

Analizde toplam **3.604 kelime** çıktı. En uzun masal **Dört Öğüt (550 kelime)**, en kısa masal **Nardaniye Hanım (373 kelime)**. En sık geçen kelimelerden bazıları **küçük (26 kez)**, **varmış (23 kez)** ve **keloğlan (19 kez)**.

Kelime bulutunda sık geçen kelimeler daha büyük görünüyor. Bence “varmış” kelimesinin sık çıkması masalların anlatım şekliyle ilgili. Bazı otomatik anahtar kelimeler ise tek başına anlamlı çıkmadı. Örneğin “nin” ifadesi önemli bir anahtar kelime sayılmaz. Çünkü bu analiz Türkçe kelimelerin eklerini ayrıntılı olarak incelemiyor.

**Önemli:** Analizi ve dört özgün PNG grafiğini Google Colab'da hazırladım. Grafikleri `grafikler/` klasörüne yükledim. Web sitesinin “Masalların Kelime Dünyası” bölümünde doğrudan bu görseller gösteriliyor.

Google Colab'daki gerçek grafiklerin GitHub'daki notebook'ta da görülebilmesi için ilgili bölümlere PNG ön izlemelerini ekledim. Bu görseller `grafikler/` klasöründeki **aynı dört özgün dosyaya** bağlı; ayrıca grafik üretilmiyor. Notebook'un kod hücrelerinin çalıştırma çıktıları ise hâlâ kayıtlı değil.

## Kitap arama bölümü

Siteme **“Bir de kitaplara bakalım”** adlı bir bölüm ekledim. Burada Open Library API'sini kullanarak kitap arayabiliyorum.

Örnek aramalar arasında **Türk masalları, Keloğlan, Nasreddin Hoca ve Anadolu masalları** var. Arama yaptığımda JavaScript, Open Library'den gelen kitap adı, yazar, tarih ve varsa kapak bilgilerini ekranda gösteriyor. Türkçe baskısı bulunan kitapları bulmak için `language:tur` filtresini kullandım.

Bu API'yi seçtim çünkü kendi sitemdeki masalları okuyanların başka masal kitaplarını da keşfetmesini istedim. Open Library'de her kitabın kaydı bulunmayabilir ve bazı kitap başlıkları farklı dillerde görünebilir.

## Kodun kısa mantığı

`script.js` dosyasında masallar `stories` dizisinde tutuluyor. `visibleStories()` arama ve filtreleme yapıyor, `renderCards()` masal kartlarını ekranda gösteriyor. Masal kartına basılınca okuma penceresi açılıyor.

Finalde eklediğim **Masalların Kelime Dünyası** bölümü Colab'dan kaydettiğim analiz sayılarını kullanıyor. Grafik çizme işlemi web sitesinde yeniden yapılmıyor.

Kitap arama bölümünde ise JavaScript'in `fetch()` fonksiyonu Open Library API'sinden veri alıyor. Gelen kitap bilgilerini kartlara dönüştürüp ekranda gösteriyor.

## Kaynaklar

Masalların derleme bağlantıları web sitesinin **Kaynaklar** bölümünde bulunuyor. Masal metinleri geleneksel anlatılardan yararlanılarak çocuklar için düzenlenmiş uyarlamalardır.

Open Library API: https://openlibrary.org/dev/docs/api/search

Open Library kapak görselleri: https://openlibrary.org/dev/docs/api/covers

## Proje bağlantısı

GitHub: https://github.com/ashyrjumayevallanazar-art/T-rk-masallar-derlemesi

**Allanazar Ashyrjumayev**  
Öğrenci numarası: 86230057  
Programlamaya Giriş
