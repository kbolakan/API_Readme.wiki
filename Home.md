API Nedir?

* API (Uygulama Programlama Arayüzü) arklı yazılım uygulamalarının birbiriyle güvenli ve standart kurallar çerçevesinde iletişim kurmasını, veri paylaşmasını ve işlevlerini kullanmasını sağlayan bir köprüdür.

Temel özellikleri ve faydaları

* İletişim Kurallar Seti: Yazılımların birbiriyle "konuşmasını" sağlayan protokoller ve tanımlar bütünüdür.
* Veri Aktarımı: Uygulamalar arası hızlı, güvenli ve yapılandırılmış veri alışverişi sağlar.
* Geliştirici Dostu: Geliştiricilerin işlevleri sıfırdan yazmak yerine, mevcut sistemleri (örn. Google Haritalar, Stripe) entegre etmelerini sağlar.



API VE WinForm ARASINDAKİ FARKLAR

API

* Temel Amaç: İki yazılım/sistem arasında veri alışverişi ve iletişim sağlamak.
* Hedef Kitle: Diğer yazılımlar, sunucular, mobil veya web uygulamaları.
* Görsellik: Yoktur. Arka planda çalışır, sadece veri döndürür.
* Platform Bağımlılığı: Genellikle platform bağımsızdır. Bir Web API'ye Windows, Mac, iOS veya Android'den erişilebilir.
* Döndürdüğü Sonuç: Veri (JSON, XML vb.)



WinForm

* Temel Amaç: Kullanıcılar (insanlar) için Windows masaüstü arayüzü oluşturmak.
* Hedef Kitle: Uygulamayı kullanan son kullanıcılar (insanlar).
* Görsellik: Tamamen görseldir (Butonlar, formlar, pencereler).
* Platform Bağımlılığı: Sadece Windows işletim sisteminde çalışacak şekilde tasarlanmıştır.
* Döndürdüğü Sonuç: Görsel ekran, kullanıcı deneyimi.



Client (İstemci) Nedir?

* Yine adı üzerinde, hizmet "isteyen" taraftır. Son kullanıcıların (yani bizim) doğrudan etkileşime girdiği cihazlar veya uygulamalardır.
* Görevi: Kullanıcıdan aldığı komutları (bir butona tıklamak, bir form doldurmak) alır, bunu arka planda bir "istek" (request) haline getirir ve Server'a gönderir. Gelen cevabı da kullanıcının anlayacağı görsel bir formata çevirip ekrana yansıtır.



Server (Sunucu) Nedir?s

* Hizmet "sunan" taraftır. Genellikle 7/24 internete bağlı, yüksek işlem gücüne sahip ve büyük verileri depolayan bilgisayarlar veya bu bilgisayarlarda çalışan programlardır.
* Görevi: Gelen talepleri (istekleri) dinlemek, işlemek, yetki kontrolü yapmak, veritabanından gerekli bilgileri çekmek ve sonucu geri göndermektir.



WinForms Bir Client mıdır?

* kesinlikle öyledir. Ancak burada küçük ve önemli bir ayrım var:
* Geliştirdiğiniz bir çiftlik simülasyonu oyununu düşünün. Eğer oyununuzdaki ineklerin, koyunların ve tavukların verilerini veya oyuncunun kaç altını kaldığı bilgisini sadece kendi bilgisayarınızda, yerel bir SQLite veritabanında tutuyorsanız; bu uygulama kendi başına çalışan (standalone) bir masaüstü uygulamasıdır. İnternete ihtiyaç duymaz. Fakat işleri büyütmek istediğinizi varsayalım: Oyununuza bir "Global Liderlik Tablosu" eklemek veya oyuncuların internet üzerinden birbirlerinin çiftliklerini ziyaret etmesini sağlamak istediniz. İşte tam bu noktada C# ve WinForms ile yazdığınız oyununuz tam anlamıyla bir Client (İstemci) görevi üstlenir.





HTTP nedir?

* HTTP (Hypertext Transfer Protocol - Hipermetin Transfer Protokolü), internetin temel dilidir. Bir önceki konumuzdaki Client (İstemci) ve Server (Sunucu) arasındaki iletişimin kurallarını belirler.



GET, POST, PUT, DELETE ne işe yarar?



1\. GET (Oku / Getir)

Sunucudan sadece veri okumak veya veri getirmek için kullanılır. GET isteği sunucudaki veriyi asla değiştirmez, sadece bilgi talep eder.



2\. POST (Oluştur / Gönder)

Sunucuya yeni bir veri eklemek (veya hassas verileri güvenli bir şekilde göndermek) için kullanılır. POST ile gönderilen veriler (örneğin bir form içeriği) URL'de görünmez, isteğin gövdesinde (body) gizlice taşınır.



3\. PUT (Güncelle / Değiştir)

Sunucuda var olan bir veriyi tamamen güncellemek veya değiştirmek için kullanılır. Belirli bir verinin üzerine yeni bilgileri yazar.



4\. DELETE (Sil)

Sunucudaki belirli bir veriyi silmek için kullanılır.



Bir API nasıl test edilir ve kullanılır?



API Test Etmek İçin Kullanılan Araçlar



* Postman: Sektör standardıdır. En popüler, en kapsamlı ve görsel olarak en rahat API test aracıdır.
* Swagger (OpenAPI): Genellikle API'yi geliştirenlerin sunduğu, doğrudan tarayıcı üzerinden hem kullanım kılavuzunu (dokümantasyon) okuyup hem de test yapabildiğiniz harika bir arayüzdür.
* Insomnia: Postman'e alternatif, daha hafif ve sade bir test programıdır.
* Web Tarayıcısı: Sadece basit GET (veri okuma) isteklerini test etmek için adres çubuğuna API URL'sini yazmanız bile yeterlidir.



Adım Adım Bir API Nasıl Test Edilir? (Postman Mantığı)



1.Metodu Seçin: Açılır menüden HTTP metodunu (GET, POST, PUT, DELETE) belirlersiniz.



2.Endpoint (Uç Nokta) URL'sini Girin: Ulaşmak istediğiniz API'nin tam adresini yazarsınız. (Örn: https://api.oyunveritabani.com/hayvanlar)



3.Gövde (Body) veya Başlık (Header) Ekleyin: Eğer bir POST isteği atıp sisteme yeni bir kayıt ekliyorsanız, göndereceğiniz veriyi genellikle JSON formatında yazarsınız:



4\.İsteği Gönderin (Send) ve Cevabı (Response) İnceleyin: Gönder butonuna bastığınızda sunucu size bir cevap döner. Burada testin başarılı olup olmadığını iki şeye bakarak anlarız:

* Durum Kodu (Status Code): İşlem başarılıysa 200 OK veya 201 Created gibi yeşil kodlar döner. Bir hata varsa 404 Not Found (Bulunamadı) veya 500 Server Error (Sunucu Hatası) döner.
* Gövde (Body): Sunucunun size verdiği asıl veri. İstediğiniz veriler doğru bir JSON formatında gelmiş mi diye kontrol edersiniz.



API Kod İçinde Nasıl Kullanılır?

* Test aracında API'nin düzgün çalıştığını (200 OK döndüğünü ve doğru veriyi verdiğini) gördükten sonra, bu işlemi C# koduna aktarma vakti gelir.



* C# dünyasında (masaüstü veya web fark etmez) API'lerle konuşmak için en çok HttpClient adında yerleşik bir sınıf kullanılır. HttpClient, kodunuzun içindeki sanal bir Postman gibidir. Arka planda belirlediğiniz URL'ye gider, isteği atar, JSON cevabını alır. Siz de bu ham JSON verisini çözümler (Deserialize) ve uygulamanızdaki görsel nesnelere veya sınıflara (örneğin C# tarafındaki bir Hayvan sınıfına) dönüştürürsünüz.



Swagger nedir?

* Temelde, geliştiricilerin bir API'nin ne işe yaradığını anlamasını ve onu denemesini sağlayan etkileşimli bir web arayüzüdür. Sektördeki resmi standart adı OpenAPI olsa da, görsel arayüzü yazılım dünyasında "Swagger" adıyla meşhurdur.
* En büyük avantajı, API'yi yazan kişinin ayrıca bir Word veya PDF belgesi hazırlamasına gerek bırakmamasıdır. API'nin içindeki kodlar okunduğunda, Swagger bu renkli ve düzenli arayüzü otomatik olarak oluşturur.



Swagger Nasıl Kullanılır?

* Swagger arayüzü doğrudan web tarayıcınızda açılır (örneğin projenizi çalıştırdığınızda http://localhost:5000/swagger adresinde belirir). Ekranı açtığınızda karşınızda renkli bloklar görürsünüz. Bu renkler az önce öğrendiğimiz HTTP metotlarını temsil eder (Mavi=GET, Yeşil=POST, Turuncu=PUT, Kırmızı=DELETE).



Diyelim ki veritabanınızdaki hayvanları yönettiğiniz bir API'niz var. Swagger üzerinden bunu test etmek şu kadar basittir:



1.Metodu Seçin ve Genişletin: Ekranda yeşil renkli POST /api/Hayvanlar satırına tıklarsınız. Bu satır aşağıya doğru açılır ve bu metodun ne işe yaradığına dair detayları gösterir.



2."Try it out" (Dene) Butonuna Basın: Swagger sağ üstte size bu butonu sunar. Buna tıkladığınızda, önceden kilitli olan parametre ve metin kutuları doldurulabilir hale gelir.



3.Gövde (Body) Verisini Girin: Sisteme yeni bir inek kaydetmek için ekrandaki metin kutusuna JSON formatında verinizi yazarsınız. İşin güzel tarafı, Swagger size ne yazmanız gerektiğinin taslağını (örnek modelini) otomatik olarak o kutuya koymuştur, siz sadece değerleri değiştirirsiniz:



4."Execute" (Çalıştır) Butonuna Tıklayın: Tıkladığınız anda Swagger arka planda bu API'ye isteği fırlatır.



5.Sonucu İnceleyin: Sayfanın hemen altında, sunucudan dönen yanıt (Response Body) ve 201 Created gibi durum kodları belirir. Kaydın başarıyla oluşup oluşmadığını buradan anında teyit edersiniz.



Bir API nerede çalışır?



1\. Geliştirme Aşaması: Kendi Bilgisayarınız (Localhost)

Kodlarınızı yazarken (örneğin Visual Studio'da) "Çalıştır" (Start) butonuna bastığınızda, API kendi bilgisayarınızda ayağa kalkar.



2\. Canlı Ortam: Bulut Sunucular (Cloud)

Uygulamanızı tamamladınız ve dünyanın her yerindeki Client'ların (örneğin oyuncuların veya mobil uygulamaların) API'nize erişmesini istiyorsunuz. Bu durumda API kodlarınızı Bulut Sunuculara (Cloud Servers) yüklersiniz.



3\. Özel Ağlar: Yerel Sunucular (On-Premise)

Her API internete açık olmak zorunda değildir. Bazen sadece bir şirketin kendi iç ağında (Intranet) çalışması istenir.


