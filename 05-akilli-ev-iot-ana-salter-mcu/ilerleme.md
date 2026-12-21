# Cisco Packet Tracer Akıllı Ev (Smart Home) Kurulum Adımları

## 1. IoT Cihazlarına Ethernet Modülü Ekleme
Cihazların (`IoT2` vb.) **I/O Config** sekmesinden **Network Adapter 2** kısmına `PT-IOT-NM-1CE` modülü eklenerek kablolu ağ arayüzü aktif edildi.

![IoT Cihazı I/O Config Ethernet Modülü](image1.png)

## 2. Merkezi Switch Üzerinden Kablolama
6 oda ve garajdaki tüm IoT cihazları, bilgisayarlar (`PC0`, `PC1`), yazıcı (`Printer0`) ve sunucu (`Server0`), merkezdeki iki adet `2960-24TT` switch'e Ethernet kablolarıyla bağlandı; iki switch de birbirine bağlandı.

![Merkezi Switch Bağlantıları ve Topoloji](image2.png)

## 3. Sunucu DHCP Servisinin Yapılandırılması
`Server0` üzerinde **Services > DHCP** sekmesinden servis **On** durumuna getirildi; `192.168.1.10` başlangıç IP'si, `255.255.255.0` alt ağ maskesi ve `100` kullanıcı kapasitesiyle `serverPool` havuzu kaydedildi.

![Server0 DHCP Ayarları](image3.png)

## 4. Sunucu Statik IP Adreslemesi
`Server0` cihazının **Desktop > IP Configuration** sekmesinden IPv4 adresi `192.168.1.1`, alt ağ maskesi `255.255.255.0` olarak statik tanımlandı.

![Server0 Statik IP Yapılandırması](image4.png)

## 5. IoT Cihazlarının DHCP'ye Alınması
IoT cihazlarının (`IoT20(1)` vb.) **Config > Ethernet3** sekmesinde **IP Configuration** seçeneği **DHCP** yapılarak sunucudan otomatik IP almaları sağlandı.

![IoT Cihazı Ethernet3 DHCP Ayarı](image5.png)

## 6. Push Button ve MCU Biriminin Eklenmesi
Sisteme bir `MCU1` mikrodenetleyicisi ile `Toggle Push Button` (`IoT35`) eklendi ve aralarında **IoT Custom Cable** ile fiziksel bağlantı kuruldu.

![MCU1 ve Toggle Push Button Yerleşimi](image6.png)

## 7. MCU1 Üzerinde JavaScript Projesi Oluşturma
`MCU1` cihazının **Programming** sekmesinde `ElektrikKes` adlı JavaScript projesi oluşturularak `main.js` dosyasına `D0` (`BUTTON_PIN = 0`) pininden buton durumunu okuyan temel döngü kodu yazıldı.

![MCU1 Programming JavaScript Kodu](image7.png)

## 8. Push Button Pin ve Ağ Durumu Kontrolü
`Toggle Push Button` (`IoT35`) cihazının `MCU1` ile `D0` pin bağlantısı ve `192.168.1.42/24` IP adresi aldığı doğrulandı.

![Toggle Push Button Durum Özeti](image8.png)

Diğer gün mcu ve push button kullanıp kullanmayacağımın kararını vereceğim şuan ilerlemem bu şekilde.