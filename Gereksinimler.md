Bu doküman, bilim iletişim platformu **Gelecek Bilimde**'nin yeni websitesi için hazırlanan gereksinimlerin ilk fazını kapsamaktadır. Gelecek Bilimde, 40’tan fazla gönüllüsü ile bilimsel bilgileri halka ulaştırmak amacıyla sosyal medya, websitesi ve YouTube kanalı üzerinden çeşitli içerikler üreten ve etkinlikler düzenleyen bir bilim iletişim platformudur.

Yeni website, bilimseverlerin özgürce yazılarını paylaşabilecekleri bir ortam sunarken, bu yazılar Gelecek Bilimde’nin alanında uzman editörleri tarafından düzenlenecektir. Yazar yetkisine sahip üyelerin içerik üretebildiği bu platformda, aynı zamanda Gelecek Bilimde’nin uzman yazarlarının  akademik nitelikteki yazılarını içeren ikinci bir kısım da yer alacaktır.

Aşağıda belirtilen gereksinimler, platformun yayına alınacak **FAZ-1** aşamasını kapsamaktadır. **FAZ-2** aşamasına geçildiğinde gereksinimler güncellenerek genişletilecektir.

Faz-1 aşamasında öncelikli olarak kullanıcılar kendi yazılarını yükleyebilecek, yazıları hakkında geri dönüt alabilecek, diğer yazarların yazılarını okuyabilecek, beğenebilecek, yorum yapabilecek,istedikleri yazarları takip edebilecek ve kendi profilini editleyebilecektir.

## **Kullanıcı Listeleme Sayfası**

Bu sayfa admin içindir.

- **Email**: Kullanıcıların sisteme giriş yapabilmesi için gerekli e-posta adresi.
- **Password**: Kullanıcıların hesaplarına erişim sağlayacak şifre.
- **First Name**: Kullanıcının adı.
- **Last Name**: Kullanıcının soyadı.
- **Avatar**: Profil fotoğrafı.
- **Biyografi**: Kullanıcının kendisi hakkında yazacağı kısa açıklama (description).
- **Doğum Tarihi**: Kullanıcının doğum tarihi.
- **Degree (Eğitim Seviyesi)**: Kullanıcının eğitim düzeyi. Değerler: `PRIMARY_SCHOOL`, `MIDDLE_SCHOOL`, `HIGH_SCHOOL`, `ASSOCIATE`, `BACHELOR`, `MASTER`, `DOCTORATE`.
- **Gender (Cinsiyet)**: Kullanıcı cinsiyeti. Değerler: `MALE`, `FEMALE`, `UNDEFINED` (Belirtmek istemeyen kullanıcılar için).
- **Role (Kullanıcı Rolü)**: Kullanıcının rolü. Değerler: `USER`, `AUTHOR`, `MODERATOR`, `ADMIN`

## Kullanıcı Detay Sayfası

Kullanıcıların profilini içerir. Giriş yapan her kullanıcı kullanıcıların profilini görebilir.

- **First Name**: Kullanıcının adı.
- **Last Name**: Kullanıcının soyadı.
- **Avatar**: Profil fotoğrafı.
    - Eğer profil fotoğrafı yok ise ad ve soyadın ilk harfi olacak şekilde düzenlenebilir.
    - Aşağıdaki görsel örnektir. MÇ şeklinde olabilir.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/aa951bfe-fc6c-40de-a4ea-462c73d4e5cc/e5e793bf-3df0-4ae7-b616-e245b06a37a9/image.png)
    
- **Biyografi**: Kullanıcının kendisi hakkında yazacağı kısa açıklama (description)
    - Eğer açıklama belirtilmedi ise ekranda görünmeyecek.
- **Doğum Tarihi**: Kullanıcının doğum tarihi.
    - Eğer doğum tarihi belirtilmedi ise ekranda görünmeyecek.
- **Degree (Eğitim Seviyesi)**: Kullanıcının eğitim düzeyi. Değerler: `PRIMARY_SCHOOL`, `MIDDLE_SCHOOL`, `HIGH_SCHOOL`, `ASSOCIATE`, `BACHELOR`, `MASTER`, `DOCTORATE`.
    - Eğer eğitim seviyesi belirtilmedi ise ekranda görünmeyecek.
- **Gender (Cinsiyet)**: Kullanıcı cinsiyeti. Değerler: `MALE`, `FEMALE`, `UNDEFINED` (Belirtmek istemeyen kullanıcılar için).
- Takipçi sayısı
- **Role (Kullanıcı Rolü)**: Kullanıcının rolü. Değerler: `USER`, `AUTHOR`, `MODERATOR`, `ADMIN`
- Kullanıcının yazdığı yazılar ( Aşağıdaki ekran görüntüsü yazıların nasıl görünmesi için örnek temsil etmektedir.)
    - Başlık
    - Özet Bilgisi
    - Kapak Fotoğrafı
    - Beğeni Sayısı
    - Yorum Sayısı
    - Oluşturulma Tarihi
    
    Kullanıcıyı takip etmek için buton olabilir.
    

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/aa951bfe-fc6c-40de-a4ea-462c73d4e5cc/21f317c6-17c4-4da8-b794-706689ceef18/image.png)

## Kullanıcı Güncelleme Sayfası- Kullanıcı

- Ad
- Soyad
- Email
- Parola
- Biyografi(Açıklama)
- Degree
- Doğum Tarihi
- Avatar

Sayfa açıldığında ilgili verilerin veritabanındaki değerleri ekrana gelecektir. Kullanıcı ekrandan istediği veriyi güncelleyecektir.

Kullanıcının kendi rolünün değişmesini istemesi ile ilgili istekleri yaptığı butonlar yer alabilir.

Yazar olma isteği ve Moderatör olma isteği bu durumun örneğidir.

## **Kullanıcı Rolleri**

Sistemde 4 farklı kullanıcı rolü olacaktır:

- **User**:
    - Sisteme giriş yapabilir.
    - Paylaşılan yazıları okuyabilir, beğenebilir, yorum yapabilir.
    - Diğer kullanıcıları takip edebilir ve kendisini takip edenleri görebilir.
    - Kendi profilini düzenleyebilir.
- **Author (Yazar)**:
    - **User** rolündeki yetkilere ek olarak aşağıdaki yetkilere sahiptir.
    - Yazı paylaşabilir.
    - Kendi yazılarını düzenleyebilir.
- **Moderator (Moderatör)**:
    - **Author** rolündeki yetkilere ek olarak aşağıdaki yetkilere sahiptir.
    - Tüm yazarların yazılarını gözden geçirebilir, geri bildirim verebilir.
    - Yazıları düzenleyebilir ve yayınlanması için onay verebilir ya da reddedebilir.
- **Admin**:
    - Sistemdeki tüm yetkilere sahiptir.
    - Kullanıcı rollerini değiştirebilir (Yazar, Moderatör yapabilir).

### **Kullanıcı Rolleri ile İlgili Ek Açıklamalar**

- Giriş yapmamış kullanıcılar sadece yazıları okuyabilir.
- Kullanıcılar yazar olmak için başvuruda bulunabilir. Bu isteği **Admin** inceleyip onaylayabilir.
- Yazarlar, moderatör olmak için başvuruda bulunabilir. **Admin** uygun görürse, kişinin profilini inceleyip moderatör yapabilir.
- Sisteme kaydolan her kullanıcıya ilk verilen rol User’dır.
- Yazar olma ve moderatör olma istekleri frontendde role göre gözüküp bir buton ile halledilebilir.


## **Kullanıcı Rol İsteği Gönderme Sayfası**

-Kullanıcılar eğer kullanıcı rolüne sahip ise yazar olma rolüne ait, eğer yazar ise moderatör olma rolüne ait butonu ekranda görebilecektir.

-Butona basıldığında bir onay pop-up'ı çıkıp pop-up'da, "(Rol Adı) isteği göndermek istediğinize emin misiniz? Yazı yazma süreci hakkında daha fazla bilgi için https://gelecekbilimde.net/sitemizde-bir-yazi-nasil-yayimlaniyor/ yazısını ziyaret ediniz(Yazının başlığı yazılıp köprü eklenebilir.)

-Kişi isteği gönderdikten sonra profil sekmesinin altında gözükecek rol değişikliği isteklerim sekmesinden rol değişikliğinin durumunu görebilecektir. Aşağıdaki statüler olabilir.

-Değerlendirme(IN_ASSESSMENT)

-Red(Rejected)

-Onaylandı(Confirmed)

-Sayfanın alt kısmında "Eğer isteğiniz hakkında detaylı bilgi edinmek istiyorsanız yazi.isleri@gelecekbilimde.net adresi ile iletişime geçiniz." yazacaktır.

## Kullanıcı Kaydı

Kullanıcılar kaydolurken aşağıdaki bilgileri sağlayacaktır:

- **Ad**
- **Soyad**
- **Email**
- **Parola**
- **Biyografi** (Opsiyonel)
- **Doğum Tarihi** (Opsiyonel)
- **Cinsiyet** (Opsiyonel)
- **Eğitim Seviyesi** (Opsiyonel)

## Kullanıcı Girişi

Kullanıcı giriş yaparken aşağıdaki bilgiler kullanılacaktır:

- **Email**
- **Parola**

### Ek Açıklama

- Kullanıcı kaydolduktan sonra, e-posta adresi üzerinden hesabının onaylanması gerekecektir.
- **Biyografi**, **Doğum Tarihi**, **Cinsiyet** ve **Eğitim Seviyesi** alanları zorunlu değildir.

## Anasayfa

- Yazıların bulunduğu bir slider yapısı
- Sistemdeki yazıların kronolojik olarak sıralandığı bir listeleme kısmı, sliderın altında bulunacaktır. Aşağıdaki özellikler her bir yazı için bulunacaktır.
    - Başlık
    - Kapak Fotoğrafı
    - Paylaşan Kullanıcı
    - Beğeni Sayısı
    - Yorum Sayısı
    - Özet
    - Yazının paylaşılma tarihi
- Yazıya gitmek için “Devamını Oku” tarzı bir buton olabilir.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/aa951bfe-fc6c-40de-a4ea-462c73d4e5cc/61efa34d-52e7-45a8-86bb-3a9f2d9d7283/image.png)
    
- Kullanıcılar daha sonra okumak üzere yazıyı kaydedebilecektir.
- Sağ veya sol tarafta en çok okunan yazıları içeren bir kısım bulunacaktır.  Bu yazılarda aşağıdakiler bulunacaktır.
    - Başlık
    - Kapak Fotoğrafı
    - Paylaşan Kullanıcı

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/aa951bfe-fc6c-40de-a4ea-462c73d4e5cc/237700fe-ae86-4ec5-aec0-49844c666bdc/image.png)

Ekranın sol tarafında kategoriler gözükmelidir. Ebeveyn kategori- alt kategorisi olduğundan dolayı bir liste şeklinde gözükebilir, eğer bir kategoriye tıklandıysa alt kategorileri dropdown list olarak gözükebilir. Kategorilere göre yazılar filtrelenebilmelidir.

## Ekranda Gözüken Post

Ekranda bir yazı için aşağıdaki değerler gözükecektir.

- Kapak fotoğrafı
- Başlık
- Yazıyı Paylaşan Hesap
- Yazının Yazarları ( Yazıya katkı veren her yazarı içerir.  Bir yazı birden fazla yazar içerebilir.)
- Yazıyı düzenleyen moderatör veya moderatörler ( Yazıyı değerlendiren moderatörleri içerir. Yazı yayınlanmadan önce ilgili moderatör kendi adını yazarak yazıyı yayınlayabilir.)
- Yazının Özeti
- Yazının İçindekiler Listesi - Yazı İçindeki başlıklardan bir liste yapılabilir.  (Frontend için)
- Okunma Süresi  -  Frontend İçin.
- Yazının İçeriği
- Yazının Fotoğrafları
- Kaynaklar
- Yazının beğeni sayısı - Her kullanıcı yazıları beğenebilecektir ve beğenisini geri çekebilecektir.
- Yazının Yorumları
    - Her kullanıcı yorum yapabilecektir ancak yorum yanıtlama mekanizması yoktur.
    - Kullanıcı diğer yorumları görebilecektir. Diğer yorumları görürken aşağıdaki özellikleri içerdiği şekilde görecektir.
        - Kişinin fotoğrafı
        - Kişinin Adı Soyadı
        - Yorum
    - Kullanıcı kendi yorumunu editleyebilir veya silebilir.
- Yazıyı Sosyal Medyada Paylaşma butonu

## Kaydedilmiş Yazılar Ekranı

Kaydedilmiş yazılar en son kaydedilme tarihine göre kronolojik olarak listelenecektir.

Bu listede her yazı için aşağıdaki kısım gözükecektir.

- Başlık
- Kapak Fotoğrafı
- Paylaşan Kullanıcı
- Beğeni Sayısı
- Yorum Sayısı
- Özet
- Yazının paylaşılma tarihi

## Yazarın Yazı Yazma Ekranı

Yazı yazma editöründe aşağıdaki kısımlar yer alacaktır.

- Kapak fotoğrafı
- Yazının başlığı
- Özeti (En fazla 200 karakter olabilecek bir özet olmalıdır.)
- Kategoriler ( Bir yazının birden fazla kategorisi olabilir.)
- İçeriği
    - İçerik yazılırken yazının içindeki bazı kelimelere link eklenebilir.
- İçerikte belirli alanlara fotoğraf eklenebilir.
- Kaynakları
    - Kaynaklar ile yazının içinde o kaynağın kullanıldığı yerle bir ilişki yapılmalıdır.

Kullanıcıya yazılarına liste ekleme, farklı tiplerde başlık ekleme gibi özellikler olabilir.

Örnek olarak Word, Gutenberg yazı editörü gibi yazı editörleri düşünülebilir.

Bir yazı yazılırken CREATE statüsünde olacaktır. Bu statü taslak aşamasındaki yazılar için düşünülebilir.

Yazı moderatöre yollandıktan sonra statüsü CONTROL olacaktır.

## Edit Sürecindeki Yazı - Yazar

Yazarlar yazılarını onaya gönderip, yazıları onaydan REQUEST_EDIT statüsü ile döndükten sonra aşağıdaki özelliklere sahip şekilde görecektir ve editleyebilecektir. 

- Kapak fotoğrafı
- Yazının başlığı
- Özeti (En fazla 200 karakter olabilecek bir özet olmalıdır.)
- Kategoriler ( Bir yazının birden fazla kategorisi olabilir.)
- İçeriği
    - İçerik yazılırken yazının içindeki bazı kelimelere link eklenebilir.
- İçerikte belirli alanlara fotoğraf eklenebilir.
- Kaynakları
    - Kaynaklar ile yazının içinde o kaynağın kullanıldığı yerle bir ilişki yapılmalıdır.
- Etiketleri ( Yazıyla ilgili olan konuları içeren SEO tarafında kullanılacak etiketlerdir.)

Yukarıdaki özelliklere ek olarak verilen geri dönütleri görebilecektir. Geri dönütler  yazının ilgili kısmında ek mesaj olarak gözükebilir. Genel geri dönüt de yapılabilir. Github’daki pull request ekranı düşünülebilir.

Mesaj kısmına ek olarak Moderatör tarafındaki checkboxları yazar sadece okunabilir olarak görebilecektir.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/aa951bfe-fc6c-40de-a4ea-462c73d4e5cc/df913e5a-f31d-402b-882d-8f4cb9fbd2b3/image.png)

## 

## Yazıları Listeleme Ekranı - Admin Paneli, Admin ve Moderatör İçin

Yazıların adminler tarafında listelendiği ekranda aşağıdaki kısımlar gözükecektir.

- Başlık
- Kapak Fotoğrafı
- Paylaşan Kullanıcı
- Beğeni Sayısı
- Yorum Sayısı
- Özet
- Yazının paylaşılma tarihi

Eğer admin veya moderatör yazının detayına gitmek isterse Yazı Edit sayfasına gidecektir.

### Ek Açıklamalar

- Authors kısmındaki her yazarın yazılarına erişirken author olarak eklendiği her yazı gözükecektir.

## Takipçileri Görme Ekranı - Bu kısım ilerisi için düşünülebilir.

Kullanıcılar takipçilerini ve takip ettiklerini görebilecektir. Bu kısımda sadece kullanıcı ad soyad ve fotoğrafını sadece okunur olarak gözükecektir.

Takip ettiği kişiyi çıkarabilir.

---

## ADMIN VE MODERATOR İÇİN OLAN EKRANLAR

## Yazıları Listeleme Ekranı - Admin Paneli, Admin ve Moderatör İçin

Yazıların adminler tarafında listelendiği ekranda aşağıdaki kısımlar gözükecektir.

- Başlık
- Kapak Fotoğrafı
- Paylaşan Kullanıcı
- Beğeni Sayısı
- Yorum Sayısı
- Özet
- Yazının paylaşılma tarihi

Eğer admin veya moderatör yazının detayına gitmek isterse Yazı Edit sayfasına gidecektir.

## Kullanıcıları Listeleme Ekranı - Admin
Bu sayfa admin içindir.

Email: Kullanıcıların sisteme giriş yapabilmesi için gerekli e-posta adresi.
Password: Kullanıcıların hesaplarına erişim sağlayacak şifre.
First Name: Kullanıcının adı.
Last Name: Kullanıcının soyadı.
Avatar: Profil fotoğrafı.
Biyografi: Kullanıcının kendisi hakkında yazacağı kısa açıklama (description). Bu açıklamanın uzunluğuna bağlı olarak sadece ilk 200 karakter gözükebilir.
Doğum Tarihi: Kullanıcının doğum tarihi.
Degree (Eğitim Seviyesi): Kullanıcının eğitim düzeyi. Değerler: PRIMARY_SCHOOL, MIDDLE_SCHOOL, HIGH_SCHOOL, ASSOCIATE, BACHELOR, MASTER, DOCTORATE.
Gender (Cinsiyet): Kullanıcı cinsiyeti. Değerler: MALE, FEMALE, UNDEFINED (Belirtmek istemeyen kullanıcılar için).
Role (Kullanıcı Rolü): Kullanıcının rolü. Değerler: USER, AUTHOR, MODERATOR, ADMIN

Bu sayfada kullanıcıların profilini güncellemek için bir düzenle butonu olabilir
Kullanıcının profilini pasif hale getirmek için pasifleştir tarzı bir buton olabilir.
Kullanıcılar bu sayfada gözüken ad-soyad, email, eğitim seviyesi, rol bilgilerine göre filtrelenebilir.

## Kategori Ekleme Ekranı - Moderatör, Admin

- Kategorinin adı
- Ebeveyn Kategorisi
- Kategorinin Açıklaması

## Edit Aşamasındaki Yazı - Moderatör

Moderatörler bir yazıyı editlerken aşağıdaki kısımları görebilecektir.

- Kapak fotoğrafı
- Yazının başlığı
- Özeti (En fazla 200 karakter olabilecek bir özet olmalıdır.)
- Kategoriler ( Bir yazının birden fazla kategorisi olabilir.)
- İçeriği
    - İçerik yazılırken yazının içindeki bazı kelimelere link eklenebilir.
- İçerikte belirli alanlara fotoğraf eklenebilir.
- Kaynakları
    - Kaynaklar ile yazının içinde o kaynağın kullanıldığı yerle bir ilişki yapılmalıdır.
- Etiketleri
- Yazıya ilgili kısımlara mesaj eklemek için olan bir ekran
- Yazının kontrolleri ile ilgili bir checkbox sistemi yapılabilir. Bu checkbox sisteminde 3 kontrol olacaktır.
    - Kaynak Kontrolü
    - Yazım Hatası Kontrolü
    - Tehlikeli İçerik Kontrolü
- Ekranda yer alacak bir buton ile yazı kullanıcıya request edit statüsünde geri gönderilebilir, yazı yayınlanabilir ve ya yazı reddedilebilir.
- Yazı yayınlandı ise statüsü PUBLISHED olacaktır.
- Yazı reddedildi ise statüsü REJECTED olacaktır.
- Eğer yazı publish edildi ise yazının yorumları da ekranda gözükecektir.

## Kullanıcı Güncelleme Sayfası - ADMİN

Kullanıcı Güncelleme Sayfasında aşağıdaki kısımlar gözükecektir.

- Parola için sıfırlama isteği yollayabilir.
- Kullanıcıların yazıları arasında herhangi bir yazı çıkartılabilir veya yazı eklenebilir.
- Kullanıcıya ait geriye kalan tüm kısımlar admin tarafından güncellenebilir.

## **Kullanıcı Rol İstekleri Görüntüleme Sayfası-ADMİN**

-Admin rol değişikliğinde bulunan kullanıcıları bir liste halinde görebilecektir.

-Listeleme ekranında kişinin adı-soyadı, emaili, hangi role yükselmek istediği yazacaktır.

-Bu ekranda admin bekleyen istekleri ve reddedilen istekleri görebilir. Reddedilen istekleri admin isterse silebilir.

-Listeleme ekranında hızlı düzenleme için Onayla ve Reddet butonları yer alacaktır.

-Bu ekranda kişinin üzerine tıklandığında kişinin profil detay sayfasına gidilecektir.

##