# Veri ve Göstergeler

Kurumsal verilerin ve kurumsal göstergelerin tanımlandığı; birim veri, hedef ve üst hedef girişlerinin yapıldığı ve
onaylandığı modüldür. Bu sayfa sol menüdeki **Veri ve Göstergeler**, **Veri ve Hedef Girişi** ve **Veri ve Hedef Onayı**
menülerini kapsar.

## Bu sayfayı kimler kullanır

| Rol | Yapacağı işler |
|-----|----------------|
| Admin, Veri ve Göstergeler Admini | [Dönem tanımlama](#1-donem-tanimlama), [Gösterge etiketi oluşturma](#2-gosterge-etiketi-olusturma), [Kurumsal veri oluşturma](#3-kurumsal-veri-olusturma), [Kurumsal gösterge oluşturma](#4-kurumsal-gosterge-olusturma), [Excel'den içe aktarma](#excelden-ice-aktarma), [Kurumsal gösterge değerlerinin girilmesi](#9-kurumsal-gosterge-degerlerinin-girilmesi) |
| Veri Giriş Yetkilisi | [Kurumsal veri girişi](#5-kurumsal-veri-girisi), [Hedef girişi](#6-hedef-girisi) |
| Süreç Yöneticisi | [Veri ve hedef onayı](#7-veri-ve-hedef-onayi) |
| Etiket Sorumlusu | [Üst hedef girişi](#8-ust-hedef-girisi) |

İşlemler aşağıdaki sırayla yapılır.

## 1. Dönem tanımlama {#1-donem-tanimlama}

!!! note "Rol"
    Admin, Veri ve Göstergeler Admini

1. **Ayarlar** > **Dönemler** menüsüne girin.
2. **Yeni Dönem Oluştur** butonuna tıklayın, **Dönem** alanını doldurun ve **Oluştur** butonuna tıklayın.
3. Oluşan dönemin sayfasında **Dönem Tarihlerini Oluştur** butonuna tıklayın.
4. **Başlangıç Tarihi** ve **Bitiş Tarihi** alanlarını doldurun ve **Oluştur** butonuna tıklayın.

## 2. Gösterge etiketi oluşturma {#2-gosterge-etiketi-olusturma}

!!! note "Rol"
    Admin, Veri ve Göstergeler Admini

1. **Veri ve Göstergeler** > **Gösterge Etiketleri** menüsüne girin.
2. **Yeni Gösterge Etiketi Oluştur** butonuna tıklayın.
3. **Gösterge Etiketi** alanını doldurun.
4. **Kurumsal Veri Dönemleri**, **Hedef Dönemleri** ve **Üst Hedef Dönemleri** alanlarından ilgili dönemleri seçin.
5. Üst hedef girecek kişileri **Etiket Sorumluları** alanından seçin.
6. Bu etiketin göstergelerinde hedef girilmesi zorunluysa **Hedef Girişi Zorunlu** kutusunu işaretleyin.
7. **Yıllar** alanını kontrol edin ve **Oluştur** butonuna tıklayın.

Alt etiket eklemek için etiketin sayfasında **Yeni Alt Gösterge Etiketi Oluştur** butonuna tıklayın.

### Etiketin kayıtlarına toplu yıl ekleme

Etikete bağlı kurumsal veri ve göstergeleri yeni yıla tek seferde eklemek için:

1. **Veri ve Göstergeler** > **Gösterge Etiketleri** menüsünde etiketin sayfasını açın.
2. **Toplu Yıl Ekle** panelinde **Kaynak Yıl**, **Hedef Yıl** ve **Kapsam** (**Kurumsal Veriler**,
   **Kurumsal Göstergeler**) alanlarını seçin.
3. **Önizle** butonuna tıklayın ve eklenecek kayıtları kontrol edin.
4. **Uygula** butonuna tıklayın ve onaylayın.

## 3. Kurumsal veri oluşturma {#3-kurumsal-veri-olusturma}

!!! note "Rol"
    Admin, Veri ve Göstergeler Admini

1. **Veri ve Göstergeler** > **Veri Kütüphanesi** menüsüne girin.
2. **Yeni Kurumsal Veri Oluştur** butonuna tıklayın.
3. **Kurumsal Veri**, **Etiketler**, **Açıklama**, **Ölçü Birimi**, **Veri Kaynağı** ve **Birimler** alanlarını
   doldurun.
4. Gerekiyorsa **Kanıt Zorunlu**, **Kümülatif** ve **Negatif Değer Girilebilir** seçeneklerini işaretleyin;
   **Örnek Kanıt Dosyası** yükleyin.
5. **Oluştur** butonuna tıklayın.

Bir etiketin kurumsal veri için istendiği son yılı belirlemek için kurumsal veriyi **Düzenle** ile açın,
**Etiket Son Yılları** tablosunda etiketin **Son Yıl** alanını seçin ve **Kaydet** butonuna tıklayın. **Süresiz**
seçiliyse etiket her yıl geçerlidir. Aynı alan kurumsal gösterge formunda da bulunur.

## 4. Kurumsal gösterge oluşturma {#4-kurumsal-gosterge-olusturma}

!!! note "Rol"
    Admin, Veri ve Göstergeler Admini

1. **Veri ve Göstergeler** > **Kurumsal Göstergeler** menüsüne girin.
2. **Yeni Kurumsal Gösterge Oluştur** butonuna tıklayın.
3. **Kod**, **Kurumsal Gösterge** ve **Etiketler** alanlarını doldurun.
4. **Kurumsal Veri Pay**, **Kurumsal Veri Payda** ve **Gösterge Yönü** alanlarını seçin.
5. Hedef girecek birimleri **Hedef Girecek Birimler** alanından seçin.
6. **Oluştur** butonuna tıklayın.

## 5. Kurumsal veri girişi {#5-kurumsal-veri-girisi}

!!! note "Rol"
    Veri Giriş Yetkilisi

1. **Veri ve Hedef Girişi** > **Kurumsal Veri Girişi** menüsüne girin.
2. Sayfanın üstündeki listeden biriminizi seçin.
3. Veri girilecek satırda **Veri Girişi Yap** butonuna tıklayın.
4. **Değer Var/Yok?** alanını seçin, **Kurumsal Veri Değeri** alanını doldurun ve gerekiyorsa **Kanıt** yükleyin.
   Değeri binlik ayırıcı kullanmadan yazın (1250); ondalık ayırıcı noktadır (12.5).
5. Gerekiyorsa **Açıklama** alanını doldurun.
6. **Kaydet** butonuna tıklayın.
7. Tüm veriler girildikten sonra **Onaya Gönder** butonuna tıklayın.
8. **Değerlendirmeler** alanını doldurun ve **Onaya Gönder** butonuna tıklayın.

Talep reddedilirse aynı sayfada **Yeniden Onaya Gönder** butonu görünür. Verileri düzelttikten sonra bu butonla talebi
yeniden gönderin.

## 6. Hedef girişi {#6-hedef-girisi}

!!! note "Rol"
    Veri Giriş Yetkilisi

1. **Veri ve Hedef Girişi** > **Hedef Girişi** menüsüne girin.
2. Sayfanın üstündeki listeden biriminizi seçin.
3. Hedef girilecek satırda **Hedef Girişi Yap** butonuna tıklayın.
4. **Hedef Var/Yok?** alanını seçin, **Gösterge Hedefi** alanını doldurun ve **Kaydet** butonuna tıklayın. Göstergenin
   etiketinde hedef girişi zorunluysa **Hedef Var/Yok?** alanında yalnızca **Var** seçilebilir.
5. Tüm hedefler girildikten sonra **Onaya Gönder** butonuna tıklayın, **Değerlendirmeler** alanını doldurun ve
   **Onaya Gönder** butonuna tıklayın.

## 7. Veri ve hedef onayı {#7-veri-ve-hedef-onayi}

!!! note "Rol"
    Süreç Yöneticisi

1. **Veri ve Hedef Onayı** > **Veri Onayı Talepleri** (hedefler için **Hedef Onayı Talepleri**) menüsüne girin.
2. Sayfanın üstündeki listeden birimi seçin.
3. **Verileri Onayla/Reddet** (hedefler için **Hedefleri Onayla/Reddet**) butonuna tıklayın.
4. **Durum** alanından **Onayla** veya **Reddet** seçin.
5. Gerekiyorsa **Açıklama (isteğe bağlı)** alanını doldurun ve **Kaydet** butonuna tıklayın.

Kararı değiştirmek için **Onay Durumunu Değiştir** butonunu kullanın.

## 8. Üst hedef girişi {#8-ust-hedef-girisi}

!!! note "Rol"
    Etiket Sorumlusu

1. **Veri ve Hedef Girişi** > **Üst Hedef Girişi** menüsüne girin.
2. Sayfanın üstündeki listeden gösterge etiketini seçin.
3. İlgili satırda **Üst Hedef Girişi Yap** butonuna tıklayın.
4. **Üst Hedef Var/Yok?** alanını seçin, **Gösterge Üst Hedefi** alanını doldurun ve **Kaydet** butonuna tıklayın.
   Göstergenin etiketinde hedef girişi zorunluysa yalnızca **Var** seçilebilir.

## 9. Kurumsal gösterge değerlerinin girilmesi {#9-kurumsal-gosterge-degerlerinin-girilmesi}

Nihai kurumsal gösterge değerleri sistem tarafından hesaplanmaz; Admin ya da Veri ve Göstergeler Admini tarafından
elle girilir.

!!! note "Rol"
    Admin, Veri ve Göstergeler Admini

1. **Veri ve Göstergeler** > **Veri ve Hedef Yönetimi** menüsüne girin.
2. **Kurumsal Gösterge Değerleri** kartında **Verileri Göster** butonuna tıklayın.
3. **Kurumsal Gösterge Değeri Oluştur** butonuna tıklayın.
4. **Değer Var/Yok?**, **Kurumsal Gösterge**, **Kurumsal Gösterge Değeri** ve **Yıl** alanlarını doldurun, gerekiyorsa
   **Kanıt** yükleyin.
5. **Oluştur** butonuna tıklayın.

Girilen kurumsal veri değerleri, hedefler ve üst hedefler aynı ekrandaki **Kurumsal Veri Değerleri**,
**Gösterge Hedefleri** ve **Gösterge Üst Hedefleri** kartlarının **Verileri Göster** butonlarıyla görüntülenir.
Kurumsal veri değerleri ve hedefler listesinde **Onaylayan** sütunu bulunur; arama alanlarındaki **Onaylayan**
seçimiyle liste onaylayan kişiye göre süzülür.

## Excel'den içe aktarma {#excelden-ice-aktarma}

!!! note "Rol"
    Admin, Veri ve Göstergeler Admini

#### Kurumsal veri ve kurumsal gösterge tanımları

1. **Veri ve Göstergeler** > **Veri Kütüphanesi** (göstergeler için **Kurumsal Göstergeler**) menüsüne girin.
2. **İçe Aktar** butonuna tıklayın.
3. **Şablonu İndir** butonuyla şablonu indirin ve her satıra bir kayıt yazın.
4. Doldurduğunuz dosyayı **Dosya (xlsx, xls, csv, ods)** alanından seçin ve **Önizle** butonuna tıklayın.
5. **Önizleme** panelinde satırları kontrol edin. Hatalı satır varsa dosyayı düzeltip yeniden yükleyin.
6. **İçe Aktar** butonuna tıklayın ve onaylayın.

#### Kurumsal veri değerleri

1. **Veri ve Göstergeler** > **Veri ve Hedef Yönetimi** menüsüne girin.
2. **Kurumsal Veri Değerleri** kartında **Verileri Göster** butonuna, ardından **Toplu Değer Aktar** butonuna tıklayın.
3. **Şablondaki Kurumsal Veriler** alanından kurumsal verileri seçin ve **Şablonu İndir** butonuna tıklayın.
4. Şablona birimlerin değerlerini yazın.
5. **Yıl** ve **Dönem** alanlarını seçin. Mevcut değerler değiştirilecekse
   **Aynı birim, yıl ve dönemde mevcut değerlerin üzerine yaz** kutusunu işaretleyin.
6. Dosyayı **Dosya (xlsx, xls, csv, ods)** alanından seçin ve **Önizle** butonuna tıklayın.
7. **Önizleme** panelini kontrol edin, **İçe Aktar** butonuna tıklayın ve onaylayın.

## İlgili raporlar

Girilen değerlerin raporları [Raporlar](raporlar.md) sayfasında anlatılır. Bu modülle ilgili raporlar: **Kurumsal Veriler**,
**Kurumsal Göstergeler**, **Kurumsal Göstergeler - Birim Performansları** ve **Nihai Kurumsal Gösterge Değerleri**.
