# Süreç Yönetimi

Süreç planlarının (alan, süreç ve faaliyetler) ve görev tanımlarının tutulduğu modüldür. Süreç planları her yıl için ayrı
tanımlanır.

## Bu sayfayı kimler kullanır

| Rol | Yapacağı işler |
|-----|----------------|
| Admin | [Süreç planlarını önceki yıldan kopyalama](#surec-kartlarini-onceki-yildan-kopyalama), [Alan, süreç ve faaliyet oluşturma](#alan-surec-ve-faaliyet-olusturma), [Görev tanımı oluşturma](#gorev-tanimi-olusturma), [Birim seçerek Süreçlerim](#birim-secerek-surecleri-goruntuleme), [Faaliyetten risk veya fırsat oluşturma](#faaliyetten-risk-veya-firsat-olusturma) |
| Kalite Sorumlusu, Süreç Yöneticisi, Süreç Koordinatörü | [Süreçlerim](#surecleri-goruntuleme) |
| Kalite Sorumlusu, Süreç Yöneticisi | [Faaliyetten DİF veya düzeltme başlatma](#faaliyetten-dif-veya-duzeltme-baslatma), [Faaliyetten risk oluşturma](#faaliyetten-risk-veya-firsat-olusturma) |
| Tüm kullanıcılar | [Süreç planlarını ve görev tanımlarını görüntüleme](#surecleri-goruntuleme) |

!!! info "Seçili yıl"
    Süreç planlarındaki (alan, süreç, faaliyet) oluşturma ve kopyalama butonları yalnızca üst çubuktaki **Seçili Yıl**
    aktif yıl olduğunda görünür.

## Süreç planlarını önceki yıldan kopyalama {#surec-kartlarini-onceki-yildan-kopyalama}

!!! note "Rol"
    Admin

1. **Süreç Yönetimi** > **Süreç Planları** menüsüne girin.
2. **Eksik Süreçleri Önceki Yıldan Kopyala** butonuna tıklayın.

## Alan, süreç ve faaliyet oluşturma {#alan-surec-ve-faaliyet-olusturma}

!!! note "Rol"
    Admin

#### Alan

1. **Süreç Yönetimi** > **Süreç Planları** menüsüne girin.
2. **Yeni Alan Oluştur** butonuna tıklayın.
3. **Kod** ve **Alan** alanlarını doldurun ve **Oluştur** butonuna tıklayın.

#### Süreç

1. Alan satırında **Göster** butonuna tıklayın.
2. **Yeni Süreç Oluştur** butonuna tıklayın.
3. **Süreç**, **Kod**, **Sürecin Amacı**, **Süreç Koordinatörü** ve **Süreçten Sorumlu Birimler** alanlarını doldurun.
4. **Yetki ve Sorumluluklar**, **Girdiler**, **Kaynaklar** ve **Çıktılar** alanlarını doldurun.
5. Gerekiyorsa **Revizyon Numarası**, **Revizyon Gerekçesi** ve **Önceki Yıldan Bağlantılı Olduğu Süreç** alanlarını
   doldurun.
6. **Oluştur** butonuna tıklayın.

Süreç Koordinatörü rolü bu formdaki **Süreç Koordinatörü** alanıyla verilir.

#### Faaliyet

1. Sürecin sayfasında (süreç planı) **Yeni Faaliyet Oluştur** butonuna tıklayın.
2. **Faaliyet**, **Kod**, **Faaliyetin Amacı**, **Faaliyet Adımları** ve **Faaliyetin Yürütüldüğü Birimler** alanlarını
   doldurun.
3. Gerekiyorsa **Görevli**, **Bilgi/Tarif Dokümanları**, **Kayıt Ortamı**, **Gösterge/Alt Etiketi** ve
   **İzleme Kriterleri** alanlarını doldurun.
4. **Oluştur** butonuna tıklayın.

## Görev tanımı oluşturma {#gorev-tanimi-olusturma}

!!! note "Rol"
    Admin

1. **Süreç Yönetimi** > **Görev Tanımları** menüsüne girin.
2. **Yeni Görev Tanımı Oluştur** butonuna tıklayın.
3. **Görev Adı**, **Kod**, **Süreç** ve **Görev, Yetki ve Sorumluluklar** alanlarını doldurun.
4. Gerekiyorsa **Vekalet Durumu**, **Aranan Nitelikler** ve **Hassas Görev** alanlarını doldurun.
5. **Durum** alanını seçin. Pasif yapılan görev tanımı için **Pasifleştirme Gerekçesi** alanını doldurun.
6. **Oluştur** butonuna tıklayın.

Tüm görev tanımlarında ortak olan metni düzenlemek için **Ortak Sorumluluklar** butonuna tıklayın.

## Süreçleri görüntüleme {#surecleri-goruntuleme}

!!! note "Rol"
    Tüm kullanıcılar (**Süreçlerim**: Kalite Sorumlusu, Süreç Yöneticisi, Süreç Koordinatörü)

- **Süreç Yönetimi** > **Süreç Planları**: alan satırında **Göster**, ardından süreç satırında **Göster** butonuna
  tıklayın. Süreç planı açılır. Planın PDF çıktısını almak için **PDF Oluştur** butonuna tıklayın.
    - Faaliyetler kapalı gelir. Bir faaliyeti açmak ya da kapatmak için adına tıklayın; hepsi için **Tümünü Aç** ve
      **Tümünü Kapat** butonlarını kullanın.
    - Faaliyet adının yanında faaliyetteki **KG**, **Risk**, **Fırsat** ve **Doküman** sayıları görünür.
- **Süreç Yönetimi** > **Süreçlerim**: biriminizin sorumlu olduğu ya da koordinatörü olduğunuz süreçler ve biriminizde yürütülen faaliyetler
  listelenir.
- **Süreç Yönetimi** > **Görev Tanımları**: görev tanımlarını listeler.
    - Listeyi Excel olarak indirmek için **Görev Tanımlarını İndir** butonuna tıklayın. Arama yaptıysanız
      arama sonucundaki tüm görev tanımları indirilir.
    - Bir sayfada gösterilecek kayıt sayısını listenin altındaki **Sayfa başına kayıt** yanından (20, 50, 100) seçin.

## Birim seçerek Süreçlerim ekranını görüntüleme {#birim-secerek-surecleri-goruntuleme}

!!! note "Rol"
    Admin

1. **Süreç Yönetimi** > **Süreçlerim** menüsüne girin.
2. Sayfanın üstündeki listeden birimi seçin ve **Göster** butonuna tıklayın.

Seçilen birimin kendi **Süreçlerim** ekranında gördüğü süreçler ve faaliyetler listelenir.

## Faaliyetten DİF veya düzeltme başlatma {#faaliyetten-dif-veya-duzeltme-baslatma}

!!! note "Rol"
    Kalite Sorumlusu, Süreç Yöneticisi

1. **Süreç Yönetimi** > **Süreçlerim** (veya **Süreç Planları**) menüsünden ilgili süreç planını açın.
2. **Faaliyetler** bölümünde ilgili faaliyetin panelinde (faaliyet panelleri **Süreçlerim** sayfasının altında da
   bulunur):
    - DİF planlamak için **DİF Oluştur** butonuna tıklayın.
    - Düzeltme kaydı için **Düzeltme Yap** butonuna tıklayın.
3. Açılan formu doldurun ve **Oluştur** butonuna tıklayın.

DİF ve düzeltme formları [İyileştirme Yönetimi](iyilestirme.md) sayfasında anlatılır.

## Faaliyetten risk veya fırsat oluşturma {#faaliyetten-risk-veya-firsat-olusturma}

!!! note "Rol"
    Admin (**Risk Oluştur** ve **Fırsat Oluştur**); Kalite Sorumlusu ve Süreç Yöneticisi (**Risk Oluştur**,
    biriminizin sorumlu olduğu ya da faaliyet yürüttüğü süreçlerde)

1. **Süreç Yönetimi** > **Süreç Planları** (veya **Süreçlerim**) menüsünden aktif yılın süreç planını açın.
2. İlgili faaliyetin panelinde **Risk Oluştur** ya da **Fırsat Oluştur** butonuna tıklayın.
3. Açılan formda **Süreç** ve **Süreç Faaliyeti** alanları dolu gelir. Diğer alanları doldurun ve **Oluştur** butonuna
   tıklayın.

Risk ve fırsat formları [Risk ve Fırsat Yönetimi](risk-ve-firsat-yonetimi.md) sayfasında anlatılır.
