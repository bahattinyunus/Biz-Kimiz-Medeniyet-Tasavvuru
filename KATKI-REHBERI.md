# Katkı Rehberi — Fikir ve İnşa Atölyesine Katılım

> *"Hiç kimseyle, hakikatin onun dilinden değil de benim dilimden ortaya çıkmasını arzu ederek tartışmadım."* — İmâm Şâfiî

**`Biz-Kimiz-Medeniyet-Tasavvuru`**, tek bir zihnin kapandığı statik bir kitaplık değil; ortak bir medeniyet tasavvurunu **tahkik, istişare ve inşa** yoluyla büyüten açık kaynaklı bir düşünce atölyesidir. Açık kaynak kültürü, yazılım dünyasında kolektif aklın ve şeffaf denetimin en güçlü aracı hâline gelmiştir; bu depo ise aynı disiplini **kavram inşası, fikir üretimi ve umran incelemeleri** alanına taşımayı amaçlar.

Bu rehber; atölyeye nitelikli, derinlikli ve kavramsal bütünlüğü koruyan katkılar sunmak isteyen herkes için yöntem, yazım standardı ve müzakere ahlakı çerçevesini ortaya koyar.

---

## 1. Katkı Felsefesi: Polemik Yerine İnşa, Taklit Yerine Tahkik

Bu depoda üretilen her satırın arkasında üç temel ilke bulunur:

* **Tahkik (Derinlemesine Araştırma):** Kulaktan dolma genellemeler, ideolojik sloganlar veya doğrulanmamış alıntılar yerine; birincil kaynaklara, kavramsal çözümlemeye ve sağlam delillere dayanan bir yaklaşım esastır.
* **İnşa Edici Üslup:** Yalnızca yıkan, suçlayan veya karşı tarafı karikatürize eden polemik dili yerine; teşhis koyan, kök nedenleri analiz eden ve **alternatif bir model/kavram** öneren kurucu bir dil benimsenir.
* **Kavramsal Tutarlılık:** Depo, [Kurucu Manifesto](./MANIFESTO.md) ve [Kavramlar Sözlüğü](./KAVRAMLAR-SOZLUGU.md) ekseninde organik bir bütünlük taşır. Katkılar bu bütünlüğü zenginleştirmeyi, eksiklerini tamamlamayı veya delilli eleştirilerle onu daha sağlam kılmayı hedefler.

| Boyut | İnşa Edici Katkı (Beklenen) | Polemikçi / Tüketici Yaklaşım (Kaçınılan) |
| :--- | :--- | :--- |
| **Amaç** | Hakikati berraklaştırmak ve ortak birikimi büyütmek | Kişisel haklılık ispatı veya ideolojik galibiyet |
| **Üslup** | Berrak, tahkiki, ölçülü ve nezaketli | Alaycı, sloganik, indirgemeci ve saldırgan |
| **Eleştiri Biçimi** | Kavramı/tezi hedef alır; alternatif teklif sunar | Kişiyi veya grubu etiketler; yıkıcı genellemeler yapar |
| **Kaynak Kullanımı** | Doğrulanmış ayet, hadis, klasik ve modern literatür | Kaynaksız internet alıntıları veya bağlamından kopuk metinler |

---

## 2. Nasıl Katkıda Bulunulur?

Atölyeye beş ana kanal üzerinden katkı sunabilirsiniz:

### A. Issue Açma (Fikir, Soru ve İstişare)
Henüz tam bir makale yazmaya hazır değilseniz bile; kavramsal bir boşluğu işaret etmek, bir metindeki mantıksal veya tarihî hatayı bildirmek, yeni bir okuma önermek ya da bir tartışma başlığı açmak için **Issue** oluşturabilirsiniz.

### B. Yeni Kavram Önerme
İslam düşünce geleneğinden veya çağdaş sosyoloji/teknoloji literatüründen depoya kazandırılması gereken kavramları (örneğin *İtkan*, *Mizan*, *Fıtrat*, *Teknopolitik*, *Dijital Vakıf* vb.) tanımları, kökenleri ve modern karşılıklarıyla birlikte önerebilirsiniz.
* Kısa kavram girdileri için hedef: [`KAVRAMLAR-SOZLUGU.md`](./KAVRAMLAR-SOZLUGU.md)
* Derinlemesine makaleler için hedef: [`02-Organik-Kavramlar/`](./02-Organik-Kavramlar/)

### C. Klasik ve Modern Metin Analizi
İbn Haldun, Gazâlî, Fârâbî, Muhammed İkbal, Aliya İzzetbegoviç, Turgut Cansever, Said Nursî, Cemil Meriç, Sezai Karakoç, Malik bin Nebi veya çağdaş düşünürlerin eserlerinden; depodaki ana temalarla bağlantılı **eleştirel özetler, kavram haritaları ve mukayeseli okumalar** hazırlayabilirsiniz.
* Hedef modül: [`05-Klasik-ve-Modern-Metinler/`](./05-Klasik-ve-Modern-Metinler/)

### D. İmar ve Umran Vaka İncelemesi
Düşüncenin mekâna inişini somutlaştırmak için; tarihî veya çağdaş bir şehir dokusunu, bir mimari yaklaşımı, afet direnci modelini ya da bir dijital platform/yapay zekâ mimarisini **İmar ve Umran** ilkeleri çerçevesinde inceleyebilirsiniz.
* Hedef modül: [`04-Imar-ve-Umran-Okumalari/`](./04-Imar-ve-Umran-Okumalari/)

### E. Pull Request (PR) Süreci
Doğrudan içerik eklemek veya mevcut bir metni geliştirmek için standart Git akışını izleyebilirsiniz:

1. Depoyu kendi GitHub hesabınıza **Fork** edin.
2. Yerelde yeni bir çalışma dalı (**Branch**) oluşturun:
   ```bash
   git checkout -b katki/kavram-adi-veya-konu
   ```
3. Değişikliklerinizi aşağıdaki yazım ve format standartlarına uygun biçimde hazırlayın.
4. Anlamlı ve açıklayıcı commit mesajları kullanın:
   ```bash
   git commit -m "ekle(02-organik-kavramlar): mizan ve adalet incelemesi eklendi"
   ```
5. Dalınızı gönderin (**Push**) ve ana depoya **Pull Request** açın.

```mermaid
flowchart LR
    A["1. Fikir / Tespit"] --> B["2. Issue ile İstişare"]
    B --> C["3. Fork ve Branch"]
    C --> D["4. Metin ve Tahkik"]
    D --> E["5. Pull Request"]
    E --> F["6. Müzakere ve İnceleme"]
    F --> G["7. Kabul ve Birleştirme"]
```

---

## 3. Yazım ve Format Standartları

Deponun hem okunabilirliğini hem de entelektüel seviyesini korumak için aşağıdaki standartlara uyulması beklenir:

### A. Markdown Belge Mimarisi
Yeni eklenen her inceleme dosyasının şu omurgayı taşıması önerilir:
1. **Ana Başlık (`#`):** Açık, kavramsal ve bütünlüklü bir başlık.
2. **Epigraf (`>`):** Metnin ruhunu özetleyen, kaynağı doğrulanmış özlü bir alıntı.
3. **Giriş:** Meselenin neden önemli olduğunu ve hangi kavramsal soruna odaklandığını ortaya koyan çerçeve.
4. **Sistematik Alt Başlıklar (`##`, `###`):** Mantıksal akış içinde derinleşen çözümlemeler.
5. **Karşılaştırmalı Tablo veya Diyagram:** Kavramlar arası farkları veya süreçleri görselleştiren en az bir Markdown tablosu veya Mermaid diyagramı.
6. **Tefekkür ve Eylem Soruları:** Okuyucuyu kendi pratiği üzerine düşünmeye davet eden 3–5 soru.
7. **İlgili Bağlantılar:** Depodaki diğer ilgili dosya ve modüllere göreceli bağlantılar (`../README.md` vb.).

### B. Kaynak Gösterimi
* **Kur'an-ı Kerim Ayetleri:** Sure adı, sure numarası ve ayet numarası birlikte verilmelidir. Örnek: *(Bakara, 2/143)*.
* **Hadis-i Şerifler:** Mümkünse temel hadis kaynağı (Buhârî, Müslim, Tirmizî vb.) ve bab/kitap bilgisi belirtilmelidir.
* **Klasik ve Modern Eserler:** Yazar adı, eser adı (*italik*) ve mümkünse bölüm/sayfa bilgisi açıkça yazılmalıdır. Örnek: *İbn Haldun, Mukaddime, 1. Bölüm.*
* Doğruluğundan emin olunmayan, internette dolaşıma girmiş anonim sözler kesinlikle büyük mütefekkirlere nispet edilmemelidir.

### C. Mermaid Diyagram Kullanımı
GitHub üzerinde sorunsuz görüntülenmesi için:
* Yalnızca yaygın ve kararlı diyagram türlerini kullanın: `flowchart TD`, `flowchart LR`, `graph TD`, `graph LR`, `sequenceDiagram`.
* Parantez, iki nokta veya özel karakter içeren düğüm etiketlerini mutlaka **çift tırnak** içine alın: `A["Muvahhid (Özgür Özne)"]`.
* Düğüm metinlerinde HTML etiketleri (`<br>`, `<b>` vb.) kullanmaktan kaçının.

### D. Dosya ve Klasör Adlandırma Kuralları
* Tüm dosya adları **küçük harf** ve **kebab-case** (kelimeler arası tire `-`) biçiminde olmalıdır.
* Dosya adlarında Türkçe özel karakterler kullanılmamalıdır (`ç->c`, `ğ->g`, `ı->i`, `ö->o`, `ş->s`, `ü->u`).
* Sıralı okuma gerektiren modüllerde iki haneli ön ek kullanılır: `01-beton-degil-umran.md`, `02-mekan-ahlak-iliskisi.md`.
* Kök dizindeki ana yönetim belgeleri büyük harfle adlandırılır: `README.md`, `MANIFESTO.md`, `KATKI-REHBERI.md`, `KAVRAMLAR-SOZLUGU.md`.

---

## 4. Örnek Issue ve Pull Request Şablonları

### Şablon 1: Yeni Kavram Önerisi (Issue)

```markdown
### Kavram Adı
(Örn: İtkan / Mizan / Dijital Umran)

### Etimolojik ve Tarihî Kök
Kavramın dil kökeni, Kur'an/Sünnet veya İslam düşünce geleneğindeki yeri nedir?

### İthal Karşılığı veya Kavramsal Yanılgı
Bu kavram, modern literatürdeki hangi dar veya indirgemeci kavramın yerine/karşısına konumlanıyor?

### Organik Tanım ve Çağdaş Karşılığı
21. yüzyılda bu kavramı düşünce, teknoloji veya toplumsal hayat açısından nasıl yorumlamalıyız?

### Hedef Dosya / Modül
- [ ] `KAVRAMLAR-SOZLUGU.md`
- [ ] `02-Organik-Kavramlar/`
- [ ] Diğer: ...

### Başvuru Kaynakları
1. ...
2. ...
```

### Şablon 2: İmar ve Umran Vaka İncelemesi (Issue)

```markdown
### Vaka Başlığı
(Örn: Geleneksel Anadolu Mahallesinde Mahremiyet ve Işık Hakkı / Yapay Zekâ Öneri Sistemlerinde Dikkat Ekonomisi)

### Vaka Boyutu
- [ ] Fiziksel İmar (Şehir, Mimari, Çevre, Afet Direnci)
- [ ] Dijital İmar (Yazılım Mimarisi, Yapay Zekâ, Veri Etiği, Dijital Kamusal Alan)

### Problem Tanımı
İncelenen mekân veya sistemde fıtratı, adaleti veya insan onurunu zedeleyen temel sorun nedir?

### Umran Perspektifinden Çözüm / Teklif
Muslih ve Organik Aydın perspektifiyle bu alanda nasıl bir alternatif tasarım önerilebilir?
```

### Şablon 3: Pull Request (PR) Açıklaması

```markdown
### Katkının Özeti
Bu Pull Request ile hangi dosya eklendi veya hangi kavramsal geliştirme yapıldı?

### İlgili Issue
İlgili Issue numarası (varsa): `#...`

### Katkı Türü
- [ ] Yeni makale / inceleme
- [ ] Kavram sözlüğü girdisi
- [ ] Mevcut metinde tahkik / tashih / derinleştirme
- [ ] Okuma listesi / kaynak güncellemesi

### Kontrol Listesi
- [ ] Dosya adlandırma kurallarına (kebab-case, ASCII karakter) uyuldu.
- [ ] Epigraf, sistematik başlıklar ve Tefekkür Soruları eklendi.
- [ ] Ayet, hadis ve eser atıfları birincil kaynaklardan doğrulandı.
- [ ] Mermaid diyagramları (varsa) GitHub uyumlu sözdizimiyle test edildi.
- [ ] Göreceli bağlantılar (`./`, `../`) kontrol edildi.
```

---

## 5. Davranış ve Müzakere Ahlakı: Âdâbü'l-Bahs ve'l-Münâzara

İslam düşünce geleneği, fikir ayrılıklarını kavgaya değil hikmete dönüştüren köklü bir tartışma etiği geliştirmiştir: **Âdâbü'l-Bahs ve'l-Münâzara** (Araştırma ve Müzakere Edebi). Bu depodaki tüm Issue tartışmaları, PR incelemeleri ve kavramsal eleştiriler şu beş klasik ilkeye tabidir:

1. **Hüsn-i Niyet ve İzhâr-ı Hak (Hakikatin Ortaya Çıkması):** Müzakerenin gayesi muhatabı susturmak veya üstünlük sağlamak değil, hakikati birlikte ortaya çıkarmaktır. Doğru görüşün karşı taraftan gelmesi bir yenilgi değil, ortak bir kazançtır.
2. **Tahrîr-i Mahall-i Nizâ (Tartışma Noktasını Netleştirme):** Eleştiriye başlamadan önce muhatabın tezini en doğru ve en güçlü biçimiyle anlamak gerekir. Söylenmemiş bir sözü muhataba yüklemek (saman adam safsatası) veya niyet okumak bu atölyenin ahlakına aykırıdır.
3. **İnsaf ve Teslim-i Hak:** Daha güçlü bir delil veya daha isabetli bir kavramsal çerçeve sunulduğunda, kendi görüşünü revize edebilmek zayıflık değil **Muhakkik** olmanın gereğidir.
4. **Mükâbere ve İnadın Reddi:** Kişisel saldırı, alay, kibir, küçümseme ve delilsiz ısrar (*mükâbere*) kesinlikle kabul edilmez. Eleştiri daima fikre ve delile yönelir; şahsiyet daima korunur.
5. **İcâz ve Vuzuh (Ölçülü ve Açık Beyan):** Sözü gereksiz yere uzatarak muhatabı yormadan; açık, berrak, anlaşılır ve delilli bir dil kullanılır.

> [!NOTE]
> Bu atölyede farklı düşünce ekollerinden, farklı disiplinlerden (mühendislik, ilahiyat, sosyoloji, mimarlık, hukuk, edebiyat vb.) gelen her katkıcı değerlidir. İhtilaf rahmettir; yeter ki *âdâb* ve *tahkik* zemininde yürütülsün.

---

## 6. Tefekkür ve Eylem Soruları

1. Bugüne kadar katıldığım entelektüel tartışmalarda amacım daha çok **hakikati ortaya çıkarmak** mı, yoksa kendi görüşümü savunup galip gelmek mi oldu?
2. Kendi meslek veya ilgi alanımdan bu depoya kazandırabileceğim, henüz yeterince işlenmemiş en özgün **kavram veya vaka incelemesi** hangisidir?
3. Bir metni eleştirirken yalnızca eksiklerini saymak yerine, onu daha güçlü kılacak **somut bir alternatif** üretme alışkanlığını nasıl kazanabilirim?

---

## 7. İlgili Bağlantılar

* [Ana Sayfa ve Genel Bakış (`README.md`)](./README.md)
* [Kurucu Manifesto (`MANIFESTO.md`)](./MANIFESTO.md)
* [Kavramlar Sözlüğü (`KAVRAMLAR-SOZLUGU.md`)](./KAVRAMLAR-SOZLUGU.md)
* **Modüller:**
  * [`01-Kavramsal-Elestiri/`](./01-Kavramsal-Elestiri/)
  * [`02-Organik-Kavramlar/`](./02-Organik-Kavramlar/)
  * [`03-Organik-Aydin-Insasi/`](./03-Organik-Aydin-Insasi/)
  * [`04-Imar-ve-Umran-Okumalari/`](./04-Imar-ve-Umran-Okumalari/)
  * [`05-Klasik-ve-Modern-Metinler/`](./05-Klasik-ve-Modern-Metinler/)
