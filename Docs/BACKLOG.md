# Ertelenen İşler (BACKLOG)

Bu dosya yarışma çekirdeğinin ilk sürümüne girmeyen fikirleri tutar. Burada yazan hiçbir şey kodlanmaz; bir öğe geri alınmadan önce README'deki Büyüme Kuralı'nın dört sorusu yeniden sorulur.

## 1. Çıkarılan öğeler ve geri dönüş koşulları

| Öğe | Neden çıkarıldı | Ne zaman geri döner |
| --- | --- | --- |
| `FlightStatus`, `FlightRuntimeState`, simülasyon sınıfları (`SimulationClock`, `SimulationEngine`, `ApproachControl`, `GroundControl`) | Yarışma çekirdeğinde tüketicisi yok | Faz 8 başlarken |
| `DisruptionType`, `DisruptionEvent`, `DisruptionInjector`, senaryo, karar ve akıllı optimizasyon modülleri | Yalnızca yarışma sonrası modüller kullanır | Faz 9 |
| `isLocked`, `isEmergency`, `horizonStartTime`, `ARCH-11`, `LIM-12` | Yalnızca canlı kurtarma kullanır | Anlık karar modülü |
| `headingDegrees`, `RuntimeParameters` | Yalnızca rüzgâr senaryosu kullanır | Senaryo modülü |
| `RiskEstimator` ailesi, `weightRisk`, `calculateRiskCost`, risk modeli | Etiket verisi yok; bağlantı odaklı hedefle uyumsuz | Veri setinde gecikme verisi çıkarsa |
| `ModelBackedPolicy`, `ModelLoader`, `ai_training/`, `resources/models/` | Eğitim hattı için gerekçe yok; `AdaptiveWeightPolicy` ek veri gerektirmeden çalışır | `AdaptiveWeightPolicy` yetersiz kalırsa |
| `ConnectionLink`, veri merkezindeki bağlantı alanları, `generateConnections`, `connectionRate` | Bağlantı ve O&D modeli şartname veri setine göre tasarlanacak | Şartname ve veri seti görülünce |
| `ValidationMode` (`AUTO_FIX`) | Çekirdek yalnızca raporlar | Faz 9 |
| `PlanExporter`, `gantt_chart.py` | Vitrin amaçlı | Vitrin fazı |
| `OptimizationResult.rejectedMoveCount`, `OptimizationState.recentAcceptRate`, `ValidationReport.getErrorCount()`, `ResourceTimeline.getNextFreeTime/findConflicts/size()`, `AirportDataCenter.getAllAssignments()` | Türetilebilir ya da tüketicisi yok | Ölçüm gerektirirse |
| `DATA-07`, `SCOPE` tablosu, `LIM-04/06/07` tahmini değerleri | Doğrulanmamış varsayım | Veri seti netleşince |
| Dal planı: Faz 8–11 ve `experiment/*` dalları | Dal, faz başlayınca açılır | Faz başlarken |

Bilinçli olarak tutulanlar: `AcceptanceRule`, `OccupancyType` (`BLOCK`), `CostFunction` arayüzü, üç `FlightComparators`, `enforce*` ayar anahtarları ve yedi kısıt sınıfı.

## 2. Ertelenmiş tasarım metinleri

### 2.1 Simülasyon sınıfları (01'den)


| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `SimulationClock` | Sınıf | Tick sayacı; simülasyon dünyasının saati |
| `currentTick` | Alan | Şu anki tick |
| `minutesPerTick` | Alan | Bir tick'in dakikası (`TimeUtil.MINUTES_PER_TICK`) |
| `advance()` | Metot | Saati bir tick ilerletir |
| `isFinished(endTick)` | Metot | Simülasyon bitiş tick'ine ulaştı mı |
| `getCurrentMinute()` | Metot | Şu anki zamanı dakika olarak verir |
| `SimulationEngine` | Sınıf | Planı tick tick yürütür ve seferlerin durumunu ilerletir |
| `run(dataCenter, clock)` | Metot | Bitiş tick'ine kadar döngüyü çalıştırır |
| `processTick(dataCenter, clock)` | Metot | Tek bir tick'te olması gereken tüm geçişleri işler |
| `updateFlightStatus(flightId)` | Metot | Seferi bir sonraki `FlightStatus` aşamasına geçirir |
| `ApproachControl` | Sınıf | Hava tarafı: iniş sırası ve pist sıralamasını yönetir |
| `handleArrival(flightId)` | Metot | Gelen uçağı iniş kuyruğuna alır |
| `sequenceRunway(runwayId)` | Metot | Pistteki iniş ve kalkışları sıraya dizer |
| `GroundControl` | Sınıf | Kara tarafı: kapı ve taksi işlemlerini yönetir |
| `allocateGate(flightId)` | Metot | Seferin kapısını ayırır |
| `handleTaxi(flightId)` | Metot | Taksi hareketini yönetir |
| `DisruptionEvent` | Sınıf | Tek bir kaos olayı (ertelenen) |
| `type` | Alan | Olayın türü (`DisruptionType`) |
| `startTick` | Alan | Olayın başladığı tick |
| `targetId` | Alan | Etkilenen sefer ya da kaynak |
| `parameters` | Alan | Olaya özel değerler (süre, yeni pist yönü gibi) |
| `DisruptionInjector` | Sınıf | Kaos olaylarını simülasyona sokar (ertelenen) |
| `injectEmergencyLanding` | Metot | Acil iniş veya yakıt kritiği olayını sokar |
| `injectWeatherShift` | Metot | Rüzgâr ve hava değişimini sokar |
| `injectResourceOutage` | Metot | Kapı veya pist arızasını kaynak çizelgesine engelleme aralığı (`BLOCK`) olarak ekler |
| `RollingHorizonRecovery` | Sınıf | Olay sonrası canlı kurtarma (ertelenen) |
| `lockCompletedFlights(currentTime, dataCenter)` | Metot | Tamamlanan ve kalkmış seferleri kilitler |
| `reoptimize(dataCenter, config, currentTime)` | Metot | Yalnızca gelecekteki seferler için optimizasyon motorunu çalıştırır |


### 2.2 Yarışma sonrası modüllerin sınıfları (01'den)

### 3. GitHub Modülleri: Sınıflar (yarışma sonrası, taslak)

Çekirdek yarışmaya teslim edildikten sonra üç modül eklenir. Hepsi çekirdeğin dışında kalır, çekirdek onlara bağlı olmaz. İş bölümü: `simulation` dünyayı yürütür (tick, kontrol merkezleri), `scenario` dünyaya olay üretir, `decision` olaylara tepki olarak karar verir, `intelligence` planı öğrenme ve senaryo bilgisiyle güçlendirir.

#### 3.1 Modüller ve paketleri

| Modül | Paket | Bağımlılığı | Faz |
| --- | --- | --- | --- |
| Anlık olay senaryoları | `scenario` | `simulation`, çekirdek | 9-A |
| Tick ve olaylarla karar veren modül | `decision` | `simulation`, `scenario`, `optimization` | 9-B |
| Yapay zekâ entegreli akıllı optimizasyon | `intelligence` | `optimization`, `scenario`, `simulation` | 9-C |

#### 3.2 Sınıflar ve açıklamaları (taslak)

| Öğe | Tür | Açıklama |
| --- | --- | --- |
| `ScenarioConfig` | Sınıf | Senaryo üretiminin ayarları: `seed`, `eventCount`, `eventTypeWeights` (hangi olay türü ne sıklıkta), `startTick`, `endTick` |
| `Scenario` | Sınıf | Bir olay dizisi: `scenarioId`, `seed`, `description`, `events` (zamana göre sıralı `DisruptionEvent` listesi) |
| `ScenarioGenerator` | Sınıf | Tohumlu rastgelelikle senaryo üretir; `generate(scenarioConfig)` bir `Scenario` döndürür |
| `ScenarioLibrary` | Sınıf | Hazır senaryolar (yoğun gün, fırtına, pist arızası); `getScenario(name)`, `listScenarios()` |
| `ScenarioRecorder` | Sınıf | Bir çalıştırmada yaşanan olayları dosyaya yazar; `saveScenario(scenario, path)` |
| `ScenarioReplayer` | Sınıf | Kayıtlı senaryoyu aynen yeniden oynatır, böylece iki strateji aynı olaylarla kıyaslanır; `loadScenario(path)`, `getEventsAt(tick)` |
| `WeatherModel` | Sınıf | Rüzgâr ve görüşü zamana göre üretir; `getWeatherAt(tick)` bir `WeatherSnapshot` (`windSpeed`, `windDirection`, `visibility`) verir |
| `RuntimeParameters` | Sınıf | Hava değişimi gibi durumlarda geçerli pist işgal süresini ve taksi süresini tutan katman; katalogdaki `Runway` ve `Taxiway` değişmez. Metotlar: `getRunwayOccupancyTime(runwayId, tick)`, `getTaxiTime(taxiwayId, tick)` |
| `EventBus` | Sınıf | Simülasyondaki olayları dinleyicilere dağıtır; `publish(event)`, `subscribe(eventType, handler)` |
| `DecisionEngine` | Sınıf | Her tick'te bekleyen olayları alıp kuralları çalıştırır; `onTick(tick, dataCenter)`, `handleEvent(event)` |
| `DecisionRule` | Arayüz | Bir olaya tepki kuralı; `canHandle(event)`, `decide(event, dataCenter)` bir `Decision` döndürür |
| `Decision` | Sınıf | Alınan karar: `decisionType`, `affectedFlightIds`, `reason` |
| `EmergencyLandingRule`, `RunwayClosureRule`, `GateOutageRule`, `WeatherRule` | Kural | Acil uçağı kuyruğun başına alma, pist kapanması, kapı arızası ve hava değişimine tepki kuralları |
| `RecoveryPlanner` | Sınıf | Gecikme eşiği aşılınca tamamlanan seferleri kilitleyip kalanlar için optimizasyonu yeniden çalıştırır; `shouldRecover(state)`, `recover(dataCenter, currentTick)` |
| `DecisionLog` | Sınıf | Her kararın nedenini ve sonucunu saklar; `record(decision, tick)`, `explain(flightId)` |
| `ScenarioEvaluator` | Sınıf | Bir planı çok sayıda senaryoda (Monte Carlo) simüle edip beklenen ve en kötü durum maliyetini ölçer; `evaluatePlan(dataCenter, scenarios)` |
| `RobustCostFunction` | Sınıf | `CostFunction` arayüzünü uygular; normal maliyete senaryolardaki beklenen ek maliyeti ekler; `calculateRobustCost(dataCenter, scenarios)` |
| `SlackPlanner` | Sınıf | Riskli seferlere tampon bırakılmasını önerir; `suggestBuffers(dataCenter, scenarios)` |
| `LearnedDecisionPolicy` | Sınıf | Olaylara tepkide öğrenilmiş modelden karar seçer; model yoksa kural tabanlı `DecisionRule`'a döner |
| `TrainingDataExporter` | Sınıf | Senaryo çalıştırmalarından eğitim verisi üretir; `exportEpisodes(path)` |

### 2.3 Algoritma modülleri 8–11 (02'den)

#### Modül 8: Tick simülasyonu (GitHub, kaossuz temel)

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

#### Modül 9: Senaryo (GitHub, Faz 9-A)

**Paket:** `scenario` · **Çıktı:** zamana göre sıralı olay listesi (`Scenario`)

1. `ScenarioConfig` hazırlanır (seed, olay sayısı, olay türü ağırlıkları, başlangıç ve bitiş tick'i).
2. `ScenarioGenerator.generate` tohumlu rastgelelikle olay dizisi üretir (acil iniş, yakıt kritiği, hava değişimi, kaynak arızası).
3. `WeatherModel.getWeatherAt(tick)` rüzgâr ve görüşü zamana göre verir.
4. `ScenarioRecorder.saveScenario` yaşanan olayları dosyaya yazar.
5. `ScenarioReplayer` kayıtlı senaryoyu her tick `getEventsAt(tick)` ile aynen oynatır; böylece iki strateji aynı olaylarla kıyaslanır.

#### Modül 10: Anlık karar (GitHub, Faz 9-B)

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

#### Modül 11: Akıllı optimizasyon (GitHub, Faz 9-C)

**Paket:** `intelligence` · **Girdi:** plan, senaryo havuzu · **Çıktı:** dayanıklı plan, tampon önerileri, eğitim verisi

1. `ScenarioEvaluator.evaluatePlan` planı çok sayıda senaryoda (Monte Carlo) simüle eder, her senaryodaki maliyeti ölçer ve beklenen ile en kötü durum maliyetini çıkarır.
2. `RobustCostFunction` normal maliyete senaryolardaki beklenen ek maliyeti ekler.
3. `RobustCostFunction`, `OptimizationConfig.costFunction` alanına verilir ve `OptimizationEngine` yeniden çalıştırılır (çekirdek değişmez).
4. `SlackPlanner.suggestBuffers` riskli seferlere bırakılması gereken tamponları önerir.
5. `LearnedDecisionPolicy` olaylara tepkide öğrenilmiş modelden karar seçer; model yoksa kural tabanlı `DecisionRule`'a döner.
6. `TrainingDataExporter.exportEpisodes` senaryo çalıştırmalarından eğitim verisi üretir ve `ai_training` hattını besler.

**Bitti ölçütü:** Dayanıklı plan, aynı senaryolarda normal plana göre daha düşük beklenen maliyet veriyor.


### 2.4 Fazlar 8–11 (02'den)

- [ ] **Faz 8, Simülasyon temeli** (Modül 8): `SimulationClock`, `FlightRuntimeState`, `SimulationEngine`, `ApproachControl`, `GroundControl`, `PlanExporter`.
- [ ] **Faz 9-A, Senaryo modülü** (Modül 9): `ScenarioConfig`, `Scenario`, `ScenarioGenerator`, `ScenarioLibrary`, `ScenarioRecorder`, `ScenarioReplayer`, `WeatherModel`, `DisruptionEvent`, `DisruptionInjector`.
- [ ] **Faz 9-B, Anlık karar modülü** (Modül 10): `EventBus`, `DecisionEngine`, `DecisionRule` ve dört kural, `RecoveryPlanner`, `RollingHorizonRecovery`, `DecisionLog`, `ValidationMode.AUTO_FIX`.
- [ ] **Faz 9-C, Akıllı optimizasyon** (Modül 11): `ScenarioEvaluator`, `RobustCostFunction`, `SlackPlanner`, `LearnedDecisionPolicy`, `TrainingDataExporter`.
- [ ] **Faz 10, GitHub vitrini:** `gantt_chart.py`, `kpi_report.py`, `compare_runs.py`, README, mimari diyagramı.
- [ ] **Faz 11, Deney çalıştırıcı ve panel:** `ExperimentRunner`, `BenchmarkSuite`, `dashboard`.



### 2.5 Ek modül önerileri (02'den)


| Modül | Neden gerekli | Paket |
| --- | --- | --- |
| Deney ve kıyaslama çalıştırıcısı | Aynı senaryo ve tohumlarla kural tabanlı, uyarlanabilir ve modele dayalı politikaları karşılaştırır; yapay zekânın katkısını sayıyla kanıtlar | `experiment` (`ExperimentRunner`, `BenchmarkSuite`) |
| Canlı görselleştirme paneli | Tick tick akan sahayı (kapı, pist, gecikmeler) gösterir | `dashboard` |
| Bağlantı etkisi göstergesi | Olay sonrası kaçan bağlantı ve etkilenen yolcu sayısı; yarışmadaki bağlantı modelini yeniden kullanır | `analytics` |
| Yapılandırma dosyası ve komut satırı arayüzü | Parametreleri koda dokunmadan dosyadan okur | `io` |

Sıra: deney çalıştırıcı ve yapılandırma/CLI önce, `dashboard` en sona; bağlantı etkisi göstergesi O&D modeli kesinleşince. Gerçek veri bağlayıcıları kapsam dışıdır.
