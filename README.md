# Bursa STEM Atlası

**Bursa İl Millî Eğitim Müdürlüğü — Yenilik ve Eğitim Teknolojileri Hizmetleri Şubesi**

Bursa'nın tarihten günümüze bilim, teknoloji, mühendislik ve matematik mirasını altı tema ve 24 STEM varlığı üzerinden sunan, GitHub Pages'te çalışan statik bir web sitesi.

## İçerik

| Bölüm | Açıklama |
|---|---|
| 6 tema | İpek · Su · Toprak ve Yapı · Ateş ve Malzeme · Gökyüzü ve Işık · Hareket |
| 24 STEM varlığı | Her biri için genel bakış, gelişim süreci, bilim köşesi, STEM ve mühendislik alanı bağlantıları |
| 24 ayrıntılı 3B model | Her varlık için etiketli parçalar, hazır görünümler ve etkileşimli bir deney ya da tasarım etkinliği (`modeller` klasörü) |
| 3B parça modeli | Parçalarına ayrılıp yeniden birleşen şematik model, 360° döndürme, etiketler, "İnşa et" modu |
| 4 etkileşimli uygulama | Kemer Kur, Su Terazisi Simülasyonu, Çini Simetri Atölyesi, Karagöz Gölge Laboratuvarı |
| 48 PDF | Her varlık için Türkçe öğretmen kılavuzu ile öğrenci çalışma kâğıdı ve kes-birleştir sayfası |
| İki dil | Site arayüzü ve içerikler Türkçe / İngilizce; PDF'ler yalnızca Türkçe |
| Erişilebilirlik | Klavye ile gezinme, ekran okuyucu etiketleri, yazı boyutu, yüksek kontrast, okuma kolaylığı ve animasyon azaltma |

## Klasör yapısı

```
index.html              Sitenin tamamı (tema, içerik, parça modelleri, uygulamalar, three.js ve Leaflet de içinde)
modeller/               24 ayrıntılı 3B model sayfası (her biri tek başına da açılabilir)
img/                    Varlık görselleri (3B modellerden), Bursa YEĞİTEK logosu, ana sayfa silueti
img/model/              Ana sayfa ve varlık kartlarında kullanılan model görselleri
pdf/tr/                 Öğretmen ve öğrenci PDF'leri (Türkçe): her varlık için genel kılavuz ve çalışma kâğıdı + okul öncesi, ilkokul, ortaokul ve lise için ayrı öğrenci etkinliği ve öğretmen kılavuzu (240 dosya)
pdf/manifest.js         PDF listesi
README.md, FOTOGRAF-REHBERI.md
```

## GitHub Pages'te yayımlama

Pakette yaklaşık 340 dosya vardır (bunların 241'i `pdf` klasöründedir). GitHub web arayüzü bir yüklemede en çok 100 dosya kabul eder ve büyük yüklemelerde hata verebilir. Bu yüzden PDF'ler ayrı verilen `Bursa-STEM-Atlasi-pdf-parcalar.zip` içinde beş küçük parçaya bölünmüştür (her biri yaklaşık 50 dosya, 10 MB'tan küçük):

1. Deponuzda **Add file → Upload files** sayfasını açın. `index.html`, `README.md`, `FOTOGRAF-REHBERI.md` dosyalarını ve **`img`** ile **`modeller`** klasörlerini birlikte sürükleyip bırakın; "Commit changes" düğmesine basın.
2. `Bursa-STEM-Atlasi-pdf-parcalar.zip` dosyasını açın. `1-genel` klasörünün **içine** girin ve oradaki **`pdf`** klasörünü sürükleyip bırakın; yükleme listesi tamamlanınca "Commit changes" düğmesine basın.
3. Aynı işlemi `2-okuloncesi`, `3-ilkokul`, `4-ortaokul` ve `5-lise` klasörlerinin içindeki **`pdf`** klasörleriyle sırayla, her seferinde ayrı bir "Commit changes" ile yineleyin. Dosyalar deponuzdaki aynı `pdf/tr` klasöründe birleşir.
4. **Settings → Pages** bölümünde Source: "Deploy from a branch", Branch: `main`, klasör: `/ (root)` seçeneklerini seçip kaydedin.

Dikkat: Klasörleri sürüklerken iç yapıyı koruyun (`img/model`, `pdf/tr`). Dosyanın adı tam olarak `index.html` olmalıdır; Türkçe klavyede yeniden adlandırırken "i" harfi noktasız "ı" olursa (`ındex.html`) site açılmaz.

## Kurum logosu

Sitede ve PDF'lerde Bursa YEĞİTEK Hizmetleri Şube Müdürlüğü logosu kullanılır (`img/logo-tam.png`, `img/logo-amblem.png`). Logoyu değiştirmek için aynı adlarla saydam arka planlı yeni dosyalar yüklemeniz yeterlidir.

## İçerik güncelleme

Varlık metinleri `index.html` içinde, her alan `{ tr: '…', en: '…' }` biçimindedir. Metin değişikliğinde güncellenmiş `index.html` dosyasını yeniden yüklemeniz yeterlidir. (PDF'ler ayrı üretildiği için metin değişikliği PDF'lere otomatik yansımaz.)

## Kaynak ilkesi

Bilgiler yalnızca resmî kurumların (bakanlıklar, belediyeler, UNESCO, Ramsar Sekretaryası), ilgili kurum ve kuruluşların kendi sitelerinden derlenmiştir. Vikipedi, ansiklopediler, akademik makaleler, haber siteleri ve görsel arşivleri kaynak olarak kullanılmamıştır.

## Varlık görselleri

Her varlık sayfasının üstündeki görsel (`img/<varlık-kimliği>.jpg`), o varlığın sitedeki 3B modelinden açık gri stüdyo fonunda üretilmiştir; fotoğraf ya da dış kaynaklı görsel kullanılmamıştır. Görseller `gorsel-sahne/` klasöründeki stüdyo düzeniyle (kaynak paketinde) yeniden üretilebilir. Görseli değiştirmek isterseniz aynı adla yeni bir dosya yüklemeniz yeterlidir; ayrıntılar **FOTOGRAF-REHBERI.md** dosyasındadır.

- Ana sayfadaki Ulu Cami silueti, kurumca sağlanan fotoğraftan hazırlanmış özgün bir vektör çizimdir; fotoğrafın kendisi pakette yer almaz.
- Harita OpenStreetMap altlığı kullanır (© OpenStreetMap katkıcıları, ODbL).

## Bilinen sınırlar

- 3B modeller öğretim amacıyla hazırlanmış şematik gösterimlerdir; oranlar yaklaşık olarak korunmuştur, ölçüler birebir değildir.
- "Yaklaşık" olarak işaretlenen harita konumları bir bölgeyi ya da süreci temsil eder.
- Etkinliklerin dijital tarafı (PDF sayfa düzeni, kes-birleştir geometrisi, uygulamalar) test edilmiştir; sınıf ortamında pilot uygulama yapılması önerilir.

## Ayrıntılı 3B modeller

- `modeller/ulu-cami.html`: Ulu Cami için hazırlanan ayrıntılı mimari model. Ulu Cami sayfasında varsayılan olarak gösterilir; "Parça modeli" düğmesiyle sitenin ayır-birleştir ve "İnşa et" modeline geçilir. Dosya kendi başına da açılabilir ve internet bağlantısı olmadan çalışır.
- `modeller/bedesten.html`: Bedesten için hazırlanan ayrıntılı model. Bedesten sayfasında aynı şekilde gösterilir.
- `modeller/cumalikizik.html`: Cumalıkızık evleri ve sokağı için hazırlanan ayrıntılı model. Cumalıkızık sayfasında aynı şekilde gösterilir.
- `modeller/irgandi.html`: Irgandı Köprüsü için hazırlanan ayrıntılı model; çarşı, taş kemer ve kilit taşı. Irgandı Köprüsü sayfasında aynı şekilde gösterilir.
- `modeller/koza-han.html`: Koza Han için hazırlanan ayrıntılı model; avlu, iki katlı revaklar, odalar, mescit ve şadırvan. Koza Han sayfasında aynı şekilde gösterilir.
- `modeller/saat-kulesi.html`: Tophane Saat Kulesi için hazırlanan ayrıntılı model; altı katlı taş gövde, gerçek saati gösteren kadranlar, gözetleme balkonu, 89 basamaklı merdiven, saat düzeneği ve sarkaç. Saat Kulesi sayfasında aynı şekilde gösterilir.
- `modeller/teleferik.html`: Uludağ Teleferiği için hazırlanan ayrıntılı model; iki istasyon arasındaki kısaltılmış bir hat bölümü, direkler ve makara grupları, sürekli dönen halat, istasyonda halattan ayrılıp yavaşlayan kabinler, motor ve tahrik makarası. Teleferik sayfasında aynı şekilde gösterilir.
- `modeller/yesil-turbe.html`: Yeşil Türbe için hazırlanan ayrıntılı model; yalnızca dış görünüş: sekizgen çini kaplı gövde, pencereler ve alınlıklar, ahşap kapı, sekiz pencereli kasnak ve kurşun kaplı kubbe; sekizgen plan ve 4.8.8 döşeme deseni. Yeşil Türbe sayfasında aynı şekilde gösterilir.
- `modeller/merinos.html`: Merinos Fabrikası'nın elektrik santrali (bugünkü Enerji Müzesi) için hazırlanan ayrıntılı model; kömür konveyörü, buhar kazanı, buhar boruları, türbin–jeneratör grupları, panolar ve fabrikaya ve şehre giden elektrik hatları; enerji zinciri hareketli olarak gösterilir. Merinos sayfasında aynı şekilde gösterilir.
- `modeller/guhem.html`: GUHEM için hazırlanan ayrıntılı model; delikli lacivert cephe, kama ve çapraz şerit, kırmızı giriş, pullu gümüş kapsül, çatı köşkü, meydan ve küre heykeli; içeride temsilî sergi alanları (uçaklar, helikopter, uzay kapsülleri, gezegenler, roket). GUHEM sayfasında aynı şekilde gösterilir.
- `modeller/karagoz.html`: Karagöz Müzesi için hazırlanan ayrıntılı model; ahşap karkaslı cephe, mavi cumba, figür panoları, geniş saçak ve payandalar; içeride hareketli gölge oyunu sahnesi (perde, ışık, eklemli figür, oynatma çubukları, değişen gölge boyu) ve ışıklı sergi panoları. Karagöz sayfasında aynı şekilde gösterilir.
- `modeller/iznik-cini.html`: İznik Çinisi için hazırlanan tasarım odaklı model; çini atölyesi sahnesi, yedi katmanına ayrılan kare çini, simetri eksenleri (kare çini, altıgen yıldız çini, 12 dilimli tabak) ve aynı çininin tekrarıyla oluşan duvar panosu. Desenler İznik üslubundan esinlenen özgün çizimlerdir. İznik Çinisi sayfasında aynı şekilde gösterilir.
- `modeller/su-terazisi.html`: Su Terazileri ve Çeşmeler için hazırlanan ayrıntılı model; kaynak ve maksem, toprak altındaki künk hattı, almaşık duvarlı terazi kulesi (yükselen ve inen boru, açık hazne), sekizgen mermer şadırvan ve duvar çeşmesi; akan su, basınç çizgisi ve cam gözlem boruları. Su Terazileri sayfasında aynı şekilde gösterilir.
- `modeller/uluabat.html`: Uluabat Gölü için hazırlanan tasarım etkinliği; güneş enerjili göl temizleme teknesi (kavram tasarımı). Tekne klavye, ekran okları ya da kameradan el hareketiyle (MediaPipe) sürülür; kol açısı, hız ve elek gözü değiştirilerek toplanan ve kaçan atık, elek tıkanması, batarya ve su bulanıklığı ölçülür; sazlıktan esinlenen süzgeç katmanlarına ayrılır. El ile sürme için internet bağlantısı ve kamera izni gerekir; görüntü cihazda işlenir, hiçbir yere gönderilmez. Uluabat sayfasında aynı şekilde gösterilir.
- `modeller/darussifa.html`: Yıldırım Darüşşifası için hazırlanan ayrıntılı model; avlu çevresine dizilmiş hasta odaları, almaşık kemerli revaklar, kubbeli salon, giriş bölümü, sıra sıra bacalar, avlu bahçesi ve sekizgen havuz; içeride bir hasta odasında hareketli havalandırma deneyi (tek pencere, karşılıklı pencereler, ocak bacası). Darüşşifa sayfasında aynı şekilde gösterilir.
- `modeller/ipek-dokuma.html`: İpek Dokuma için hazırlanan etkileşimli jakarlı tezgâh; delikli kart zinciri, gücü telleri, çözgü iplikleri, mekik, tarak, levendler ve pedal hareketli olarak çalışır. Desen panelinde 24×12'lik 0–1 ızgarası düzenlenir, hazır örgüler seçilir, atkı rengi doğal boyalardan seçilir; dokunan kumaş ve en uzun atlama ölçülür. İpek Dokuma sayfasında aynı şekilde gösterilir.
- `modeller/ipek-bocegi.html`: İpek Böceği ve Koza için hazırlanan model; kerevette dut yaprakları üzerinde hareketli yaşam döngüsü (yumurta, tırtıl, koza örme, pupa, kelebek), ortadan kesilebilen koza, fibroin–serisin lif büyüteci ve ipek çekme düzeneği (kazanda kozalar, kılavuz, çıkrık, tur sayısından iplik uzunluğu hesabı). İpek Böceği sayfasında aynı şekilde gösterilir.
- `modeller/teknik-tekstil.html`: Teknik Tekstil için hazırlanan laboratuvar modeli; büyütülmüş katmanlı kumaş numunesi (su itici kaplama, dokuma dış kumaş, gözenekli zar/kapalı film, astar, iletken iplik ve sensör), yağmur testi, ter buharı haznesi, kurutma kâğıdı ve veri tableti; katman seçimiyle su geçirmezlik ve nefes alabilirlik ölçülür, denemeler tabloda karşılaştırılır. Teknik Tekstil sayfasında aynı şekilde gösterilir.
- `modeller/eski-kaplica.html`: Eski Kaplıca için hazırlanan hamam modeli; kurşun kaplı kubbeler, fil gözleri, soğukluk–ılıklık–sıcaklık bölümleri, sütunlar, havuz, şadırvan ve kubbede yoğuşma; "Isıyı Kaçırmayan Oda" deneyinde kubbe/düz tavan, fil gözü sayısı ve kapı değiştirilerek soğuma eğrileri karşılaştırılır. Eski Kaplıca sayfasında aynı şekilde gösterilir.
- `modeller/termal-kaynak.html`: Çekirge Termal Kaynakları için hazırlanan şematik yer kesiti; Uludağ'a düşen yağış, geçirgen kayaç, geçirimsiz katman, sıcak derin kayaçlar, fay hattı, kaynak çıkışı, kaptaj ve kaplıca yapısı; suyun yeraltı yolculuğu sıcaklık renkleriyle gösterilir. Sondaj deneyinde üç kuyuda derinlik–sıcaklık grafiği çizilir, Boru hattı deneyinde yalıtımın etkisi karşılaştırılır. Termal Kaynaklar sayfasında aynı şekilde gösterilir.
- `modeller/uludag.html`: Uludağ için hazırlanan teleferik hattı tasarım modeli; Teferrüç, Kadıyayla, Sarıalan ve Oteller Bölgesi istasyonları, direkler, halat, sürekli dönen kabinler ve yolculuk boyunca bitki kuşakları. "Hattı tasarla" panelinde direk sayısı, direk boyu ve halat gerginliğiyle sarkma, güvenlik payı ve direk yükü; halat hızı ve kabin aralığıyla kapasite, yolculuk süresi ve motor gücü hesaplanır. Uludağ sayfasında aynı şekilde gösterilir.
- `modeller/otomotiv.html`: Bursa Otomotiv Sanayisi için hazırlanan montaj hattı modeli; fabrika salonu, istasyonlar, konveyör, işçiler, robot kol ve kalite kontrol tünelinde parçaları etiketli araç. "Hattı dengele" panelinde istasyon sayısı, görev dağılımı ve robotla çevrim süresi, darboğaz, saatlik üretim ve hat dengesi hesaplanır. Bursa Otomotiv Sanayisi sayfasında aynı şekilde gösterilir.
- `modeller/togg.html`: Elektrikli Araç: TOGG Gemlik için hazırlanan, otomotiv modelinin devamı olan model; 4 istasyonlu elektrikli araç montaj hattı, gövdesi kaldırılmış kaykay platformu sergisi ve enerji akışı gösterilen test pisti. "Menzil laboratuvarı" panelinde batarya, güzergâh, hız, yolcu, klima ve rejeneratif frenle tüketim, menzil ve enerji dağılımı hesaplanır. Araç belirli bir modeli kopyalamayan temsilî bir tasarımdır. Elektrikli Araç sayfasında aynı şekilde gösterilir.
- `modeller/rayli-sistem.html`: BursaRay ve Yerli Tramvay İpekböceği için hazırlanan tramvay hattı modeli; çim yataklı çift hat, duraklar, katener sistemi, hatta çalışan iki tramvay ve bakım deposunda parçaları ile elektrik devresi gösterilen tramvay. "Hattı planla" panelinde durak seçimi, hız ve sefer aralığıyla yolculuk süresi, hizmet verilen kişi, kapasite ve gereken tramvay sayısı hesaplanır. Tramvay belirli bir aracı kopyalamayan temsilî bir tasarımdır. BursaRay sayfasında aynı şekilde gösterilir.

Kartlarda (ana sayfa, STEM Varlıkları ve tema sayfaları) ayrıntılı modeli olan varlıklar için `img/model/<varlık-kimliği>.jpg` model görseli kullanılır. Varlık sayfasının üstündeki görsel ise `img/<varlık-kimliği>.jpg` dosyasıdır. Model görseli bulunamazsa kart otomatik olarak bu görseli gösterir.

## Kademeli etkinlikler

Her varlığın "Etkinlik" bölümünde dört kademe kartı bulunur. Her kademe için ayrı bir öğrenci etkinliği (3–4 sayfa) ve öğretmen kılavuzu (2–3 sayfa) vardır:

- `pdf/tr/ogrenci-<varlık-kimliği>-okuloncesi.pdf`, `-ilkokul`, `-ortaokul`, `-lise`
- `pdf/tr/ogretmen-<varlık-kimliği>-okuloncesi.pdf`, `-ilkokul`, `-ortaokul`, `-lise`

Öğretmen kılavuzlarında öğrenme çıktıları, Türkiye Yüzyılı Maarif Modeli ilişkisi (kavramsal beceriler, eğilimler, değerler), malzeme ve hazırlık, süreli uygulama akışı, 3B modeli kullanma önerisi, farklılaştırma, güvenlik, aile katılımı, dereceli puanlama anahtarı, cevap anahtarı ve kaynaklar yer alır. Okul öncesi etkinliklerindeki boyama sayfaları sitedeki 3B model görsellerinden üretilmiştir. Etkinliklerdeki temsilî sayısal değerler kılavuzlarda ayrıca belirtilmiştir.
