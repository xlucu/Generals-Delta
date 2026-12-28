# Dokunmatik kılavuz - Gelişmiş

[Tüm diller](README.md) · [Basit](simplified-tr.md) · Generals Δ 1.1.0

> [!IMPORTANT]
> İlk maçınızdan önce bu kılavuzu okumanızı önemle tavsiye ederiz. Bir çatışmada kamerayı hareket ettirmeyi, birlik seçmeyi ve komut çemberini açmayı deneyin.

[Kamera](#guide-1) · [Seçim](#guide-4) · [Halka ve iptal](#guide-9) · [Gruplar](#guide-12) · [Humvee sürme](#drive)

## Başlamadan önce

Ayarlar > Kontroller > Kılavuz: Basit veya Gelişmiş yolunu açın. Dili seçip çevrimdışı okuyun veya PDF kaydedin. Kılavuzlar sabit profilleri anlatır; Uygulanan kontroller etkin atamaları ve seçili nesnenin komutlarını gösterir. Kılavuz dili seslendirmeyi değiştirmez.

## Özel kontroller

**Jest:** Kontrollerden Basit, Gelişmiş veya Özel seçip uygulayın. Değişiklikten sonra Uygulanan kontrolleri yeniden açın. Liste giriş aygıtı, atamalar ve seçime bağlıdır; süreler milisaniyedir. Sabit kılavuz özel atamalarınızı değiştirmez.

**Sonuç:** Profilin değiştirilmesi orijinal savaş kurallarını asla değiştirmez.

<a name="guide-9"></a>

## Halka ve iptal

![Halka ve iptal](ring.svg)

**Jest:** Uygun birimler seçiliyken seçili birime veya boş zemine 200 ms basın, halka komutuna sürükleyip bırakın. İptal için merkeze dönün; hareket yolu çizmek için halkanın dışına çıkın. Zemin kısayolu sabit profillere aittir; Özel kendi atamalarını kullanır.

**Sonuç:** Uygun seçili birimlere uygulanır; gerekirse ardından hedef seçilir.

**Örnek:** Halkayı açıp emir vermeden iptal edin.

Halo'da yalnızca seçilen birimler tarafından desteklenen komutlar görünür. Dozerin saldırı komutu yoktur. Karışık seçimler orijinal oyun uygunluk kurallarını korur.

## Altı halka emri

**Jest:** Saldırarak ilerleme, koruma, zorunlu saldırı, dağılma, haritada aynı tür, zorunlu hareket.

**Sonuç:** Koruma zemin/dost içindir; dağılma anlıktır; özgün kurallar sürer.

**Örnek:** Dostu koruyun; zorunlu hareket geçilmez araziyi açmaz.

## Yol ve düzen

**Jest:** Halkanın dışına sürükleyin, yolu çizip bırakın; düzen için seçili portrelerde yukarı kaydırın.

**Sonuç:** Çizilen rota yalnızca hareket ara noktalarını sıraya koyar. Saldırıları veya inşaat emirlerini sıraya koymaz.

**Örnek:** Binanın çevresinden yol çizip düzeni açın.

<a name="guide-12"></a>

## Gruplar

> **Varsayılan hızda bir grubu kaydetmek için parmağınızı bir numaranın üzerinde 250 ms oynatmadan tutun. Grubu yeniden seçmek için numaraya dokunun.**

**Jest:** Seçmek için sayıya dokunun; kaydetmek için 250 ms tutun; seçip ortalamak için çift dokunun; yalnız bakmak için kısa yukarı kaydırın. Grup numarası üzerinde sağa kaydırmak ekrandaki savaş birimlerini, sola kaydırmak uçakları seçer. 300 ms içinde aynı yönü tekrarlamak tüm haritayı seçer. Çift dokunma: gruplar 300 ms; ayrı Ordu ve Uçak düğmeleri 350 ms. + grupları ekler ve çift dokunmayla merkezlemeyi kapatır. Uygun tek üretim binası bir numaraya atanabilir.

**Sonuç:** Bakmak seçimi korur; 10 özgün 0 grubudur.

**Örnek:** İki tankı 1'e kaydedip izleyin.

1-10 ve + grup numaraları seçim yapılmadan kullanılabilir durumda kalır. Bir tank fabrikasını geri çağırmak ve birimleri hızlıca eğitmek için bir numaraya kaydedin. Görüntülenen 10, orijinal grup 0'ı temsil eder.

## Savaş birimleri ve uçaklar

**Jest:** Ordu düğmesine ekrandaki birimler için bir kez veya haritanın tamamı için 350 ms içinde iki kez dokunun. Uçak düğmesini aynı şekilde kullanın. Her iki düğme de mevcut bir seçim olmadan çalışır.

**Sonuç:** Ordu, uygun kara birimlerini ve uçakları içerir; yapılar, inşaatçılar ve biçerdöverler hariçtir. Uçak yalnızca uçağı seçer.

**Örnek:** Haritadaki uçağı seçmek için Uçak'a iki kez dokunun.

## + modu

**Jest:** Grupların yanındaki + simgesine dokunun, ardından bunları eklemek için birimlere veya grup numaralarına dokunun. Ekleme modundan çıkmak için +'ya tekrar dokunun. Geri, önizlemeleri iptal eder ve seçimi temizler.

**Sonuç:** + aktifken boş zemin muslukları hareket emri vermez.

**Örnek:** Tanka iki asker ekleyin.

<a name="guide-1"></a>

## Kamera

![Kamera](camera.svg)

**Jest:** İki sabit profilde de kamerayı kaydırmak için iki parmağı hareket ettirin; yakınlaştırmak için açıp kapatın. Dört parmağı yatay sürükleyerek döndürün, dikey sürükleyerek eğin; dört parmakla dokunarak sıfırlayın. İki parmakla çevirme bu sürümde uygulanmamıştır.

## Eğim ve sıfırlama

**Jest:** Dört parmağı dikey sürükleyin; sıfırlamak için dört parmakla hareketsiz dokunun.

**Sonuç:** Eğim, dönüş ve yakınlık sıfırlanır; konum ve seçim kalır.

**Örnek:** Bölünmüş görünümün yalnızca birini sıfırlayın.

## Radar

**Jest:** Kamera için kullanılabilir radara dokunun. 200 ms basılı tutup bırakarak komuta merkezine dönün; kahraman için yukarı, sonraki boşta inşaatçı için aşağı kaydırın. Uyarı işaretine dokunarak konumuna gidin.

**Sonuç:** Etkin kamera gider; kahraman ve inşaatçı da seçilir.

<a name="guide-4"></a>

## Seçim

![Seçim](selection.svg)

**Jest:** Dost birime dokunun veya tek parmakla hemen seçim kutusu çizin.

**Sonuç:** + açık değilse eski seçimi değiştirir.

**Örnek:** İki askeri kutuya alın.

## Aynı tür

**Jest:** Ekrandaki aynı tür birimleri seçmek için zaten seçili dost birime veya seçili portresine 300 ms içinde iki kez dokunun. Tüm harita için halka menüsünden Aynı tür seçin. Özel atamalar farklı olabilir.

**Sonuç:** İlk dokunuş hemen seçer; uygun aynı tür birimler seçilir.

**Örnek:** Görünen aynı tür tankları seçin.

## Seçimi temizleme

**Jest:** Geri önce sohbeti veya general panelini kapatır. Oyunda bekleyen komutları, seçimi ve + kipini birimleri durdurmadan iptal eder; başka durumda oyun menüsüne gider. Gelişmiş, zemine 200 ms basıp bırakmayı da destekler; ancak uygun seçimde halka önceliklidir. Basit, halka öncelikli değilse 600 ms basmayı sağ tık olarak işler.

**Sonuç:** Mevcut siparişler devam ederken seçim temizlenir.

## Hareket, saldırı, durma

**Jest:** Hareket için zemine, saldırı için düşmana, durmak için özgün Stop düğmesine dokunun.

**Sonuç:** Özgün birim ve hedef kuralları geçerlidir.

**Örnek:** Bayrağa gidip durun.

## Saldırarak ilerleme

**Jest:** Üç parmakla hareketsiz dokunup tek parmakla hedefe dokunun; halka da kullanılabilir.

**Sonuç:** Bir kez uygulanır, sonra normal hareket döner.

**Örnek:** Askerleri hedef alanından geçirin.

## Üretim ve toplanma

**Jest:** Fabrikayı seçip toplanma noktası için zemine dokunun; birim simgesine dokunun veya 200 ms tutup her 200 ms'de tekrarlayın.

**Sonuç:** Para, koşullar ve kuyruk sınırlar; bırakmak fazladan eklemez. Simgeye dokunmak açıklamayı hemen gösterir ve normal eylemi yapar. Basılı tutmak birim üretimini tekrarlar, yükseltmeleri tekrarlamaz. Kuyruk portresine dokunarak o isteği iptal edin. Para, ön koşullar ve kapasite geçerlidir. Şablonlar birimleri kayıtlı sırayla ister ve kısmen başarılı olabilir; binaları kuyruğa almaz.

## Kuyruk ve yükseltmeler

**Jest:** Tek isteği iptal için kuyruk portresine dokunun; yükseltmeyi simgesinden alıp kuyruktaki portresinden iptal edin.

**Sonuç:** Özgün kurallar, ek onay yok.

**Örnek:** Son askeri iptal edip diğerlerini bırakın.

## İnşa ve döndürme

**Jest:** Simge seçin, konuma dokunun, tek parmakla döndürüp bırakın; önizlemeyi iptal için çubukta bırakın veya Geri.

**Sonuç:** Geçerli bırakma inşa eder; döndürmek için önce beklemek gerekmez.

**Örnek:** Kışlayı döndürün; geçersiz yer alternatif emir vermez.

## İnşaat, onarım ve satış

**Jest:** Bitmemiş binayı iptal simgesiyle iptal edin; Stop yalnız inşaatçıyı durdurur. İnşaatçıyla binaya dokunup devam edin/onarın; uygun tesiste iyileşin; özgün simgeden satın.

**Sonuç:** Özgün kurallar; satış doğrudandır.

**Örnek:** İnşaatçıyı durdurup aynı binaya devam edin.

## Binme ve boşaltma

**Jest:** Piyadeyi seçip uygun araç/binaya dokunun; boşaltma hepsini, portre destekleniyorsa tek yolcuyu çıkarır.

**Sonuç:** Özgün kapasite ve kısıtlamalar.

**Örnek:** Humvee'ye iki asker bindirip birini çıkarın.

<a name="drive"></a>

## Humvee sürme

En az bir Humvee seçin. Seçime yalnızca ambulans ekleyebilirsiniz. Sürüş düğmesine dokunun ve soldaki kumanda kolunu sürükleyin. Kamera araçları takip eder. Durmak için kolu bırakın.

## Yetenekler ve hedefler

**Jest:** Simgeye ve hedefe dokunun veya simgeyi hedefe sürükleyin; alan önizlemesini taşıyıp bırakın; iptal için çubuğa dönün veya Geri. Silahı özgün simgeden değiştirin.

**Sonuç:** Geçersiz hedef emri hazır tutar; geçerli bırakma ek onaysız uygular.

**Örnek:** Geçersiz, ardından geçerli hedef deneyin.

## Özel güçler

**Jest:** Particle Cannon'ı zemin dokunuşlarıyla yönetin; Sneak Attack'ı bina gibi yerleştirip döndürün; general yıldızından özgün puanlarla yükseltme alın.

**Sonuç:** Geri önce bu paneli kapatır; normal A-10/Carpet Bomb için uçuş açısı seçimi vaat edilmez.

**Örnek:** Yıldızdan uygun yükseltme alın.

## Bölünmüş görünüm

**Jest:** Arayüzün gerçek kartlarına dokunun; saydam aralıklar dokunuşu savaş alanına iletebilir. Bölünmüş ekranda istediğiniz görünümden başlayın; seçim ortaktır. İkinci parmak seçim kutusunu veya onaylanmamış sürüklemeyi iptal edip uygunsa kamerayı başlatır. Sonraki hareketten önce tüm parmakları kaldırın. Odak kaybı tamamlanmamış girdiyi iptal eder ama çevrimiçi maçı duraklatmayı garanti etmez.

**Sonuç:** Hareket başladığı görünümde kalır; kamera hazır inşa/yeteneği onaylamaz.

## Üretim paketleri

**Jest:** Ordu/fabrika türü başına en çok üç paket kaydedin; sıra, sayı ve adı düzenleyip seçili fabrikada dokunun.

**Sonuç:** Kayıtlı sırada yasal kısmi kabul; dağıtım veya otomatik deneme yok.

## Klavye ve fare

**Jest:** Bağladıktan sonra seçin; Almanca Leikeze/QWERTZ dilden bağımsızdır; Y/Z'yi iki kez değiştirmeyin.

**Sonuç:** Cihaz kaybı basılı girişleri/önizlemeleri bırakır, Stop vermeden kayıtlı dokunmatiğe döner; yeniden bağlamak otomatik seçmez.

**Örnek:** Fare kaybında dokunmatik devam edip cihazı elle seçin.

## Sohbet ve bağlantı kopmaları

Çok oyunculuda balona dokunun, Herkes veya Müttefikler seçin, yazıp gönderin. Kapat veya Geri girişi kapatır. Kopma ekranının kendi sohbeti ve oylama düğmeleri vardır; Geri önce onun girişini kapatır. Bağlantısı kopan oyuncu mesajı alamayabilir. Gruplar ve tanılama sayaçları bu ekranda gizlenir. Ölçümler arızanın sorumlusunu kanıtlamaz.

## Telefon düğmeleri ve menüler

Maç sırasında oyun öndeyken bağlantı kalitesini açmak için Ses Aç düğmesine 1,2 saniye içinde üç kez basıp bırakın. Her basış en fazla 500 ms olmalı; basılı tutmak sayılmaz. Normal ses ayarı devam eder. Geri önce bu paneli kapatır. Listeleri dikey sürüklemek seçim yapmadan kaydırır; satıra dokunmak seçer. Kılavuzlar dikey kaydırılır.

## General yetenekleri

Askeri komutanınızın becerilerini açmak için yıldız düğmesine dokunun. Beceri puanlarınızla satın almak için mevcut bir beceriye dokunun. Mevcut becerilerin altın rengi bir sınırı vardır; kilitli beceriler gridir; satın alınan becerilerde yeşil bir onay işareti bulunur. Beceriler ve gereksinimler, hangi askeri komutanla oynadığınıza bağlıdır. Bu pencereyi kapatmak için telefonun Geri düğmesine basın.

## Harita ekle

1. .map veya .zip dosyasını telefona kaydedin. Görselleri ve diğer harita dosyalarını ZIP içinde bir arada tutun.
2. Oyunda Android ayarlarını açıp Harita ekle seçeneğine dokunun.
3. İndirilenlerde bir dosyaya basılı tutup birden fazla harita seçin veya bir ZIP seçin. Her haritayı dosyalarıyla birlikte ZIP içinde ayrı bir klasöre koyun.
4. Adı görünce oyunu kapatıp yeniden açın. Çatışma modunda haritanızı seçin.

---

[Tüm diller](README.md) · [Basit](simplified-tr.md)
