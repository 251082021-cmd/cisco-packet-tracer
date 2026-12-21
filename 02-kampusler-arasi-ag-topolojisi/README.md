# Kampüsler Arası Ağ Topolojisi ve Yapılandırma Özeti

Bu doküman; **Rektörlük** merkezli ve **Ballıca**, **Canik**, **Mühendislik** kampüslerinde yer alan 30'ar bilgisayarlık laboratuvarların birbirleriyle ve merkezle haberleşmesi amacıyla Cisco Packet Tracer üzerinde gerçekleştirilen kurulum ve yapılandırma adımlarını özetlemektedir.

---

## 1. Sorun Tanımı
* **Mevcut Durum:** Rektörlük kampüsündeki bilgi işlem sorumlusu tüm laboratuvar bilgisayarlarına erişebilmekte (`ping` atabilmekte), ancak laboratuvarlar kendi aralarında iletişim kuramamaktaydı.
* **Temel Neden:** Kampüs router'ları arasında diğer laboratuvar alt ağlarına (subnet) yönelik statik yönlendirme (`ip route`) kayıtlarının bulunmaması ve ağ geçidi/yönlendirme tanımlarının eksikliği.

---

## 2. Kullanılan Donanımlar ve Topoloji Yapısı
Topoloji **yıldız (star) mimarisi** temel alınarak Rektörlük merkezli kurgulanmıştır:

| Birim / Kampüs | Router Modeli | Switch Modeli | Uç Cihazlar | LAN Alt Ağı |
| :--- | :--- | :--- | :--- | :--- |
| **Rektörlük (Merkez)** | Cisco `2911` | — (Doğrudan bağlantı) | 1 Bilgi İşlem PC | `192.168.10.0/24` |
| **Ballıca Kampüsü** | Cisco `2911` | 2 adet `2960-24TT` | 30 Laboratuvar PC | `192.168.20.0/24` |
| **Canik Kampüsü** | Cisco `2911` | 2 adet `2960-24TT` | 30 Laboratuvar PC | `192.168.30.0/24` |
| **Mühendislik Kampüsü** | Cisco `2911` | 2 adet `2960-24TT` | 30 Laboratuvar PC | `192.168.40.0/24` |

### Router'lar Arası Noktadan Noktaya (WAN) Bağlantılar
* **Rektörlük $\leftrightarrow$ Ballıca:** `10.0.12.0/30` (`10.0.12.1` - `10.0.12.2`)
* **Rektörlük $\leftrightarrow$ Canik:** `10.0.13.0/30` (`10.0.13.1` - `10.0.13.2`)
* **Rektörlük $\leftrightarrow$ Mühendislik:** `10.0.14.0/30` (`10.0.14.1` - `10.0.14.2`)

---

## 3. Gerçekleştirilen Yapılandırma Adımları

1. **Fiziksel Yerleşim ve Kablolama:**
   * Her laboratuvardaki 30 bilgisayar, port kapasitesi (`24 port`) nedeniyle ikişer adet `2960-24TT` switch'e **Copper Straight-Through** kablolarla dağıtıldı ve switch'ler birbirine bağlandı.
   * Kampüs switch'leri kendi router'larının `GigabitEthernet0/0` arayüzlerine bağlandı.
   * Rektörlük router'ı ile üç kampüs router'ı arasında WAN bağlantıları oluşturuldu ve tüm arayüzler `no shutdown` komutuyla aktif hale getirildi.

2. **IP Adresleme ve Statik Yönlendirme (Static Routing):**
   * Her router'ın LAN arayüzüne kendi alt ağının varsayılan ağ geçidi (Default Gateway) IP'si (`.1`) tanımlandı.
   * Rektörlük router'ına üç laboratuvar ağına giden statik rotalar (`ip route`) eklendi.
   * Ballıca, Canik ve Mühendislik router'larına hem Rektörlük hem de diğer iki laboratuvar alt ağına ulaşabilmeleri için Rektörlük WAN IP'si üzerinden statik rotalar girildi.

3. **Dinamik IP Dağıtımı (DHCP):**
   * 90 laboratuvar bilgisayarına tek tek statik IP tanımlamak yerine her kampüs router'ında kendi alt ağına özel **DHCP havuzu (`ip dhcp pool`)** oluşturuldu.
   * Router arayüz IP'lerinin çakışmaması için ilk adres blokları (`ip dhcp excluded-address`) havuz dışında bırakıldı ve istemci PC'ler DHCP moduna alındı.

---

## 4. Doğrulama ve Testler
* Router'larda `show ip interface brief` ve `show ip route` komutlarıyla arayüzlerin `up/up` durumda olduğu ve statik (`S`) rotaların tabloya eklendiği doğrulandı.
* DHCP üzerinden otomatik IP alan bilgisayarlar arasında yerel ağda ve kampüsler arası uçtan uca `ping` testleri gerçekleştirilerek laboratuvarların birbirleriyle ve Rektörlük ile sorunsuz haberleştiği doğrulandı.