### Airport_Manager

## Proje Hakkında
Bu proje, başlangıçta TEKNOFEST Havaalanı Optimizasyon Yarışması kapsamında geliştirilmek üzere planlanmıştır. Ancak zaman içerisinde yarışmanın kapsamı dışına çıkarak daha geniş bir havaalanı yönetim ve optimizasyon projesine dönüştürülmesi hedeflenmiştir.

Projenin temel amacı, TEKNOFEST Havaalanı Optimizasyon Yarışması'nın gereksinimlerini karşılayan bir algoritma geliştirmektir. Bununla birlikte proje, ek modüller ve geliştirmelerle hava, yer ve kontrol merkezlerini kapsayan daha kapsamlı bir yapıya dönüştürülecektir.

İlk aşamada yarışma gereksinimlerine odaklanılacak; sonraki aşamalarda ise rastgele uçak, sefer ve benzeri nesneler oluşturan, bunların planlamasını ve yönetimini gerçekleştiren modüller eklenecektir.

Uzun vadede hedef, gerçek bir havaalanının operasyonel süreçlerini ve anlık gelişen olayları simüle edebilen, bütün seferlerin planlama ve yönetimini üstlenen kapsamlı bir havaalanı yönetim sistemi oluşturmaktır.


## Dokümanlar

| Dosya | İçerik |

| [docs/01-variables-and-classes.md](docs/01-variables-and-classes.md) | Paketler, sınıflar, alanlar ve metotlar, her biri açıklamalı |

| [docs/02-algorithm-plan.md](docs/02-algorithm-plan.md) | Modüllere bölünmüş, adım adım algoritma ve geliştirme sırası |

| [docs/03-branch-strategy.md](docs/03-branch-strategy.md) | Dal adları, içerikleri ve birleştirme kuralları |


## Temel Tasarım Kararları

- **Kapsam:** Yarışma kuralları ve şartları esastır; GitHub için gereken uyarlamalar yarışma sonrası yama olarak yapılır.
- **Zaman:** Tick tabanlı. 1 tick = 1 dakika. Tüm zaman değerleri gün başından itibaren tamsayı dakikadır. Tarih-saat dönüşümü yalnızca `CompetitionAdapter` sınırında yapılır.
- **Çift mod:** `ExecutionMode` (DIGITAL_TWIN_MODE, COMPETITION_MODE). Çözücüde `if (isTeknofestMode)` yoktur; farklar `OptimizationConfig` ile yönetilir.
- **Tek yönlü bağımlılık:** `optimization` paketi `simulation` paketini ve `System.out`'u import etmez. `simulation` ve `analytics` silinince çekirdek (`enums`, `util`, `model`, `data`, `service`, `optimization`, `io`) tek satır değişmeden derlenir.
- **Veri merkezi (`AirportDataCenter`):** Yalnızca depodur, mantık içermez. Dört bölümü vardır: katalog, girdi, plan, çalışma durumu. Servislere constructor ile verilir (statik singleton yok). Çekirdek pakettedir.
- **Girdi ile karar ayrımı:** `FlightLeg` (girdi) değişmez, `Assignment` (karar) değişir. Yarışmadaki "girdi dokunulmaz" kuralı yapısal olarak garanti olur.
- **Geri alma:** Plan değişiklik günlüğü ile O(k). Tam kopya alınmaz.
- **Kaydırma:** `Assignment` yalnızca `shiftMinutes` tutar (0 = değişmedi); planlanan saat `scheduledTime + shiftMinutes` olarak türetilir.
- **Maliyet:** `CostFunction` bir arayüzdür; varsayılan `WeightedCostFunction`, hedef değişince yeni bir uygulama takılır.
- **Gün içi arıza:** Katalog değişmez; arıza kaynak çizelgesine `BLOCK` türünde engelleme aralığı olarak girer, hava değişimi ayrı bir `RuntimeParameters` katmanında tutulur.
- **Doğrulama:** Temel seviye. Yarışma modunda yalnızca rapor üretir, veriyi düzeltmez.
- **Bağımsız çözüm denetçisi (`SolutionChecker`):** Sonuç yazılmadan önce tüm kısıtları baştan kontrol eder.
- **Tekrarlanabilirlik:** Üretici ve optimizasyon aynı `seed` ile çalışır.
- **Arama:** Açgözlü ilk plan, ardından operatörlerle yerel arama. Kabul kuralı ve süre sınırı `OptimizationConfig` içindedir.
- **Yapay zekâ:** Kancalar mimaride şimdiden vardır, uygulama Faz 7'dedir. Model dosyası yoksa varsayılan sınıflara düşülür; çekirdek her koşulda çalışır.
- **Ertelenen:** Kaos senaryoları (acil iniş, hava değişimi, arıza). Mimari bunlara hazır tutulur, uygulama temel sistem çalıştıktan sonra yapılır.
