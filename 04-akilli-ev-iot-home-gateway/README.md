# Cisco Packet Tracer – Akıllı Ev (IoT) Ağ Projesi Dokümantasyonu

## 1. Proje Özeti
Bu projede; 4 oda, bir koridor ve bir çalışma odasından oluşan akıllı ev topolojisi Cisco Packet Tracer üzerinde kurulmuştur. Evdeki tüm kablolu ve kablosuz IoT cihazları merkezi olarak **Home Gateway1** üzerinden yapılandırılmış ve **Tablet  / Masaüstü-PC** üzerindeki **IoT Monitor** arayüzünden izlenebilir/yönetilebilir hale getirilmiştir.

![Akıllı Ev Topolojisi](topoloji.png)
![Akıllı Ev Topolojisi](calisan.png)


## 2. Ağ Altyapısı ve Topoloji
* **Merkezi Ağ Geçidi:** `DLC100 Home Gateway1` (DHCP sunucusu ve IoT Server olarak yapılandırıldı).
![alt text](dhcp.png)
* **Kablolu Dağıtım:** `2960-24TT Switch2` üzerinden **Masaüstü-PC**, **Printer0**, **Hub0** ve kablosuz modülü bulunmayan kablolu IoT cihazları (`Fire Sprinkler` vb.) ağa bağlandı.
* **Kablosuz Erişim:** Ev genelinde kesintisiz kapsama sağlamak amacıyla iki adet **Access Point** (`Access Point-Ofis` ve `Access Point-kapı`) aynı **SSID** ve güvenlik ayarlarıyla yapılandırıldı.
* **IP Yapılandırması:** Tüm uç cihazlar ve IoT nesneleri IP adreslerini **DHCP** üzerinden otomatik alacak şekilde ayarlandı.

![Akıllı Ev Topolojisi](genel.png)

## 3. Bağlı Akıllı Ev (IoT) Cihazları

Tüm IoT cihazlarının **Config > Settings > IoT Server** ayarı `Home Gateway` olarak tanımlanmıştır:

| Kategori | Cihaz Adları | Bağlantı Türü | IP / Erişim Yöntemi |
| ----- | ----- | ----- | ----- |
| **Aydınlatma** | `Oda-1 Işık`, `Oda-3 Işık`, `Oda-4 Işık`, `Ofis-Işık`, `Mutfak-Işık` | Kablosuz (`SSID` / `WPA2-PSK`) | DHCP |
| **Pencere & Kapı** | `Oda-1 Pencere`, `Oda-3 Pencere`, `Oda-4 Pencere`, `Kapı (Door)` | Kablosuz (`SSID` / `WPA2-PSK`) | DHCP |
| **İklimlendirme** | `Koridor-Klima (AC)`, `Termostat-Mutfak`, `Fırın (Furnace)` | Kablosuz (`SSID` / `WPA2-PSK`) | DHCP |
| **Güvenlik & Yangın** | `Koridor-Duman`, `Mutfak-Duman`, `Koridor-söndürme`, `Mutfak-Söndürme` | Kablolu (`FastEthernet0`) / Kablosuz | DHCP |

---

## 4. Önemli Teknik Notlar ve Kontroller
* **Fire Sprinkler (IoT13) Bağlantısı:** Cihazda kablosuz arayüz bulunmadığı için `FastEthernet0` portu üzerinden düz kablo (*Copper Straight-Through*) ile `Switch2` üzerine bağlanmış ve DHCP ile IP alması sağlanmıştır.
* **Akıllı Kapı (`Door`) Kontrolü:** Packet Tracer'daki standart **Door** nesnesinde **IoT Monitor** paneli üzerinden yalnızca kilit (`Lock / Unlock`) durumu butonla değiştirilebilmektedir. `Open` satırı salt-okunur durum göstergesi olarak çalışır; kapıyı fiziksel olarak açıp kapatmak için kat planında **Alt + Tık** veya **IoT Monitor > Conditions** sekmesinden tetikleyici kural tanımlanması gerekir.