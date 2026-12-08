# Airport Manager

Bu proje, başlangıçta TEKNOFEST Havaalanı Optimizasyon Yarışması kapsamında geliştirilmek üzere planlanmıştır. Ancak zaman içerisinde yarışmanın kapsamı dışına çıkarak daha geniş bir havaalanı yönetim ve optimizasyon projesine dönüştürülmesi hedeflenmiştir.

Projenin temel amacı, TEKNOFEST Havaalanı Optimizasyon Yarışması'nın gereksinimlerini karşılayan bir algoritma geliştirmektir. Bununla birlikte proje, ek modüller ve geliştirmelerle hava, yer ve kontrol merkezlerini kapsayan daha kapsamlı bir yapıya dönüştürülecektir.

İlk aşamada yarışma gereksinimlerine odaklanılacak; sonraki aşamalarda ise rastgele uçak, sefer ve benzeri nesneler oluşturan, bunların planlamasını ve yönetimini gerçekleştiren modüller eklenecektir.

Uzun vadede hedef, gerçek bir havaalanının operasyonel süreçlerini ve anlık gelişen olayları simüle edebilen, bütün seferlerin planlama ve yönetimini üstlenen kapsamlı bir havaalanı yönetim sistemi oluşturmaktır 

Havalimanı uçuş planlama, simülasyon ve optimizasyon projesi. Proje iki katmanlıdır:

- **İzole optimizasyon çekirdeği:** Sefer verisini okur, geçerli bir ilk plan kurar ve bağlantı kalitesini artırmak için planı optimize eder. TEKNOFEST Yapay Zekâ Destekli Havayolu Optimizasyonu Yarışması için geliştirilmektedir.
- **Dijital ikiz ve kaos simülatörü (yarışma sonrası):** Tick tabanlı simülasyon, anlık olay senaryoları, olaylara göre karar veren modül ve yapay zekâ destekli akıllı optimizasyon.

Çekirdek, simülasyon ve analitik klasörleri çıkarıldığında tek satır değişmeden derlenecek şekilde tasarlanmıştır.

## Durum

Tasarım taslağı aşamasındadır. Faz 0 tamamlandı (`AircraftType`), sırada Faz 1 (model ve enums) var. Faz listesi için [docs/02-algorithm-plan.md](docs/02-algorithm-plan.md).

## Dokümanlar

| Dosya | İçerik |
| --- | --- |
| [docs/01-variables-and-classes.md](docs/01-variables-and-classes.md) | Paketler, sınıflar, alanlar ve metotlar, her biri açıklamalı |
| [docs/02-algorithm-plan.md](docs/02-algorithm-plan.md) | Modüllere bölünmüş, adım adım algoritma ve geliştirme sırası |
| [docs/03-branch-strategy.md](docs/03-branch-strategy.md) | Dal adları, içerikleri ve birleştirme kuralları |
| [docs/04-rules-and-constraints.md](docs/04-rules-and-constraints.md) | Mimari, veri ve havacılık kuralları, sayısal sınırlar, kural kimlikleri |
| [docs/BACKLOG.md](docs/BACKLOG.md) | Ertelenen ve çıkarılan işler, geri dönüş koşulları |

## Büyüme Kuralı

Projede kontrolsüz büyümekten kaçınılır. Bu, projeyi yarım yapmak değil, gereksiz modül, değişken ve kuraldan kaçınmaktır. Projeye yeni bir sınıf, alan, kural, modül ya da dal eklenmeden önce dört soru sorulur:

1. Bir sonraki fazın ihtiyacı mı?
2. Mevcut yapıyla karşılanamıyor mu?
3. Dayandığı veri ya da şartname bilgisi elimizde mi (varsayım değil mi)?
4. Onu kullanacak kod belli mi?

Dördüne de "evet" denmiyorsa öğe [docs/BACKLOG.md](docs/BACKLOG.md) dosyasına tek satır olarak yazılır; koda ya da tasarıma girmez.

## Temel Tasarım Kararları

- **Kapsam:** Yarışma kuralları ve şartları esastır; GitHub için gereken uyarlamalar yarışma sonrası yama olarak yapılır.
- **Zaman:** Tick tabanlı. 1 tick = 1 dakika. Tüm zaman değerleri gün başından itibaren tamsayı dakikadır. Tarih-saat dönüşümü yalnızca `CompetitionAdapter` sınırında yapılır.
- **Çift mod:** `ExecutionMode` (DIGITAL_TWIN_MODE, COMPETITION_MODE). Çözücüde `if (isTeknofestMode)` yoktur; farklar `OptimizationConfig` ile yönetilir.
- **Tek yönlü bağımlılık:** `optimization` paketi `simulation` paketini ve `System.out`'u import etmez. `simulation` ve `analytics` silinince çekirdek (`enums`, `util`, `model`, `data`, `service`, `optimization`, `io`) tek satır değişmeden derlenir.
- **Veri merkezi (`AirportDataCenter`):** Yalnızca depodur, mantık içermez. Üç bölümü vardır: katalog, girdi, plan. Servislere constructor ile verilir (statik singleton yok). Çekirdek pakettedir.
- **Girdi ile karar ayrımı:** `FlightLeg` (girdi) değişmez, `Assignment` (karar) değişir. Yarışmadaki "girdi dokunulmaz" kuralı yapısal olarak garanti olur.
- **Geri alma:** Plan değişiklik günlüğü ile O(k). Tam kopya alınmaz.
- **Kaydırma:** `Assignment` yalnızca `shiftMinutes` tutar (0 = değişmedi); planlanan saat `scheduledTime + shiftMinutes` olarak türetilir.
- **Maliyet:** `CostFunction` bir arayüzdür; varsayılan `WeightedCostFunction`, hedef değişince yeni bir uygulama takılır.
- **Gün içi arıza:** Katalog değişmez; arıza kaynak çizelgesine `BLOCK` türünde engelleme aralığı olarak girer.
- **Doğrulama:** Temel seviye. Yarışma modunda yalnızca rapor üretir, veriyi düzeltmez.
- **Bağımsız çözüm denetçisi (`SolutionChecker`):** Sonuç yazılmadan önce tüm kısıtları baştan kontrol eder.
- **Tekrarlanabilirlik:** Üretici ve optimizasyon aynı `seed` ile çalışır.
- **Arama:** Açgözlü ilk plan, ardından operatörlerle yerel arama. Kabul kuralı ve süre sınırı `OptimizationConfig` içindedir.
- **Yapay zekâ:** Operatör seçimi bir arayüzdür (`OperatorSelectionPolicy`); varsayılan `UniformRandomPolicy`, ilk zekâ parçası `AdaptiveWeightPolicy` (Faz 7). Eğitilmiş model gerektiren parçalar ertelendi.
- **Ertelenen:** Simülasyon, kaos senaryoları, anlık karar ve akıllı optimizasyon modülleri yarışma sonrasına bırakıldı ([docs/BACKLOG.md](docs/BACKLOG.md)).
