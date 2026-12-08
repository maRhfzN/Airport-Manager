# Değişkenler, Sınıflar ve Metotlar

Bu dosya projedeki paketleri, sınıfları, alanları ve metotları açıklamalarıyla listeler. İşlemlerin sırası için [02-algorithm-plan.md](02-algorithm-plan.md), dal yapısı için [03-branch-strategy.md](03-branch-strategy.md) dosyasına bakın. Bu bir tasarım taslağıdır; adlar geliştirme ilerledikçe kesinleşir.

## 1. Paket ve Dosya Yapısı

```
airport/
  enums/          ExecutionMode, OperatorType, FlightType,
                  IssueSeverity, AcceptanceRule, OccupancyType
  util/           TimeUtil
  model/          AircraftType, Aircraft, Gate, Runway, Taxiway,
                  FlightLeg, Assignment, OccupancyInterval
  data/           AirportDataCenter, ResourceTimeline, OccupancyCalculator,
                  PlanChangeJournal, ChangeRecord
  service/        DataValidationService, ValidationReport, ValidationIssue,
                  FlightComparators, GreedyAssignmentService, InitialPlanResult,
                  SolutionChecker
  service/constraint/
                  ConstraintValidator (arayüz), GateConflictConstraint,
                  RunwayConflictConstraint, TailRotationConstraint,
                  GateCompatibilityConstraint, GateBufferConstraint,
                  MaintenanceConstraint, ShiftLimitConstraint
  optimization/   OptimizationConfig, OptimizationEngine, OptimizationResult,
                  OptimizationState, CostFunction (arayüz), WeightedCostFunction,
                  NeighborhoodOperator (arayüz), MoveResult,
                  TimeShiftOperator, TailSwapOperator,
                  GateSwapOperator, FlightInsertOperator
  optimization/policy/
                  OperatorSelectionPolicy (arayüz), UniformRandomPolicy,
                  AdaptiveWeightPolicy
  io/             GeneratorConfig, SyntheticDataGenerator, CompetitionAdapter,
                  ResultWriter, ConfigFactory
  Main.java
analytics/        kpi_report.py, compare_runs.py
```

Her paketin görevi ve bağımlılık yönü (bir paket yalnızca tabloda yazan paketleri kullanabilir):

| Paket | Görevi | Bağımlılığı |
| --- | --- | --- |
| `enums` | Sabit değer kümeleri: çalışma modu, operatör türü, durumlar | Hiçbir pakete bağlı değil |
| `util` | Zaman dönüşümü gibi küçük yardımcılar | `enums` |
| `model` | Havaalanı varlıkları: uçak tipi, kapı, pist, sefer, atama. Yalnızca alan ve erişimci içerir | `enums`, `util` |
| `data` | Veri merkezi: modelleri tutan depo, kaynak doluluk çizelgeleri, değişiklik günlüğü | `model` |
| `service` | Doğrulama, ilk plan (açgözlü atama), çözüm denetimi | `model`, `data` |
| `service/constraint` | Havacılık kısıtlarını tek tek kontrol eden sınıflar | `model`, `data` |
| `optimization` | Maliyet hesabı, hamle operatörleri, ana optimizasyon döngüsü | `model`, `data`, `service` |
| `optimization/policy` | Hangi operatörün seçileceğini belirleyen stratejiler (yapay zekâ kancası) | `optimization` |
| `io` | Veri üretimi, yarışma dosyası okuma ve yazma, ayar önayarları | Çekirdeğin tamamı |
| `Main.java` | Giriş noktası: mod seçimi, uçtan uca akış. `System.out` yalnızca burada kullanılır | Hepsi |
| `analytics` | KPI raporu ve çalıştırma karşılaştırması (Python). Çıkarılabilir | Çıktı dosyalarını okur |

## 2. Sınıflar, Alanlar ve Metotlar (taslak)

Model sınıflarında yalnızca alanlar ve erişimciler bulunur. Adlandırma: sınıf UpperCamelCase, alan/metot camelCase, sabit UPPER_SNAKE_CASE. Bütün adlar İngilizcedir.

### 2.1 enums ve util

| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `ExecutionMode` | Enum | Programın çalışma biçimi |
| `DIGITAL_TWIN_MODE` | Değer | Sentetik veri üretir, sahayı simüle eder (GitHub vitrini) |
| `COMPETITION_MODE` | Değer | Yarışma verisini okur, optimize eder, sonuç dosyası üretir |
| `OperatorType` | Enum | Optimizasyondaki hamle türleri; liste şartnameye göre budanır |
| `TIME_SHIFT` | Değer | Bir seferin saatini izinli sınırlar içinde kaydırır |
| `TAIL_SWAP` | Değer | İki seferin uçaklarını (kuyruk numarası) takas eder |
| `GATE_SWAP` | Değer | İki seferin kapısını takas eder ya da seferi boş kapıya taşır |
| `FLIGHT_INSERT` | Değer | Atanamayan bir seferi plana yerleştirir |
| `FlightType` | Enum | `ARRIVAL` (iniş) ve `DEPARTURE` (kalkış); bir sefer yalnızca birini içerir |
| `IssueSeverity` | Enum | `WARNING` (devam edilebilir) ve `ERROR` (plan veya veri geçersiz) |
| `AcceptanceRule` | Enum | `STRICT_IMPROVEMENT` yalnızca iyileştiren hamleyi kabul eder; `SIMULATED_ANNEALING` kötüleştireni de azalan olasılıkla kabul eder |
| `OccupancyType` | Enum | Doluluk aralığının türü: `FLIGHT` (sefer) veya `BLOCK` (gün içi arıza gibi engelleme) |
| `TimeUtil` | Sınıf | Dakika ve saat metni dönüşümleri; tüm zaman değerleri gün başından itibaren tamsayı dakikadır |
| `MINUTES_PER_DAY` | Sabit | Bir günün dakikası (1440) |
| `MINUTES_PER_TICK` | Sabit | Bir tick'in dakikası (1) |
| `minutesToClockString(minutes)` | Metot | Dakikayı "SS:dd" biçimli metne çevirir (çıktı ve ekran için) |
| `clockStringToMinutes(text)` | Metot | "SS:dd" metnini gün başından itibaren dakikaya çevirir (girdi okurken) |
| `minuteToTick(minute)` | Metot | Dakikayı tick numarasına çevirir |
| `tickToMinute(tick)` | Metot | Tick numarasını dakikaya çevirir |

### 2.2 model

| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `AircraftType` | Sınıf | Uçak tipinin sabit özellikleri (tamamlandı) |
| `typeCode` | Alan | Tip kodu; tipi tanımlayan anahtar |
| `modelName` | Alan | Okunabilir model adı |
| `defaultMinTat` | Alan | Bu tipin varsayılan asgari yerde bekleme (turnaround) süresi, dakika |
| `passengerCapacity` | Alan | Azami yolcu kapasitesi |
| `Aircraft` | Sınıf | Fiziksel bir uçak |
| `tailNumber` | Alan | Uçağın tekil kimliği (kuyruk numarası) |
| `typeCode` | Alan | Uçağın tipi; `AircraftType`'a işaret eder |
| `isUnderMaintenance` | Alan | Girdideki kalıcı bakım durumu; true ise bu uçağa sefer atanamaz. Gün içi arızalar bu alanla değil engelleme aralığıyla modellenir |
| `Gate` | Sınıf | Uçağın yolcu indirip bindirdiği kapı |
| `gateId` | Alan | Kapının kimliği |
| `isRemoteStand` | Alan | Uzak park pozisyonu mu (yolcu köprüsü yok) |
| `compatibleTypeCodes` | Alan | Kapının kabul ettiği uçak tipleri |
| `gateBufferTime` | Alan | İki uçak arasında bırakılması gereken tampon süre, dakika |
| `taxiwayId` | Alan | Kapıya hizmet eden taksi yolu; taksi süresi buradan bulunur |
| `isUnderMaintenance` | Alan | Girdideki kalıcı bakım durumu (kapı bakımdaysa true); gün içi arızalar engelleme aralığıyla modellenir |
| `isCompatibleWith(typeCode)` | Metot | Bu tipin kapıya uyup uymadığını söyler (Faz 1'de yazılır) |
| `isAvailable()` | Metot | Kapı kullanıma açık mı, yani bakımda değil mi (Faz 1'de yazılır) |
| `Runway` | Sınıf | Pist |
| `runwayId` | Alan | Pistin kimliği |
| `runwayOccupancyTime` | Alan | Bir iniş veya kalkışın pisti meşgul ettiği süre, dakika |
| `minSeparationTime` | Alan | Ardışık iki işlem arasındaki asgari süre, dakika |
| `isUnderMaintenance` | Alan | Girdideki kalıcı bakım durumu (pist kapalıysa true); gün içi arızalar engelleme aralığıyla modellenir |
| `isAvailable()` | Metot | Pist kullanıma açık mı (Faz 1'de yazılır) |
| `Taxiway` | Sınıf | Taksi yolu; graf yok, yalnızca süre bilinir |
| `taxiwayId` | Alan | Taksi yolunun kimliği |
| `taxiTime` | Alan | Yolun süresi, dakika |
| `isUnderMaintenance` | Alan | Girdideki kalıcı bakım durumu (taksi yolu kapalıysa true); gün içi arızalar engelleme aralığıyla modellenir |
| `FlightLeg` | Sınıf | Girdi seferi; tüm alanları final, yani hiçbir zaman değişmez |
| `flightId` | Alan | Seferin tekil kimliği |
| `flightType` | Alan | İniş mi kalkış mı |
| `scheduledTime` | Alan | Girdideki planlanan saat (gün başından itibaren dakika) |
| `passengerCount` | Alan | Seferdeki yolcu sayısı |
| `requiredTypeCode` | Alan | Seferin gerektirdiği uçak tipi |
| `originalTailNumber` | Alan | Girdide seferin ilk uçağı |
| `maxEarlyShift` | Alan | Seferin en fazla ne kadar erkene alınabileceği, dakika |
| `maxDelayShift` | Alan | Seferin en fazla ne kadar geciktirilebileceği, dakika |
| `otherAirportCode` | Alan | Seferin diğer ucundaki havalimanı (kalkış yeri ya da varış yeri) |
| `Assignment` | Sınıf | Bir sefer için verilen karar; optimizasyonun değiştirdiği tek model |
| `flightId` | Alan | Kararın ait olduğu sefer |
| `assignedGateId` | Alan | Atanan kapı |
| `assignedRunwayId` | Alan | Atanan pist |
| `assignedTailNumber` | Alan | Atanan uçak |
| `shiftMinutes` | Alan | Kaydırma miktarı, dakika (0 = değişmedi); planlanan saat `scheduledTime + shiftMinutes` olarak türetilir, sınırlar `maxEarlyShift` ve `maxDelayShift` |
| `copy()` | Metot | Atamanın yedeğini üretir; değişiklik günlüğü bunu kullanır |
| `isFullyAssigned()` | Metot | Kapı, pist ve uçak atanmış mı |
| `OccupancyInterval` | Sınıf | Bir kaynağın dolu olduğu zaman aralığı (başlangıç dahil, bitiş hariç) |
| `startTime` | Alan | Aralığın başlangıcı |
| `endTime` | Alan | Aralığın bitişi |
| `flightId` | Alan | Aralığı dolduran sefer (`BLOCK` aralığında boş) |
| `intervalType` | Alan | Aralığın türü (`OccupancyType`) |

### 2.3 data

| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `AirportDataCenter` | Sınıf | Veri merkezi: tüm modelleri, seferleri ve planı tutan depo. Mantık içermez, yalnızca saklar ve erişim verir |
| `aircraftTypesByCode` | Alan (katalog) | Uçak tiplerini tip koduyla bulmak için harita |
| `aircraftByTail` | Alan (katalog) | Uçakları kuyruk numarasıyla bulmak için harita |
| `gatesById` | Alan (katalog) | Kapıları kimlikle bulmak için harita |
| `runwaysById` | Alan (katalog) | Pistleri kimlikle bulmak için harita |
| `taxiwaysById` | Alan (katalog) | Taksi yollarını kimlikle bulmak için harita |
| `flightsById` | Alan (girdi) | Seferleri kimlikle bulmak için harita |
| `flightIdsInOrder` | Alan (girdi) | Sefer kimliklerinin saate göre sıralı listesi |
| `assignmentsByFlightId` | Alan (plan) | Her seferin güncel kararı |
| `gateTimelines` | Alan (plan) | Her kapının doluluk çizelgesi |
| `runwayTimelines` | Alan (plan) | Her pistin doluluk çizelgesi |
| `tailTimelines` | Alan (plan) | Her uçağın sefer çizelgesi |
| `journal` | Alan (plan) | Geri alma için tutulan değişiklik günlüğü |
| `addAircraftType`, `addAircraft`, `addGate`, `addRunway`, `addTaxiway`, `addFlight` | Metot | Katalog ve girdi kayıtlarını depoya ekler (yükleme sırasında bir kez çağrılır) |
| `getGate(gateId)`, `getRunway(runwayId)`, `getTaxiway(taxiwayId)`, `getAircraftType(typeCode)`, `getAircraft(tailNumber)`, `getFlight(flightId)` | Metot | Kimlikle tek kayıt döndürür |
| `getAllFlights()`, `getAllGates()`, `getAllRunways()` | Metot | Tüm kayıtların listesini döndürür |
| `getGateCount()`, `getRunwayCount()`, `getFlightCount()` | Metot | Kayıt sayılarını döndürür (listeden türetilir, ayrı alan yok) |
| `getAssignment(flightId)` | Metot | Seferin güncel kararını döndürür |
| `applyAssignment(newAssignment)` | Metot | Yeni kararı uygular: eski aralıkları çizelgelerden çıkarır, yenilerini ekler, günlüğe yazar |
| `clearAssignment(flightId)` | Metot | Seferin atamasını ve doluluk kayıtlarını siler |
| `getGateTimeline(gateId)`, `getRunwayTimeline(runwayId)`, `getTailTimeline(tailNumber)` | Metot | İlgili kaynağın doluluk çizelgesini verir |
| `takeSnapshot()` | Metot | Günlüğün o anki boyutunu işaret (marker) olarak döndürür |
| `rollbackTo(marker)` | Metot | Marker'dan sonraki tüm değişiklikleri sondan başa geri alır; maliyet yalnızca değişen kayıt sayısı kadardır |
| `commitSnapshot(marker)` | Metot | Değişiklikleri kalıcılaştırır, günlüğü marker'a kadar temizler |
| `exportAssignments()` | Metot | Tüm kararların bağımsız kopyasını verir (en iyi planı saklamak için) |
| `importAssignments(assignments)` | Metot | Saklanan kararları plana geri yükler |
| `ResourceTimeline` | Sınıf | Tek bir kaynağın (kapı, pist, uçak) doluluk çizelgesi |
| `resourceId` | Alan | Çizelgenin ait olduğu kaynak |
| `intervals` | Alan | Başlangıca göre sıralı, birbirini kesmeyen aralıklar |
| `isFree(startTime, endTime)` | Metot | Aralık boş mu; ikili arama ile yalnızca iki komşuya bakar |
| `addInterval(interval)` | Metot | Aralığı (sefer ya da engelleme) sıralı yerine ekler |
| `removeByFlightId(flightId)` | Metot | Bir seferin aralığını çıkarır |
| `OccupancyCalculator` | Sınıf | Bir seferin kaynağı ne zaman ve ne kadar meşgul edeceğini hesaplayan saf hesap sınıfı |
| `gateInterval(flight, assignment, gate)` | Metot | Kapı doluluk aralığı (tampon dahil) |
| `runwayInterval(flight, assignment, runway)` | Metot | Pist doluluk aralığı (işgal süresi dahil) |
| `tailInterval(flight, assignment, aircraftType)` | Metot | Uçağın bu seferdeki meşguliyeti (asgari yerde bekleme dahil) |
| `ChangeRecord` | Sınıf | Tek bir değişikliğin geri alma kaydı |
| `flightId` | Alan | Değişen sefer |
| `previousAssignment` | Alan | Değişiklikten önceki karar; ilk atamaysa boş |
| `PlanChangeJournal` | Sınıf | Değişiklik kayıtlarının yığını |
| `records` | Alan | Kayıt listesi; sonuncusu en son değişiklik |
| `append(record)` | Metot | Kayıt ekler |
| `size()` | Metot | Kayıt sayısı (marker olarak kullanılır) |
| `popLast()` | Metot | Son kaydı çıkarıp döndürür |

### 2.4 service

| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `DataValidationService` | Sınıf | Girdi verisini temel seviyede denetler; yarışma modunda yalnızca raporlar, düzeltmez |
| `validateAll(dataCenter)` | Metot | Tüm denetimleri çalıştırıp tek bir rapor döndürür |
| `validateUniqueIds` | Metot | Kapı, pist, sefer ve uçak kimliklerinin tekrarlanmadığını kontrol eder |
| `validateReferences` | Metot | Bir kaydın işaret ettiği kayıt var mı (sefer tipi, kapının taksi yolu gibi) |
| `validateTimes` | Metot | Saatler geçerli aralıkta mı, kaydırma sınırları mantıklı mı |
| `validateCapacities` | Metot | Yolcu sayısı ve kapasite değerleri tutarlı mı |
| `ValidationReport` | Sınıf | Denetim sonucu |
| `issues` | Alan | Bulunan sorunların listesi |
| `addIssue(issue)` | Metot | Sorun ekler |
| `hasErrors()` | Metot | Durduran (ERROR) bir sorun var mı |
| `getIssues()` | Metot | Tüm sorunları verir |
| `ValidationIssue` | Sınıf | Tek bir sorun |
| `severity` | Alan | Önem derecesi (`IssueSeverity`) |
| `entityId` | Alan | Sorunlu kaydın kimliği |
| `message` | Alan | Sorunun açıklaması |
| `FlightComparators` | Sınıf | Açgözlü atamada seferlerin işlenme sırasını belirleyen karşılaştırıcılar; sıra dışarıdan seçilir |
| `byScheduledTime()` | Metot | Planlanan saate göre (kronolojik) |
| `byPassengerCountDescending()` | Metot | Yolcu sayısı çoktan aza |
| `byFlexibilityAscending()` | Metot | Esnekliği (kaydırma payı) az olandan çok olana |
| `GreedyAssignmentService` | Sınıf | İlk geçerli planı kurar |
| `buildInitialPlan(dataCenter, comparator, config)` | Metot | Seferleri sıralayıp her birine uygun pist, kapı ve uçak atar |
| `findGateFor(flight, candidateTime, dataCenter)` | Metot | Uyumlu, bakımda olmayan, o saatte boş kapı bulur |
| `findRunwayFor(flight, candidateTime, dataCenter)` | Metot | O saatte boş ve açık pist bulur |
| `findTailFor(flight, candidateTime, dataCenter)` | Metot | Önce asıl uçağı dener, doluysa uyumlu başka uçak bulur |
| `InitialPlanResult` | Sınıf | İlk plan sonucu |
| `assignedCount` | Alan | Atanan sefer sayısı |
| `unassignedFlightIds` | Alan | Atanamayan seferler; `FLIGHT_INSERT` operatörü bunları dener |
| `ConstraintValidator` | Arayüz | Bir kısıtın sözleşmesi; yeni kısıt eklemek için bunu uygulamak yeterlidir |
| `getName()` | Metot | Kısıt adı (raporlarda görünür) |
| `validate(dataCenter)` | Metot | Tüm planı kontrol eder (denetim için) |
| `validateFlight(flightId, dataCenter)` | Metot | Yalnızca ilgili seferi kontrol eder; optimizasyon döngüsünde hız için |
| `GateConflictConstraint` | Kısıt | Aynı kapıda zaman çakışması olmasın |
| `RunwayConflictConstraint` | Kısıt | Pistte çakışma ve ayrım süresi ihlali olmasın |
| `TailRotationConstraint` | Kısıt | Aynı uçağın iki seferi arasında tipin asgari yerde bekleme süresi korunsun |
| `GateCompatibilityConstraint` | Kısıt | Uçak tipi kapıya uysun (`enforceStrictCapacity` ile kapatılabilir) |
| `GateBufferConstraint` | Kısıt | Kapı tampon süresi korunsun (`enforceGateBuffer`) |
| `MaintenanceConstraint` | Kısıt | Bakımdaki kaynak kullanılmasın (`enableMaintenanceCheck`) |
| `ShiftLimitConstraint` | Kısıt | Kaydırma izinli sınırları aşmasın |
| `SolutionChecker` | Sınıf | Optimizasyondan bağımsız son denetçi; sonuç yazılmadan önce çalışır |
| `checkSolution(dataCenter, constraints)` | Metot | Tüm kısıtları baştan çalıştırıp rapor döndürür |
| `isFeasible(dataCenter, constraints)` | Metot | Plan geçerli mi (hata yok mu) |

### 2.5 optimization

| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `OptimizationConfig` | Sınıf | Optimizasyonun tüm ayarları; çözücü modu bilmez, farkları buradan okur |
| `weightDelay`, `weightShift`, `weightConnectionLoss`, `weightResourceChange` | Alan | Maliyetin bileşenlerinin ağırlıkları (adlar şartnamedeki hedefe göre yeniden adlandırılacak) |
| `unassignedPenalty` | Alan | Atanamayan her sefer için maliyet cezası |
| `seed` | Alan | Rastgele sayı üretecinin tohumu; aynı tohum aynı sonucu verir |
| `timeLimitMillis` | Alan | Çalışma süresi sınırı |
| `maxIterations` | Alan | Azami hamle denemesi sayısı |
| `enabledOperators` | Alan | Kullanılacak operatörler; şartnamenin izin vermediği kapatılır |
| `acceptanceRule` | Alan | Hamle kabul kuralı (`AcceptanceRule`) |
| `initialTemperature` | Alan | Benzetimli tavlamada başlangıç sıcaklığı |
| `coolingRate` | Alan | Her iterasyonda sıcaklığın düşme oranı |
| `enforceStrictCapacity` | Alan | Yolcu ve kapasite uyumu kuralı açık mı |
| `enforceGateBuffer` | Alan | Kapı tampon süresi kuralı açık mı |
| `allowRemoteStand` | Alan | Uzak park pozisyonları kullanılabilir mi |
| `enableMaintenanceCheck` | Alan | Bakım kontrolü açık mı |
| `constraints` | Alan | Çalışacak `ConstraintValidator` listesi |
| `operatorSelectionPolicy` | Alan | Operatör seçim stratejisi |
| `costFunction` | Alan | Kullanılacak maliyet hesaplayıcı (`CostFunction`); varsayılan `WeightedCostFunction` |
| `OptimizationEngine` | Sınıf | Ana optimizasyon döngüsü; simülasyonu ve konsolu bilmez |
| `optimize(dataCenter, config)` | Metot | İlk plandan başlayıp en iyi planı arar, sonuç döndürür (adımlar: `02-algorithm-plan.md`, Modül 5) |
| `shouldStop(startMillis, iteration, config)` | Metot | Süre veya iterasyon sınırı doldu mu |
| `isAccepted(deltaCost, temperature, config, random)` | Metot | Hamleyi kabul kuralına göre kabul eder ya da reddeder |
| `OptimizationResult` | Sınıf | Çalışmanın özeti |
| `initialCost` | Alan | Başlangıç planının maliyeti |
| `bestCost` | Alan | Bulunan en iyi maliyet |
| `iterationCount` | Alan | Yapılan deneme sayısı |
| `acceptedMoveCount` | Alan | Kabul edilen hamle sayısı |
| `elapsedMillis` | Alan | Geçen süre |
| `bestAssignments` | Alan | En iyi planın atama kopyası |
| `OptimizationState` | Sınıf | Döngünün anlık durumu; politikalar kararını bundan verir |
| `iteration` | Alan | Kaçıncı deneme |
| `temperature` | Alan | Güncel sıcaklık |
| `currentCost` | Alan | Şu anki planın maliyeti |
| `bestCost` | Alan | Şimdiye kadarki en iyi maliyet |
| `CostFunction` | Arayüz | Planın ne kadar iyi olduğunu sayıya çevirir (düşük iyi); hedef değişince motor değil bu uygulama değişir |
| `calculateTotalCost(dataCenter)` | Metot | Tüm planın maliyeti |
| `calculateFlightCost(flightId, assignment, dataCenter)` | Metot | Tek seferin verilen atamayla maliyeti; fark hesabında eski ve yeni atamayla çağrılır |
| `WeightedCostFunction` | Sınıf | `CostFunction`'ın varsayılan uygulaması; bileşenlerin ağırlıklı toplamı |
| `calculateDelayCost`, `calculateShiftCost`, `calculateConnectionCost`, `calculateResourceChangeCost` | Metot | `WeightedCostFunction` bileşenleri: gecikme, kaydırma, kaybedilen bağlantı, kaynak değişimi |
| `NeighborhoodOperator` | Arayüz | Planı küçük bir hamleyle değiştiren operatörün sözleşmesi |
| `getType()` | Metot | Operatörün türü (`OperatorType`) |
| `tryApply(dataCenter, random)` | Metot | Hamleyi dener ve uygular; sonucu `MoveResult` olarak döndürür |
| `MoveResult` | Sınıf | Hamle sonucu |
| `wasApplied` | Alan | Hamle uygulanabildi mi |
| `changedFlightIds` | Alan | Değişen seferler; kısıt kontrolü ve fark hesabı yalnızca bunlara bakar |
| `TimeShiftOperator`, `TailSwapOperator`, `GateSwapOperator`, `FlightInsertOperator` | Sınıf | Dört hamle türünün uygulamaları (mantıkları: `02-algorithm-plan.md`, Modül 5) |
| `OperatorSelectionPolicy` | Arayüz | Hangi operatörün seçileceğini belirler |
| `selectOperator(state)` | Metot | Mevcut duruma bakıp operatör seçer |
| `reportOutcome(operatorType, deltaCost, wasAccepted)` | Metot | Hamlenin sonucunu politikaya bildirir; öğrenme buradan olur |
| `UniformRandomPolicy` | Sınıf | Varsayılan: operatörleri eşit olasılıkla seçer |
| `AdaptiveWeightPolicy` | Sınıf | Başarılı operatörün seçilme ağırlığını artırır (yapay zekâ 1) |

### 2.6 io ve Main

| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `GeneratorConfig` | Sınıf | Sentetik veri üretiminin ayarları |
| `seed` | Alan | Aynı tohum aynı veriyi üretir |
| `flightCount` | Alan | Üretilecek sefer sayısı |
| `gateCount`, `runwayCount`, `taxiwayCount` | Alan | Üretilecek kapı, pist ve taksi yolu sayısı |
| `peakHourCount` | Alan | Yoğun saat dilimi sayısı (seferler bu saatlerde kümelenir) |
| `SyntheticDataGenerator` | Sınıf | Rastgele ama geçerli aralıklarda senaryo üretir; bu yüzden doğrulama temel seviyede yeterlidir |
| `generate(generatorConfig, dataCenter)` | Metot | Tüm üretim adımlarını sırayla çalıştırıp veri merkezini doldurur |
| `generateAircraftTypes`, `generateAircraft`, `generateTaxiways`, `generateGates`, `generateRunways` | Metot | Katalog kayıtlarını üretir |
| `generateFlights` | Metot | Seferleri, yoğun saatlere kümelenmiş saatlerle üretir |
| `CompetitionAdapter` | Sınıf | Yarışma verisini veri merkezine bağlar (yalnızca okur, değiştirmez) |
| `loadInto(dataCenter, inputPath)` | Metot | Girdi dosyalarını okuyup veri merkezine yükler |
| `parseFlightRow(row)` | Metot | Bir satırı `FlightLeg`'e çevirir |
| `parseTimeText(text)` | Metot | Yarışma zaman biçimini gün başından itibaren dakikaya çevirir (zaman dönüşümü yalnızca burada yapılır) |
| `ResultWriter` | Sınıf | Yarışma çıktı dosyasını yazar |
| `writeResult(dataCenter, outputPath)` | Metot | Planı yarışmanın istediği biçimde dosyaya yazar |
| `ConfigFactory` | Sınıf | Hazır ayar önayarları |
| `forCompetition()` | Metot | Yarışma modu ayarlarını döndürür (katı kurallar, süre sınırı) |
| `forDigitalTwin()` | Metot | Dijital ikiz modu ayarlarını döndürür |
| `Main` | Sınıf | Giriş noktası; konsola yazan tek sınıf |
| `main(args)` | Metot | Programı başlatır |
| `selectMode(args)` | Metot | Komut satırı parametresinden `ExecutionMode` seçer |
| `runCompetitionMode()` | Metot | Yükle, doğrula, ilk plan, optimize et, denetle, yaz akışını çalıştırır |
| `runDigitalTwinMode()` | Metot | Üret, doğrula, planla, optimize et, simüle et akışını çalıştırır |
| `printSummary(result)` | Metot | Sonucu konsola yazar |

### 2.7 Python

| Dosya | Klasör | Açıklama |
| --- | --- | --- |
| `kpi_report.py` | `analytics/` | Gecikme, kaydırma ve maliyet gibi göstergeleri tabloya döker |
| `compare_runs.py` | `analytics/` | Farklı çalıştırmaları ve politikaları karşılaştırır |

Yarışma sonrası modüllerin sınıfları [BACKLOG.md](BACKLOG.md) dosyasındadır; kodlama başlamadan önce yeniden değerlendirilir.
