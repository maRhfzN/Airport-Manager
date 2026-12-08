# Branch Stratejisi

Bu dosya repoda hangi dalların (branch) kurulacağını, her dalın içeriğini ve birleştirme kurallarını anlatır. Dallar [02-algorithm-plan.md](02-algorithm-plan.md) dosyasındaki fazlara karşılık gelir; sınıf adları için [01-variables-and-classes.md](01-variables-and-classes.md) dosyasına bakın.

## 1. Model

Sadeleştirilmiş Git Flow kullanılır:

- **Uzun ömürlü dallar:** `main` ve `develop`.
- **Kısa ömürlü dallar:** `feature/*` (bir faz), `docs/*` (dokümantasyon), `experiment/*` (deney), `fix/*` (hata düzeltme), `release/*` (teslim).
- **Adlandırma:** `feature/phase-<faz>-<kısa-ad>`, küçük harf, kelimeler tire ile ayrılır.
- **Akış:** Her `feature/*` dalı `develop`'tan açılır ve pull request ile `develop`'a birleşir. Doğrudan `main` ya da `develop` üzerine commit atılmaz.

## 2. Dallar

| Dal | Açıldığı → Birleştiği | İçerik | Bitti ölçütü | Ne zaman |
| --- | --- | --- | --- | --- |
| `main` | — | Kararlı, çalışan sürüm. Yalnızca `develop`'tan gelen birleştirmeleri alır. Etiketler: `v0.1-draft` (taslak), `v1.0-teknofest` (yarışma teslimi) | Her zaman derleniyor ve testleri geçiyor | Şimdi |
| `develop` | `main` → `main` | Entegrasyon dalı; bütün `feature/*` dalları buraya birleşir | Her zaman derleniyor ve testleri geçiyor | Şimdi |
| `docs/architecture-draft` | `develop` → `develop` | `README.md`, `docs/01`, `docs/02`, `docs/03`, `.gitignore`, boş paket iskeleti (`.gitkeep`) | Dokümanlar GitHub'da okunuyor, Mermaid diyagramı görünüyor | Şimdi |
| `feature/phase-1-model-enums` | `develop` → `develop` | `airport/enums`, `airport/util/TimeUtil`, `airport/model`: önce `FlightLeg`, `Assignment`, `OccupancyInterval`. `Gate`, `Runway`, `Taxiway`, `Aircraft` yarışma veri seti doğrulanınca eklenir. `AircraftType` zaten tamam | Yazılanlar derleniyor; eklendiyse `Gate` ve `Runway` kontrol metotları yazıldı | Şimdi |
| `feature/phase-2-data-center` | `develop` → `develop` | `airport/data`: `OccupancyCalculator`, `ResourceTimeline`, `ChangeRecord`, `PlanChangeJournal`, `AirportDataCenter`; testler `ResourceTimelineTest`, `DataCenterRollbackTest` | Rastgele atamalar ve geri alma sonrası plan birebir eski haline dönüyor | Faz 1 bitince |
| `feature/phase-3-generator-validation` | `develop` → `develop` | `GeneratorConfig`, `SyntheticDataGenerator` (seed'li), `ValidationIssue`, `ValidationReport`, `DataValidationService` | Aynı seed aynı veriyi üretiyor; üretilen veri doğrulamadan hatasız geçiyor | Faz 2 bitince |
| `feature/phase-4-constraints-greedy` | `develop` → `develop` | `service/constraint` altındaki `ConstraintValidator` ve 7 kısıt, `FlightComparators`, `GreedyAssignmentService`, `InitialPlanResult`, `SolutionChecker`, `Main` (ilk boru hattı) | İlk plan `SolutionChecker`'dan geçiyor | Faz 3 bitince |
| `feature/phase-5-optimization` | `develop` → `develop` | `OptimizationConfig`, `CostFunction` (arayüz), `WeightedCostFunction`, `MoveResult`, 4 operatör, `UniformRandomPolicy`, `OptimizationEngine`, `OptimizationResult` | Aynı seed aynı sonucu veriyor; maliyet ilk plandan düşük; GitHub paketleri olmadan derleniyor | Faz 4 bitince |
| `feature/phase-6-competition-adapter` | `develop` → `develop` | `CompetitionAdapter`, `ResultWriter`, `ConfigFactory.forCompetition()`, süre sınırı testi, çıktı formatı doğrulaması | Yarışma verisi yükleniyor, geçerli sonuç dosyası üretiliyor | Şartname netleşince (Faz 5 sonrası) |
| `feature/phase-7-adaptive-policy` | `develop` → `develop` | `optimization/policy` (`AdaptiveWeightPolicy`), karşılaştırma deneyi (`kpi_report.py`, `compare_runs.py`) | `AdaptiveWeightPolicy`, aynı seed ve süreyle `UniformRandomPolicy` ile karşılaştırıldı; sonuç raporlandı | Faz 5 bitince (Faz 6 ile paralel olabilir) |
| `release/teknofest-submission` | `develop` → etiket `v1.0-teknofest` | Teslim paketi: `analytics` ve yarışma sonrası eklenen GitHub paketleri çıkarılmış hâli. `main`'e birleştirilmez, `main` tam proje olarak kalır | Çekirdek tek satır değişmeden derleniyor; sonuç dosyası ve süre sınırı doğrulandı | Teslimden önce |
| `feature/phase-8-*` ve sonrası | `develop` → `develop` | Yarışma sonrası işler (simülasyon, senaryo, karar, akıllı optimizasyon, vitrin) | [BACKLOG.md](BACKLOG.md)'de planlanır | Dal, faz başlayınca açılır; şimdi planlanmaz |
| `fix/<kısa-ad>` | `develop` → `develop` | Tek bir hatanın düzeltmesi (örnek: `fix/rollback-empty-journal`) | Hata için test yazıldı ve geçiyor | Gerektiğinde |

## 3. Şimdi Kurulacak Dallar (taslak aşaması)

Boş dallar birikmesin diye yalnızca dört dal şimdi açılır: `main`, `develop`, `docs/architecture-draft`, `feature/phase-1-model-enums`. Diğerleri ilgili faz başlayınca açılır.

Başlangıç komutları (ilk commit `main` üzerinde `.gitignore` ve kısa bir `README.md` ile atılmış olmalı):

```bash
git switch main
git switch -c develop
git switch -c docs/architecture-draft develop
# dokümanları ekle, commit et, GitHub'da docs/architecture-draft -> develop PR'ı aç
git switch develop
git switch -c feature/phase-1-model-enums
```

## 4. Kurallar

- **Pull request zorunludur.** PR başlığı faz numarasıyla başlar (örnek: `[Faz 2] Veri merkezi`). PR açıklamasında ilgili fazın "bitti ölçütü" bir kontrol listesi olarak bulunur.
- **Commit mesajları** `tür(kapsam): açıklama` biçimindedir. Türler: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`. Örnek: `feat(data): ResourceTimeline.isFree eklendi`.
- **Tek yönlü bağımlılık denetimi (CI).** GitHub Actions'ta iki iş önerilir: `full-build` (tüm proje) ve `core-build` (GitHub paketleri ve `analytics` silinmiş hâlde derleme). `core-build` geçmezse PR birleşmez; bu, `optimization` paketinin simülasyona bağımlı olmaması kuralını otomatik doğrular.
- **Fazlar sırayla bitirilir.** Faz 1'den 5'e kadar dallar art arda birleşir; Faz 6 ve 7 Faz 5'ten sonra paralel yürüyebilir; Faz 8 ve sonrası yarışma teslimi sonrasına bırakılır.

## 5. Yarışma Verisi ve Gizlilik

Yarışma şartnamesi, organizatörün verdiği veri seti ve yarışma çıktıları repoya eklenmez. `.gitignore` içine en az şunlar konur:

```
competition-data/
competition-output/
*.pdf
```

Organizatörün veri kullanımı ve paylaşım koşulları ayrıca kontrol edilmelidir. Repoda yalnızca sentetik veri üreticisi (`SyntheticDataGenerator`) ve onun ürettiği örnek veriler yer alır.

## 6. Önerilen Repo Düzeni

```
airport-manager/
  README.md
  docs/
    01-variables-and-classes.md
    02-algorithm-plan.md
    03-branch-strategy.md
    04-rules-and-constraints.md
    BACKLOG.md                  ertelenen işler
  src/main/java/airport/        enums, util, model, data, service, optimization, io
  analytics/                    Python: kpi_report.py, compare_runs.py
  competition-data/             (.gitignore'da, repoda yok)
```
