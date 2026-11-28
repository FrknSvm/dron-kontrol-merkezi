# Dron Kontrol Merkezi

Dron görüntüsünü canlı izleyen, uçuşu 3B haritada takip eden ve görev planlayan Windows programı.
İnternetsiz çalışır: haritalar bir kez kurulur, sonra bilgisayarda kalır.

**[⬇ Son sürümü indir](https://github.com/FrknSvm/dron-kontrol-merkezi/releases/latest)** · **[🗺 Hazır haritalar](https://github.com/FrknSvm/dron-kontrol-merkezi/releases/tag/haritalar)**

---

## 1. Kurulum

1. [Son sürüm sayfasından](https://github.com/FrknSvm/dron-kontrol-merkezi/releases/latest) **`DronMerkezi-Kurulum-<sürüm>.exe`** dosyasını indirin (~350 MB).
2. Dosyaya çift tıklayın.
   - Windows *"Windows bilgisayarınızı korudu"* derse: **Ek bilgi → Yine de çalıştır**. (Program imzasız olduğu için bu uyarı çıkar.)
3. Kurulum yönetici izni istemez. **İleri → Kur → Son**.
4. Masaüstündeki ya da Başlat menüsündeki **Dron Kontrol Merkezi** ile açın.

Gerekenler: Windows 10 veya 11 (64 bit), ~1,5 GB boş alan (harita ile). Python ya da başka bir şey kurmanız gerekmez; hepsi programın içinde gelir.

## 2. Harita kurma

Program haritasız kurulur. Her bölgenin haritası ayrı bir dosyadır (`.dmharita`). Üç yol var:

| Yol | Nasıl |
|---|---|
| **Hazır haritalar** (en kolayı) | Programda **Araçlar → Yüklü haritalar → Hazır haritalar** listesinden seçin, **İndir ve kur**'a basın. |
| **Harita dosyası** | [Haritalar sayfasından](https://github.com/FrknSvm/dron-kontrol-merkezi/releases/tag/haritalar) ya da birinden aldığınız `.dmharita` dosyasını **Harita dosyası yükle** ile seçin. |
| **İstediğiniz yer** | Konum kutusunda yeri arayın; indirilmemişse program indirmeyi teklif eder. Ya da haritayı oraya getirip **Ekrandaki alanı indir**. |

Harita kurulunca yalnızca harita değişir; açık görev, uçuş izleri ve ayarlar olduğu gibi kalır.

**Kendi haritanızı paylaşmak:** Yüklü haritalar listesinde bölgenin yanındaki **Dosyaya kaydet**'e basın. Dosya *İndirilenler* klasörüne kaydedilir; başka bir bilgisayarda **Harita dosyası yükle** ile kurulur.

### Hazır haritalar

| Harita | Boyut |
|---|---|
| Ankara (il geneli) | 743 MB |

## 3. Güncelleme

Program açılınca yeni sürüm olup olmadığına kendisi bakar. Varsa üstte bir şerit çıkar:

1. **Güncelle**'ye basın (genelde 1 MB'tan küçük).
2. *"Güncelleme hazır"* yazınca programı kapatıp yeniden açın.

Ayarlarınız, uçuşlarınız ve haritalarınız güncellemede korunur. İsterseniz **Ayarlar**'dan otomatik denetimi kapatabilirsiniz.

> **1.0.0 kullananlar:** 1.0.0'da güncelleme denetimi yoktu. [1.0.1 kurulum dosyasını](https://github.com/FrknSvm/dron-kontrol-merkezi/releases/tag/v1.0.1) bir kez kurun (eskinin üstüne kurulur, verileriniz silinmez). Sonraki güncellemeler kendiliğinden gelir.

## 4. Kaldırma

**Ayarlar → Uygulamalar → Dron Kontrol Merkezi → Kaldır.** Program klasörü, indirilen haritalar ve ayarlar silinir.

## Sık sorulanlar

**Harita gri/boş görünüyor.** O bölgenin haritası kurulu değil. Bkz. [2. Harita kurma](#2-harita-kurma).

**İnternet gerekiyor mu?** Yalnızca harita indirirken ve güncellemede. Kurulu haritalarla program internetsiz çalışır.

**Gizlilik:** Görüntüleriniz ve konumunuz hiçbir yere gönderilmez. Güncelleme denetimi yalnızca bu GitHub sayfasındaki sürüm bilgisini okur. "İstediğiniz yer" ile indirirken yalnızca indirilen bölge harita sunucularına (OpenFreeMap, Amazon AWS) bildirilir.

**Ayrıntılı kılavuz:** Kurulumdan sonra Başlat menüsündeki **Dron Kontrol Merkezi Kılavuzu**.

---

Harita verisi: © OpenStreetMap katkıcıları (ODbL) · OpenMapTiles · OpenFreeMap. Yükseklik: Copernicus DEM GLO-30 © DLR, Airbus (ESA). Yer adları: GeoNames (CC BY 4.0).
