# Şematik Stil Rehberi

Bu dosya KiCad şematiklerinin nasıl çizilmesini istediğimi anlatır. Bir AI asistanına veya bir insana şematik işi verirken bu dosyayı prompt'a ekle ya da "sematik_stil_rehberi.md'deki kurallara uy" de.

Buradaki kurallar **geneldir**, hangi devre veya hangi sayfa olursa olsun geçerlidir. Belirli bir parçanın sayfanın neresinde duracağı, bir pinin sembolün hangi tarafında olacağı, bir label'ın yönü gibi şeyler **sabit kural değildir**. Bunlar her sayfada o devreye göre, en temiz ve en kolay okunan sonucu verecek şekilde seçilir.

Son bölümde (Bölüm 9) 12V buck sayfasından **örnekler** var. Bunlar o sayfa için yapılmış seçimlerdir; kuralların nasıl uygulandığını gösterirler ama başka sayfalara kopyalanacak kurallar değildir.

---

## 0. Kısa özet (prompt'a tek paragraf koymak istersen)

> Şematik bir bakışta okunabilmeli, temiz ve düzgün görünmeli. Bağlantılar mümkün olduğunca kabloyla, mümkün olduğunca düz ve az kırılarak çizilir. Net label gerektiğinde kullanılır ama en aza indirilir. Pinler, parçalar ve semboller birbirine bağlanan şeylerin aynı hizaya geleceği şekilde yerleştirilir; böylece kablolar dümdüz gider, gereksiz kablo, kesişme ve label oluşmaz. İki kabloyu/satırı birleştiren 2 pinli parça iki satırın tam ortasına konur ve iki ucunda eşit kablo kalır. Bir parça iki IC pini arasındaysa o iki pin arası açılır (7.62 mm). Parça ile parça ve parça ile GND sembolü arasında her zaman kısa bir kablo bırakılır, böylece yazılar yanlış parçaya aitmiş gibi görünmez. Yazılar hiçbir şeyle çakışmaz ve ait oldukları parçanın yanında/üstünde ortalı durur. IC sembolleri devreye göre düzenlenir: pin o tarafa konur ki kablo kısa ve düz olsun, sembolde gereksiz boşluk kalmasın. Notlar KiCad tablosu olarak, İngilizce ve sade yazılır. Kesikli grup kutusu ve başlık sadece gerekirse ve temiz duruyorsa kullanılır. Fonksiyonel değişiklik sormadan yapılmaz. Her değişiklikten sonra ERC 0 hata, netlist aynı, PDF render edilip gözle kontrol edilir.

---

## 1. Genel ilkeler

1. **Okunabilirlik ve temiz görüntü her şeyden önce.** Şematiğe bakan biri devrenin topolojisini label avlamadan görebilmeli.
2. **Düzen işi elektriği değiştirmez.** Yerleşim yapılırken netlist (ref + pin grupları) birebir aynı kalmalı. Tek kabul edilen fark, yönsüz parçalarda (R, C) pin 1/pin 2'nin yer değiştirmesidir. Bir net adı değişiyorsa (ör. bir power sembolü kalkınca) bu kullanıcıya söylenir.
3. **Fonksiyonel ekleme/çıkarma sormadan yapılmaz.** Parça eklemek, silmek veya değer değiştirmek ayrı bir karardır; önce sorulur.
4. **Kullanıcının elle yaptığı düzen korunur.** Kullanıcı KiCad'de bir şeyi taşıdıysa, sonraki değişiklikler o dosyanın üzerine yapılır. Bir generator script'i yeniden çalıştırılıp dosyanın üzerine yazılmaz. Generator varsa sadece referanstır.
5. **Küçük adımlarla ilerle.** Her istekten sonra PDF üretilip gönderilir; kullanıcı görüp bir sonraki düzeltmeyi söyler.

---

## 2. Yerleşim

1. **Akış mantıklı ve takip edilebilir olur.** Güç veya sinyal bir yerden girip bir yerden çıkıyorsa, göz bu yolu kolayca takip edebilmeli. Yön (soldan sağa, yukarıdan aşağı) devreye göre seçilir; sabit değildir.
2. **İlgili parçalar hizmet ettikleri pinin/node'un yakınında durur.** Dekuplaj kapasitörü bağlı olduğu pinin yanında, pull-up bağlı olduğu pinin yanında, koruma parçası (TVS vb.) koruduğu noktanın yanında durur. Uzak bir köşeye konup uzun kabloyla getirilmez.
3. **Parçalar, bağlandıkları şeyin bulunduğu tarafa konur.** Böylece kablolar kısa olur, birbirini kesmez ve label gerekmez.
4. **Benzer parçalar düzenli sıralar oluşturur.** Paralel kapasitörler gibi parçalar eşit aralıklı bir sıra hâlinde dizilir. Ortak uçları tek bir kabloda toplanır ve o kabloda tek bir power sembolü (GND vb.) olur.
5. **Hierarchical label ve test noktaları** bağlandıkları pine/node'a makul bir kablo uzunluğuyla bağlanır; sayfanın öbür ucuna uzatılmaz. Label kablonun ucunda durur ve okunur yöndedir. Yönü ve sayfadaki yeri devreye göre seçilir.
6. **Notlar (tablolar) sayfada bulunur.** Sayfanın neresinde durdukları önemli değildir. Devreyle çakışmazlar ve düzenli görünürler.
7. **Sayfada gereksiz boşluk veya sıkışıklık olmaz.** Bloklar arasında makul boşluk kalır. Yazılar sığmıyorsa aralık açılır.

---

## 3. Kablolama

1. **Kablolar mümkün olduğunca düz ve temiz gider.** Bu kural tüm parçalar için geçerlidir. Bağlanan iki uç mümkünse aynı hizaya getirilir, böylece kablo kırılmadan dümdüz gider. Gereksiz köşe, zikzak ve kesişme olmaz.
2. **Label minimize edilir ama yasak değildir.** Bağlantı kabloyla temiz çizilebiliyorsa kablo tercih edilir. Kablo şematiği karmaşıklaştıracaksa (çok uzun, çok kesişen) label kullanılabilir. Önemli olan temiz görüntü ve anlaşılırlıktır. Bir label kabloyla aynı bağlantıyı tekrar etse bile net'e anlamlı bir ad veriyorsa kalır. Ör. kök sayfada label kalkınca net adı `/EN_LOADS` yerine `/100W USB-C PD/EN_LOADS` gibi rastgele bir alt sayfa adına döner. Label silmeden önce netlist'te net adının değişip değişmediğine bakılır.
3. **Power sembolleri:** Aynı kabloya bağlı birden fazla GND varsa bunlar bir kabloda toplanıp **tek** bir GND sembolüne bağlanır. Her parçanın altına ayrı GND sembolü konmaz (fiziksel olarak ayrı duran yerler hariç).
4. **Pin kablonun ortasına düşmez.** Bir pin veya parça ucu bir kabloya bağlanıyorsa kablo o noktada bölünür. KiCad, kablonun ortasına değen pini bağlı saymaz.
5. **Sıfır uzunlukta kablo ve üst üste binen kablo olmaz.**
6. **Junction** yalnızca gerçek T bağlantılarında olur.
7. **Köşede power sembolü:** GND (veya başka bir power sembolü) bir kablo köşesinden/node'dan direkt çıkmaz. Köşeden kısa bir kablo (≈2.54 mm) uzatılır ve sembol oraya konur.
8. **Grid:** Tüm pin uçları ve kablo uçları 1.27 mm grid'inde olur; tercihen 2.54 mm.

---

## 4. IC sembol tasarımı (proje kütüphanesindeki semboller)

Sembol şematiğe hizmet eder. Pin sırası datasheet'teki paket sırasına göre değil, **o şematikte kabloların en temiz gideceği şekilde** seçilir.

1. **Pin, bağlandığı parçanın bulunduğu tarafa konur.** Hangi pinin sağda, solda, üstte veya altta olacağı sabit değildir; çizilen şemaya göre belirlenir. Amaç gereksiz kablodan ve label'dan kurtulmaktır. Bir pinin yönü de (yatay/dikey, üst/alt) aynı şekilde, kabloyu daha düz yapıyorsa değiştirilebilir.
2. **Pinler bağlandıkları şeyle aynı hizaya getirilir.** Ör. bir pinin bağlandığı transistör gate'i veya parça ucu aynı yükseklikteyse kablo dümdüz gider.
3. **Arasına parça giren pinler açılır.** İki pin arasına 2 pinli bir parça girecekse o iki pin arası **7.62 mm** yapılır. Bir pin yukarı, öbürü aşağı alınır; sıkıştırılmaz. Arasında parça olmayan komşu pinler 5.08 mm olabilir.
4. **Birden fazla toprak pini** (AGND, PGND, EP vb.) varsa bunlar yan yana konur ve tek bir kablo/GND sembolüne bağlanır.
5. **Sembol kompakt olur.** Pinler toplanır, ortada gereksiz boşluk kalmaz ve dikdörtgen pinlere göre kısaltılır. Pin isimleri birbirine ve sembol kenarına çarpmamalı.
6. **Sembol değişince:**
   - Hem proje kütüphanesi (`hardware/lib/*.kicad_sym`) hem de şematiğin içindeki `lib_symbols` kopyası güncellenir.
   - Pine bağlı kablolar, parçalar ve junction'lar pinle birlikte kaydırılır.
   - Kullanıcıya "Update PCB from Schematic" gerektiği söylenir.

---

## 5. Parça yerleşimi

1. **İki satır arasındaki 2 pinli parça tam ortadadır.**
   - Bir R/C iki paralel kabloyu (iki pin satırı, bir node ile GND hattı vb.) birleştiriyorsa gövdesi iki satırın orta noktasına konur.
   - Üstte ve altta **eşit uzunlukta** kablo kalır.
   - Bir satırdan sarkıtıp öbür uçta uzun kuyruk bırakmak yanlıştır.
2. **Her bağlantıda kısa kablo (stub) olur:**
   - Parça ile parça arasında (seri iki parçanın arasında kablo olur).
   - Parça ile GND/power sembolü arasında.
   - Parça ile ortak kablo arasında.
   - Parça pini doğrudan başka bir parçanın pinine veya bir power sembolüne yapışık durmaz.
   - Stub en az ~1.27–2.54 mm olur; iki pin arasında ortalarken bırakılan kadar.
   - Amaç: ref/değer yazısının hangi parçaya ait olduğu karışmasın. Ör. "yazılar GND'ninmiş gibi görünüyor" olmamalı.
3. **Seri zincirler** (direnç + kapasitör gibi) aynı sütunda, aralarında eşit stub'larla dizilir.
4. **Yatay parçalar (90° döndürülmüş):** Ref ve değer yazıları parçanın **tam üstünde ve ortalı** durur (justify center). Sola/sağa kaymış veya ters yazı olmaz.
5. **Dikey parçalar:** Ref ve değer yazıları parçanın yanında, üst üste iki satır olur. Komşu parçanın yazısına veya kabloya taşmaz.
6. **Paralel parça sıraları** eşit aralıklı olur, yazılar birbirine değmez. Sıkışık görünürse aralık açılır.
7. **DNP parçalar** yerinde çizilir. KiCad'in DNP işareti (kırmızı çarpı, gri yazı) görünür kalır.

---

## 6. Yazılar ve başlıklar

1. **Hiçbir yazı çakışmaz.** Bu kapsar:
   - ref/değer ↔ başka bir parça veya kablo
   - pin adı ↔ pin adı
   - power sembol yazısı ↔ parça değeri
   - herhangi bir yazı ↔ sayfa çerçevesi
2. Yazı, ait olduğu parçanın **yanında/üstünde** durur. Uzakta kalıp başka parçaya aitmiş gibi görünmez.
3. **Kesikli çizgili grup kutuları gerekirse kullanılabilir**, yasak değildir. Ama temiz görünmeli: parçaları ve yazıları kesmemeli, devreyi kalabalıklaştırmamalı. Gruplama kutusuz da anlaşılıyorsa kutu konmaz.
4. **Başlıklar minimumdadır.** Her küçük gruba ara başlık konmaz. Gerekli bir başlık varsa ilgili bloğun hemen üstünde durur.
5. **Tasarım notları KiCad 9 `table` objesi olarak yazılır**, düz metin olarak değil:
   - Başlık satırı renklidir.
   - Sütunlar Parameter / Value / Note gibi bir düzendedir.
   - Tablonun üstünde kısa bir başlık olur.
6. **Şematikteki tüm notlar İngilizce**, sade ve kısa yazılır. Sayısal değerlerin **hepsi korunur**; kısaltırken değer kaybedilmez.

---

## 7. Her değişiklikten sonra doğrulama (zorunlu)

1. Değişiklikten önce kullanıcının dosyasının bir kopyasını al.
2. `kicad-cli sch erc <proje>.kicad_sch` → **0 violation**.
3. `kicad-cli sch export netlist` ile önceki ve sonraki netlist'i karşılaştır. (ref, pin) gruplarının kümesi aynı olmalı. Net adları da kontrol edilir; değişen olursa kullanıcıya söylenir.
4. `kicad-cli sch export pdf` ile PDF üret. İlgili sayfayı `pdftoppm` ile render et ve **gözle kontrol et**: çakışan yazı, yanlış yerde yazı, kablonun ortasına düşen pin, gereksiz boşluk, kırık/dolambaçlı kablo.
5. PDF'i kullanıcıya gönder.
6. Sembol pinleri değiştiyse "Update PCB from Schematic" gerektiğini söyle.
7. Commit'i kullanıcı yapar; istenirse sadece kısa bir commit mesajı öner.

---

## 8. Yapılmayacaklar listesi

- Generator script'ini yeniden çalıştırıp kullanıcının elle düzenlediği dosyanın üzerine yazmak.
- Kabloyla temiz çizilebilecek bir bağlantı için label koymak.
- Gereksiz kırılan, dolambaçlı veya kesişen kablolar.
- Parçayı bir satırdan sarkıtıp öbür ucunu uzun kuyrukla bağlamak (ortalamamak).
- Parçayı doğrudan başka parçaya veya power sembolüne yapıştırmak (stub bırakmamak).
- Yazıları çakışık, kaymış veya ters bırakmak.
- Gereksiz veya çirkin duran kesikli grup kutusu ve gereksiz ara başlık eklemek.
- Notları düz metin olarak veya Türkçe yazmak.
- Sormadan parça eklemek/silmek ya da değer değiştirmek.
- ERC/netlist/PDF kontrolü yapmadan "bitti" demek.

---

## 9. Örnekler: 12V buck sayfası (`hardware/sheets/12v20a.kicad_sch`)

Aşağıdakiler **o sayfa için** yapılmış seçimlerdir. Kuralların nasıl uygulandığını gösterirler ama başka sayfada aynı yerleşim aranmaz.

- **Hizalama:** FET gate'leri sürücü pinleri (HO, LO) ile aynı yükseklikte; gate kabloları dümdüz gidiyor.
- **Dikey pin:** VIN pini sembolün üstüne, dikey olarak alındı. Yukarıdan inen besleme kablosuyla aynı hizada; kablo kırılmadan iniyor. Bu, o sayfada güzel göründüğü için seçildi.
- **Pin aralığı:** VIN–EN, CBOOT–SW, RT–VCC, VCC–PG ve VOUT–FB pin çiftleri 7.62 mm. Aralarındaki R/C'ler tam ortada.
- **Toprak pinleri:** AGND, EP ve PGND altta yan yana; sembolün altındaki tek GND kablosunda tek GND sembolü var. Kompanzasyon, dekuplaj ve feedback parçaları da bu kabloya bağlı.
- **Label yok:** Kontrolcünün VCC rail'i label yerine kabloyla dağıtıldı, çünkü kabloyla temiz çiziliyordu.
- **SW hattı:** SW pini ile aynı yükseklikte, düz bir hat. Sırasıyla snubber, bobin, shunt ve çıkış barası.
- **Kelvin hatları:** ISNS ve VOUT, shunt'ın iki ucuna ayrı düz kablolarla gidiyor.
- **Kapasitör sıraları:** Giriş ve çıkış kapasitörleri eşit aralıklı sıralar hâlinde; her sıranın tek GND sembolü var.
- **Konnektörler ve net adı:** Konnektörler çıkış barasının ucuna doğrudan kabloyla bağlı. Barada çıkış netine ad veren tek bir +12V_OUT sembolü var.
- **TVS:** Koruduğu FET drain kablosundan dal alıyor.
- **Tablolar:** DESIGN SUMMARY ve LAYOUT NOTES sayfanın altında.

---

## 10. Örnek prompt

```
<sayfa>.kicad_sch sayfasını sematik_stil_rehberi.md'deki kurallara göre düzenle.
Fonksiyonel hiçbir şeyi değiştirme; netlist aynı kalsın.
Benim elle yaptığım yerleşimi koru, dosyayı doğrudan düzenle.
Her adımdan sonra ERC, netlist karşılaştırması ve PDF render yap, PDF'i bana gönder.
Özellikle şunları istiyorum: <maddeler>
```
