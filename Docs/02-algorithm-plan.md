# Algoritma Planı: Modüller ve Çalışma Sırası

Bu dosya projenin hangi işlemi hangi sırayla yaptığını modül modül anlatır. Sınıf, alan ve metot adları için [01-variables-and-classes.md](01-variables-and-classes.md), dal yapısı için [03-branch-strategy.md](03-branch-strategy.md) dosyasına bakın. Dosyada kod yoktur; yalnızca adımlar vardır.

## 1. Genel Akış

```mermaid
flowchart TD
    M0["0. Başlatma"] --> M1["1. Veri hazırlama"]
    M1 --> M2["2. Doğrulama"]
    M2 --> M4["4. İlk plan"]
    M4 --> M5["5. Optimizasyon"]
    M6["6. Yapay zekâ (operatör seçimi)"] -.-> M5
    M5 --> M7["7. Denetim ve çıktı"]
```

Düz oklar yarışma çekirdeğinin akışıdır; kesikli ok takılabilir yapay zekâ parçasıdır. Yarışma sonrası modüller [BACKLOG.md](BACKLOG.md) dosyasındadır. Modül 3 (veri merkezi) hiçbir adımın öncesinde ya da sonrasında değildir; bütün modüllerin ortak deposudur.

| Modül | Paket | Kapsam |
| --- | --- | --- |
| 0. Başlatma | `Main`, `io` | Yarışma çekirdeği |
| 1. Veri hazırlama | `io` | Yarışma çekirdeği |
| 2. Doğrulama | `service` | Yarışma çekirdeği |
| 3. Veri merkezi | `data` | Yarışma çekirdeği |
| 4. İlk plan | `service` | Yarışma çekirdeği |
| 5. Optimizasyon | `optimization` | Yarışma çekirdeği |
| 6. Yapay zekâ (operatör seçimi) | `optimization/policy` | Yarışma çekirdeği (takılabilir) |
| 7. Denetim ve çıktı | `service`, `io` | Yarışma çekirdeği |

## 2. Modüller

### Modül 0: Başlatma

**Paket:** `Main`, `ConfigFactory` · **Girdi:** komut satırı parametreleri · **Çıktı:** seçilmiş mod, ayar nesnesi, boş veri merkezi

1. `selectMode(args)` ile `ExecutionMode` seçilir (DIGITAL_TWIN_MODE veya COMPETITION_MODE).
2. `ConfigFactory.forCompetition()` ya da `forDigitalTwin()` ile `OptimizationConfig` alınır.
3. `seed` değeri belirlenir; üretici ve optimizasyon aynı tohumu kullanır.
4. `AirportDataCenter` oluşturulur ve servislere constructor ile verilir (statik singleton yok).

### Modül 1: Veri hazırlama

**Paket:** `io` · **Girdi:** üretici ayarları veya yarışma dosyaları · **Çıktı:** dolu veri merkezi (katalog ve girdi bölümleri)

Dijital ikiz modu:

1. `GeneratorConfig` hazırlanır (seed, sefer, kapı, pist, taksi yolu sayıları, yoğun saat sayısı).
2. `SyntheticDataGenerator.generate` sırayla uçak tiplerini, uçakları, taksi yollarını, kapıları ve pistleri üretir (katalog).
3. Seferler yoğun saatlere kümelenmiş saatlerle üretilir.
4. Her kayıt `add*` metotlarıyla veri merkezine eklenir. Değerler geçerli aralıklarda üretildiği için doğrulama temel seviyede yeterlidir.

Yarışma modu:

1. `CompetitionAdapter.loadInto` girdi dosyalarını okur.
2. Her satır `parseFlightRow` ile `FlightLeg`'e çevrilir; zaman metinleri `parseTimeText` ile gün başından itibaren tamsayı dakikaya dönüştürülür. Zaman dönüşümü yalnızca bu adımda yapılır.
3. Önce katalog, sonra girdi (seferler) veri merkezine yüklenir.
4. Girdi alanları finaldir; yükleme sonrası hiçbir adım girdiyi değiştirmez.

**Bitti ölçütü:** Aynı seed aynı veriyi üretiyor; yarışma dosyası eksiksiz yükleniyor.

### Modül 2: Doğrulama

**Paket:** `service` · **Girdi:** dolu veri merkezi · **Çıktı:** `ValidationReport`

1. `validateUniqueIds`: kapı, pist, sefer ve uçak kimlikleri tekil mi.
2. `validateReferences`: bir kaydın işaret ettiği kayıt var mı (sefer tipi, kapının taksi yolu).
3. `validateTimes`: saatler geçerli aralıkta mı, kaydırma sınırları mantıklı mı.
4. `validateCapacities`: yolcu sayısı ve kapasite değerleri tutarlı mı.
5. Rapor `Main`'e döner. Yarışma modunda ERROR varsa akış durur; twin modunda uyarı verilip devam edilir. Yarışma modunda veri düzeltilmez.

### Modül 3: Veri merkezi (ortak altyapı)

**Paket:** `data` · **Rolü:** Tüm modellerin, seferlerin ve planın tek deposu. Mantık içermez.

Veri merkezi üç bölümden oluşur: katalog (uçak tipi, uçak, kapı, pist, taksi yolu), girdi (seferler), plan (atamalar, kaynak çizelgeleri, değişiklik günlüğü). Üç temel mekanizma vardır.

**3.A Kaynak doluluk sorgusu (`ResourceTimeline.isFree`)**

1. Aralıklar başlangıca göre sıralı ve birbirini kesmeyen şekilde tutulur.
2. İkili arama ile `startTime`'dan önceki son aralık ve sonraki ilk aralık bulunur; yalnızca bu iki komşuya bakılır.
3. Önceki aralığın bitişi `startTime`'dan büyükse çakışma vardır.
4. Sonraki aralığın başlangıcı `endTime`'dan küçükse çakışma vardır.
5. İkisi de yoksa kaynak boştur. Tampon süreleri `OccupancyCalculator` tarafından aralığa zaten katılmıştır.

Gün içi arızalar `BLOCK` türünde bir aralık olarak aynı çizelgeye girer; `isFree` bunları da çakışma sayar, ayrı bir arıza kontrolü gerekmez.

**3.B Atama uygulama (`applyAssignment`)**

1. Sefer için eski atama varsa kopyası `ChangeRecord` olarak günlüğe yazılır (günlük yalnızca açık bir snapshot varken kayıt alır).
2. Eski atamanın aralıkları kapı, pist ve uçak çizelgelerinden çıkarılır.
3. Yeni atama için `OccupancyCalculator` aralıkları hesaplar, üç çizelgeye eklenir ve atama kaydedilir.

**3.C Snapshot ve geri alma**

1. `takeSnapshot()` günlüğün o anki boyutunu işaret (marker) olarak döndürür.
2. `rollbackTo(marker)` günlük boyutu marker'a inene kadar son kaydı çıkarır ve içindeki eski atamayı günlüğe yazmadan geri yükler (eski atama boşsa atamayı temizler). Maliyet yalnızca değişen kayıt sayısı kadardır: O(k).
3. `commitSnapshot(marker)` günlüğü marker'a kadar temizler.

**Bitti ölçütü:** Rastgele atamalar ve geri alma sonrası plan birebir eski haline dönüyor.

### Modül 4: İlk plan

**Paket:** `service` · **Girdi:** doğrulanmış veri merkezi, comparator, ayar · **Çıktı:** `InitialPlanResult` (atanan sayısı, atanamayan sefer listesi)

1. Seferler dışarıdan verilen comparator ile sıralanır (kodda sabit sıralama yoktur): kronolojik, yolcu sayısı veya esneklik payı.
2. Her sefer için `candidateTime = scheduledTime` ile başlanır.
3. Uygun pist aranır: bakımda olmayan ve zaman çizelgesi boş olan.
4. Uygun kapı aranır: tip uyumlu, bakımda olmayan, çizelgesi boş olan. Temas kapısı yoksa ve `allowRemoteStand` açıksa uzak park yerleri denenir.
5. Uygun uçak aranır: önce `originalTailNumber`, çizelgesi doluysa uyumlu başka uçak.
6. Üçü de bulunursa `Assignment` oluşturulur ve `applyAssignment` ile kaydedilir.
7. Bulunamazsa `candidateTime` bir tick ilerletilir ve 3. adıma dönülür. `scheduledTime + maxDelayShift` aşılırsa sefer `unassignedFlightIds` listesine eklenir.
8. `InitialPlanResult` döndürülür.

**Bitti ölçütü:** İlk plan `SolutionChecker`'dan geçiyor.

### Modül 5: Optimizasyon

**Paket:** `optimization`, `service/constraint` · **Girdi:** ilk plan, `OptimizationConfig` · **Çıktı:** `OptimizationResult` (en iyi plan, maliyetler, sayaçlar)

Bu modül simülasyonu ve konsolu bilmez; farklar yalnızca `OptimizationConfig` ile gelir.

**5.A Ana döngü (`OptimizationEngine.optimize`)**

1. `config.seed` ile rastgele sayı üreteci kurulur.
2. `CostFunction.calculateTotalCost` ile `currentCost` ve `bestCost` hesaplanır; en iyi atamalar `exportAssignments` ile saklanır.
3. `shouldStop` doğruysa (süre veya iterasyon sınırı) 11. adıma gidilir.
4. `OperatorSelectionPolicy.selectOperator(state)` ile operatör seçilir.
5. `takeSnapshot()` ile marker alınır.
6. `tryApply` çalıştırılır. Uygulanamadıysa hamle reddedilir ve 3. adıma dönülür.
7. Değişen seferler için tüm kısıtların `validateFlight` metodu çalıştırılır. İhlal varsa `rollbackTo(marker)` yapılır ve hamle reddedilir.
8. `deltaCost` hesaplanır: değişen seferlerin yeni maliyeti (güncel atama) eksi eski maliyeti (günlükteki eski atama).
9. `isAccepted` ile karar verilir. Kabulde `commitSnapshot` çağrılır, `currentCost` güncellenir; yeni en iyi ise atamalar saklanır. Redde `rollbackTo(marker)` yapılır.
10. `reportOutcome` ile politika bilgilendirilir, sıcaklık düşürülür, 3. adıma dönülür.
11. En iyi atamalar `importAssignments` ile geri yüklenir ve `OptimizationResult` döndürülür.

**5.B Operatörler**

- **TIME_SHIFT:** Kilitsiz bir sefer seçilir, `-maxEarlyShift` ile `+maxDelayShift` arasında yeni `shiftMinutes` seçilir ve `applyAssignment` ile uygulanır.
- **TAIL_SWAP:** Uyumlu tipte iki seferin uçakları takas edilir. Rotasyon ihlali kısıtlara bırakılır.
- **GATE_SWAP:** Zamanca yakın iki seferin kapıları takas edilir ya da bir sefer uygun boş kapıya taşınır.
- **FLIGHT_INSERT:** Atanamayanlar listesinden bir sefer seçilir; uygun kapı, pist ve zaman bulunup yerleştirilir (şartnamedeki anlamı netleşince kesinleşir).

**5.C Maliyet (`CostFunction`)**

`CostFunction` bir arayüzdür; `OptimizationConfig.costFunction` alanıyla seçilir, varsayılan uygulaması `WeightedCostFunction`'dır. Hedef değişince (örneğin bağlantı odaklı maliyet) motor değişmez, yeni bir uygulama takılır. `WeightedCostFunction` toplam maliyeti bileşenlerin ağırlıklı toplamı olarak hesaplar: gecikme (`shiftMinutes` değerinin pozitif kısmı), kaydırma miktarı, kaybedilen bağlantı, kaynak değişimi, atanamayan sefer cezası. Delta hesabı yalnızca değişen seferlerin eski ve yeni maliyetine bakar; tüm planı taramaz.

**5.D Kısıtlar**

`GateConflictConstraint`, `RunwayConflictConstraint`, `TailRotationConstraint`, `GateCompatibilityConstraint`, `GateBufferConstraint`, `MaintenanceConstraint`, `ShiftLimitConstraint`. Her biri `ConstraintValidator` arayüzünü uygular; şartname farkları `OptimizationConfig` anahtarlarıyla (`enforceStrictCapacity`, `enforceGateBuffer`, `allowRemoteStand`, `enableMaintenanceCheck`) kapatılır ya da yeni bir `ConstraintValidator` bağlanır.

**Bitti ölçütü:** Aynı seed aynı sonucu veriyor, maliyet ilk plandan düşük, `simulation` ve diğer GitHub paketleri silinince proje derleniyor.

### Modül 6: Yapay zekâ (operatör seçimi)

**Paket:** `optimization/policy` · **Rolü:** Optimizasyonun hangi operatörü seçeceğini öğrenen, çıkarılınca çekirdeği bozmayan tek yapay zekâ parçası

**Uyarlanabilir operatör seçimi (`AdaptiveWeightPolicy`)**

1. Başlangıçta her operatörün ağırlığı eşittir.
2. `selectOperator` operatörü ağırlıklarla orantılı olasılıkla seçer.
3. `reportOutcome` hamlenin kabul edilip maliyeti düşürüp düşürmediğini alır; başarıda operatörün ağırlığı artar, başarısızlıkta azalır (hareketli ortalama).
4. Keşif kaybolmasın diye ağırlıklara alt sınır konur. Dış veri, model dosyası ya da Python gerekmez.

**Karşılaştırma deneyi**

1. Aynı seed'ler ve aynı süre sınırıyla `UniformRandomPolicy` ve `AdaptiveWeightPolicy` çalıştırılır.
2. `bestCost`, iterasyon sayısı ve kabul oranı `compare_runs.py` ve `kpi_report.py` ile karşılaştırılır; fayda çıkmazsa bu da raporlanır.

Eğitilmiş model gerektiren parçalar (risk tahmini, modele dayalı politika) yalnızca bu yetersiz kalırsa ve gerekli veri bulunursa değerlendirilir; bkz. [BACKLOG.md](BACKLOG.md).

### Modül 7: Denetim ve çıktı

**Paket:** `service`, `io`, `Main` · **Girdi:** optimizasyon sonucu · **Çıktı:** sonuç dosyası, konsol özeti

1. `SolutionChecker.checkSolution` en iyi planı bütün kısıtlarla baştan kontrol eder (optimizasyondan bağımsız).
2. İhlal varsa son geçerli plana dönülür.
3. `ResultWriter.writeResult` planı yarışmanın istediği biçimde yazar.
4. `Main.printSummary` sonucu konsola yazar (`System.out` yalnızca burada kullanılır).

## 3. Geliştirme Sırası (Fazlar)

Bir faz bitmeden sonrakine geçilmez. Her fazın dalı [03-branch-strategy.md](03-branch-strategy.md) dosyasında.

- [x] **Faz 0, Mevcut durum:** `AircraftType` tamamlandı.
- [ ] **Faz 1, Model ve enums** (Modül 1'in veri tipleri): önce `FlightLeg`, `Assignment`, `OccupancyInterval`, tüm enum'lar, `TimeUtil`. `Gate`, `Runway`, `Taxiway` ve `Aircraft` yarışma veri seti doğrulanınca eklenir (veri setinde kapı ve pist yoksa GitHub modülüne kayar). Bitti: yazılanlar derleniyor; eklendiyse `Gate` ve `Runway` kontrol metotları yazıldı.
- [ ] **Faz 2, Veri merkezi** (Modül 3): `OccupancyCalculator`, `ResourceTimeline`, `ChangeRecord`, `PlanChangeJournal`, `AirportDataCenter`; testler `ResourceTimelineTest`, `DataCenterRollbackTest`.
- [ ] **Faz 3, Veri üretimi ve doğrulama** (Modül 1 ve 2): `GeneratorConfig`, `SyntheticDataGenerator`, `ValidationIssue`, `ValidationReport`, `DataValidationService`.
- [ ] **Faz 4, Kısıtlar ve ilk plan** (Modül 4): `ConstraintValidator` ve 7 kısıt, `FlightComparators`, `GreedyAssignmentService`, `InitialPlanResult`, `SolutionChecker`, `Main` (ilk boru hattı).
- [ ] **Faz 5, Optimizasyon** (Modül 5): `OptimizationConfig`, `CostFunction` (arayüz), `WeightedCostFunction`, `MoveResult`, 4 operatör, `UniformRandomPolicy`, `OptimizationEngine`, `OptimizationResult`.
- [ ] **Faz 6, Yarışma adaptörü ve teslim** (Modül 0, 1, 7; şartname gelince): `CompetitionAdapter`, `ResultWriter`, `ConfigFactory.forCompetition()`, süre sınırı testi, çıktı formatı doğrulaması. Şartname gecikirse Faz 7 öne alınabilir.
- [ ] **Faz 7, Yapay zekâ ve karşılaştırma** (Modül 6): `AdaptiveWeightPolicy`; `UniformRandomPolicy` ile karşılaştırma deneyi; `kpi_report.py`, `compare_runs.py`.
- [ ] **Faz 8 ve sonrası:** simülasyon, senaryo, anlık karar, akıllı optimizasyon ve vitrin işleri yarışma sonrasına ertelendi; bkz. [BACKLOG.md](BACKLOG.md).

## 4. Açık Noktalar

Yarışma şartnamesindeki veri seti, kısıtlar ve çıktı formatı netleşince kesinleşecekler:

1. Hedef fonksiyon ve `OptimizationConfig` ağırlık adları (bağlantı kalitesi, rekabetçi O&D sayısı).
2. Hangi operatörlerin serbest olduğu (özellikle `TAIL_SWAP`, `GATE_SWAP`, `FLIGHT_INSERT`).
3. Bağlantı ve O&D veri modeli (şartname veri setine göre tasarlanacak; `Itinerary`, `OdPair` ve `BANK_SHIFT` seçenekleri ancak o zaman değerlendirilir).
4. Kapı ve pist doluluk aralığının tanımı (`OccupancyCalculator` formülleri).
5. Girdi ve çıktı dosya formatları, zaman formatı.
6. Çalışma süresi sınırı, izin verilen dil ve harici kütüphaneler, model dosyası kullanımının serbest olup olmadığı.
7. Kapı ve uçak tipi uyumluluğunun nasıl tanımlandığı.
8. Veri setinde kapı, pist ve taksi yolu verisi var mı? Yoksa `Gate`, `Runway`, `Taxiway` ve `GreedyAssignmentService` yarışma çekirdeğinden çıkıp GitHub modülüne kayar.
