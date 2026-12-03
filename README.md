Airport Manager
Proje Hakkında
Bu proje, başlangıçta TEKNOFEST Havaalanı Optimizasyon Yarışması kapsamında geliştirilmek üzere planlanmıştır. Ancak zaman içerisinde yarışmanın kapsamı dışına çıkarak daha geniş bir havaalanı yönetim ve optimizasyon projesine dönüştürülmesi hedeflenmiştir. 

Proje iki katmanlıdır:

- **İzole optimizasyon çekirdeği:** Sefer verisini okur, geçerli bir ilk plan kurar ve bağlantı kalitesini artırmak için planı optimize eder. TEKNOFEST Yapay Zekâ Destekli Havayolu Optimizasyonu Yarışması için geliştirilmektedir.
- **Dijital ikiz ve kaos simülatörü (yarışma sonrası):** Tick tabanlı simülasyon, anlık olay senaryoları, olaylara göre karar veren modül ve yapay zekâ destekli akıllı optimizasyon.

Çekirdek, simülasyon ve analitik klasörleri çıkarıldığında tek satır değişmeden derlenecek şekilde tasarlanmıştır.

## Durum

Tasarım taslağı aşamasındadır. Faz 0 tamamlandı (`AircraftType`), sırada Faz 1 (model ve enums) var. Faz listesi için [docs/02-algoritma-plani.md](docs/02-algoritma-plani.md).

## Dokümanlar

| Dosya | İçerik |
| --- | --- |
| [docs/01-degiskenler-ve-siniflar.md](docs/01-degiskenler-ve-siniflar.md) | Paketler, sınıflar, alanlar ve metotlar, her biri açıklamalı |
| [docs/02-algoritma-plani.md](docs/02-algoritma-plani.md) | Modüllere bölünmüş, adım adım algoritma ve geliştirme sırası |
| [docs/03-branch-stratejisi.md](docs/03-branch-stratejisi.md) | Dal adları, içerikleri ve birleştirme kuralları |

## Temel Tasarım Kararları

- **Kapsam:** Yalnızca IST operasyonları. Yarışma kuralları ve şartları esastır; GitHub için gereken uyarlamalar yarışma sonrası yama olarak yapılır.
- **Zaman:** Tick tabanlı. 1 tick = 1 dakika. Tüm zaman değerleri gün başından itibaren tamsayı dakikadır. Tarih-saat dönüşümü yalnızca `CompetitionAdapter` sınırında yapılır.
- **Çift mod:** `ExecutionMode` (DIGITAL_TWIN_MODE, COMPETITION_MODE). Çözücüde `if (isTeknofestMode)` yoktur; farklar `OptimizationConfig` ile yönetilir.
- **Tek yönlü bağımlılık:** `optimization` paketi `simulation` paketini ve `System.out`'u import etmez. `simulation` ve `analytics` silinince çekirdek (`enums`, `util`, `model`, `data`, `service`, `optimization`, `io`) tek satır değişmeden derlenir.
- **Veri merkezi (`AirportDataCenter`):** Yalnızca depodur, mantık içermez. Dört bölümü vardır: katalog, girdi, plan, çalışma durumu. Servislere constructor ile verilir (statik singleton yok). Çekirdek pakettedir.
- **Girdi ile karar ayrımı:** `FlightLeg` (girdi) değişmez, `Assignment` (karar) değişir. Yarışmadaki "girdi dokunulmaz" kuralı yapısal olarak garanti olur.
- **Geri alma:** Plan değişiklik günlüğü ile O(k). Tam kopya alınmaz.
- **Doğrulama:** Temel seviye. Yarışma modunda yalnızca rapor üretir, veriyi düzeltmez.
- **Bağımsız çözüm denetçisi (`SolutionChecker`):** Sonuç yazılmadan önce tüm kısıtları baştan kontrol eder.
- **Tekrarlanabilirlik:** Üretici ve optimizasyon aynı `seed` ile çalışır.
- **Arama:** Açgözlü ilk plan, ardından operatörlerle yerel arama. Kabul kuralı ve süre sınırı `OptimizationConfig` içindedir.
- **Yapay zekâ:** Kancalar mimaride şimdiden vardır, uygulama Faz 7'dedir. Model dosyası yoksa varsayılan sınıflara düşülür; çekirdek her koşulda çalışır.
- **Ertelenen:** Kaos senaryoları (acil iniş, hava değişimi, arıza). Mimari bunlara hazır tutulur, uygulama temel sistem çalıştıktan sonra yapılır.
