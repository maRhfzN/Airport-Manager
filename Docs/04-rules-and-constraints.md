# Kurallar, Sınırlar ve Kimlik Kodları

Bu dosya projenin uyduğu bütün kuralların tek kaynağıdır: mimari kurallar, veri doğrulama kuralları, gerçek havacılık kuralları, sayısal sınırlar ve yarışma kuralları. Her kuralın bir kimlik kodu vardır; dokümanlar, kod, testler ve PR'lar kuralı bu kodla anar. Sınıf adları için [01-variables-and-classes.md](01-variables-and-classes.md), çalışma sırası için [02-algorithm-plan.md](02-algorithm-plan.md) dosyasına bakın.

## 1. Kimlik Kodları ve Okuma Rehberi

| Önek | Anlamı | Uygulayan |
| --- | --- | --- |
| `ARCH-nn` | Mimari kural | Kod incelemesi ve CI |
| `DATA-nn` | Veri doğrulama kuralı | `DataValidationService` |
| `CON-nn` | Havacılık (alan) kısıtı | `ConstraintValidator` sınıfları, `SolutionChecker` |
| `LIM-nn` | Sayısal sınır ve varsayılan değer | `OptimizationConfig`, `ValidationReport` |
| `COMP-nn` | Yarışma kuralı | Şartname; `ConfigFactory.forCompetition()` |

**Tür sütunu:** `HARD` ihlalde hamle reddedilir ya da plan geçersiz sayılır. `SOFT` ihlal maliyete ceza olarak yazılır. `OFF` ayar anahtarıyla kapatılabilir demektir (kapalıyken kural uygulanmaz, ceza katsayısı 0 olur).

**Durum sütunu:** `Kesin` karar verilmiştir. `Varsayılan` öneri değerdir, veri seti veya şartnameyle doğrulanacaktır. `Şartname` değer şartnameden gelecektir.

**Öncelik:** Yarışma kuralı (`COMP`) varsa `CON` ve `LIM` varsayılanlarını geçersiz kılar. `ARCH` kuralları hiçbir zaman gevşetilmez.

**Kimlik kuralları:** Bir kimlik başka kurala verilmez. Kaldırılan kural silinmez, durumu `KALDIRILDI` yapılır.

**Büyüme kuralı:** Yeni kural eklemeden önce README'deki Büyüme Kuralı sınanır; gerekçesiz kural eklenmez.

## 2. Mimari Kurallar

| Kimlik | Kural | Tür | Doğrulama |
| --- | --- | --- | --- |
| `ARCH-01` | `optimization` paketi simülasyon, senaryo, karar ve zekâ paketlerini import etmez | HARD | CI `core-build` işi |
| `ARCH-02` | Çekirdekte `System.out` kullanılmaz; konsola yalnızca `Main` yazar | HARD | Kod incelemesi |
| `ARCH-03` | Çözücüde mod koşulu (`if (isTeknofestMode)`) yoktur; farklar `OptimizationConfig` ile gelir | HARD | Kod incelemesi |
| `ARCH-04` | Yüklemeden sonra girdi (`FlightLeg`) ve katalog değiştirilmez; yalnızca `Assignment` değişir | HARD | Test |
| `ARCH-05` | Zaman tamsayı dakikadır; metin dönüşümü yalnızca `CompetitionAdapter` içinde yapılır | HARD | Kod incelemesi |
| `ARCH-06` | Aynı `seed` aynı sonucu verir; rastgelelik yalnızca `seed` ile kurulan üreteçten gelir | HARD | Test |
| `ARCH-07` | Plan değişiklikleri yalnızca `AirportDataCenter.applyAssignment` üzerinden yapılır (günlük her değişikliği görmeli) | HARD | Test |
| `ARCH-08` | Sonuç dosyası yazılmadan önce `SolutionChecker` çalışır; ihlalli plan yazılmaz | HARD | Test |
| `ARCH-09` | Yapay zekâ parçaları isteğe bağlıdır; varsayılan politika `UniformRandomPolicy`'dir; çalışma zamanında Python gerekmez | HARD | Test |
| `ARCH-10` | Katalog gün içinde değişmez; gün içi arıza `BLOCK` türünde engelleme aralığıyla modellenir | HARD | Test |
| `ARCH-11` | KALDIRILDI: kilitli seferler ve kurtarma ufku (kurtarma modülüne ertelendi) | — | — |
| `ARCH-12` | `AirportDataCenter` yalnızca depodur, karar mantığı içermez | HARD | Kod incelemesi |

## 3. Veri Doğrulama Kuralları

Yarışma modunda doğrulama yalnızca rapor üretir; veri düzeltilmez.

| Kimlik | Kural | Şiddet | Durum |
| --- | --- | --- | --- |
| `DATA-01` | Kapı, pist, taksi yolu, uçak tipi, uçak ve sefer kimlikleri kendi türü içinde tekildir | ERROR | Kesin |
| `DATA-02` | Her referans çözülür: `typeCode`, `taxiwayId`, `originalTailNumber`, bağlantılardaki sefer kimlikleri | ERROR | Kesin |
| `DATA-03` | Zamanlar tamsayı dakikadır ve `[0, MINUTES_PER_DAY)` aralığındadır | ERROR | Varsayılan (şartname çok günlü olabilir) |
| `DATA-04` | `maxEarlyShift` ve `maxDelayShift` negatif olamaz | ERROR | Kesin |
| `DATA-05` | `passengerCount` negatif olamaz; kapasiteyi aşması WARNING'dir, `enforceStrictCapacity` açıksa ERROR olur | WARNING / ERROR | Kesin |
| `DATA-06` | Süre alanları (`gateBufferTime`, `taxiTime`, `runwayOccupancyTime`, `minSeparationTime`, `defaultMinTat`) negatif olamaz; `runwayOccupancyTime` sıfırdan büyüktür | ERROR | Kesin |
| `DATA-07` | KALDIRILDI: tip uyuşmazlığı uyarısı (doğrulanmamış varsayım) | — | — |

## 4. Havacılık Kuralları (Alan Kısıtları)

Kısıtlar `ConstraintValidator` arayüzünü uygular. Aşağıdaki "gerçek dayanak" sütunu kuralın havacılıktaki karşılığını gösterir; sayısal değerler bölüm 5'tedir.

| Kimlik | Kural | Gerçek dayanak | Tür | Uygulayan sınıf | Ayar anahtarı |
| --- | --- | --- | --- | --- | --- |
| `CON-01` | Aynı pistte iki hareketin işgal aralığı çakışmaz | Bir pist aynı anda tek hareket için kullanılır | HARD | `RunwayConflictConstraint` | Yok (hep açık) |
| `CON-02` | Aynı pistteki ardışık iki hareket arasında en az pist ayrım süresi bulunur; yan akıntı (wake turbulence) kategori verisi varsa ICAO değerleri uygulanır | ICAO PANS-ATM (Doc 4444) türbülans ayrımı | HARD | `RunwayConflictConstraint` | Yok (hep açık) |
| `CON-03` | Bir kapıda aynı anda tek uçak bulunur | Park pozisyonu tek uçağa tahsis edilir | HARD | `GateConflictConstraint` | Yok (hep açık) |
| `CON-04` | Uçak tipi kapıya uymalıdır | Kapılar ICAO Annex 14 referans kodu harfine (kanat açıklığına göre A–F) göre sınıflanır | HARD, OFF | `GateCompatibilityConstraint` | `enforceStrictCapacity` |
| `CON-05` | Aynı kapıda ardışık iki uçak arasında `gateBufferTime` bırakılır | Operasyonel tampon (havalimanına göre değişir) | HARD, OFF | `GateBufferConstraint` | `enforceGateBuffer` |
| `CON-06` | Temas kapısı bulunamazsa uzak park yalnızca izin varsa kullanılır | Uzak park pozisyonu yolcu köprüsüz hizmettir | HARD, OFF | `GateCompatibilityConstraint` | `allowRemoteStand` |
| `CON-07` | Aynı uçağın ardışık iki seferi arasında en az tipin `defaultMinTat` süresi bulunur | Yerde bekleme (turnaround) süresi tipe ve hizmete bağlıdır | HARD | `TailRotationConstraint` | Yok (hep açık) |
| `CON-08` | Bir uçak aynı anda tek seferde bulunur; uçağın sefer aralıkları çakışmaz | Fiziksel süreklilik | HARD | `TailRotationConstraint` | Yok (hep açık) |
| `CON-09` | Bakımdaki ya da engellenmiş (`BLOCK`) uçak, kapı, pist ve taksi yolu kullanılmaz | Bakım ve kapatma (NOTAM) | HARD, OFF | `MaintenanceConstraint` | `enableMaintenanceCheck` |
| `CON-10` | Kaydırma sınırı: `-maxEarlyShift ≤ shiftMinutes ≤ +maxDelayShift` | Program değişikliği sınırı | HARD | `ShiftLimitConstraint` | Yok (hep açık) |
| `CON-11` | Aktarma bağlantısı, varış ile kalkış arasındaki süre `minConnectionTime`'dan kısa değilse geçerlidir | Asgari bağlantı süresi (MCT) | SOFT | `CostFunction` uygulaması (`weightConnectionLoss`) | `weightConnectionLoss` |
| `CON-12` | Her planlanan sefere kapı, pist ve uçak atanır; atanamayan sefer ceza alır | Tam atama | SOFT | `CostFunction` uygulaması (`unassignedPenalty`) | `unassignedPenalty` |

## 5. Sayısal Sınırlar ve Varsayılanlar

| Kimlik | Parametre | Sınır ya da değer | Kaynak ve durum |
| --- | --- | --- | --- |
| `LIM-01` | `MINUTES_PER_TICK` | 1 dakika | Kesin |
| `LIM-02` | Plan zamanı aralığı | `[0, MINUTES_PER_DAY)`, `MINUTES_PER_DAY = 1440` | Varsayılan; şartname çok günlü ise değişir |
| `LIM-03` | `shiftMinutes` | `[-maxEarlyShift, +maxDelayShift]`; değerler girdiden gelir | Yapı kesin, değer girdi ve şartname |
| `LIM-04` | `runwayOccupancyTime` | Sıfırdan büyük (tick çözünürlüğü nedeniyle en az 1 dakika) | Değer veri setinden |
| `LIM-05` | Pist ayrım süresi (yan akıntı) | Tablo aşağıda | ICAO, Varsayılan |
| `LIM-06` | `gateBufferTime` | Sıfır ya da büyük; evrensel bir düzenleyici değer yoktur | Veri setinden, varsayılan yok |
| `LIM-07` | `defaultMinTat` | Sıfırdan büyük | Değer `AircraftType` verisinden |
| `LIM-08` | `minConnectionTime` | Sıfır ya da büyük; havalimanı, terminal ve yolcu türüne göre değişir | Veri setinden, varsayılan yok |
| `LIM-09` | Maliyet ağırlıkları | Hepsi sıfır ya da büyük, en az biri sıfırdan büyük | Kesin |
| `LIM-10` | `timeLimitMillis`, `maxIterations` | İkisi de sıfırdan büyük | Kesin; yarışma değeri `COMP-02` |
| `LIM-11` | `initialTemperature`, `coolingRate` | Sıcaklık sıfırdan büyük, `0 < coolingRate < 1` | Kesin |
| `LIM-12` | KALDIRILDI: `horizonStartTime` (kurtarma modülüne ertelendi) | — | — |
| `LIM-13` | `seed` | Zorunlu, boş olamaz | Kesin |

**`LIM-05` ayrım tablosu (ICAO eski dört kategori, aynı pist, zaman tabanlı):**

| Önceki uçak → Sonraki uçak | Ardışık iniş (radarsız) | Ardışık kalkış |
| --- | --- | --- |
| Heavy → Medium | 2 dk | 2 dk |
| Heavy → Light | 3 dk | 2 dk |
| Medium → Light | 3 dk | 2 dk |
| Super → Heavy | 2 dk | Doc 4444'e bakın |
| Super → Medium | 3 dk | Doc 4444'e bakın |
| Super → Light | 4 dk | Doc 4444'e bakın |

Notlar:
- Radar gözetiminde ICAO mesafe tabanlı ayrım uygular: Heavy→Heavy 4 NM, Heavy→Medium 5 NM, Heavy→Light 6 NM, Medium→Light 5 NM, Super→Heavy 5 NM, Super→Medium 7 NM, Super→Light 8 NM. Projede zaman tabanlı tablo kullanılır; mesafe değerleri bilgi içindir.
- Kasım 2020'den beri ICAO yedi türbülans grubunu (A–G, "eWTS") da tanımlar. Proje varsayılan olarak dört kategoriyi kullanır.
- `Runway.minSeparationTime` tek bir değerdir. Çift bazlı ayrım için uçak tipine `wakeCategory` bilgisi eklenmesi gerekir; bu bir açık noktadır (bölüm 7). Veri yoksa yalnızca `minSeparationTime` uygulanır.

## 6. Yarışma Kuralları

| Kimlik | Kural | Durum |
| --- | --- | --- |
| `COMP-01` | Yarışma girdisi değiştirilmez (`ARCH-04` ile aynı) | Kesin |
| `COMP-02` | Çalışma süresi sınırı (`timeLimitMillis` değeri) | Şartname bekleniyor |
| `COMP-03` | Serbest olan operatörler (`enabledOperators`) | Şartname bekleniyor |
| `COMP-04` | Hedef: bağlantı kalitesini ve rekabetçi O&D sayısını artırmak; sayısal tanım ve puan formülü | Şartname bekleniyor |
| `COMP-05` | Çıktı dosyası biçimi | Şartname bekleniyor |
| `COMP-06` | Girdi dosyası biçimi ve zaman biçimi | Şartname bekleniyor |
| `COMP-07` | İzin verilen dil, harici kütüphane ve model dosyası kullanımı | Şartname bekleniyor |
| `COMP-08` | Kaydırma sınırlarının değerleri (`maxEarlyShift`, `maxDelayShift`) | Girdi verisi ve şartname bekleniyor |

## 7. Kapsam Dışı ve Açık Noktalar

Kapsam dışı (veri setinde yoksa modellenmez): mürettebat süreleri, yakıt, seyir trafik akışı, slot ve gürültü kısıtları, terminal kapasitesi, yer hizmeti kaynakları.

**Açık noktalar:**

1. Uçak tipine `wakeCategory` alanı eklensin mi? (`CON-02`, `LIM-05`)
2. `DATA-03` çok günlü veri için nasıl genişleyecek?
3. `COMP` kuralları şartname sayfaları geldikçe doldurulacak.

## 8. İzlenebilirlik

Kimlik kodları şu yerlerde kullanılır:

- **Kod:** `ValidationIssue` içine `ruleId` alanı ve `ConstraintValidator` arayüzüne `getRuleId()` metodu eklenecek (`01-variables-and-classes.md` güncellemesi bekliyor). Böylece raporda hangi kuralın ihlal edildiği kodla görünür.
- **Test:** Test adları kuralın kimliğiyle başlar (örnek: `CON01_overlappingRunwayUse_isRejected`).
- **PR ve commit:** Açıklamada ilgili kimlik anılır (örnek: `feat(constraint): CON-05 eklendi`).
- **Ayar anahtarları:** Bölüm 4'teki "Ayar anahtarı" sütunu `OptimizationConfig` alanlarıyla birebir eşleşir.
- **Yeni kural:** Bu dosyaya yeni kimlikle satır eklenir; kural, uygulayan sınıf ve test aynı PR'da gelir.

## 9. Kaynaklar

- ICAO Doc 4444, PANS-ATM (Değişiklik 9, 2020): yan akıntı ayrım değerleri. Özet erişimi: SKYbrary "Mitigation of Wake Turbulence Hazard" ve "RECAT - Wake Turbulence Re-categorisation".
- ICAO Annex 14: havaalanı referans kodu.
- IATA asgari bağlantı süresi (MCT) uygulaması: havalimanı yayınına göre.
