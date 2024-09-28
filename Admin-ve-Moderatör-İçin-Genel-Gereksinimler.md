**Admin ve Moderatör İçin**  **Genel Gereksinimler**

Bu gereksinim dosyası, Admin ve Moderatör paneli için gerekli olan tüm işlevleri, ekranları ve kullanıcı etkileşimlerini içermektedir. Admin ve moderatörlerin platformdaki içerikleri, kullanıcıları, izinleri ve diğer verileri yönetmesi için gereken işlevler aşağıda sıralanmıştır.

**1.Temel Gereksinimler:**

• Kullanıcı yönetimi: (Admin, Moderatör, Yazar vb. rolleri yönetme).

• Yazı ve yorum yönetimi: (Yeni yazı ekleme, mevcut yazıları düzenleme, onaylama/reddetme).

• Kategori ve etiket yönetimi: (Yeni kategoriler ve etiketler ekleme/düzenleme).

• Raporlama: Belirli veriler için analizler, grafikler ve logları görüntüleme.

**1.1. Kullanıcı Rolleri ve Yetkilendirme**

• Admin ve Moderatör, yetkilendirme bazlı olarak sisteme giriş yapar.

• Admin: Tüm sistem üzerinde tam kontrole sahiptir. Kullanıcı, içerik, sistem ayarları ve yetkilerle ilgili işlemleri gerçekleştirebilir.

• Moderatör: Yazı yönetimi, yorumlar ve belirli kullanıcı işlemleri üzerinde sınırlı yetkilere sahiptir.

**1.2. Güvenlik**

• Admin ve moderatörlere özel oturum açma sistemi sağlanacaktır.

• Admin paneline erişim yalnızca yetkilendirilmiş kullanıcılar tarafından yapılacaktır. Rol tabanlı erişim kontrolü uygulanmalıdır.

**1.3. Genel Kullanıcı Arayüzü Gereksinimleri**

• Responsive: Admin paneli tüm cihazlarda sorunsuz çalışmalı.

• Basit ve Anlaşılır Arayüz: Kullanıcı dostu ve kolay anlaşılır bir arayüz sunulmalı.

• Bildirim Sistemi: Admin ve moderatörlere önemli aksiyonlar ve olaylar için bildirimler sağlanmalı. (2. aşama)

**2. Ekranlar ve Modüller**

**2.1. Dashboard (Kontrol Paneli)**

Admin ve moderatörler için hazırlanan Dashboard, sistemdeki önemli metriklerin ve olayların özetini sunar. Bu ekran, hızlı aksiyonlar alınabilmesi için görselleştirilmiş veriler ve uyarılar içerir.

**2.1.1. Gösterilecek Veriler**

• Toplam kullanıcı sayısı: Bir buton ile Kullanıcı Yönetim sayfasına yönlendirmeli.

• Toplam kullanıcı rol talebi sayısı: Bir buton ile Kullanıcı Rol İstekleri Görüntüleme Sayfasına yönlendirme yapılabilir.

• Toplam yazı sayısı: Bir detay butonu ile Yazıları listeleme ekranına yönlendirebilir.

• Onay bekleyen yazıların sayısı: Henüz onaylanmamış ve incelenmesi gereken yazı sayısı. Detay butonuna tıklanarak incelenmek üzere yazıların listesine gidilebilir.

**2.1.2. Yazı İstatistikleri**

• En Çok Beğenilen Yazılar: En çok beğeni alan 5 yazının başlığı ve beğeni sayıları.

**•** En Çok Yorum Alan Yazılar: En çok yorum alan 5 yazının başlığı ve yorum sayıları.

• Yazıların Beğeni/Paylaşım Grafiği: Zaman bazlı yazıların aldığı beğeni ve paylaşımların grafiği.

• Son Yayımlanan Yazılar: Platformda en son yayımlanan yazıların listesi.

**2.1.3. Kullanıcı Yönetimi**

• Son Engellenen Kullanıcılar: Son 30 gün içinde engellenen kullanıcılar.

• Destek Talepleri: Kullanıcılardan gelen destek talepleri ve detayları. (2. Aşama)

**2.1.4. Sistem Uyarıları ve Bildirimler (2. Aşama)**

• Sistem Durumu: Sunucu durumu, hata kayıtları, kritik uyarılar.

• Bildirimler: Admin ve moderatörlere yönelik önemli bildirimler ve uyarılar.

**2.1.5. Hızlı Aksiyonlar**

• Yeni Yazı Ekle: Direkt olarak yeni yazı ekleme.

• Kullanıcı Ekle: Yeni kullanıcı oluşturma veya rol düzenleme.

• Raporlama: Yazı, kullanıcı veya performans raporlarına hızlı erişim.

**Front-End Gereksinimleri:**

• Dashboard bileşenleri (cards, charts) oluşturulmalı ve backend’den gelen veriler dinamik olarak gösterilmeli.

• İstatistik verileri, görselliği artırmak için uygun kütüphanelerle görselleştirilmeli.

**2.2. Admin ve Moderatör Giriş Ekranı**

• Giriş Formu: Kullanıcı adı ve şifre girişi.

• Şifre Kurtarma: Şifre sıfırlama özelliği.

• Giriş Hataları: Hatalı giriş denemeleri için uyarılar ve maksimum giriş deneme sayısı.

• Güvenlik Bildirimi: Başka cihazda oturum açıldığında uyarı gösterimi. (2. Aşama)

**2.3. Kullanıcı Yönetimi**

**2.3.1. Kullanıcı Listeleme Ekranı**

• Kullanıcı adı, email, son giriş tarihi.

• Kullanıcının rolü (Admin, Moderatör, Yazar, Kullanıcı).

• Kullanıcı hesabının aktif/pasif durumu (user status).

• Kullanıcı profiline yönlendiren detay butonu.

**2.3.2. Kullanıcı Profili Ekranı**

Kullanıcı profil bilgileri, tüm yazıları, yazı sayısı, rol isteği gibi veriler görüntülenir. Admin, tüm profil bilgilerini güncelleyebilir ve yazılar üzerinde ekleme/çıkarma işlemi yapabilir.

**2.3.3. Rol ve Yetki Yönetimi Ekranı**

Admin, rol değişikliği talebinde bulunan kullanıcıları bir liste halinde görebilir. Liste; ad-soyad, e-mail, mevcut rol ve talep edilen rol gibi bilgileri içerir. Her isteğin yanında onayla ve reddet butonları bulunur. Aynı zamanda admin burada kullanıcıların profil detay sayfasına gidebilmelidir.

**Ek özellik:** Onay Bekleyenler(Varsayılan), Onaylananlar, Reddedilenler olarak filtreleme yapılabilmeli.

**2.3.4. Ek Fonksiyonlar**

• Kullanıcıyı Engelleme: Kullanıcıların platformdan engellenmesi ve engellemeyi kaldırma işlemleri olmalı. (Bkz. user status)

• Kullanıcı arama

• Kullanıcıları filtreleme (rol ve, statuse göre filtrelemeler eklensin)

• Toplu İşlem Desteği: Birden fazla kullanıcıya toplu olarak işlem yapılabilmesi (örneğin toplu silme, engelleme).

**2.4. Yazıları Listeleme Ekranı**

• Tüm Yazılar: Varsayılan olarak platformdaki tüm yazılar listelenebilir. Ancak, yazıların yoğunluğunu azaltmak için pagination kullanılabilir. (örneğin, her sayfada 20 yazı gösterilecek şekilde).

• Filtreler: Beliri kategorilere, yazarlara, tarihlere veya statülere göre yazıları filtreleyebilmelidir.

• Statü Filtreleri: “Tüm Yazılar”, “Onay Bekleyenler”, “Yayınlananlar”, “Taslaklar”, “Reddedilenler” gibi filtreler eklenmeli.

• Kategori ve Etiket Filtreleri: Yazılar belirli kategori veya etiketlere göre listelenebilir.

• Yazar Filtreleri: Belirli bir yazara ait yazıları listeleme seçeneği.

• Gösterilecek Veriler: Başlık, Kapak Fotoğrafı, Paylaşan Kullanıcı, Beğeni Sayısı, Yorum Sayısı, Özet, Paylaşılma Tarihi.

**2.4.1. Aksiyonlar ve İşlemler:**

Her yazının yanında çeşitli aksiyonlar yer alabilir:

• Detay Görüntüle: Yazının detay sayfasına yönlendirme butonu.

• Düzenle: Yazıyı düzenlemek için editör ekranına yönlendirme.

• Onayla/Red Et: Onay bekleyen yazılar için admin veya moderatörler yazıyı onaylayabilir veya reddedebilir.

• Sil: Yazıyı sistemden silme işlemi.

• Statü Güncelle: Yazının statüsünü (yayınla, taslak yap vb.) değiştirme seçeneği.

Örnek Arayüz:
 <a href="https://resmim.net/"><img src="https://resmim.net/cdn/2024/09/28/m5pU7h.png" alt="resim yükle" border="0" /></a>
  

**2.5. Editör Ekranı**

• Admin veya moderatör, yazının detay sayfasına yönlenebilir ve burada yazıyı inceleyebilir ya da düzenleyebilir. Buradaki düzenle butonu da editör ekranını açar.

**2.5.1. Gösterilecek Bilgiler:**

• Kapak Fotoğrafı: Yazının mevcut kapak fotoğrafı.

• Yazı Başlığı: Yazının başlığı.

• Özet: 200 karakter ile sınırlı yazı özeti.

• Kategoriler: Birden fazla kategori seçilebilmeli.

• İçerik: Yazının tüm içeriği.

• Link Ekleme: İçerikteki belirli kelimelere link ekleyebilme.

• Fotoğraf Ekleme: İçerikte belirli yerlere fotoğraf ekleyebilme.

• Kaynaklar: Yazıya eklenen kaynaklar ve kullanıldığı yerler.

• Etiketleri.

**2.5.2. Yazıya Mesaj Ekleme:**

• Admin ve Moderatör, yazıya açıklama veya geri bildirim ekleyebilir.

**2.5.3. Kontroller (Checkbox Sistemi):**

• Kaynak Kontrolü: Yazının kaynaklarının doğruluğunu kontrol eden bir checkbox.

• Yazım Hatası Kontrolü: Yazının yazım hatalarını kontrol eden bir checkbox.

• Tehlikeli İçerik Kontrolü: Yazıda tehlikeli içerik olup olmadığını kontrol eden bir checkbox.

**2.5.4. Aksiyonlar:**

• Yazıyı Geri Gönder: Yazı düzenlenmek üzere kullanıcıya geri gönderilebilir (request edit status).

• Yazıyı Yayınla: Yayınlanabilir ve PUBLISHED statüsüne geçer.

• Yazıyı Reddet: Yazı reddedilir ve REJECTED statüsüne geçer.

**2.5.5. Yorumlar:**

• Yayınlanmış yazıların altında yapılan yorumlar görüntülenebilir.

**2.5.6. Ek Fonksiyonlar (2. Aşama)**

• Arama: başlık, yazar, kategori veya anahtar kelimeye göre yazıları arayabileceği bir arama çubuğu eklenmelidir.

• Toplu İşlem: Admin ve moderatörler birden fazla yazıyı seçip toplu olarak silme, onaylama, reddetme veya başka işlemler yapabilmelidir.

• Ön İzleme: Yazının özetini ekranında göstermek, moderatörlerin veya adminlerin yazıya hızlıca göz atmasını sağlar.

• Sıralama: Beğeni sayısına, yorum sayısına, eklenme tarihine veya başlığa göre sıralama yapılabilmeli.

• Yazı Görünürlüğü: Moderatör veya admin yazının görünürlüğünü belirleyebilir. Örneğin, sadece belirli bir tarihten sonra yayına alınacak yazılar için bir görünürlük ayarı eklenebilir.

**2.6. Sistem Ayarları**

• Admin ve moderatör kategorileri yönetebilir. Kategori eklenecekse; Kategorinin adı, ebeveyn kategori ve kategorinin açıklaması gereklidir.