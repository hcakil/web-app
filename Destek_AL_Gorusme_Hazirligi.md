<a id="top"></a>

# Destek AL – Görüşme Hazırlığı

Hazim Çakıl | Mustafa İldemir ile görüşme | 17 Aralık 2026

Bu dosya görüşme hazırlığında onaylanan cevapları toplar. Başvuru: 10 Aralık 2026; 30+ saat/hafta, hemen başlangıç, 1.000 TL net/saat veya düzenli çalışma için 120.000 TL net/ay. Proje bedeli kapsama bağlıdır.

<a id="section-1"></a>

## 1. Bu sistemi hangi teknolojilerle ve nasıl kurarsınız?

- 9+ yıldır yazılım geliştiriyorum. Son 6,5 yıldır Flutter odaklı production uygulamaları geliştirdim ve idamesini yaptım.
- Native mobil, Node.js, TypeScript ve backend/API tecrübem de var. Son dört yıl ABD merkezli Rent Ready'de portal, mobil uygulamalar ve backend servisleri üzerinde çalıştım.
- Öğrenci, koç, ders, program ve deneme sonuçları ilişkili veriler olduğundan PostgreSQL uygun bir seçenek.
- Mobilde Flutter; web portalında ihtiyaçlara göre Flutter Web veya Next.js öneririm. Ortak kod ve hızlı geliştirme için Flutter Web, SEO gereken landing page'ler için Next.js düşünülebilir.
- Supabase zaten PostgreSQL kullanıyor. Auth, Storage, Realtime ve Edge Functions sayesinde altyapıyı daha hızlı kurabiliriz.
- Mobil push bildirimleri için Firebase Cloud Messaging; sesli/görüntülü görüşme için LiveKit değerlendirilebilir.
- Gerektiğinde Node.js/TypeScript ile ortak backend/API katmanı geliştiririm.
- Nihai teknoloji kararını mevcut altyapıyı ve dokümantasyonu gördükten sonra veririm.

<a id="section-2"></a>

## 2. İlk çalışan sürümü ne kadar sürede çıkarabilirsiniz?

- Dokümantasyonun, tasarımların ve kullanıcı senaryolarının hazır olması geliştirme sürecini hızlandıracaktır.
- Öncelikle dokümanları inceleyip özellikleri önceliklendiririm.
- İlk 1–2 hafta içerisinde kullanıcıların deneyebileceği sınırlı kapsamlı bir çalışan versiyon çıkarmayı hedeflerim.
- Her hafta geri bildirim alarak geliştirmeye devam ederim.
- Dördüncü haftada gerçek kullanıcılarla pilot kullanıma geçmeyi hedeflerim.
- Projenin tamamlanma süresini kapsamı gördükten sonra netleştiririm.

Başvurudaki ön tahmin: 2–3 hafta çalışan MVP, 4 hafta pilot, 6–8 hafta daha kapsamlı ürün. Bunlar kesin teslim taahhüdü değildir. İlk 1–2 haftalık demo hedefi sınırlı işlevli bir sürüm içindir.

Ana mesaj: Dört hafta kapalı kapılar ardında geliştirmek yerine ilk haftadan itibaren somut çıktılar göstererek ilerlemek.

<a id="section-3"></a>

## 3. Yapay zekâyı yazılım geliştirme sürecinde nasıl kullanıyorsunuz?

- Claude Code, Codex ve Cursor gibi araçları aktif kullanıyorum.
- Projeyi küçük ve yönetilebilir görevlere bölüyorum.
- Mimariyi ve iş kurallarını kendim belirliyorum.
- Kod geliştirme, refactoring, debugging ve test yazma süreçlerinde AI'dan faydalanıyorum.
- Üretilen kodu review ve otomatik testlerden geçiriyorum.

Yapay zekâyı sadece kod yazdırmak için değil, bütün geliştirme sürecini hızlandırmak için kullanıyorum. Ancak teknik kararlar ve kodun kalitesi benim sorumluluğumda.

<a id="section-4"></a>

### Takip sorusu: Bunu somut olarak nasıl yaparsınız? Sıfırdan bir projeye nasıl başlarsınız?

**1. Dokümantasyon ve analiz**
- Hazırladığınız dokümanları ve kullanıcı senaryolarını incelerim.
- Eksik veya birbiriyle çelişen gereksinimleri AI yardımıyla tespit ederim.
- Projeyi modüllere ve geliştirme görevlerine bölerim.

**2. Mimari ve proje kurulumu**
- Veritabanı modelini, API yapısını ve kullanıcı yetkilerini belirlerim.
- Projenin klasör yapısını, kod standartlarını ve mimari kurallarını oluştururum.
- Bu kuralları AGENTS.md ve CLAUDE.md gibi dosyalarda tanımlarım.

**3. Geliştirme**
- Yapay zekâya bütün projeyi tek seferde yazdırmam.
- Her modül için kapsamı, iş kurallarını ve kabul kriterlerini veririm.
- Küçük görevler halinde geliştirme yaparım.

**4. Kontrol ve teslim**
- Üretilen kodu incelerim.
- Unit ve integration testlerini çalıştırırım.
- Git üzerinden değişiklikleri yönetirim.
- Çalışan özellikleri staging ortamına alarak geri bildiriminize sunarım.

**Somut örnek:** Koçun öğrenciye haftalık ders programı oluşturacağı modülde önce veri modelini, ekranları, yetkileri ve iş kurallarını belirlerim. Ardından AI araçlarına bu kapsamı vererek geliştirmeyi hızlandırırım. Koçun yalnızca kendisine atanmış öğrencilerin programını değiştirebildiğini de otomatik testlerle doğrularım.

Ana mesaj: Önemli olan AI'a ne yazdırdığımız değil, geliştirme sürecini nasıl kontrol ettiğimizdir.

<a id="section-5"></a>

## 4. WhatsApp yerine kendi iletişim altyapınızı nasıl kurarsınız?

- Mesajlaşma: Supabase Realtime.
- Sesli ve görüntülü görüşme: LiveKit.
- Push bildirimleri: Firebase Cloud Messaging (FCM).
- Dosya ve fotoğraf paylaşımı: Supabase Storage.
- Mesaj ve görüşme geçmişi: Supabase'in yönetilen PostgreSQL veritabanı.
- Koç denetimi: Rol bazlı yetkilendirme ve işlem kayıtları (audit log).

WhatsApp benzeri altyapıyı tamamen sıfırdan yazmak yerine hazır ve ölçeklenebilir servislerden yararlanırım. Kullanıcı sayısı, eş zamanlı görüşme sayısı, görüşme süresi, medya trafiği ve depolama ihtiyacına göre maliyetleri değerlendiririm.

<a id="section-6"></a>

### Takip sorusu: PostgreSQL'i ayrı bir yerde mi tutacağız? Servisler nasıl birlikte çalışacak?

Supabase zaten bulut üzerinde yönetilen PostgreSQL sağlıyor. Ayrı veritabanı kurmaya gerek yok.

- Öğrenci bir mesaj gönderir; mesaj PostgreSQL'e kaydedilir.
- Supabase Realtime ile yetkili koç mesajı anında görür.
- Backend, gerekli durumlarda FCM üzerinden push bildirimi gönderir.
- Fotoğraf ve dosyalar Supabase Storage'da, bunlara ait referanslar PostgreSQL'de tutulur.
- LiveKit ses ve görüntü aktarımını sağlar. Görüşme katılımcıları, zaman, süre ve durum PostgreSQL'de saklanır.
- Görüşmenin ses/video kaydı isteniyorsa uygun izinler ve veri saklama politikası belirlenerek object storage'a yazılır.

Ana mesaj: Tek bir temel veritabanı, ihtiyaca göre birbirini tamamlayan servisler.
<a id="section-7"></a>

## 5. Excel'deki öğrenci takip sistemini nasıl portala dönüştürürsünüz?

- Öncelikle Excel'deki 25 sekmeyi ve aralarındaki ilişkileri analiz ederim.
- Öğrenci, koç, ders, çalışma programı, konu ve deneme sonuçları için ilişkisel bir veri modeli oluştururum.
- Üç temel kullanıcı rolü tanımlarım: öğrenci, koç ve yönetici.
- Her kullanıcıya kendi ihtiyacına uygun ekranlar ve yetkiler sağlarım.
- Mevcut Excel verilerinin sisteme aktarılmasını planlarım.
- Haftalık ilerleme, deneme sonuçları ve performans grafiklerini dinamik olarak oluştururum.

Amacım Excel'i birebir kopyalamak değil, Excel'de manuel yürütülen süreçleri otomatikleştirmek ve merkezi bir yönetim platformuna dönüştürmek.

<a id="section-8"></a>

### Excel incelemesi ve uygulamadaki karşılıkları

Orijinal şablon: https://docs.google.com/spreadsheets/d/1IGGsx0ruJ3spmyJzvm1JMXTEt6oiAUR3/edit?gid=1751421709#gid=1751421709

17 Aralık'ta dosyanın 25 sekmeli olduğu yeniden doğrulandı.

| Excel bölümü | Uygulamadaki karşılığı |
|---|---|
| Haftalık ilerleme | Ders programı, çalışma saati, çözülen soru sayısı, notlar |
| TYT/AYT deneme | Sınav sonuçları ve net grafikleri |
| TYT/AYT branş | Ders bazlı performans |
| Konular | Konu öğrenme durumları |
| D.A. | Konu bazlı yanlışların takibi |
| K.T. | Kitap ve soru bankası ilerlemesi |

Excel'de mavi (işlenmedi), kırmızı (%15), turuncu (%40), sarı (%70), yeşil (tamamlandı) şeklinde konu durumları bulunuyor. Bunları veritabanında yapılandırılmış veri olarak tutabiliriz.

<a id="section-9"></a>

### Kullanıcı rolleri ve somut senaryo

- Öğrenci: mobil/web üzerinden görevlerini görür, çalışma ve deneme sonuçlarını girer.
- Koç: kendisine atanmış öğrencileri takip eder, program ve geri bildirim verir.
- Yönetici: öğrenci ve koçları yönetir, yetkisi kapsamında raporları takip eder.
- Gerektiğinde veli, koç koordinatörü veya müşteri desteği gibi yeni roller eklenebilir. İlk üç rol bir MVP önerisidir; kesin roller mevcut dokümana göre belirlenecek.
- Üç arayüz aynı backend ve PostgreSQL veritabanına bağlanır. Portal sadece admin paneli değildir.

Örnek: Koç, öğrenciye pazartesi günü 40 problem sorusu çözme görevi verir. Öğrenci uygulamadan görevi görür ve 30 doğru/10 yanlış sonucunu girer. Koç sonucu anlık görür, haftalık grafikler güncellenir. Yönetici yetkisi dahilinde genel performansı takip eder.

<a id="section-10"></a>

### Önerilen temel veri modeli

- profiles: kullanıcılar
- coach_assignments: koç-öğrenci eşleştirmeleri
- subjects ve topics: dersler ve konular
- study_plans ve study_tasks: haftalık programlar ve günlük görevler
- exam_results: deneme sonuçları
- topic_progress: konu ilerlemesi
- resources: kitap ve soru bankaları
- resource_progress ve exam_topic_errors: kaynak ilerlemesi ve konu bazlı yanlışlar

Supabase/PostgreSQL Row Level Security (RLS) ile öğrenci kendi verisini, koç ise sadece kendisine atanmış öğrencilerin yetkili olduğu kayıtlarını görür. Yönetici yetkileri de ihtiyaca göre sınırlandırılır.

Ana mesaj: Excel'deki 25 sekmeyi 25 farklı ekran veya tablo olarak kopyalamam. Tekrar eden yapıları ortak bir veri modeline dönüştürürüm. Böylece yeni öğrenci, ders ve kaynak eklendikçe sistem ölçeklenebilir.

<a id="section-11"></a>

## 6. Daha önce buna benzer bir projede çalıştınız mı?

- Yaklaşık dört yıl ABD merkezli Rent Ready'de çalıştım.
- Web portalı, mobil uygulamalar ve backend servisleri geliştirdim.
- Farklı kullanıcı rollerinin bulunduğu, ortak veritabanı ve API'lerle çalışan sistemlerde görev aldım.
- Sekiz farklı repository'de 910 pull request gerçekleştirdim.
- Geliştirmenin yanında production deployment, otomatik testler, performans ve canlı sistem sorunlarının çözümünde sorumluluk aldım.

Sizin projeniz eğitim sektöründe olsa da temel yazılım mimarisi ve operasyonel ihtiyaçlar açısından daha önce çalıştığım sistemlerle önemli benzerlikler taşıyor.

Ana mesaj: Yalnızca prototip değil, gerçek kullanıcıların kullandığı production sistemlerinde tecrübeliyim.

<a id="section-12"></a>

## 7. Ücret beklentiniz nedir?

- Başvuru formunda saatlik 1.000 TL net ücret beklentimi belirtmiştim.
- Düzenli çalışmada aylık 120.000 TL net üzerinden ilerleyebiliriz.
- Proje bazlı çalışmaya da açığım.
- Dokümantasyonu inceledikten sonra iş gücü, süre ve maliyet hesabı yaparak teklif sunabilirim.

Benim tercihim uzun vadeli ve sürdürülebilir bir iş birliği kurmak. Kapsamı görmeden toplam proje bedelini sabitlemem; bütçeyi, teslim kriterlerini ve çalışma modelini öğrenirim.

---

<a id="section-13"></a>

## Ek hazırlık: Formdaki bir saatlik teknik senaryo

Soru: Koç paneline öğrencilerin haftalık deneme netlerini gösteren grafik eklenecek. İlk bir saatte ne yaparsınız?

- İlk 10 dakika: Mevcut kodu, kullanıcı hikâyesini, veritabanı şemasını ve grafiğin gereksinimlerini incelerim.
- 10–20 dakika: Net hesabı, hafta tanımı, boş veri durumları ve koçun erişim yetkisini netleştiririm.
- 20–40 dakika: Mevcut API/veri modelinden yararlanarak sorguyu ve grafik bileşenini geliştiririm; AI ile implementasyonu hızlandırabilirim.
- 40–55 dakika: Doğru veri, boş sonuç, yetkisiz erişim ve filtreleme senaryolarını test ederim.
- Son 5 dakika: Çalışan çıktıyı gösterir, kalan işleri ve varsa eksikleri bildiririm.

Bu süre mevcut altyapının hazır olduğu varsayımıyla önerilen ilk saat planıdır; kesin teslim taahhüdü değildir.

<a id="section-14"></a>

## Görüşmede bizim soracağımız sorular

1. Şu anda çalışan bir uygulama, kod tabanı veya backend/veritabanı var mı? Hangi teknolojileri kullanıyorsunuz?
2. Mevcut tasarım ve kullanıcı senaryolarının ne kadarı hazır? İlk yayında mutlaka bulunması gereken modüller hangileri?
3. Aktif öğrenci ve koç sayısı, eş zamanlı kullanıcı ve görüşme beklentisi nedir?
4. Geliştirmeyi tek başıma mı üstleneceğim, yoksa CTO veya mevcut geliştiricilerle birlikte mi çalışacağım?
5. Excel'deki eski öğrenci verileri aktarılacak mı? Öğrenci ve koç görüşmeleri için kayıt, erişim ve saklama beklentiniz nedir?
6. Proje bazlı teslimden sonra bakım ve yeni geliştirmeler için uzun süreli iş birliği düşünüyor musunuz?
7. Bütçe, ödeme modeli, teslim etapları ve kabul kriterleri konusunda nasıl bir planınız var?

<a id="section-15"></a>

## Kısa hatırlatma

- Rent Ready: gerçek kullanıcı, mobil + web + backend, 910 PR, production sorumluluğu.
- Teknoloji: Flutter / Flutter Web veya Next.js, Supabase (PostgreSQL), gerektiğinde Node.js, FCM, LiveKit.
- Hedef: 1–2 haftada sınırlı demo, 2–3 haftada MVP, dört haftada pilot; kesin kapsam doküman sonrasında.
- AI: doküman analizi, küçük görevler, mimari kontrol, review, test, staging.
- Ücret: 1.000 TL net/saat veya düzenli işte 120.000 TL net/ay; toplam proje bedeli kapsamdan sonra.
