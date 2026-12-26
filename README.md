# İleri Mikroişlemciler — SAÜ

**Batuhan Köksaldı**  
Sakarya Üniversitesi — Elektrik-Elektronik Mühendisliği

## Ödevler

| Ödev | Konu |
|---|---|
| [Ödev 1](Odev_01/) | LCD metin gösterimi ve kaydırma |
| [Ödev 2](Odev_02/) | Butonlarla LED hızı kontrolü |
| [Ödev 3](Odev_03/) | Timer kesmesiyle LCD saat |
| [Ödev 4](Odev_04/) | UART ile LCD saat ve SharpDevelop arayüzü |
| [Ödev 5](Odev_05/) | ADC sıcaklık ölçümü, LCD ve UART |

## Donanım ve yazılım

- TI TM4C123GH6PM LaunchPad
- HD44780 uyumlu 16×2 LCD
- Code Composer Studio 12.8.0; TI ARM derleyicisi 20.2.7.LTS
- TivaWare C Series 2.2.0.295
- Ödev 4 C# uygulaması: SharpDevelop 4.4, .NET Framework 4.0 Client Profile

LCD kullanılan projelerde RS = PB0, E = PB1, D4–D7 = PB4–PB7. UART0 kullanılan projelerde PA0 (RX) ve PA1 (TX), 9600 baud.

## Projeleri açma

1. CCS'te projeleri içe aktarma seçeneğinden ilgili ödevin `CCS` klasörünü seçin.
2. Proje ayarlarında TivaWare include ve driverlib kütüphanesi yollarını kendi kurulumunuza göre düzenleyin. Mevcut yollar `C:\ti\TivaWare_C_Series-2.2.0.295` konumuna göre verilmiştir.
3. Gerekiyorsa TM4C123GH6PM ve LaunchPad'in Stellaris ICDI bağlantısı için hedef konfigürasyonu oluşturun. Ardından derleyip karta yükleyin.
4. Ödev 4 grafik arayüzü için `Odev_04/SharpDevelop/Odev_4.sln` dosyasını açın.

Derleme çıktıları ve tekrar eden arayüz kopyaları bu pakete dahil edilmemiştir. Ödev 5 için ayrı bir SharpDevelop projesi kaynak arşivde bulunmamaktadır. Kodlar bu düzenleme sırasında CCS veya fiziksel donanımda test edilmemiştir.
