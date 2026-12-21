# Cisco Packet Tracer Çoklu Ağ (Multi-Segment) Yapılandırma Özeti

Bu doküman, iki farklı alt ağın (`192.168.10.0/24` ve `192.168.50.0/26`) merkezi bir yönlendirici (**Router0 - 2911**) üzerinden birbirine bağlanması, DHCP sunucularının yapılandırılması ve uç cihazların ağa dahil edilmesi süreçlerini özetler.


## 1. Ağ Segmentleri ve IP Planlaması

| Ağ Bölgesi | Ağ Adresi / Prefix | Alt Ağ Maskesi | Varsayılan Ağ Geçidi (Gateway) | DHCP Sunucusu IP | Dağıtılan IP Aralığı |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Yönetim / Sınıflar & IoT Ağı** | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | `192.168.10.2` (`DHCP`) | `192.168.10.10` – `192.168.10.59` |
| **Bilgisayar Laboratuvarı (30 PC)** | `192.168.50.0/26` | `255.255.255.192` | `192.168.50.1` | `192.168.50.2` (`Server0`) | `192.168.50.10` – `192.168.50.39` |



## 2. Yapılan Yapılandırma Adımları

### A. Router0 (Cisco 2911) Arayüz Ayarları
İki farklı alt ağ arasındaki yönlendirmeyi (inter-network routing) sağlamak için `GigabitEthernet0/0` ve `GigabitEthernet0/1` arayüzleri aktif edildi ve NVRAM'e kaydedildi:

```text
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 192.168.50.1 255.255.255.192
 no shutdown
end
write memory
```

### B. Ana Ağ DHCP Sunucusu (`DHCP` — `192.168.10.2`)
Sınıflardaki bilgisayarlar (`PC0`–`PC6`), Access Point'ler ve IoT cihazları (Webcam, Smoke Detector, Fire Sprinkler) için DHCP servisi yapılandırıldı:
* **Service:** `On`
* **Default Gateway:** `192.168.10.1` *(Varsayılan `0.0.0.0` hatası düzeltilerek ağlar arası ping erişimi sağlandı)*
* **DNS Server:** `192.168.10.2`
* **Start IP Address:** `192.168.10.10`
* **Subnet Mask:** `255.255.255.0`

### C. Laboratuvar DHCP Sunucusu (`Server0` — `192.168.50.2`)
Laboratuvardaki 30 bilgisayar için statik sunucu IP'si ve DHCP havuzu tanımlandı:
* **Statik IP Ayarı:** IP `192.168.50.2`, Mask `255.255.255.192`, Gateway `192.168.50.1`
* **DHCP Havuzu (`serverPool`):** Service `On`, Gateway `192.168.50.1`, DNS `192.168.50.2`, Start IP `192.168.50.10`, Mask `255.255.255.192`


