# Algoritma Planı: Modüller ve Çalışma Sırası

Bu dosya projenin hangi işlemi hangi sırayla yaptığını modül modül anlatır. Sınıf, alan ve metot adları için [01-variables-and-classes.md](01-variables-and-classes.md), dal yapısı için [03-branch-strategy.md](03-branch-strategy.md) dosyasına bakın. Dosyada kod yoktur; yalnızca adımlar vardır.

## 1. Genel Akış

```mermaid
flowchart TD
    M0["0. Başlatma"] --> M1["1. Veri hazırlama"]
    M1 --> M2["2. Doğrulama"]
    M2 --> M4["4. İlk plan"]
    M4 --> M5["5. Optimizasyon"]
    M6["6. Yapay zekâ kancaları"] -.-> M5
    M5 --> M7["7. Denetim ve çıktı"]
    M7 -.-> M8["8. Tick simülasyonu"]
    M9["9. Senaryo"] -.-> M8
    M8 --> M10["10. Anlık karar"]
    M10 -.-> M5
    M11["11. Akıllı optimizasyon"] -.-> M5
```

Düz oklar yarışma çekirdeğinin akışıdır. Kesikli oklar takılabilir parçalardır (yapay zekâ kancaları ve yarışma sonrası GitHub modülleri). Modül 3 (veri merkezi) hiçbir adımın öncesinde ya da sonrasında değildir; bütün modüllerin ortak deposudur.

| Modül | Paket | Kapsam |
| --- | --- | --- |
| 0. Başlatma | `Main`, `io` | Yarışma çekirdeği |
| 1. Veri hazırlama | `io` | Yarışma çekirdeği |
| 2. Doğrulama | `service` | Yarışma çekirdeği |
| 3. Veri merkezi | `data` | Yarışma çekirdeği |
| 4. İlk plan | `service` | Yarışma çekirdeği |
| 5. Optimizasyon | `optimization` | Yarışma çekirdeği |
| 6. Yapay zekâ kancaları | `optimization/policy`, `optimization/risk`, `ai_training` | Yarışma çekirdeği (takılabilir) |
| 7. Denetim ve çıktı | `service`, `io` | Yarışma çekirdeği |
| 8. Tick simülasyonu | `simulation` | GitHub, yarışma sonrası |
| 9. Senaryo | `scenario` | GitHub, yarışma sonrası |
| 10. Anlık karar | `decision` | GitHub, yarışma sonrası |
| 11. Akıllı optimizasyon | `intelligence` | GitHub, yarışma sonrası |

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

1. `GeneratorConfig` hazırlanır (seed, sefer, kapı, pist, taksi yolu sayıları, yoğun saat sayısı, bağlantı oranı).
2. `SyntheticDataGenerator.generate` sırayla uçak tiplerini, uçakları, taksi yollarını, kapıları ve pistleri üretir (katalog).
3. Seferler yoğun saatlere kümelenmiş saatlerle üretilir.
4. Uygun sefer çiftleri arasında bağlantılar üretilir.
5. Her kayıt `add*` metotlarıyla veri merkezine eklenir. Değerler geçerli aralıklarda üretildiği için doğrulama temel seviyede yeterlidir.

Yarışma modu:

1. `CompetitionAdapter.loadInto` girdi dosyalarını okur.
2. Her satır `parseFlightRow` ile `FlightLeg`'e çevrilir; zaman metinleri `parseTimeText` ile gün başından itibaren tamsayı dakikaya dönüştürülür. Zaman dönüşümü yalnızca bu adımda yapılır.
3. Önce katalog, sonra girdi (seferler, bağlantılar) veri merkezine yüklenir.
4. Girdi alanları finaldir; yükleme sonrası hiçbir adım girdiyi değiştirmez.

**Bitti ölçütü:** Aynı seed aynı veriyi üretiyor; yarışma dosyası eksiksiz yükleniyor.

### Modül 2: Doğrulama

**Paket:** `service` · **Girdi:** dolu veri merkezi · **Çıktı:** `ValidationReport`

1. `validateUniqueIds`: kapı, pist, sefer ve uçak kimlikleri tekil mi.
2. `validateReferences`: bir kaydın işaret ettiği kayıt var mı (sefer tipi, kapının taksi yolu).
3. `validateTimes`: saatler geçerli aralıkta mı, kaydırma sınırları mantıklı mı.
4. `validateCapacities`: yolcu sayısı ve kapasite değerleri tutarlı mı.
5. Rapor `Main`'e döner. Yarışma modunda ERROR varsa akış durur; twin modunda uyarı verilip devam edilir. Yarışma modunda veri düzeltilmez (`REPORT_ONLY`).

### Modül 3: Veri merkezi (ortak altyapı)

**Paket:** `data` · **Rolü:** Tüm modellerin, seferlerin ve planın tek deposu. Mantık içermez.

Veri merkezi dört bölümden oluşur: katalog (uçak tipi, uçak, kapı, pist, taksi yolu), girdi (seferler, bağlantılar), plan (atamalar, kaynak çizelgeleri, değişiklik günlüğü), çalışma durumu (simülasyon). Üç temel mekanizma vardır.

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

Kural: `isLocked` olan seferleri ve `horizonStartTime` öncesindeki seferleri hiçbir operatör seçmez. Bu kural kayan ufuklu kurtarmanın temelidir.

**5.B Operatörler**

- **TIME_SHIFT:** Kilitsiz bir sefer seçilir, `-maxEarlyShift` ile `+maxDelayShift` arasında yeni `shiftMinutes` seçilir ve `applyAssignment` ile uygulanır.
- **TAIL_SWAP:** Uyumlu tipte iki seferin uçakları takas edilir. Rotasyon ihlali kısıtlara bırakılır.
- **GATE_SWAP:** Zamanca yakın iki seferin kapıları takas edilir ya da bir sefer uygun boş kapıya taşınır.
- **FLIGHT_INSERT:** Atanamayanlar listesinden bir sefer seçilir; uygun kapı, pist ve zaman bulunup yerleştirilir (şartnamedeki anlamı netleşince kesinleşir).

**5.C Maliyet (`CostFunction`)**

`CostFunction` bir arayüzdür; `OptimizationConfig.costFunction` alanıyla seçilir, varsayılan uygulaması `WeightedCostFunction`'dır. Hedef değişince (örneğin bağlantı odaklı maliyet) motor değişmez, yeni bir uygulama takılır. `WeightedCostFunction` toplam maliyeti bileşenlerin ağırlıklı toplamı olarak hesaplar: gecikme (`shiftMinutes` değerinin pozitif kısmı), kaydırma miktarı, kaybedilen bağlantı, kaynak değişimi, atanamayan sefer cezası ve tahmini risk. Tek seferin maliyeti hesaplanırken o seferin bağlantıları `getConnectionsOf` ile alınır; böylece delta hesabı tüm planı taramaz.

**5.D Kısıtlar**

`GateConflictConstraint`, `RunwayConflictConstraint`, `TailRotationConstraint`, `GateCompatibilityConstraint`, `GateBufferConstraint`, `MaintenanceConstraint`, `ShiftLimitConstraint`. Her biri `ConstraintValidator` arayüzünü uygular; şartname farkları `OptimizationConfig` anahtarlarıyla (`enforceStrictCapacity`, `enforceGateBuffer`, `allowRemoteStand`, `enableMaintenanceCheck`) kapatılır ya da yeni bir `ConstraintValidator` bağlanır.

**Bitti ölçütü:** Aynı seed aynı sonucu veriyor, maliyet ilk plandan düşük, `simulation` ve diğer GitHub paketleri silinince proje derleniyor.

### Modül 6: Yapay zekâ kancaları

**Paket:** `optimization/policy`, `optimization/risk`, `ai_training`, `resources/models` · **Rolü:** Optimizasyona takılan, çıkarılınca çekirdeği bozmayan yapay zekâ parçaları

**AI-1: Uyarlanabilir operatör seçimi (`AdaptiveWeightPolicy`)**

1. Başlangıçta her operatörün ağırlığı eşittir.
2. `selectOperator` operatörü ağırlıklarla orantılı olasılıkla seçer.
3. `reportOutcome` hamlenin kabul edilip maliyeti düşürüp düşürmediğini alır; başarıda operatörün ağırlığı artar, başarısızlıkta azalır (hareketli ortalama).
4. Keşif kaybolmasın diye ağırlıklara alt sınır konur. Dış veri veya Python gerekmez.

**AI-2: Gecikme riski tahmini (`RiskEstimator`)**

1. `generate_training_data.py` eğitim verisini üretir.
2. `feature_builder.py` özellikleri çıkarır (saat dilimi yoğunluğu, kapı ve pist doluluk oranı, bağlantı sayısı, kaydırma miktarı).
3. `train_risk_model.py` küçük bir model (doğrusal veya karar ağacı) eğitir.
4. `export_model.py` modeli `resources/models/risk_model.json` dosyasına yazar.
5. `ModelLoader` dosyayı okur, `ModelBackedRiskEstimator` yalnızca çıkarım yapar; çalışma zamanında Python gerekmez.
6. `CostFunction.calculateRiskCost` tahmini maliyete katar.

Not: Etiket için gerçek ya da simüle gecikme verisi gerekir (yarışma veri setine veya Modül 8 simülasyonuna bağlı).

**AI-3: Modele dayalı politika (`ModelBackedPolicy`)**

1. `train_operator_policy.py` durum (`OptimizationState`) bilgisinden operatör ağırlığı tablosu çıkarır.
2. `export_model.py` tabloyu `policy_table.json` olarak yazar.
3. `ModelBackedPolicy` tabloyu okuyup `selectOperator` kararında kullanır.

**AI-4: Karşılaştırma deneyi**

1. Aynı seed'ler ve aynı süre sınırıyla `UniformRandomPolicy`, `AdaptiveWeightPolicy` ve `ModelBackedPolicy` çalıştırılır.
2. `bestCost`, iterasyon sayısı ve kabul oranı karşılaştırılır; sonuçlar `compare_runs.py` ve `kpi_report.py` ile raporlanır.
3. Operatör katkısı (hangi operatör maliyeti ne kadar düşürdü) ayrıca analiz edilir. Fayda çıkmazsa bu da raporlanır.

**Güvenlik ağı:** Model dosyası yoksa ya da okunamazsa `UniformRandomPolicy` ve `ZeroRiskEstimator` devreye girer.

### Modül 7: Denetim ve çıktı

**Paket:** `service`, `io`, `Main` · **Girdi:** optimizasyon sonucu · **Çıktı:** sonuç dosyası, CSV, konsol özeti

1. `SolutionChecker.checkSolution` en iyi planı bütün kısıtlarla baştan kontrol eder (optimizasyondan bağımsız).
2. İhlal varsa son geçerli plana dönülür.
3. `ResultWriter.writeResult` planı yarışmanın istediği biçimde yazar.
4. Twin modunda `PlanExporter.exportPlanCsv` Gantt şeması için CSV üretir.
5. `Main.printSummary` sonucu konsola yazar (`System.out` yalnızca burada kullanılır).

### Modül 8: Tick simülasyonu (GitHub, kaossuz temel)

**Paket:** `simulation` · **Girdi:** plan, `SimulationClock` · **Çıktı:** gerçekleşen sefer durumları ve gecikmeler

1. `SimulationClock` tick 0'dan başlatılır (1 tick = 1 dakika).
2. Her sefer için `FlightRuntimeState` oluşturulur: durum SCHEDULED, `nextEventTick` planlanan saatten hesaplanır.
3. `processTick` her tick'te şunları yapar:
   - `nextEventTick` bu tick'e gelen seferler bulunur.
   - `updateFlightStatus` seferi sıradaki `FlightStatus` aşamasına geçirir.
   - Görev devri uygulanır: inişte pist çıkışında hava tarafından (`ApproachControl`) kara tarafına (`GroundControl`), kalkışta pist bekleme noktasında kara tarafından hava tarafına.
   - Gerçekleşen gecikme `actualDelay` olarak güncellenir.
4. `advance()` ile saat bir tick ilerler.
5. Tüm seferler COMPLETED olunca ya da bitiş tick'inde döngü biter.

**Bitti ölçütü:** Aksaksız bir günde tüm seferler COMPLETED oluyor.

### Modül 9: Senaryo (GitHub, Faz 9-A)

**Paket:** `scenario` · **Çıktı:** zamana göre sıralı olay listesi (`Scenario`)

1. `ScenarioConfig` hazırlanır (seed, olay sayısı, olay türü ağırlıkları, başlangıç ve bitiş tick'i).
2. `ScenarioGenerator.generate` tohumlu rastgelelikle olay dizisi üretir (acil iniş, yakıt kritiği, hava değişimi, kaynak arızası).
3. `WeatherModel.getWeatherAt(tick)` rüzgâr ve görüşü zamana göre verir.
4. `ScenarioRecorder.saveScenario` yaşanan olayları dosyaya yazar.
5. `ScenarioReplayer` kayıtlı senaryoyu her tick `getEventsAt(tick)` ile aynen oynatır; böylece iki strateji aynı olaylarla kıyaslanır.

### Modül 10: Anlık karar (GitHub, Faz 9-B)

**Paket:** `decision` · **Girdi:** tick, olaylar, plan · **Çıktı:** kararlar, güncellenmiş plan, karar günlüğü

Her tick'te:

1. `EventBus` o tick'in olaylarını yayınlar.
2. `DecisionEngine.onTick` bekleyen olaylar için `DecisionRule` kurallarının `canHandle` metodunu sırayla çağırır.
3. Uygun kuralın `decide` metodu bir `Decision` üretir ve uygulanır:
   - `EmergencyLandingRule`: acil uçağı iniş kuyruğunun başına alır, diğer iniş ve kalkışları bekletir, en yakın aktif kapıyı acil tahsis eder.
   - `WeatherRule`: pist yönünü, pist işgal süresini ve taksi süresini `RuntimeParameters` katmanında günceller; katalogdaki `Runway` ve `Taxiway` değişmez.
   - `RunwayClosureRule` ve `GateOutageRule`: kaynağın çizelgesine engelleme (`BLOCK`) aralığı ekler, etkilenen seferleri yeniden yerleştirir.
4. `DecisionLog.record` kararı ve nedenini saklar.
5. `RecoveryPlanner.shouldRecover(state)` gecikme eşiğinin aşıldığını söylerse `recover` çalışır:
   - Simülasyon o tick'te duraklatılır.
   - Tamamlanan ve kalkmış seferler kilitlenir (`isLocked = true`).
   - `horizonStartTime` o tick'e ayarlanıp `OptimizationEngine` yalnızca kalan seferler için çalıştırılır.
   - Yeni atamalar uygulanır ve simülasyon devam eder.

**Bitti ölçütü:** Üç kaos olayında (acil iniş, pist kapanması, kapı arızası) kararlar alınıyor ve nedeni `DecisionLog.explain` ile okunuyor.

### Modül 11: Akıllı optimizasyon (GitHub, Faz 9-C)

**Paket:** `intelligence` · **Girdi:** plan, senaryo havuzu · **Çıktı:** dayanıklı plan, tampon önerileri, eğitim verisi

1. `ScenarioEvaluator.evaluatePlan` planı çok sayıda senaryoda (Monte Carlo) simüle eder, her senaryodaki maliyeti ölçer ve beklenen ile en kötü durum maliyetini çıkarır.
2. `RobustCostFunction` normal maliyete senaryolardaki beklenen ek maliyeti ekler.
3. `RobustCostFunction`, `OptimizationConfig.costFunction` alanına verilir ve `OptimizationEngine` yeniden çalıştırılır (çekirdek değişmez).
4. `SlackPlanner.suggestBuffers` riskli seferlere bırakılması gereken tamponları önerir.
5. `LearnedDecisionPolicy` olaylara tepkide öğrenilmiş modelden karar seçer; model yoksa kural tabanlı `DecisionRule`'a döner.
6. `TrainingDataExporter.exportEpisodes` senaryo çalıştırmalarından eğitim verisi üretir ve `ai_training` hattını besler.

**Bitti ölçütü:** Dayanıklı plan, aynı senaryolarda normal plana göre daha düşük beklenen maliyet veriyor.

## 3. Geliştirme Sırası (Fazlar)

Bir faz bitmeden sonrakine geçilmez. Her fazın dalı [03-branch-strategy.md](03-branch-strategy.md) dosyasında.

- [x] **Faz 0, Mevcut durum:** `AircraftType` tamamlandı.
- [ ] **Faz 1, Model ve enums** (Modül 1'in veri tipleri): önce `FlightLeg`, `Assignment`, `OccupancyInterval`, tüm enum'lar, `TimeUtil`. `Gate`, `Runway`, `Taxiway`, `Aircraft` ve `ConnectionLink` yarışma veri seti doğrulanınca eklenir (veri setinde kapı ve pist yoksa GitHub modülüne kayar). Bitti: yazılanlar derleniyor; eklendiyse `Gate` ve `Runway` kontrol metotları yazıldı.
- [ ] **Faz 2, Veri merkezi** (Modül 3): `OccupancyCalculator`, `ResourceTimeline`, `ChangeRecord`, `PlanChangeJournal`, `AirportDataCenter`; testler `ResourceTimelineTest`, `DataCenterRollbackTest`.
- [ ] **Faz 3, Veri üretimi ve doğrulama** (Modül 1 ve 2): `GeneratorConfig`, `SyntheticDataGenerator`, `ValidationIssue`, `ValidationReport`, `DataValidationService`.
- [ ] **Faz 4, Kısıtlar ve ilk plan** (Modül 4): `ConstraintValidator` ve 7 kısıt, `FlightComparators`, `GreedyAssignmentService`, `InitialPlanResult`, `SolutionChecker`, `Main` (ilk boru hattı).
- [ ] **Faz 5, Optimizasyon** (Modül 5): `OptimizationConfig`, `CostFunction` (arayüz), `WeightedCostFunction`, `MoveResult`, 4 operatör, `UniformRandomPolicy`, `ZeroRiskEstimator`, `OptimizationEngine`, `OptimizationResult`.
- [ ] **Faz 6, Yarışma adaptörü ve teslim** (Modül 0, 1, 7; şartname gelince): `CompetitionAdapter`, `ResultWriter`, `ConfigFactory.forCompetition()`, süre sınırı testi, çıktı formatı doğrulaması. Şartname gecikirse Faz 7 öne alınabilir.
- [ ] **Faz 7, Yapay zekâ ve analitik** (Modül 6): AI-1 `AdaptiveWeightPolicy`; AI-2 `ai_training/` hattı, `ModelLoader`, `ModelBackedRiskEstimator`; AI-3 `ModelBackedPolicy`; AI-4 karşılaştırma deneyi ve KPI tablosu.
- [ ] **Faz 8, Simülasyon temeli** (Modül 8): `SimulationClock`, `FlightRuntimeState`, `SimulationEngine`, `ApproachControl`, `GroundControl`, `PlanExporter`.
- [ ] **Faz 9-A, Senaryo modülü** (Modül 9): `ScenarioConfig`, `Scenario`, `ScenarioGenerator`, `ScenarioLibrary`, `ScenarioRecorder`, `ScenarioReplayer`, `WeatherModel`, `DisruptionEvent`, `DisruptionInjector`.
- [ ] **Faz 9-B, Anlık karar modülü** (Modül 10): `EventBus`, `DecisionEngine`, `DecisionRule` ve dört kural, `RecoveryPlanner`, `RollingHorizonRecovery`, `DecisionLog`, `ValidationMode.AUTO_FIX`.
- [ ] **Faz 9-C, Akıllı optimizasyon** (Modül 11): `ScenarioEvaluator`, `RobustCostFunction`, `SlackPlanner`, `LearnedDecisionPolicy`, `TrainingDataExporter`.
- [ ] **Faz 10, GitHub vitrini:** `gantt_chart.py`, `kpi_report.py`, `compare_runs.py`, README, mimari diyagramı.
- [ ] **Faz 11, Deney çalıştırıcı ve panel:** `ExperimentRunner`, `BenchmarkSuite`, `dashboard`.

## 4. Planlanan Ek Modüller

| Modül | Neden gerekli | Paket |
| --- | --- | --- |
| Deney ve kıyaslama çalıştırıcısı | Aynı senaryo ve tohumlarla kural tabanlı, uyarlanabilir ve modele dayalı politikaları karşılaştırır; yapay zekânın katkısını sayıyla kanıtlar | `experiment` (`ExperimentRunner`, `BenchmarkSuite`) |
| Canlı görselleştirme paneli | Tick tick akan sahayı (kapı, pist, gecikmeler) gösterir | `dashboard` |
| Bağlantı etkisi göstergesi | Olay sonrası kaçan bağlantı ve etkilenen yolcu sayısı; yarışmadaki bağlantı modelini yeniden kullanır | `analytics` |
| Yapılandırma dosyası ve komut satırı arayüzü | Parametreleri koda dokunmadan dosyadan okur | `io` |

Sıra: deney çalıştırıcı ve yapılandırma/CLI önce, `dashboard` en sona; bağlantı etkisi göstergesi O&D modeli kesinleşince. Gerçek veri bağlayıcıları kapsam dışıdır.

## 5. Açık Noktalar

Yarışma şartnamesindeki veri seti, kısıtlar ve çıktı formatı netleşince kesinleşecekler:

1. Hedef fonksiyon ve `OptimizationConfig` ağırlık adları (bağlantı kalitesi, rekabetçi O&D sayısı).
2. Hangi operatörlerin serbest olduğu (özellikle `TAIL_SWAP`, `GATE_SWAP`, `FLIGHT_INSERT`).
3. Bağlantı ve O&D veri modeli (`ConnectionLink` yerine türetilen `Itinerary` ve `OdPair`, hedef fonksiyonu, `BANK_SHIFT` operatörü).
4. Kapı ve pist doluluk aralığının tanımı (`OccupancyCalculator` formülleri).
5. Girdi ve çıktı dosya formatları, zaman formatı.
6. Çalışma süresi sınırı, izin verilen dil ve harici kütüphaneler, model dosyası kullanımının serbest olup olmadığı.
7. Kapı ve uçak tipi uyumluluğunun nasıl tanımlandığı.
8. Veri setinde kapı, pist ve taksi yolu verisi var mı? Yoksa `Gate`, `Runway`, `Taxiway` ve `GreedyAssignmentService` yarışma çekirdeğinden çıkıp GitHub modülüne kayar.
