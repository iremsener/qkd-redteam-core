# Rapor: QKD-Redteam-Core SDK Dönüşümü ve Rust–Qiskit Backlog Analizi

- Tarih: Aralık 2026
- Kapsam: `proposals/` dokümanları, `qkd_redteam_core/` kaynak kodu, `proposals/issues/` backlog'u
- İlgili dokümanlar:
  [Proposal 0001](0001-hardware-calibrated-quantum-experiment-model.md),
  [Proposal 0002](0002-sdk-architecture-and-technology-stack.md),
  [Backlog](issues/README.md)

## 1. Yönetici özeti

Proje bugün beş Python sınıfı ve bir demo betiğinden oluşan, testi ve CI'ı
olmayan bir NumPy simülatörü. Mevcut planlama dokümanları (Proposal 0001 ve
16 issue) hedef fiziği iyi tanımlıyor; ancak projenin bir **SDK** olarak nasıl
paketleneceğini, hangi Rust/Python teknolojilerinin kullanılacağını ve Qiskit
ile nasıl entegre olunacağını somut olarak tanımlamıyordu.

Bu çalışmada:

1. Mevcut kod denetlendi; Rust'a taşınmaması gereken **12 bulgu** kayıt altına alındı.
2. Qiskit C API'nin güncel durumu (Qiskit 2.4–2.6) araştırıldı; bu bilgiler
   entegrasyon stratejisini değiştirdi.
3. SDK mimarisi ve teknoloji yığını
   [Proposal 0002](0002-sdk-architecture-and-technology-stack.md) olarak yazıldı.
4. Mevcut 16 issue alt teknolojilerle detaylandırıldı.
5. Eksik kalan konular için **13 yeni issue** (#17–#29) yazıldı.
6. Dokümanlar arasındaki kırık linkler ve hatalı iş sırası düzeltildi.

**Ana öneri:** Qiskit entegrasyonunda birincil yol Qiskit'in **Python API'si**
olmalı (Rust, backend'den bağımsız bir devre ara gösterimi üretir; Python
adaptörü bunu çalıştırır). Qiskit **C API** ise isteğe bağlı, sürüme kilitli bir
hızlandırıcı olarak kalmalı.

## 2. Mevcut kodun denetimi

| # | Konum | Bulgu | SDK'ya etkisi |
|---|---|---|---|
| A1 | Tüm motorlar | Global `np.random` kullanılıyor, seed parametresi yok. | Sonuçlar tekrarlanamıyor; Python–Rust karşılaştırma testleri bu haliyle yazılamaz. Önce #17 gerekli. |
| A2 | `calculate_channel_noise` | Fiber kaybı `0.15` (E91'de `0.10`) ile çarpılıp bit-flip hatası olarak ekleniyor; 50 km'de %14,5 "gürültü" çıkıyor. | Kayıp QBER'i değil tespit oranını düşürür. Yalnızca `legacy_v0_1` ön ayarı olarak tutulacak. |
| A3 | `attack_detected` | Alarm eşiği `%11 + kanal gürültüsü`; gürültü arttıkça eşik de yükseliyor (50 km'de %25,5). | Alarm politikası gürültüden ayrı ve istatistiksel olmalı (#25). |
| A4 | `e91_engine.py` | Bazlar indeksle karşılaştırılıyor; Alice (0°/45°/90°) ve Bob (45°/90°/135°) kümeleri farklı olduğu için indeks 0, 0° ile 45°'yi eşliyor. | Anahtar çiftleri yanlış seçiliyor. Rust tarafında eşit fiziksel açıya göre seçilecek (#9). |
| A5 | `e91_engine.py` | CHSH S değeri ölçümden hesaplanmıyor, normal dağılımdan rastgele çekiliyor. | Taşınmayacak; S ham sayımlardan hesaplanacak. |
| A6 | `e91_engine.py` | Saldırıda Eve, Alice'in kendi ölçüm sonucunu değiştiriyor. | Fiziksel değil; saldırı yalnızca Bob'a giden kanala uygulanacak. |
| A7 | `b92_engine.py` | Gürültü durum seçimini (\|0⟩ ↔ \|+⟩) çeviriyor; %50 sonuçlu ölçüm olasılığı sabit kodlanmış. | Protokol mantığı taşınacak, gürültü modeli taşınmayacak (#8). |
| A8 | `attack_models.py` | PNS modeli vakumu, kanal geçirgenliğini ve Eve'in tek fotonlu darbeleri engelleme ihtiyacını yok sayıyor. | Fotonik olay motorunda yeniden modellenecek (#12, #23). |
| A9 | `defense_models.py` | Decoy sonucu `attack_active` bayrağına bağlı sabit çarpanlarla (0.95 / 0.40) belirleniyor; `is_decoy` hiç kullanılmıyor. | Tespit kendi kendini doğruluyor. Gözlenen sayımlardan kestirim yapılacak (#25). |
| A10 | Tüm motorlar | Darbe başına Python döngüsü; motor içinde `round(…, 2)` ile yuvarlama. | Rust'a geçişin gerekçesi; yuvarlama yalnızca sunum katmanında yapılacak. |
| A11 | `pyproject.toml` | `requires-python >= 3.8`, setuptools. | Qiskit 2.6 en az Python 3.10, Aer 0.18 en az 3.11 istiyor; derleme maturin'e taşınacak. |
| A12 | Lisans başlıkları | URL `http://apache.org` olarak kesilmiş. | `http://www.apache.org/licenses/LICENSE-2.0` olarak düzeltilecek (#17). |

**Sonuç:** Eski motorlar yalnızca fiziğin doğru olduğu yerlerde karşılaştırma
referansı olarak kullanılabilir (ör. ideal kanalda BB84 QBER = 0, tam
intercept-resend altında %25). E91 QBER'i, CHSH değeri, PNS sızıntısı ve decoy
anomalisi için referans eski kod değil, analitik değerler ve Qiskit olmalı.

## 3. Qiskit tarafındaki güncel durum

Aralık 2026 itibarıyla doğrulanan bilgiler:

| Konu | Durum | Etkisi |
|---|---|---|
| C API kararlılığı | Deneysel. 2.N.0'a karşı derlenen eklenti 2.N.x'te çalışır, 2.(N+1)'de bozulabilir. | C API'ye bağlı modül her Qiskit minor sürümü için yeniden derlenmeli. |
| C API kapsamı | Devre, parametre, register, `QkTarget`, `QkDag`, transpiler aşamaları, `QkObs`, Python nesnelerine dönüşüm. | Devre kurma ve transpile mümkün. |
| C API'de olmayanlar | Simülatör, Sampler/Estimator, gürültü modeli. | Aer ve gerçek donanım her durumda Python üzerinden çağrılmak zorunda. |
| Header dağıtımı | 2.4'ten beri `qiskit` wheel'i içinde (`qiskit.capi.get_include()`). | Eklenti modunda Qiskit'i kaynaktan derlemeye gerek yok. |
| Eklenti modu | `QISKIT_PYTHON_EXTENSION` tanımlanmalı, `qk_import()` çağrılmalı. | Rust bu makroları doğrudan çağıramaz; küçük bir C ara katmanı (shim) gerekir. |
| Bağımsız kütüphane | Yalnızca kaynaktan `make c` ile derlenir; Python kütüphanesine bağlanır. | "Bağımsız" mod Python'dan tamamen bağımsız değil. |
| Sürümler | Qiskit 2.6.3 (Python ≥ 3.10); qiskit-aer 0.18.4 (Python ≥ 3.11, azaltılmış bakım modunda). | Python alt sınırı 3.10'a çıkmalı; Aer isteğe bağlı olmalı. |

## 4. Önerilen entegrasyon stratejisi

| Mod | Açıklama | Önerilen rol |
|---|---|---|
| M1 Python API | Rust devre IR'si üretir; Python adaptörü `QuantumCircuit` kurup Sampler/Aer/Runtime ile çalıştırır. | **Birincil yol** |
| M2 C API (eklenti modu) | Ayrı `_qiskit_capi` modülü; `QkCircuit` oluşturup Python'a aktarır. | İsteğe bağlı hızlandırıcı, sürüme kilitli |
| M3 C API (bağımsız) | Rust programları kaynaktan derlenmiş `libqiskit`'e bağlanır. | Yalnızca CI/HPC |
| M4 OpenQASM 3 | Metin tabanlı devre çıktısı. | Her zaman mevcut |

**Gerekçe:** QKD devreleri 1–2 qubit genişliğinde. Darbeler sınıflarına göre
gruplandığında (BB84 için bit, Alice bazı ve Bob bazı) darbe sayısından
bağımsız olarak yalnızca 8 devre gerekiyor (Eve eklenince 16). Bu nedenle C
API'nin çalıştırma hızına katkısı küçük; değeri yerel transpile ve yalnızca
Rust ile devre kurabilmekte. Son karar #2'deki üç kavram kanıtı (PoC) ve
ölçümlerle verilecek.

## 5. SDK mimarisi

### Rust workspace

```text
rust/crates/
├── qkd-core/        alan tipleri, devre IR'si, şemalar, birimler, RNG, metrikler
├── qkd-protocols/   BB84, B92, E91, saldırılar, savunmalar (yalnızca qkd-core'a bağlı)
├── qkd-sim/         yoğunluk matrisi, MCWF, fotonik olay motoru, sahte backend
├── qkd-qasm/        OpenQASM 3 çıktısı
├── qiskit-sys/      ham FFI bağlamaları + C shim
├── qiskit-adapter/  güvenli sarmalayıcılar, IR → QkCircuit dönüşümü
├── qkd-cli/         `qkd-redteam` komut satırı aracı
└── qkd-python/      PyO3 eklentisi → qkd_redteam_core._native
```

**Katman kuralları (CI'da `cargo-deny` ile zorlanacak):**

- `qkd-core` Python'a ve Qiskit'e bağımlı olamaz.
- Protokoller hiçbir backend tipini göremez; bu sayede "protokol kodu backend
  adına göre dallanmaz" kuralı derleme zamanında garanti edilir.
- `extern "C"` yalnızca `qiskit-sys`'de, PyO3 yalnızca `qkd-python`'da bulunur.

### Python paketi

- Çekirdek wheel: abi3, CPython ≥ 3.10, Qiskit'e bağımlı değil.
- Ek paketler: `[qiskit]`, `[aer]` (Python ≥ 3.11), `[ibm]`, `[lab]` (HDF5).
- v0.1 sınıfları (`BB84RedTeamEngine` vb.) `legacy/` altında, seed destekli ve
  dondurulmuş halde korunur; 1.0'a kadar kaldırılmaz.

## 6. Teknoloji yığını (özet)

| Alan | Seçim |
|---|---|
| Lineer cebir | `faer` + `num-complex` |
| Python dizi sınırı | `ndarray` + `numpy` (rust-numpy), mümkünse kopyasız |
| ODE / matris üstel | Uygulama içi Dormand–Prince 5(4) ve Padé ölçekle-kare al |
| RNG | `rand_chacha::ChaCha20Rng`, akışlar `blake3` ile etiketten türetilir |
| Dağılımlar | `rand_distr` (sürümü sabitlenir ve sonuçlara yazılır) |
| Paralellik | `rayon`, sabit boyutlu parçalar ve sıralı toplama |
| Serileştirme / şema | `serde`, `serde_json`, `schemars` |
| Birimler | SI newtype'ları + birim dizesi ayrıştırıcı (`uom` yerine) |
| İstatistik | `statrs` (Clopper–Pearson, Garwood, χ²) |
| Hata / log | `thiserror`, `tracing` + `pyo3-log` |
| FFI | `bindgen` + `cc` (C shim) |
| Python bağlama | PyO3 (`abi3-py310`) + maturin |
| CLI | `clap` |
| Test | `cargo-nextest`, `proptest`, `approx`, `insta`, `trybuild`, `pytest`, `hypothesis` |
| Bellek güvenliği | ASan, Valgrind, (yalnızca saf Rust için) Miri |
| Tedarik zinciri | `cargo-deny`, `cargo-audit`, `pip-audit`, CycloneDX SBOM, PyPI trusted publishing |
| Dokümantasyon | MkDocs Material + mkdocstrings, rustdoc, ADR'ler, `lychee` |

Ayrıntılı gerekçeler ve alternatifler
[Proposal 0002 §4](0002-sdk-architecture-and-technology-stack.md#4-technology-decisions)'te.

## 7. Backlog'da yapılan değişiklikler

### Mevcut issue'lara eklenenler

| Issue | Eklenen içerik |
|---|---|
| #1 Epic | SDK çıktıları, 7 aşamalı plan, 29 alt issue |
| #2 Entegrasyon sınırı | Güncel Qiskit kısıtları, 4 mod, 3 PoC ve ölçüm listesi |
| #3 Workspace | 8 crate'lik yapı, MSRV, feature flag'ler, header/kütüphane bulma sırası |
| #4 C API sarmalayıcıları | C shim, sahiplenilen/ödünç alınan handle tipleri, hata enum'u, sürüm kontrolü, IR dönüşümü |
| #5 Deney modeli | Takip maddeleri yeni issue'lara bağlandı; açık sorulara önerilen cevaplar |
| #6 Backend | `Capabilities` yapısı, doğrulanmadan çalıştırmayı engelleyen tip, iptal, zaman aşımı, kısmi sonuç, `PyBackend` köprüsü |
| #7–#9 Protokoller | Sınıf bazlı gruplama; B92 kuralı; E91 açı ve CHSH formülleri |
| #10 Intercept-resend | Ara ölçümle modelleme, beklenen %25 QBER |
| #11 Gürültü | Yerel backend ↔ Aer eşleme tablosu, `legacy_v0_1` ön ayarı |
| #12 PNS / decoy | Gerçekçi Eve stratejisi |
| #13 Python bağlamaları | maturin düzeni, istisna hiyerarşisi, GIL bırakma, type stub'ları |
| #14 Testler | Referansların geçerlilik tablosu, istatistiksel test politikası |
| #15 CI | Yedi iş akışının tek tek tanımı |
| #16 Dokümantasyon | Araçlar; yetenek matrisinin koddan üretilmesi |

### Yeni issue'lar

| Issue | Konu |
|---|---|
| #17 | Eski NumPy motorlarına seed eklenmesi ve referans olarak dondurulması |
| #18 | Deterministik RNG akışları |
| #19 | Sürümlü şemalar, birimler, kalibrasyon verisi |
| #20 | Backend'den bağımsız devre IR'si ve OpenQASM 3 çıktısı |
| #21 | Kraus kanalları ve kesin yoğunluk matrisi çözücüsü |
| #22 | Lindblad ve MCWF çözücüleri |
| #23 | Fotonik olay Monte Carlo motoru |
| #24 | Qiskit Python/Aer/Runtime adaptörü |
| #25 | Güven aralıkları, decoy kestirimi, asimptotik anahtar hızı |
| #26 | SDK API'si, sürümleme ve kararlılık politikası |
| #27 | Komut satırı aracı (`main.py`'nin yerini alır) |
| #28 | Wheel yayınlama ve tedarik zinciri güvenliği |
| #29 | Performans ölçümleri ve hedefler |

### Düzeltmeler

- Proposal 0001 → issue 005 ve issue 005 → Proposal 0001 linkleri kırıktı; düzeltildi.
- Eski iş sırasında #10, bağımlı olduğu #8'den önce geliyordu; düzeltildi.
- Tüm göreli linkler ve bağımlılık grafiği betikle kontrol edildi: kırık link
  ve döngüsel bağımlılık yok.

## 8. Yol haritası

| Aşama | Issue'lar | Çıkış kriteri |
|---|---|---|
| 0 Karar | #2, #17, #26 | ADR kabul edildi; eski motorlar seed'li ve dondurulmuş |
| 1 Temel | #3, #18, #19, #20, #4 | Workspace derleniyor; spec/IR/şema/RNG hazır |
| 2 Referans fizik | #5, #6, #21 | Yoğunluk matrisi ve sahte backend doğrulanmış spec'i çalıştırıyor |
| 3 Protokoller | #7, #8, #10, #9 | BB84/B92/E91 + intercept-resend yerel ve Qiskit backend'lerinde |
| 4 Optik ve açık sistemler | #23, #11, #22, #25, #12 | Gürültü, MCWF, fotonik olaylar, PNS/decoy kestirimi |
| 5 SDK yüzeyi | #24, #13, #27 | Python API, Qiskit/Aer adaptörü, CLI |
| 6 Kalite ve yayın | #14, #15, #29, #28, #16 | Testler yeşil, wheel'ler yayınlandı, dokümantasyon tamam |

#17 ve #5 hemen başlayabilir; ikisinin de bağımlılığı yok.

## 9. Karar bekleyen konular

1. **Entegrasyon modu (#2):** Python API birincil, C API isteğe bağlı olsun mu?
2. **Eski sınıflar:** v0.1 sınıfları 1.0'a kadar eski NumPy motoruyla mı
   çalışsın (önerilen), yoksa Rust motoruna mı geçsin?
3. **Python alt sınırı:** 3.8/3.9 kullanıcıları için 3.10'a geçiş 0.2.0'da duyurulsun mu?
4. **Windows desteği:** Tier 2 (derlenir + smoke test) mi, en iyi çaba mı?
5. **İlk laboratuvar verisi:** Hangi laboratuvar ve hangi anonimleştirilmiş veri seti?

## 10. Riskler

| Risk | Olasılık | Etki | Önlem |
|---|---|---|---|
| Qiskit C API minor sürümlerde kırılır | Yüksek | Orta | C API modülü ayrı ve isteğe bağlı; uyumsuzlukta M1'e geri düşülür |
| Aer bakımının azalması | Orta | Orta | Aer isteğe bağlı; yerel yoğunluk matrisi backend'i referans çözücü |
| Rust motorunun sayıları eski motordan farklı çıkar ve kullanıcıyı şaşırtır | Yüksek | Orta | v0.1 sınıfları eski motorda kalır; yeni API ayrı; farklar dokümante edilir |
| İstatistiksel testlerin kararsızlığı | Orta | Düşük | Sabit seed, α = 10⁻⁶ tabanlı toleranslar, tekrar deneme yasağı |
| Python 3.10 alt sınırının kullanıcıları dışarıda bırakması | Düşük | Düşük | 0.1.x hattı 3.8+ için kurulabilir kalır |

## Kaynaklar

- [Qiskit C API referansı](https://quantum.cloud.ibm.com/docs/api/qiskit-c)
- [Qiskit C API kurulumu](https://quantum.cloud.ibm.com/docs/en/guides/install-c-api)
- [Qiskit C API ile Python eklentisi](https://quantum.cloud.ibm.com/docs/en/guides/c-extension-for-python)
- [Qiskit 2.4 sürüm notları](https://eu-de.quantum.cloud.ibm.com/docs/api/qiskit/release-notes/2.4)
- [Qiskit 2.6 sürüm notları](https://quantum.cloud.ibm.com/docs/en/api/qiskit/release-notes/2.6)
- [qiskit (PyPI)](https://pypi.org/project/qiskit/)
- [qiskit-aer (PyPI)](https://pypi.org/project/qiskit-aer/)
- Ma, Qi, Zhao, Lo, "Practical decoy state for quantum key distribution", *Phys. Rev. A* 72, 012326 (2005)
