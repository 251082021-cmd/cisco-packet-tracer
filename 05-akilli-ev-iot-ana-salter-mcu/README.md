# Akıllı Ev Sistemi - Ana Şalter (Master Switch) Dokümantasyonu

Bu doküman, Cisco Packet Tracer üzerinde kurgulanan akıllı ev topolojisinde bulunan IoT cihazlarının ağa dahil edilmesi, merkezi sunucuya (`Server0`) kaydedilmesi ve tek bir ana şalter (**Rocker Switch / ŞALTER**) ile `MCU` üzerinden tüm sistemin kapatılması adımlarını özetler.

---

## 1. Sistem Bileşenleri ve Topoloji

* **Merkezi Sunucu (`Server0`):** `192.168.1.1` IP adresiyle çalışan IoT Registration Server ve HTTP sunucusu.
* **Kontrolcü (`MCU`):** Ana şalterden gelen fiziksel giriş sinyalini okuyan mikrodenetleyici (`MCU-PT`).
* **Giriş Bileşeni (`ŞALTER`):** Sistemi toplu olarak tetiklemek için `MCU` cihazına **IoT Custom Cable** ile bağlanan **Rocker Switch**.
* **Ağ Altyapısı:** Evdeki tüm odaların (`Oda1`, `Salon`, `Giriş`, `Mutfak`, `Yatak Odası`, `Garaj`, `Sunucu Odası`) IoT cihazlarını birbirine bağlayan `2960-24TT` switch'ler ve yönetim bilgisayarı (`PC1`).

---

## 2. Kurulum ve Yapılandırma Adımları

### A. Sunucu (`Server0`) Servislerinin Aktif Edilmesi
1. `Server0` üzerinde **Services > IoT > Registration Server** ve **Services > HTTP** servisleri **On** konumuna getirildi.
2. Tüm akıllı ev cihazları (klimalar, lambalar, fanlar, pencereler, nemlendirici vb.) `Config > Settings > IoT Server` bölümünden **Remote Server** (`192.168.1.1`, `admin` / `admin`) ayarlarıyla sunucuya kaydedildi.

### B. `MCU` ve `Rocker Switch (ŞALTER)` Bağlantısı
1. Çalışma alanına bir **MCU-PT** (`MCU`) ve bir **Rocker Switch** (`ŞALTER`) eklendi.
2. **IoT Custom Cable** kullanılarak `ŞALTER` cihazının dijital çıkış pini (`D0`), `MCU` cihazının dijital giriş pinine (`D1`) bağlandı.
3. `MCU` içerisindeki **Programming > main.js** ekranından ilgili pin `INPUT` olarak tanımlandı ve şalterin durumu (`HIGH` / `LOW`) sürekli okunacak şekilde programlandı.

### C. Merkezi Kapatma Kurallarının (`Conditions`) Tanımlanması
1. `PC1` üzerinden **Desktop > Web Browser** açılarak `http://192.168.1.1` adresine (`admin` / `admin`) giriş yapıldı.
2. **Conditions** sekmesinden yeni bir kapatma kuralı oluşturuldu:
   * **If (Koşul):** Ana kapatma tetikleyicisinin aktif konuma gelmesi (`On` / `true`).
   * **Then set (Aksiyonlar):** Tüm odalardaki kontrol edilebilir IoT cihazlarının (klimalar, ışıklar, fanlar, pencereler vb.) `false` / `Off` durumuna getirilmesi.
   * *Not:* `Server0` ve `PC1` gibi temel ağ/yönetim cihazları kural dışında bırakıldı.

---

## 3. Çalışma Prensibi ve Test

1. `MCU` üzerinde **Programming** sekmesinden **Run** butonuna basılarak kontrol kodu başlatıldı.
2. Çalışma alanında **Rocker Switch (`ŞALTER`)** üzerine **ALT + Tık** ile basılarak şalter konumu değiştirildi.
3. `MCU` şalter sinyalini algılayıp **Serial Outputs** ekranında tetikleme durumunu raporladı ve tanımlanan kapatma senaryosu üzerinden evdeki tüm IoT cihazları devre dışı bırakıldı.