# EONVIUM · Bütünleşik kaynak kataloğu — REV-09

**15 Aralık 2026 · 57 ayrı araştırma kaydı · Owner politika düzeltmesi · REV-08 ve içerdiği önceki revizyonlar değiştirilmeden eklenmiştir.**

[İşlev kataloğu](#rev-09-işlev-kataloğu) · [Açık kalan işlevler](#açık-kalan-işlevler) · [Ürün öncelikleri](#ürün-öncelikleri) · [Özgün REV-08](#özgün-rev-08)

## 1. Kapsam, kanıt ve kabul sınırı

**Güncel Owner politikası:** Aynı işlev için araştırma ve uygun mevcut kaynak seçim sırası doğrudan yazılmış x86-64 Assembly → C → C++. Bu sıra, her işlevin Assembly ile yazılmasını veya C/C++ kaynaklarının Assembly diline taşınmasını gerektirmez. Native ürün geliştirmesinde ana dil C'dir. Uygun mevcut Assembly ve C kaynakları, ayrıca uygun Assembly/C çözümü bulunmadığında kullanılabilir mevcut C ABI sunan C++ kütüphaneleri, güncel Owner yetkilendirmesi ve DevStd kaynak kabul koşulları dahilinde özgün dillerinde kullanılabilir. Yeni C++ uygulama kodu veya yeni C++ uyarlayıcısı bu belgeyle yetkilendirilmez. Web uygulaması için WAT → WASM politikası değişmez. Standart, sözlük, model, şema ve veri setleri uygulama kodundan ayrı değerlendirilir. C ABI, SIMD intrinsic, JIT, derleyici çıktısı veya ORC üretimi tek başına doğrudan yazılmış Assembly kanıtı değildir. Bu araştırmada kaynak kabulü, entegrasyon, test veya performans ölçümü yapılmadı.

**Ürün önceliği:** Dört projenin Functional Release teslimatları önceliklidir. Assembly migrasyonu, bağımsız Assembly Ar-Ge ve benchmark çalışmaları ertelenmiştir. Uygun kütüphane mevcutsa, yalnızca dil tercihi nedeniyle yeniden yazılmaz. Katalogda uygun çözümü olmayan tekrar kullanılabilir genel amaçlı işlev Owner/Manager'a bildirilir; ilgili iş bekletilir ve diğer bağımsız ürün geliştirmeleri sürdürülür. EONVIUM'a özgü ürün mantığı geliştiricinin görevidir. Bu belge yeni geliştirme, bağımlılık veya kaynak kabul yetkisi vermez.

**Tarihsel kayıtlar:** Ekli REV-08 ve önceki revizyonlar özgün baytlarıyla korunur. Bu bölümlerdeki Assembly-only, C/C++ yalnız pasif referans ve zorunlu migrasyon ifadeleri tarihsel olup güncel Owner politikası değildir. Çelişki halinde Owner tarafından yetkilendirilmiş güncel DevStd esas alınır.

Araştırmacının özgün REV-09 oturumunda DevStd kamu bağlantısına erişilemedi; Owner tarafından belirlenmiş güncel arşivin tamamı o oturumda yeniden doğrulanamadı. Bu politika düzeltmesinde yerel DevStd-05 README ve Library-First hükümleri ile Owner'ın sonraki ürün öncelikleri esas alındı; arşivin tamamı için yeni uygunluk veya kabul beyanı verilmez. Bu nedenle yalnız katalog araştırması yapıldı; geliştirme veya entegrasyon başlatılmadı. Her gerçek kabul öncesinde güncel DevStd, tam kaynak ve lisans, özgün yazarlık, hedef ABI/ISA, transitive bağımlılıklar ve ürün kapsamı doğrulanmalıdır. Tarihsel öneriler yeni yetki anlamına gelmez.

**Durum kodları:** A = ilgili Assembly alt yordamı için somut aday (tam işlev değil); R = C/C++ araştırma adayı (uygun kaynak kabulünden sonra özgün dilinde kullanılabilir); S = standart/teknik belge; D = pasif veri veya model; P = ön aday, ayrıntı veya kaynak erişimi doğrulanmamış; X = doğrudan kullanım dışı. V = bu revizyonda kamuya açık belge/kaynak sayfası veya arama sonucu görüldü; H = REV-08'den devralınan iz. V tam dosya denetimi veya kabul değildir. Lisanslar proje düzeyinde ön bilgidir; türetilmiş kaynak ve veri hakları ayrıca incelenir. Bağlantılar sabit commit olarak kabul edilmemelidir. A bulunmayan her satırda bu durum açıkça belirtilir. İlgili Assembly adayına öncelik verilir; ancak kısmi bir çekirdek, tüm işlevin yerine geçmez. Linux x86-64 başlıca native araştırma hedefidir; diğer platformlar ve ABI'ler ayrı doğrulanır. Ivy Bridge/i5-3470 için AVX2, FMA3, AVX-512 ve VNNI kullanılamaz; AVX, SSE4.2 ve F16C için ilgili CPU/OS sözleşmesi ayrıca incelenir.

## REV-09 işlev kataloğu

### 01 · Ses ve multimedya

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F01 · libsoxr | A: [FFmpeg resample.asm](https://github.com/FFmpeg/FFmpeg/blob/master/libswresample/x86/resample.asm) (V, dosya lisansı incelenecek); aynı kütüphane değildir | R: [soxr.c](https://github.com/chirlu/soxr/blob/master/src/soxr.c), [soxr.h](https://github.com/chirlu/soxr/blob/master/src/soxr.h) (V, LGPL-2.1+); H: K04 libsamplerate (BSD-2) | `soxr_create/process/delete`, FIR/polyphase, kesirli faz, kanal düzeni, akış sonu ve gecikme. Tam Assembly soxr yok; FFT/filtre tabloları ve matematik ayrıştırılmalı. LASR. |
| F02 · libebur128 | A/H: FFT ve filtre alt yordamları; doğrudan R128 uygulaması yok | R: [ebur128.c](https://github.com/jiixyj/libebur128/blob/master/ebur128/ebur128.c), [proje](https://github.com/jiixyj/libebur128) (V, MIT) | `ebur128_add_frames_float`, `ebur128_loudness_global`, `ebur128_true_peak`; K-weighting, momentary/short-term/integrated LUFS, mutlak/bağıl gate, kanal ağırlığı, true peak oversampling. Ses tepe değeri LUFS değildir. LASR/LLS. |
| F03 · GStreamer | A/H: FFmpeg codec/SIMD parçaları; bütün pipeline için Assembly yok | R: [GStreamer audio-resampler.c](https://github.com/GStreamer/gst-plugins-base/blob/master/gst-libs/gst/audio/audio-resampler.c) (V, LGPL ailesi); [ORC tasarımı](https://gstreamer.freedesktop.org/documentation/additional/design/orc-integration.html) (V, X: üretilmiş kod); [ana proje](https://github.com/GStreamer/gstreamer) (P: güncel yollar) | Pad/caps, timestamp, segment, backpressure, buffer lifetime, EOS ve hata yayılımı. GObject/GLib ve eklenti bağımlılıklarını incele; yalnız gerekli işlev ve uygun mevcut kütüphane bileşenlerini seç. Migrasyon zorunlu değildir. LASR. |

### 02 · Model dosyaları ve sayısal işlemler

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F04 · SafeTensors | H: ASM-008/009 JSON yordamları kısmi; tam okuyucu yok | S: [biçim](https://github.com/safetensors/safetensors) (V; upstream Rust, X uygulama); R: [safetensors.hh](https://github.com/syoyo/safetensors-cpp/blob/main/safetensors.hh) (V, lisans dosyası teyit edilecek) | 8 bayt LE başlık uzunluğu, JSON dtype/shape/offset, taşma, çakışma, eksik veri ve bellek eşleme. LASR için zorunluluk değildir; mevcut model biçimi kararını değiştirmez. |
| F05 · GGUF | Tam Assembly parser bulunmadı | S: [GGUF belirtimi](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md); R: [gguf.cpp](https://github.com/ggml-org/ggml/blob/master/src/gguf.cpp) (V, MIT proje) | Magic/version, typed metadata, tensor dizini, alignment, blok boyutu, offset ve taşma. GGUF farklı model mimarilerini kendiliğinden çalıştırmaz. |
| F06 · FP32 | A/H: ASM-003 [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS), SGEMM x86-64; ASM-020 aktivasyon (ISA kısıtlı). [Assembly çekirdek sürüm notları](https://github.com/OpenMathLib/OpenBLAS/releases) V | R: OpenBLAS C packing/dispatch; ggml C CPU işlemleri (P: seçilecek dosya); BSD-3/MIT proje | FP32 GEMM/GEMV, dot, softmax, layer norm, NaN/Inf, taşma, stride, accumulation sırası. Ivy Bridge AVX yolunu seçmeden önce kaynak/ISA incele. LASR. |
| F07 · FP16 | H: OpenBLAS FP32 çekirdeği ancak çevrilmiş veriyle; tam FP16 Assembly motoru yok | R: [ggml x86 quants.c](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-cpu/arch/x86/quants.c) (V, MIT); [XNNPACK yapı tanımı](https://github.com/google/XNNPACK/blob/master/BUILD.gn) (V, BSD-3 proje) | binary16 → FP32 dönüşümü F16C ile mümkün; FP16 native aritmetik ayrı. RNE, subnormal, NaN, signed zero, overflow ve FP32 accumulation; C intrinsic Assembly sayılmaz. |
| F08 · INT8 | Tam, özgün ve hedef ISA uyumlu Assembly quant motoru teyit edilmedi | R: ggml [x86 quants.c](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-cpu/arch/x86/quants.c) (V, MIT); XNNPACK VNNI izleri (V, hedef dışı) | Signed/unsigned, scale/zero point, int32 accumulation, saturation, requantize. AVX2/VNNI şartı kabul edilemez; SSE tabanlı sınırlı yolların semantiği ayrıca araştırılmalı. |
| F09 · INT4 | Tam Assembly Q4 çekirdek teyit edilmedi | R: [ggml q4_0/q8_0 x86 dot](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-cpu/arch/x86/quants.c) (V, MIT) | Nibble unpack, block scale, Q4_0/Q4_K ayrımı, int32 veya FP32 birikim. INT4 genel bir dosya biçimi değildir. Quantize/dequantize ayrı işler; i5 AVX2 yok. |

### 03 · Konuşma ve ses analizi

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F10 · Acoustic Echo Cancellation | A/H: ASM-022 FFT; tam adaptif echo giderici yok | R: [SpeexDSP mdf.c](https://github.com/xiph/speexdsp/blob/master/libspeexdsp/mdf.c) (V, BSD ailesi); WebRTC AEC3 C++ (P, dosya/izin teyidi) | Referans playback + mikrofon; adaptif MDF, gecikme, double-talk, residual echo. Tek kanallı kayıt gürültü temizleme ile aynı değildir. LASR. |
| F11 · Audio Event Classification | A/H: FP32/FFT parçaları; tam sınıflandırıcı yok | R: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) audio tagging (V, Apache-2.0 proje); D: [YAMNet model kartı](https://huggingface.co/litert-community/MediaPipe-AudioClassifier-YAMNet) (V; model hakları ayrı) | Log-mel, pencere, multi-label skor, zamansal birleştirme, bilinmeyen sınıf. ONNX/TFLite yürütme bağımlılıkları ayrı kaynak kabulü gerektirir; otomatik kabul yoktur. Müzik/konuşma/çevresel ses etiketleme; ASR yerine geçmez. |
| F12 · Speaker Separation | A/H: FFT, FP32; tam ayrıştırma Assembly kaynağı yok | R: [sherpa-onnx source separation](https://github.com/k2-fsa/sherpa-onnx) (V, Apache-2.0; model ayrı) | Örtüşen konuşmaların dalga biçimlerini ayırmak, diarization veya speaker identification değildir. Kaynak ayrıştırma modelinin özellikle konuşmacı ayrımı yaptığı ve izinleri doğrulanmadı; generic music separation yeterli değil. LASR. |

### 04 · Yazım, mesafe ve heceleme

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F13 · Aspell | Tam Assembly yazım motoru yok | R: [Aspell typo_editdist.cpp](https://sources.debian.org/src/aspell/0.60.8.3-1/modules/speller/default/typo_editdist.cpp) (V, C++, LGPL ailesi); H: K02 Hunspell | `aspell_speller_check/suggest`, sözlük lookup, ağırlıklı typo maliyeti ve öneri sıralaması. Dil sözlükleri ayrı haklar; Unicode ve Türkçe ek kuralları ayrıca. LLS. |
| F14 · libvoikko | Tam Assembly uygulama yok | R: [libvoikko README](https://github.com/voikko/corevoikko/blob/master/libvoikko/README) (V, C++/C API; GPL ailesi, kesin dosya lisansı teyit) | `voikkoSpellCstr`, morphology, grammar, hyphenation; özellikle dil kaynaklarına bağlıdır. Fince kapsamı Türkçe veya tüm diller için kanıt değildir. LLS. |
| F15 · Edlib | H: ASM metin/bit yordamları; bulunan x86 eğitim örnekleri lisans/64-bit/kapsam teyitsiz | R: C alternatifi [strgroup](https://github.com/reifjulian/strgroup) (V, lisans teyidi); C++ [Edlib](https://github.com/Martinsos/edlib), [MIT](https://github.com/Martinsos/edlib/blob/master/LICENSE) (V) | `edlibAlign`, Myers bit-vector, global/prefix/infix alignment, edit path. Unicode codepoint/grapheme eşlemesi ve özel maliyet ayrı. LLS/ER/ET. |
| F16 · libhyphen | Tam Assembly desen tabanlı heceleyici yok | R: [hyphen.c](https://github.com/hunspell/hyphen/blob/master/hyphen.c), [hyphen.h](https://github.com/hunspell/hyphen/blob/master/hyphen.h) (V, LGPL-2+ dosya bildirimi; diğer lisans seçenekleri ayrıca) | `hnj_hyphen_hyphenate2`, Liang pattern, minimum left/right, bileşik kelime ve replacement. Türkçe heceleme sözlüğü, dil kuralları ve görünür tire davranışı ayrı. LLS. |

### 05 · Metin yerleşimi ve düzenleme

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F17 · Pango | H: ASM-018 glyph, ASM-025 glass; tam şekillendirme/layout yok | R: [Pango README](https://github.com/GNOME/pango/blob/main/README.md), [API](https://docs.gtk.org/Pango/index.html) (V, LGPL-2.1+) | `pango_layout_set_text`, cursor positions, itemization, bidi, shaping, cluster, wrap. GLib/HarfBuzz/font backend zinciri; yalnız gereken metin sözleşmeleri. LLS/ET. |
| F18 · Fontconfig | H: glyph; font keşfi ve eşleştirme motoru yok | R: [Fontconfig](https://www.freedesktop.org/software/fontconfig/), [fcmatch.c mirror](https://github.com/behdad/fontconfig/blob/master/src/fcmatch.c) (V, izinli MIT-benzeri lisans; kesin dosya kontrolü) | `FcFontMatch`, family/style/weight/lang/charset, config substitutions, cache. Font lisansı ayrı; font fallback davranışı Owner kapsamına bağlı. LLS/ET. |
| F19 · GtkSourceView | H: glass (kısmi çizim); tam editor yok | R: [GtkSourceView](https://github.com/GNOME/gtksourceview) (V, LGPL-2.1+ proje) | GtkTextView temeli, search/replace, undo, syntax highlighting, line numbers, snippets. C/GObject ve GTK/Pango bağımlılıkları; mevcut UI kütüphanesinin uygunluğu ve bağımlılıkları ayrı değerlendirilir; doğrudan kullanım ancak kaynak kabulüyle mümkündür. LLS. |
| F20 · GtkTextView | H: ASM-025 glass; interaktif çok satırlı editör değil | R: [gtktextview.c](https://github.com/GNOME/gtk/blob/main/gtk/gtktextview.c) (V, LGPL ailesi) | TextBuffer/iter, selection, caret, IME, scroll, hit testing, wrap, değişiklik olayları ve document ownership. Atomic save ayrı işlev. LLS/ET. |

### 06 · Dil kaynakları değişim biçimleri

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F21 · TMX | Tam Assembly TMX yok | S: [TMX 1.4b](https://www.ttt.org/oscarStandards/tmx/) (V); R/H: libxml2 genel XML C ayrıştırıcı; özel C/C++ TMX motoru teyit edilmedi | `tu/tuv/seg`, `xml:lang`, inline codes, metadata, duplicate segments, round-trip. XML okuyabilmek TMX uyumluluğu değildir. LLS. |
| F22 · TBX | Tam Assembly TBX yok | S: [ISO 30042:2019](https://www.iso.org/cms/%20render/live/en/sites/isoorg/contents/data/standard/06/25/62510.html), [TBX-Basic RNG/XSD/Schematron](https://www.tbxinfo.net/developer-resources/) (V); R/H: libxml2 | `conceptEntry/langSec/termSec`, terminoloji, tanımlar, data categories, dialect profili. Özel C/C++ TBX motoru teyitsiz. Şema ve terminoloji veri izinleri ayrı. LLS. |
| F23 · XLIFF | Tam Assembly XLIFF yok | S: [OASIS TC FAQ](https://www.oasis-open.org/committees/xliff/faq.php), [OMOS](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=xliff-omos) (V); R/H: libxml2 | 1.2 ve 2.x ayrı profiller; source/target, unit/segment, inline codes, state, skeleton ve ID round-trip. Özel C/C++ tam parser teyitsiz; normative sürüm seçilmeli. LLS. |

### 07 · Corpus ve istatistiksel dil araştırması

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F24 · Concordance | H: ASM-017 LinAsm arama/sıralama; corpus motoru yok | R: [CWB Core](https://cwb.sourceforge.io/projects/cwb/), [CQP docs](https://cwb.sourceforge.io/docs/documentation/) (V, C, GPL ailesi; dosya teyidi) | Token-position index, KWIC, sol/sağ bağlam, corpus/konuşmacı/zaman filtreleri ve sonuç kaynağı. LLS/ER. |
| F25 · N-gram | H: ASM-017 sayma/sıralama; n-gram motoru yok | R: CWB C (V, corpus sayımı); C++ [KenLM lisansı](https://github.com/kpu/kenlm/blob/master/LICENSE), [proje](https://github.com/kpu/kenlm) (V/P, LGPL ailesi ve dosya istisnaları) | Karakter/token n-gram frekansı ile backoff olasılık modeli ayrı. Trie/hash, log-probability, OOV, smoothing ve sınır belirteçleri. LLS/LASR. |
| F26 · Collocation | H: ASM-017 ve FP32 istatistik; tam collocation yok | R: CWB [CQP](https://cwb.sourceforge.io/docs/documentation/) (V); C [GSL](https://www.gnu.org/software/gsl/) (P, GPL; resmi erişim başarısız) | Pencere co-occurrence, observed/expected, PMI, log-likelihood, t-score, min frekans ve yönlü bağlam. CWB'nin özel collocate kaynak dosyası teyitsiz; istatistik formülleri ayrı. LLS. |

### 08 · Dilbilimsel analiz

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F27 · Fonetik analiz | H: FFT ve ses çekirdekleri; tam G2P/akustik analiz yok | R: C [eSpeak NG dictionary/G2P](https://github.com/espeak-ng/espeak-ng/blob/master/docs/dictionary.md) (V, GPL-3+ proje); H: K03 PocketSphinx | Yazı→fonem, vurgu, istisnalar; gerçek ses için acoustic alignment, duration ve confidence ayrı. IPA telaffuz veri lisansı ve dil kapsaması. |
| F28 · Morfolojik analiz | Tam Assembly morfolojik FST yok | R: C [Foma](https://fomafst.github.io/), [kaynak README](https://github.com/mhulden/foma/blob/master/foma/README) (V, Apache-2); D/P: [TRmorph](https://github.com/coltekin/TRmorph) (V, MIT sürüm bildirimi) | FST lookup/generation, lemma, ekler, POS/feature, çoklu çözüm. Türkçe TRmorph verisi Foma ve derleme araçları ister; yalnız izinli pasif varlık. |
| F29 · Semantik analiz | H: FP32 dot/vector; tam bağlamsal anlam motoru yok | D/R: [Princeton WordNet](https://wordnet.princeton.edu/) (V, özel WordNet izinleri; C kaynak API ayrı teyit); C++ fastText [proje](https://github.com/facebookresearch/fastText) (V, MIT proje) | Synset, hypernym/hyponym, sense ambiguity; embedding cosine ve bağlamsal anlam ayrı. WordNet İngilizce ağırlıklı, embedding tek başına anlamsal doğrulama değildir. LLS/ER. |
| F30 · Dilbilgisi analizi | Tam Assembly grammar parser yok | R: C [Link Grammar](https://github.com/opencog/link-grammar), [dokümantasyon](https://opencog.github.io/link-grammar-website/) (V, LGPL-2.1); C++ libvoikko (F14) | Bağlantılı sözdizimi, parse ambiguity, agreement, grammar errors. Türkçe sınırlı sözlük varlığı kapsam/kalite garantisi değildir. LLS. |
| F31 · Lehçe analizi | Tam Assembly lehçe sınıflandırıcısı yok | R: C++ [fastText language ID](https://fasttext.cc/docs/en/language-identification) (V, MIT kod; model ayrı); D/P: [LIDstral Arabic](https://huggingface.co/Morocco-MITNRA-Labs/LIDstral-Arabic?library=fasttext) (V model kartı) | Dil kimliği lehçe kimliği değildir. Alt sınıflar, bölgesel corpora, unknown/abstain, calibration, metin ve ses ayrı. Türkçe lehçe modeli veya tam C/C++ lehçe çözümü doğrulanmadı. |

### 09 · Profesyonel altyazı

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F32 · DAPT | Tam Assembly DAPT motoru yok | S: [W3C DAPT](https://www.w3.org/TR/dapt/) (V; sürüm/durum uygulama öncesi sabitlenmeli); [requirements](https://www.w3.org/TR/dapt-reqs/); R/H: XML/TTML parser; [BBC validator](https://github.com/bbc/ttml-validator) (V, uygulama dili teyit edilmeden referans kabul edilmez) | TTML2 profil, script event, dialogue/description, original/translated text, timing, speaker ve audio mixing metadata. Tam C/C++ DAPT parser teyitsiz. |
| F33 · iTT | Tam Assembly iTT motoru yok | S: [Apple Film Specification — iTT](https://help.apple.com/itc/filmspec/en.lproj/static.html) (V); R/H: REV-06 V10 FFmpeg TTML ve libass kısmi | TTML1 subset, izinli namespaces/tags, frame rate/timecode, regions, stiller, Apple teslim kuralları. Tam iTT C/C++ converter/validator teyit edilmedi. |
| F34 · Profesyonel altyazı QC | H: FFmpeg/libass çekirdekleri; tam QC motoru yok | S: [Netflix timing](https://partnerhelp.netflixstudios.com/hc/en-us/articles/360051554394-Timed-Text-Style-Guide-Subtitle-Timing-Guidelines), [W3C IMSC](https://github.com/w3c/imsc); Y/P: [BBC TTML validator](https://github.com/bbc/ttml-validator) (V); R/H: libass, FFmpeg, Edlib, hyphen | Ayrı kontroller: CPS/WPM, min/max duration, gap/overlap, frame sync, shot change, satır uzunluğu, line break, safe area, glyph/encoding, speaker/SDH, missing/duplicate cues, translation consistency. Profile/language-specific eşik; editorial kalite otomatik doğrulanamaz. BBC araç dili ve lisansı ayrıca; tam Assembly/C/C++ QC paketi yok. LLS/LASR. |

### 10 · Finans ve kayıt bütünlüğü

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F35 · MPFR | A/H: ASM-027 [GMP](https://gmplib.org/) mpn/x86_64 (LGPL-3+ veya GPL-2+ aileleri, seçilen dosyaya göre); tam MPFR Assembly yok | R: [MPFR](https://mpfr.org/), [C manual](https://mpfr.org/mpfr-current/mpfr.html) (V, LGPL-3+) | `mpfr_add/mul/div`, precision, doğru yönlü rounding, exponent bounds, flags. GMP integer limb alt katmanıdır. Para için sabit ölçekli tam sayı/decimal sözleşmesini MPFR ile değiştirme; ikili floating-point decimal kesinliği garanti etmez. ET/ER. |
| F36 · Transaction Ledger | Tam Assembly double-entry ledger kütüphanesi doğrulanmadı | R: SQLite [session API](https://www.sqlite.org/session.html) (V, public domain; işlemler için H: SQLite); S: [TigerBeetle veri modeli](https://docs.tigerbeetle.com/coding/data-modeling/) (V, yalnız davranış dokümanı; Zig uygulama X) | Balanced debit/credit, currency/scale, idempotency, atomic posting, reversal, append-only audit, crash recovery. SQLite yalnız depolama davranışı referansı; ledger semantiğini sağlamaz. Tam C/C++ ledger kaynağı bulunmadı. ET. |
| F37 · Change Data Capture (CDC) | H: Assembly hash/dosya işlemleri; tam log capture yok | R: [SQLite session extension](https://www.sqlite.org/sessionintro.html), [API](https://www.sqlite.org/session.html) (V, C, public domain) | `sqlite3session_changeset`, row key, old/new values, conflict, replay. Session net değişiklikleri birleştirir; silinen/geri alınan ara işlemlerin eksiksiz audit log'u değildir. Commit sequence, durable cursor, replay idempotency ayrı. ET/ER. |

### 11 · Ürün kodları, sınıflandırma ve ticari değişim

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F38 · GTIN | Tam Assembly GS1 validator bulunmadı | S: [GS1 check digit](https://www.gs1.dk/en/vaerktojer/beregn-dit-kontrolciffer); R: C [Zint manual](https://github.com/zint/zint/blob/master/docs/manual.pmd) (V, backend BSD-3 ailesi; dosya teyidi) | GTIN-8/12/13/14, ağırlık 3/1, mod-10, leading zero korunumu, 14 haneli canonical eşleştirme; checksum geçerli olması tahsis edilmiş ürün kimliği olduğunu göstermez. ET/ER. |
| F39 · EAN | Tam Assembly EAN decoder/encoder yok | R: C [Zint](https://github.com/zint/zint/blob/master/docs/manual.pmd) (V); [GS1 GTIN/EAN ayrımı](https://support.gs1.org/support/solutions/articles/43000734124-what-is-the-difference-between-a-gs1-gtin-a-barcode-an-ean-and-a-upc%22) (V); ZBar C decoder (P, LGPL ailesi) | EAN-8/13, check digit, parity ve guard pattern, quiet zone. Görsel tarama ayrı; sayısal doğrulama tek başına barkod tanıma değildir. |
| F40 · UPC | Tam Assembly UPC motoru yok | R: C [Zint UPC-A/E](https://github.com/zint/zint/blob/master/docs/manual.pmd) (V); ZBar C (P) | UPC-A GTIN-12; UPC-E zero suppression, number system ve expansion kuralları. UPC-E'yi yalnız sıfır ekleyerek normalleştirme. ET/ER. |
| F41 · ISBN | Tam Assembly ISBN parser yok | S: [GS1 ISBN barcode](https://support.gs1.org/support/solutions/articles/43000734165-how-is-an-isbn-used-in-a-gs1-barcode); R: C Zint ISBN/EAN (V) | ISBN-10 mod-11 ve X; ISBN-13 mod-10, 978/979, dönüşüm kısıtları. ISBN-13'ün tümü ISBN-10'a dönüştürülemez. Kitap kayıt yetkisi ve range metadata ayrı. |
| F42 · GS1 GPC | Assembly/C/C++ özel sınıflandırıcı teyit edilmedi | D/S: [GS1 GPC archive](https://ref.gs1.org/standards/gpc/archive), [artefacts](https://ref.gs1.org/standards/gpc/artefacts) (V; Kasım 2026 veri sürümü görüldü; GS1 şartları) | Segment/family/class/brick/attribute, XML/XLSX veri, sürüm ve tarih, dil eşlemeleri. GPC ürün sınıfı olup GTIN değildir. Otomatik sınıflandırma için ayrı kanıt ve belirsizlik gerekir. |
| F43 · UNSPSC | Assembly/C/C++ özel sınıflandırıcı teyit edilmedi | D/S: [UNDP UNSPSC](https://www.undp.org/unspsc) (V; codeset erişimi, dağıtım ve kullanım şartları ayrı) | 8 haneli segment/family/class/commodity kodu, hiyerarşi ve sürüm; hizmetler de kapsanır. GPC↔UNSPSC kesin bire bir eşleme varsayılmaz. |
| F44 · EDI | Tam Assembly EDIFACT/X12 parser yok | R/P: C [Edival](https://sourceforge.net/projects/edival/) (V proje tanımı; kaynak dosya/lisans teyitsiz), S: GS1 [EDI GTIN kuralı](https://support.gs1.org/support/solutions/articles/43000734355-what-is-the-required-format-of-gtin-in-gs1-edi-standards-) (V) | EDIFACT UNA/UNB/UNH/UNT, release char; X12 ISA/GS/ST/SE, delimiters ve kontrol sayıları. Message directory ve X12 lisans hakları ayrı. EDI tek bir format değil; Edival bakım ve güvenlik durumu açık. |
| F45 · UBL | Tam Assembly UBL motoru yok | S: [OASIS UBL 2.4](https://docs.oasis-open.org/ubl/UBL-2.4.html) (V), [şemalar](https://docs.oasis-open.org/ubl/os-UBL-2.4/xsd/common/index.html); R/H: libxml2 (C, genel XML) | Invoice/order/credit note, currency/tax/quantity, namespaces, XSD + business rules, imza profili. UBL-TR gibi ülke profili ayrıca doğrulanır. Tam C/C++ UBL iş kuralları motoru teyit edilmedi. |

### 12 · Bilimsel hesaplama, sınıflandırma ve optimizasyon

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F46 · GSL | A/H: OpenBLAS/ASM-017; bütün GSL yok | R: [GNU GSL](https://www.gnu.org/software/gsl/) (P, bu erişim başarısız); [GSL reference mirror](https://irtfweb.ifa.hawaii.edu/SoftwareDocs/gsl/gsl-ref-html/gsl-ref_1.html) (V, C, GPL) | Statistics, BLAS, linear algebra, integration, roots, random distributions. `gsl_stats_mean`, `gsl_linalg_*`; GPL türev şartları. Yalnız ihtiyaç duyulan yordamı seç; OpenBLAS sadece alt katman. |
| F47 · LIBLINEAR | A/H: OpenBLAS dot; bütün linear solver yok | R: [LIBLINEAR](https://github.com/cjlin1/liblinear), [resmi açıklama](https://www.csie.ntu.edu.tw/~cjlin/liblinear/) (V, C/C++, BSD-3) | `train/predict`, sparse feature nodes, logistic regression, linear SVM, regularization, model serialization. C API C++ çekirdeğini değiştirmez. ER/ET. |
| F48 · LIBSVM | A/H: vector dot; tam kernel SVM yok | R: [LIBSVM](https://github.com/cjlin1/libsvm), [FAQ](https://www.csie.ntu.edu.tw/~cjlin/libsvm/faq.html) (V, C++, BSD-3 ailesi) | `svm_train/predict`, kernel, support vectors, scaling, SMO, classification/regression/one-class. Model kalibrasyonu ve sınıf dengesi ayrı. ER/ET. |
| F49 · GLPK | A/H: lineer cebir alt yordamı; tam LP/MIP Assembly yok | R: [GNU GLPK](https://www.gnu.org/software/glpk/) (P, doğrudan erişim başarısız; C, GPL-3+ ön bilgi); [Debian kaynak arşivi](https://sources.debian.org/src/glpk/) (P, takip izi) | `glp_simplex`, `glp_intopt`, bounds/constraints, sparse matrix, infeasible/unbounded, tolerans ve branch-and-bound. Kaynak dosya doğrulaması eksik. |
| F50 · HiGHS | A/H: BLAS; tam LP/QP/MIP solver yok | R: C++ [HiGHS](https://github.com/ERGO-Code/HiGHS), [resmi açıklama](https://highs.dev/index.html) (V, MIT) | C interface `highs_c_api.h`, LP/MIP/convex QP; presolve, simplex/IPM, sparse model, status/optimality. C interface doğrudan Assembly kabulü sağlamaz. GLPK ile kapsam/lisans karşılaştırması. ER/ET. |

### 13 · Benzerlik ve tekilleştirme

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F51 · Perceptual Hashing | A/H: ASM-007 libjpeg-turbo DCT ve ASM-006 codec; tam pHash yok | R: C++ [pHash](https://github.com/aetilius/pHash) (V, GPL ailesi olası; seçilen fork lisansı teyit edilmeden kullanılamaz), [DCT hash örneği](https://github.com/alangshur/perceptual-dct-hash) (V, lisans teyitsiz) | Resize/grayscale, düşük frekans DCT, median threshold, Hamming distance, orientation ve collision. JPEG DCT'nin ölçek/normalizasyonu pHash'e eşit kabul edilmez. Image hash exact hash değildir. ET/ER. |
| F52 · Deduplication | A/H: R5-004 BLAKE3 x86-64, ASM-004 ISA-L CRC; exact digest alt yordamı | R: C++ [FastCDC header](https://github.com/google/cdc-file-transfer/blob/main/fastcdc/fastcdc.h) (V, Apache-2 proje ön bilgisi); S: [FastCDC algorithm](https://www.usenix.org/conference/atc16/technical-sessions/presentation/xia) (V/P: URL parametresiz iz) | Dosya exact dedup: digest + uzunluk + doğrulama; chunk dedup: gear rolling hash, min/avg/max, chunk index. Ürün entity dedup: canonical identifiers + fuzzy candidate + kanıtlı merge, ayrı iş. CRC collision nedeniyle kimlik kanıtı değildir. |

### 14 · Ticari araştırma ve veri analizi

| ID / işlev | Assembly önceliği | C → C++ kaynakları / kanıt / lisans | İşlevsel sınır ve entegrasyon değerlendirmesi |
|---|---|---|---|
| F53 · Forecasting | A/H: OpenBLAS, ASM-017 istatistik; tam forecasting yok | R: C [ctsa](https://github.com/rafat/ctsa) (V, lisans dosyası teyit edilecek); H: TA-Lib K07 (göstergeler, tahmin motoru değil) | ARIMA/SARIMA/SARIMAX, ETS/naive karşılaştırması, seasonality, missing dates, fit ve forecast intervals. Geçmiş talep verisinden tahmin; belirsizlik ve leakage kontrolü gerekli. ET/ER. |
| F54 · Anomaly Detection | A/H: istatistik/vector alt yordamları; tam anomaly engine yok | R: C++ [isotree](https://github.com/david-cortes/isotree) (V, BSD-2 proje ön bilgisi); [librcf](https://github.com/ankane/librcf) (V, lisans/bağımlılık teyit edilecek); GSL temel z-score/MAD | Robust z/MAD, Isolation Forest, streaming drift; threshold, segment/seasonality, false positives. Aykırılık tek başına sahtecilik kanıtı değildir. ER/ET. |
| F55 · Graph Analysis | H: ASM-017 data structures; bütün graph analytics yok | R: C [igraph](https://igraph.org/c/) (V, GPL ailesi), H: K22 Graphviz (çizim/yerleşim, graph analytics ile aynı değil) | BFS/DFS, components, shortest path, PageRank, community, weighted/directed edge; provenance ile bağlantılı edge identity. Graphviz çizim motoru bu analizleri ikame etmez. ER/ET. |
| F56 · Data Provenance | H: BLAKE3 digest, native journal/storage alt yordamları; tam provenance engine yok | S: [W3C PROV-DM](https://www.w3.org/TR/prov-dm/) (V, Recommendation); R: SQLite changeset F37 yalnız persistence referansı | Entity, Activity, Agent, used/generated/derived, source URL + retrieval time + content hash, version, transformations, traceable claims. Hash kaynak gerçekliğini veya hukuki geçerliliği tek başına göstermez. Tam C/C++ provenance motoru teyit edilmedi. ER/ET. |
| F57 · Multi-Criteria Ranking | H: ASM-017 sıralama, OpenBLAS/GSL vektör normları; tam ranking engine yok | R/P: [TOPSIS Solver](https://github.com/lgosek/TOPSIS_Solver) (V proje açıklaması, dil ve lisans kesinleştirilmedi; kabul edilebilir C/C++ kaynak henüz bulunmadı); GSL C norm/istatistik, HiGHS C++ optimization farklı amaç | Weighted sum, benefit/cost, normalize, TOPSIS ideal/anti-ideal distance, missing values, tie break, weights ve sensitivity. Eksik veri skorunu sıfıra çevirmemeli; her kriter ve veri kaynağı açıklanabilir olmalı. ER/ET. |

## Açık kalan işlevler

Bu taramada **57 talep kalemi** ayrı kaydedildi. Başlıkların geniş kapsamı nedeniyle kaynak düzeyinde tamamlanmış veya kabul edilmiş işlev sayısı sıfırdır; araştırma kaynaklarının varlığı işlev kabulü değildir. Adayların tekrar kullanımı nedeniyle satır sayısı benzersiz kütüphane sayısı değildir.

### Tam doğrudan yazılmış x86-64 Assembly karşılığı doğrulanamayanlar

F01–F05, F07–F57: ilgili işlevin tamamını kapsayan, kaynak kökeni, lisans, bağımlılık ve hedef ISA'sı doğrulanmış Assembly kütüphanesi bulunmadı. F06'da SGEMM için somut eski Assembly adayları vardır, fakat bütün FP32 model motoru bulunmadı. Bu nedenle 57 işlevin hiçbirine tam Assembly kabulü verilmez. Bu durum uygun C/C++ kaynaklarının kabulünü veya ürünlerin ilerlemesini tek başına engellemez. Araştırmanın sınırı içinde bulunan kısmi çekirdekler ayrıca listelendi: FFmpeg resampling (F01), OpenBLAS SGEMM (F06), GMP mpn (F35), BLAKE3 digest (F52); REV-08 diğer çekirdekleri H olarak korunmuştur. AVX2/VNNI/JIT/intrinsic kaynaklar doğrudan Assembly olarak sınıflandırılmaz.

### Özel amaçlı uygun C/C++ uygulama kaynağı bulunamayan veya kapsamı tamamlanmayan işlevler

| ID | İşlev | Mevcut kanıt | Açık eksik |
|---|---|---|---|
| F12 | Speaker Separation | sherpa-onnx genel source separation | Özellikle örtüşen konuşmacıları ayıran model/uygulama ve haklar doğrulanmadı. |
| F21 | TMX | TMX 1.4b + genel XML | Tam TMX C/C++ okuyucu/yazıcı teyitsiz. |
| F22 | TBX | ISO özeti + TBX şemaları | TBX profiline özgü tam C/C++ motor teyitsiz. |
| F23 | XLIFF | OASIS belgeleri + genel XML | Tam C/C++ profil motoru ve round-trip teyitsiz. |
| F26 | Collocation | CWB/CQP + GSL | Özel collocation uygulama dosyası ve metrik kapsamı teyitsiz. |
| F31 | Lehçe analizi | fastText + Arapça model izi | Dil bağımsız veya Türkçe özel lehçe motoru ve veri lisansı teyitsiz. |
| F32 | DAPT | W3C + BBC validator | İzinli dilde tam DAPT motoru teyitsiz. |
| F33 | iTT | Apple belirtimi + genel TTML | Tam iTT parser/writer/validator teyitsiz. |
| F34 | Profesyonel altyazı QC | BBC, Netflix, IMSC, kısmi bileşenler | Tek izinli kaynakta bütün QC ve editoryal kontroller teyitsiz. |
| F36 | Transaction Ledger | SQLite ve TigerBeetle davranış belgeleri | Tam C/C++ double-entry ve recovery motoru teyitsiz. |
| F42 | GS1 GPC | Resmi sınıflandırma şeması | GPC'ye özgü otomatik C/C++ sınıflandırıcı yok. |
| F43 | UNSPSC | Resmi codeset | UNSPSC'ye özgü otomatik C/C++ sınıflandırıcı yok. |
| F44 | EDI | Edival C aday | Dosya lisansı, sürüm ve kapsam/aktif bakım teyitsiz. |
| F45 | UBL | OASIS XSD + XML | Özel C/C++ business-rules motoru teyitsiz. |
| F49 | GLPK | Kamuya açık C proje izi | Resmi sayfa erişilemedi; doğrudan kaynak incelemesi eksik. |
| F56 | Data Provenance | W3C PROV-DM | Tam C/C++ lineage motoru teyitsiz. |
| F57 | Multi-Criteria Ranking | TOPSIS proje izi + sayısal çekirdekler | İzinli dil ve lisans kesinleşmiş bağımsız MCDA uygulaması bulunmadı. |

Ek doğrulama boşlukları: F04 safetensors-cpp, F15 strgroup, F51 pHash fork/örnek, F53 ctsa ve F54 librcf için lisans ve bağımlılık dosyası ayrıntılı incelemesi açık; F07–F09 için tam kaynak seviyesinde ISA/dispatch denetimi açık. GSL/GLPK resmi GNU sayfaları ve OpenBLAS/GMP/BLAKE3 bazı kaynak ağacı bağlantıları bu oturumda doğrudan açılmadı; geçmiş kayıtlar silinmedi. Bu boşluklar olumlu kabul olarak yorumlanmaz.

## Ürün öncelikleri

| Ürün | Öncelikli inceleme (yalnız mevcut yetkili kapsam dahilinde) | Sonraki/koşullu araştırma |
|---|---|---|
| LASR | Faster-Whisper/CTranslate2 mevcut model biçimi (`model.bin` ve gerekli eşlik eden dosyalar), OurWay, sıralı gözetimsiz toplu işleme, offline ve canlı ASR, güvenilir altyazı üretimi; F01, F02, F10–F12, F27, F34 yalnız ürün gereksinimi dahilinde | F04–F09 genel katalog araştırması olarak korunur; ilk Functional Release için SafeTensors, model dönüştürücü veya özel tensör motoru zorunluluğu yoktur. Mevcut çıkarım motorunun iç hesaplamaları korunur. CTranslate2 Whisper işlevlerinin DevStd uyumlu erişim yolu ayrı araştırma ve kabul konusudur. |
| LLS | F13–F23, F24–F34: editör, biçimler, dil kaynakları ve QC | F01–F02 ses önizleme/ölçüm gerekirse; kapsam genişletilmez. |
| eTradeon | F35–F45, F51–F52, F56: finans kayıtları, ürün tanımları, veri kanıtı | F46–F50, F53–F55, F57 yalnız ticari kapsam gerektiriyorsa. |
| ER | F15, F24–F31, F38–F45, F46–F57: semantik doğrulama, comparables/opportunities, sıralama ve provenance | F35–F37 finans ve kalıcı değişiklik kaydı yetkili ise. |

Not: Bu öncelikler araştırma amaçlı editoryal sınıflandırmadır. Hiçbir yeni release gereksinimi, model geçişi, ortak kütüphane, veri lisansı, dış bağımlılık veya kabul yetkisi yaratmaz. Mevcut uygulamaların doğru ve yetkili parçaları yalnız daha kısa uygun yol bulunduğunda yeniden değerlendirilir.

### Manager notu — ürün başlangıcı öncesinde açık kararlar

- Araştırma sırası performans garantisi değildir. İşlev kapsamı, doğruluk, lisans, mevcut C API/ABI, hedef işlemci/işletim sistemi ve bağımlılık uyumu sağlanmadan aday seçilmez; benchmark şu anda başlatılmaz.
- Faster-Whisper/CTranslate2 erişim yolu LASR için öncelikli açık araştırma konusudur. Mevcut katalogdaki CTranslate2 kayıtları gerekli Whisper işlevlerinin hazır ve yeterli C ABI'sini doğrulamamıştır. Bu düzeltme yeni bir C ABI, uyarlayıcı veya motor değişikliği yetkilendirmez. SafeTensors ya da GGUF kayıtlarının katalogda bulunması LASR model biçimini değiştirmez.
- Genel kaynak envanteri, onaylanmış ürün bağımlılık listesi değildir. Bir işlevin tam kütüphane karşılığı bulunamaması, diğer bağımsız işlerin durdurulmasını gerektirmez. Yeni genel amaçlı uygulama ancak Owner'ın ayrı kararıyla yapılabilir.
- LASR Engine ile SaaS/API sunucusu ayrı projelerdir; sunucu işlevleri LASR motoruna eklenmez.

## Önceki kayıtların bütünlüğü

REV-08 özgün dosyası: `EONVIUM-Library-Catalog-REV-08.md`, 127733 bayt. SHA-256: `34914dab6cd2445d33fb7379d6c4c723f3aed8befd172bc7e22e35d17d47e387`.

Aşağıdaki bölüm REV-08'in özgün baytlarını aynen içerir. REV-08'in içindeki REV-07 ve eski kayıtlar, tarihsel başlıklar, bağlantılar, sınıflandırmalar ve önceki sayım açıklamaları değiştirilmedi. REV-09'daki 57 kayıt, yeni işlev odaklı incelemelerdir; eski sayılara benzersiz kaynak olarak eklenmez.

## Özgün REV-08

# EONVIUM · Bütünleşik kaynak kataloğu

**REV-08 · 15 Aralık 2026 · 16 uzmanlık grubu · 49 yeni kaynak**

[İşlev dizini](#işlev-dizini) · [Kütüphaneler](#kütüphaneler) · [Pasif veriler](#pasif-veriler) · [Teknik standartlar](#teknik-standartlar) · [Bağımsız yazılımlar](#bağımsız-yazılımlar) · [Harici hizmetler](#harici-hizmetler) · [Geçmiş kayıtlar](#geçmiş-kayıtlar) · [REV-07](#rev-07)

| Yeni kayıt sınıfı | Sayı | Kapsam |
|---|---:|---|
| K · Kütüphane | 31 | 2 Assembly çekirdekli karma proje, 24 C bileşeni, 5 C arayüzlü C++ veya karma proje |
| VD · Pasif veri | 4 | Dil ve ses derlemleri, saat dilimleri, karakter özellikleri |
| S · Teknik standart ve belirtim | 10 | Uygulama sözleşmeleri, belge profilleri, protokoller ve bilgilendirici RFC |
| Y · Bağımsız yazılım | 2 | Altyazı ayırma ve depolama iş yükü tanımları |
| H · Harici hizmet | 2 | Merkez bankası ve istatistik verisi |

**Sayım.** REV-05’in 161 temel kaydı, REV-06’nın 55 işlev satırı ve REV-07’nin 25 ürün satırı korunur. Son iki küme aynı kütüphaneye farklı amaçlarla başvurabildiğinden bunların toplamı benzersiz kütüphane sayısı olarak kullanılmaz. K01–K31 eklendiğinde REV-05 tabanı ile yeni kütüphanelerin ara toplamı 192 olur. Geçmiş sürümlerin kendi sayıları yalnız o sürüm için geçerlidir.

**Kapsam.** Bu belge bir araştırma kataloğudur. Kaynak kabulü, kurulum, performans ölçümü veya dağıtım onayı içermez. C ve C++ girdileri arayüz ve davranış incelemesi içindir. Yerel hedef doğrudan yazılmış x86-64 Assembly, web hedefi doğrudan yazılmış WAT → WASM olarak kalır. Eski bölümlerdeki teknoloji önerileri tarihsel bağlamıyla korunmuştur.

## İşlev dizini

| Grup | Eksik işlev | Eski bağlantı | Yeni kayıtlar |
|---|---|---|---|
| Linguistics | Adres bileşenleri, sözlük tabanlı yazım ve Türkçe sözdizimi | V06 | K01 · K02 · VD01 |
| SpeechAI | Verilen metni sesle hizalama ve değişken oranlı örnekleme | LS11 | K03 · K04 · VD02 |
| Subtitles | Yayın altyazıları ile TTML teslim profilleri | V10 · R5-003 | K05 · K06 · S01 · S02 · Y01 |
| Finance | Teknik göstergeler, banka hareketleri ve kur serileri | ET07 | K07 · K08 · H01 |
| Analytics | Küme indeksleri ve sütunlu belleğin paylaşımı | R5-083 | K09 · K10 · S03 · H02 |
| Search & Matching | Hata toleranslı arama ve eşzamanlı çoklu desen | R5-007 | K11 · K12 |
| DataManagement | Çok boyutlu veri, boyut adları ve parçalı erişim | ET08 · LS06 | K13 · K14 |
| WebServices | QUIC taşıması, HTTP/3 ve API sözleşmesi | ET01 · LS01 | K15 · K16 · S04 · S05 · S06 |
| Security | Toplu şifreleme, parola türetimi ve fiziksel doğrulayıcı | ET12 · LS05 | K17 · K18 · K19 · S07 |
| Internationalization | Satır bölme kuralları ve tarihsel saat dilimleri | REF-012 · V06 | K20 · VD03 · VD04 · S08 · S09 |
| Visualization | İlişki grafiği yerleşimi ve sunucu tarafında raster çıktı | R5-080 | K21 · K22 |
| DocumentManagement | PDF nesne yapısı ve ZIP içindeki seçili dosyanın değiştirilmesi | D07 | K23 · K24 |
| ResourceManagement | Donanım yerleşimi ve NUMA bellek politikası | G10 | K25 · K26 |
| Diagnostics | Çağrı zinciri ve adreslerin kaynak satırlarına eşlenmesi | LS12 | K27 · K28 |
| Distribution | Paket uyuşmazlıkları, atomik dağıtım ve imzalı güncelleme metaverisi | REV-06 masaüstü | K29 · K30 · S10 |
| Benchmark | Donanım olaylarının tanımı ve depolama iş yükü terminolojisi | LS12 | K31 · Y02 |

### Araştırma sırası ve kanıt sınırı

Her işlevde önce x86-64 Assembly, sonra C, son olarak C++ incelenir. Aşağıdaki sıra grup içinde geçerlidir. **ASM+C** yalnız belirli alt işlevde Assembly izi bulunduğunu gösterir. Diğer satırlarda o işlevin tamamını karşılayan, kaynak kökeni ve arayüzü belirlenmiş bağımsız Assembly adayı doğrulanamadı. C++ satırlarında aynı işlev ve biçim kapsamına sahip yeterli yeni C adayı da belirlenemedi. Bu bulgular evrensel yokluk iddiası taşımaz. Veri, standart, araç ve hizmetler dil yarışına sokulmaz.

- **K17** için Intel’in çoklu tampon kodunda NASM bileşenleri ve C iş yöneticisi birlikte değerlendirilir. [Paket sürümleri](https://sources.debian.org/src/intel-ipsec-mb/) ayrı izlenir. Her yordamın elle yazıldığı ya da her x86-64 işlemcide çalıştığı doğrulanmadı.
- **K27** için [x86-64 getcontext.S kaynak örneği](https://android.googlesource.com/platform/external/libunwind/%2B/master/src/x86_64/getcontext.S) yazmaçların alınmasını gösterir. Bu, Android kaynak ağacındaki bir kopyadır. Üst projenin bütün sürümlerini ve tüm çağrı zinciri çözümünü temsil etmez.
- **K01 ve K02** farklı dil işlevlerine, **K05 ve K06** farklı yayın standartlarına, **K07 ve K08** gösterge hesabı ile banka dosyalarına yöneliktir. **K11** yaklaşık eşleşme, **K12** çoklu desen taraması yapar. **K23** ZIP girişleri, **K24** PDF nesneleri içindir.
- SIMD, derleyici iç işlevleri ve üretilmiş Assembly tek başına elle yazılmış Assembly sayılmaz. Örneğin K09’un AVX2 yolu i5-3470 için uygun kabul edilmemelidir.

### Okuma anahtarı

**X** x86-64, **A** ARM64, **P** belirli bir komut kümesine bağlanmayan taşınabilir kaynak adayıdır. P için x86-64 ve ARM64 ikilileri ayrıca doğrulanmalıdır. **L** Linux, **W** Windows, **M** macOS, **D** Android, **I** iOS. **?** desteğin veya bağımlılık zincirinin belirsiz olduğunu gösterir. İşaretlenmeyen hedefler için sonuç çıkarılmadı. Platformlar kaynak ve proje belgelerindeki hedefleri gösterir. Özellikle Apple Silicon, Windows ARM64 ve mobil sürümler için işlemci ile işletim sistemi sütunlarının her birleşimi doğrulanmış sayılmaz. ¹ MSYS2 gibi bir araç zinciri koşulu vardır.

C API sütununda mevcut giriş noktaları veya türler bulunur. C++ kaynaklarında da yalnız projenin sunduğu C yüzeyi gösterilir. Sürümler arası sabit ikili ABI varsayılmaz. System V AMD64 ve Win64 çağrı düzeni, yapı hizası, dışa aktarılan semboller, bellek sahipliği ve bağımlılık sürümleri seçilecek pakette ayrıca kontrol edilmelidir. Lisanslar üst proje düzeyinde belirtilmiştir. Dosya istisnaları, sözlük, model, eklenti ve veri hakları ayrı değerlendirilir.

## Kütüphaneler

### 01 · Linguistics

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K01 · C | [libpostal](https://github.com/openvenues/libpostal) · Adres metnini ülke, şehir ve sokak alanlarına ayırma | `libpostal_parse_address` | MIT kod, model hakları ayrı | P · L M W¹ | Model dosyaları, açılışta veri dizini, Windows’ta MSYS2 yolu. Türkçe doğruluk ölçülmedi |
| K02 · C++ | [Hunspell](https://github.com/hunspell/hunspell) · Ek kurallı yazım denetimi ve öneri, genel kök bulmanın ötesinde | `Hunspell_create` / `Hunspell_spell` | MPL 1.1 veya GPL 2.0 veya LGPL 2.1 ailesi | P · L W M | C++ çalışma zamanı, dile özel .aff ve .dic lisansları, isteğe bağlı iconv |

### 02 · SpeechAI

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K03 · C | [PocketSphinx](https://github.com/cmusphinx/pocketsphinx) · Bilinen metni konuşmayla hizalama, ikinci geçişte fonem zamanları | `ps_set_align_text` / `ps_set_alignment` | BSD-2 türevi | P · L W M | Dille uyumlu akustik model ve telaffuz sözlüğü. İngilizce model Türkçe kapsamı sağlamaz |
| K04 · C | [libsamplerate](https://github.com/libsndfile/libsamplerate) · Akış sırasında örnekleme oranını değiştirme ve durum saklama | `src_new` / `src_process` | BSD-2-Clause | P · L W M | Matematik işlevleri, araçlar için isteğe bağlı libsndfile. Örnek biçimi ve kanal sayısı ayrıca belirlenir |

### 03 · Subtitles

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K05 · C | [libcaption](https://github.com/szatmary/libcaption) · CEA-608 metni ve H.264 SEI taşıması | `caption_frame_decode` / `caption_frame_to_text` | MIT | P · L W? M? | C çalışma zamanı, video paketlerini ayıran dış katman. Tam CEA-708 çözücü sayılmaz |
| K06 · C++ | [libaribcaption](https://github.com/xqq/libaribcaption) · ARIB STD-B24 yayın altyazılarını çözme ve çizme | `aribcc_decoder_alloc` / `aribcc_decoder_decode` | MIT | P · L W M D I | C++17, Linux FreeType ve Fontconfig, Android FreeType, Windows DirectWrite, Apple CoreText |

### 04 · Finance

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K07 · C | [TA-Lib](https://github.com/TA-Lib/ta-lib) · Zaman serisinden RSI, MACD ve hareketli ortalamalar | `TA_Initialize` / `TA_RSI` | BSD-3-Clause | X A · L W M | Matematik kitaplığı, sıralı seri ve başlangıç aralığı. Muhasebe yuvarlaması ET07’de kalır |
| K08 · C++ | [LibOFX](https://github.com/libofx/libofx) · OFX ve QFX banka hareketlerini olaylar halinde okuma | `libofx_get_new_context` / `libofx_proc_file` | GPL-2.0 ailesi | P · L M W? | OpenSP, C++ çalışma zamanı, kodlama dönüşümü ve DTD dosyaları. Dağıtım koşulları incelenmeli |

### 05 · Analytics

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K09 · C | [CRoaring](https://github.com/RoaringBitmap/CRoaring) · Ürün kimliklerini sıkıştırılmış kümelerde kesiştirme ve sayma | `roaring_bitmap_and_cardinality` | Apache-2.0 veya MIT | X A · L W M | C çekirdeği, seçime bağlı AVX2, AVX-512 veya NEON. SIMD varlığı Assembly kanıtı sayılmadı |
| K10 · C | [nanoarrow](https://github.com/apache/arrow-nanoarrow) · Sütun tamponlarını ve sahiplik bilgisini Arrow C üzerinden paylaşma | `ArrowArrayInitFromType` / `ArrowArrayViewSetArray` | Apache-2.0 | P · L W M | Temel C bileşeni bağımsız, IPC ve sıkıştırma ekleri ayrı. Release geri çağrısının sahibi belirlenmeli |

### 06 · Search & Matching

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K11 · C | [TRE](https://github.com/laurikari/tre) · Yazım hatası içeren düzenli ifade eşleşmesi, maliyet sınırı | `tre_regaexec` | BSD-2-Clause | P · L M W? | libc, geniş karakter ve yerel ayar seçenekleri. Unicode normalizasyonu ayrı |
| K12 · C++ | [Hyperscan](https://github.com/intel/hyperscan) · Tek akışta çok sayıda ifadeyi birlikte tarama | `hs_compile_multi` / `hs_scan` | BSD-3-Clause ve üçüncü taraf bildirimleri | X SSSE3+ · L W? M? | C/C++ çekirdek, Boost başlıkları, Ragel ve geliştirme araçları. Derlenmiş desen verisi CPU özelliklerine bağlı |

### 07 · DataManagement

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K13 · C | [HDF5](https://github.com/HDFGroup/hdf5) · Büyük çok boyutlu dizileri parça ve alt bölge bazında saklama | `H5Dread` / `H5Sselect_hyperslab` | HDF Group özel koşulları ve BSD-3-Clause bileşenler | P · L W M | İsteğe bağlı zlib, SZIP uyumlu filtre ve paralel sürümde MPI. Harici filtreler ayrı bağımlılık |
| K14 · C | [netCDF-C](https://github.com/Unidata/netcdf-c) · Adlandırılmış eksen, değişken ve niteliklerle seri arşivi | `nc_open` / `nc_get_vara_double` | Unidata izinli özel lisans | P · L W M | Klasik biçim bağımsız, netCDF-4 için HDF5, uzaktan DAP için libcurl |

### 08 · WebServices

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K15 · C | [ngtcp2](https://github.com/ngtcp2/ngtcp2) · QUIC bağlantısı, akış ve kayıp yönetimi | `ngtcp2_conn_read_pkt` | MIT | P · L M W? | UDP ve zamanlayıcı uygulamaya ait, TLS 1.3 için uyumlu sağlayıcı ve kripto arayüzü |
| K16 · C | [nghttp3](https://github.com/ngtcp2/nghttp3) · HTTP/3 çerçeveleri ve QPACK başlık yönetimi | `nghttp3_conn_read_stream` | MIT | P · L M W? | Çekirdek bağımsız, gerçek bağlantı için QUIC ve TLS gerekir. Sunucu itmesi desteklenmiyor |

### 09 · Security

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K17 · ASM+C | [Intel Multi-Buffer Crypto](https://github.com/intel/intel-ipsec-mb) · Birden fazla tamponda AES ve kimlik doğrulama işlemleri | `IMB_MGR` / `IMB_SUBMIT_JOB` | BSD-3-Clause, Apache-2.0 bildirimleri ayrıca incelenmeli | X · L W | NASM, C yöneticisi, sürüme ve işleme özel AES ve vektör komutları. Tam TLS katmanı sağlamaz |
| K18 · C | [Argon2 referansı](https://github.com/P-H-C/phc-winner-argon2) · Paroladan bellek maliyetli anahtar türetme ve doğrulama | `argon2id_hash_encoded` / `argon2id_verify` | CC0-1.0 veya Apache-2.0 | P · L W M | Bellek bütçesi, isteğe bağlı iş parçacıkları, dış rastgele tuz kaynağı. Mevcut güvenlik katmanında aynı işlev varsa eklenmez |
| K19 · C | [libfido2](https://github.com/Yubico/libfido2) · USB doğrulayıcıdan FIDO iddiası alma ve denetleme | `fido_dev_get_assert` / `fido_assert_verify` | BSD-2-Clause | P · L W M | libcbor, OpenSSL 3+, zlib, Linux’ta libudev. Sunucu oturumu ve WebAuthn ilkeleri ayrı |

### 10 · Internationalization

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K20 · C | [libunibreak](https://github.com/adah1972/libunibreak) · UTF-8 satır, sözcük ve grafem sınırlarını ayrı dizilere aktarma | `set_linebreaks_utf8` / `set_graphemebreaks_utf8` | zlib/libpng | P · L W M | Dahili Unicode tabloları, sürüm eşleşmesi gerekir. Altyazıda okuma hızı ve anlam bölmesi ayrıca ele alınır |

### 11 · Visualization

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K21 · C | [libgd](https://github.com/libgd/libgd) · Sunucuda metin ve şekillerden raster grafik üretimi | `gdImageCreateTrueColor` / `gdImagePngPtr` | GD özel izinli lisansı, bildirim koşullu | P · L W M | PNG için libpng ve zlib, yazı için FreeType, diğer kodlayıcılar seçimli |
| K22 · C | [Graphviz libgvc](https://graphviz.org/docs/library/) · İlişki ağını otomatik yerleştirip çizim verisi üretme | `gvContext` / `gvLayout` / `gvRenderData` | Eclipse Public License, sürüm paketle doğrulanmalı | P · L W M | libcgraph ve yerleşim eklentileri, seçilen çıktı için Cairo veya Pango gerekebilir |

### 12 · DocumentManagement

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K23 · C | [libzip](https://libzip.org/) · Belge paketinde tek girdiyi değiştirme ve arşivi yeniden kapatma | `zip_open` / `zip_file_replace` / `zip_close` | BSD-3-Clause | P · L W M | zlib, seçimli bzip2, LZMA, Zstd ve kripto sağlayıcısı. Belge şeması ve imza geçerliliği ayrı |
| K24 · C++ | [QPDF](https://github.com/qpdf/qpdf) · PDF sayfa nesnelerini inceleme ve içerik akışını yeniden düzenleme | `qpdf_init` / `qpdf_read` / `qpdf_cleanup` | Apache-2.0 | P · L W M | C++ çalışma zamanı, zlib, JPEG kitaplığı, seçilen kripto altyapısı. C arayüzü sınırlı, görüntüleyici sağlamaz |

### 13 · ResourceManagement

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K25 · C | [hwloc](https://github.com/open-mpi/hwloc) · CPU, önbellek, NUMA ve aygıt yakınlığını topoloji ağacı olarak alma | `hwloc_topology_init` / `hwloc_topology_load` | BSD-3-Clause | X A · L W M | İşletim sistemi topoloji API’leri, seçimli PCI ve XML eklentileri. Bağlama desteği sisteme bağlı |
| K26 · C | [libnuma](https://github.com/numactl/numactl) · Bellek ayırmayı NUMA düğümlerine yönlendirme | `numa_available` / `numa_alloc_onnode` | LGPL-2.1 ailesi, araç lisansı ayrı | X A · L | Linux NUMA sistem çağrıları, sysfs, düğüm izinleri. Tek düğümde ek kazanç varsayılmaz |

### 14 · Diagnostics

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K27 · ASM+C | [libunwind](https://github.com/libunwind/libunwind) · x86-64 yazmaç bağlamını yakalama ve çağrı zincirinde ilerleme | `unw_getcontext` / `unw_init_local` / `unw_step` | MIT, dosya bildirimleri saklanmalı | X · L ELF, ayrı A arka ucu | getcontext.S ile C gezici, unwind metaverisi, isteğe bağlı uzak süreç bileşenleri. Apple ve LLVM adaşlarından ayrı |
| K28 · C | [libbacktrace](https://github.com/ianlancetaylor/libbacktrace) · Program sayacını dosya, satır ve işlev adına eşleme | `backtrace_create_state` / `backtrace_pcinfo` | BSD-3-Clause, dosya bazında doğrula | P · L M W? | İlgili yürütülebilir biçim ve hata ayıklama bilgisi, olası sıkıştırma desteği. Sinyal içinde ilk çağrı kısıtlı |

### 15 · Distribution

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K29 · C | [libsolv](https://github.com/openSUSE/libsolv) · Paket bağımlılıklarında çakışma ve sürüm çözümü | `pool_create` / `solver_solve` | BSD-3-Clause, LICENSE.BSD | P · L M? W? | Çekirdek ve libsolvext ayrı. Seçilen depo biçiminde RPM, XML ve sıkıştırma kitaplıkları gerekebilir |
| K30 · C | [libostree](https://github.com/ostreedev/ostree) · İçerik adresli Linux sistem ağacı ve sürüm geri alma | `ostree_repo_new` / `ostree_repo_pull` | LGPL-2.0+ çekirdek, araçlar ayrı | X A · L | GLib, GIO, libarchive, ağ için libcurl veya libsoup. Masaüstü çapraz platform kurucusu kapsam dışı |

### 16 · Benchmark

| ID · dil | Kaynak ve işlev | C API / ABI izi | Kaynak lisansı | CPU · OS | Bağımlılık ve sınır |
|---|---|---|---|---|---|
| K31 · C | [PAPI](https://github.com/icl-utk-edu/papi) · Donanım olaylarının sayaç kümeleri ve anlamlarını belgelemek | `PAPI_library_init` / `PAPI_event_name_to_code` | BSD tipi, bileşen bildirimleri ayrı | X A · L | PMU, uygun çekirdek arayüzü ve izinler, bileşene bağlı libpfm. Katalogda yalnız belge incelemesi |

## Pasif veriler

Bu kayıtlarda C API/ABI yoktur. CPU ve işletim sistemi bağımsız veri dosyalarıdır. Okuyucu ve veri kullanım koşulları ayrıca belirtilir.

| ID · grup | Kaynak | İşlev | Lisans veya kullanım koşulu | Arayüz ve bağımlılıklar |
|---|---|---|---|---|
| VD01 · Linguistics | [UD Turkish BOUN](https://universaldependencies.org/treebanks/tr_boun/) | Türkçe bağımlılık ilişkileri ve biçimbilim etiketleri | CC BY-SA 4.0 | CoNLL-U okuyucusu, sürüm ve atıf bilgisi. Sözlük görevi görmez |
| VD02 · SpeechAI | [LibriSpeech ASR Corpus](https://www.openslr.org/12/) | İngilizce ses ve metin çiftleri | CC BY 4.0 | FLAC çözme, metin eşlemesi ve depolama. Türkçe konuşma kapsamı yok |
| VD03 · Internationalization | [IANA tzdb veri dosyaları](https://www.iana.org/time-zones) | Tarihsel saat farkı ve yaz saati geçişleri | Ana veri kamu malı, dosya istisnaları kontrol edilmeli | Yalnız veri bölümü, zaman dilimi okuyucusu ve sürüm tarihi. Finansal kayıtta bölge adı korunur |
| VD04 · Internationalization | [Unicode Character Database](https://www.unicode.org/ucd/) | Harf özellikleri, birleştirme sınıfları ve büyük/küçük harf eşlemeleri | [Unicode lisansı](https://www.unicode.org/license.txt), sürüm bildirimleri | UCD metin dosyaları, uyumlu Unicode sürümü ve okuma katmanı |

## Teknik standartlar

Belgeler işlemci ve işletim sisteminden bağımsızdır. S03 doğrudan C veri düzenini tarif eder. Diğer belgeler çağrılabilir C sembolleri sunmaz.

| ID · grup | Kaynak | İşlev | Lisans veya kullanım koşulu | Arayüz ve bağımlılıklar |
|---|---|---|---|---|
| S01 · Subtitles | [W3C TTML2](https://www.w3.org/TR/ttml2/) | Zaman tabanı, stil, bölge ve metin modeli | W3C belge koşulları | XML ve zaman ifadeleri. Teslimde istenen profil ayrıca belirtilir |
| S02 · Subtitles | [W3C IMSC 1.2](https://www.w3.org/TR/ttml-imsc1.2/) | Yayın için metin ve görüntü profillerinin kısıtları | W3C belge koşulları | TTML2, profil kimliği, bölge ve yazı tipi kuralları |
| S03 · Analytics | [Arrow C Data Interface](https://arrow.apache.org/docs/format/CDataInterface.html) | Aynı süreçte sütun tamponu ve şema paylaşımı | Apache Arrow belge koşulları, Apache-2.0 | C yapı ABI’si tanımlı. ArrowArray ve ArrowSchema, release sorumluluğu. Ağ protokolü sağlamaz |
| S04 · WebServices | [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) | LASR istek, yanıt, hata ve yetkilendirme sözleşmesi | Apache-2.0, OpenAPI metni | JSON veya YAML, şema ve sunucu sözleşmesi. Kod üretimi gerektirmez |
| S05 · WebServices | [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000.html) | QUIC bağlantı, akış ve taşıma kuralları | IETF Trust belge koşulları | UDP, ilgili TLS ve kayıp kurtarma belgeleri |
| S06 · WebServices | [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114.html) | HTTP semantiğinin QUIC akışlarına eşlenmesi | IETF Trust belge koşulları | QUIC ve QPACK, uç nokta desteği |
| S07 · Security | [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html) | Argon2 türevleri ve parametre anlamları | IETF Trust belge koşulları | Bilgilendirici RFC, uygulama veya lisans onayı sağlamaz |
| S08 · Internationalization | [Unicode UAX 14](https://www.unicode.org/reports/tr14/) | İzinli ve zorunlu satır sonları | Unicode belge kullanım koşulları | LineBreak özellikleri, dile özgü uyarlama ve genişlik ölçüsü |
| S09 · Internationalization | [Unicode UAX 29](https://www.unicode.org/reports/tr29/) | Grafem, kelime ve cümle sınırları | Unicode belge kullanım koşulları | Eşleşen UCD sürümü. Altyazı uzunluğu için bayt ve grafem ayrımı |
| S10 · Distribution | [TUF Specification](https://theupdateframework.github.io/specification/latest/) | Güncellemede kök, hedef, anlık görüntü ve zaman damgası rolleri | Community Specification License | Güvenilen ilk kök, imzalı metaveri, güvenilir zaman ve kalıcı sürüm bilgisi |

## Bağımsız yazılımlar

Kataloglanan arayüz komut satırı ve dosyadır. Kararlı bir gömülü C ABI varsayılmadı.

| ID · grup | Kaynak | İşlev | Lisans veya kullanım koşulu | Arayüz ve bağımlılıklar |
|---|---|---|---|---|
| Y01 · Subtitles | [CCExtractor](https://github.com/CCExtractor/ccextractor) | Yayın kapsayıcılarından altyazı çıkarma | GPL-2.0 ailesi | CLI ve dosya, X · L W M, sürüme göre Rust bileşenleri ve medya kitaplıkları. Yalnız araç kaydı |
| Y02 · Benchmark | [fio](https://github.com/axboe/fio) | Depolama iş yüklerinde blok boyutu, kuyruk derinliği ve gecikme terimleri | GPL-2.0 ailesi | CLI ve rapor, X A · L, W M platforma özel motorlar. İşletim sistemi G/Ç arayüzü. Çalıştırılmadı |

## Harici hizmetler

İstemci açısından CPU ve işletim sistemi bağımsız HTTPS arayüzleridir. C ABI ve sunucu kaynak kodu lisansı uygulanmaz. Veri şartları sağlayıcıya aittir.

| ID · grup | Kaynak | İşlev | Lisans veya kullanım koşulu | Arayüz ve bağımlılıklar |
|---|---|---|---|---|
| H01 · Finance | [ECB Data Portal](https://data.ecb.europa.eu/help/getting-data-web-services-sdmx-0) | EXR kur serilerini tarih ve para birimine göre alma | [ECB yeniden kullanım koşulları](https://www.ecb.europa.eu/services/using-our-site/disclaimer/html/index.en.html) | HTTPS, SDMX seri anahtarı ve tarih filtresi. Kur yönü, birim ve yayın zamanı saklanmalı |
| H02 · Analytics | [Eurostat API](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-introduction) | Ülke ve dönem bazında resmi istatistikler | [Eurostat kullanım koşulları](https://ec.europa.eu/eurostat/about-us/communicating-disseminating-statistics), veri istisnaları ayrı | HTTPS, veri kümesi kodu, alan filtreleri, JSON-stat veya SDMX. Revizyon ve eksik gözlem işaretleri korunur |

## Ürünlere göre seçim notları

**eTradeon.** Önce ET01–ET04 ile izinli API verisi, gerekli yerde ET05–ET06 ile belge ayrıştırma. H01 kur verisi için kaynak para birimi, karşı para birimi, tarih ve yayımlayan kurum birlikte saklanır. ET07 parasal hassasiyeti, K07 gösterge hesabını kapsar. K08 banka dışa aktarımları içindir. Adres bileşenlerini K01 ile ayırmak, ürün adlarının K11 ile yaklaşık eşleştirilmesinden ayrı bir ihtiyaçtır. H02’de eksik gözlem sıfıra çevrilmemelidir.

**LASR ve LinguaEon.** LS11 sonrasında örnekleme ihtiyacı varsa K04 incelenir. K03, metni önceden bilinen bir kaydı zamanlamak içindir. Mevcut tanıma motorunun yerini alacağı veya süreyi kısaltacağı varsayılmadı. K20 ile satır sonu adayları, S08 ve S09 ile metin sınırları değerlendirilir. S01 ve S02 teslim sözleşmesini belirler. K05 ve K06 yalnız ilgili yayın biçimleri için anlamlıdır. VD01 ses derlemi değildir, VD02 ise Türkçe değildir. Türkçe konuşma verisi ve uygun model lisansı açık ihtiyaçtır.

**api.linguaeon.com.** S04 ile iş oluşturma, durum, sonuç ve hata yanıtları tanımlanabilir. K15–K16 yalnız HTTP/3 uç noktası doğrudan uygulamada ele alınacaksa incelenir. Protokolün ön uçta sonlandırılması durumunda aynı işlevin işçiye eklenmesi gerekmez. İşçi kaynak yerleşimi K25–K26, hata incelemesi K27–K28, dağıtım güven zinciri S10 kapsamında değerlendirilir. K31 ve Y02 ölçüm sonuçları içermez.

## Ek kanıtlar

- Dil ve ses için [Hunspell arayüz belgesi](https://github.com/hunspell/hunspell/blob/master/man/hunspell.3) ve [PocketSphinx arama başlığı](https://cmusphinx.github.io/doc/pocketsphinx/search_8h_source.html).
- Finans ve analitik için [TA-Lib C API](https://ta-lib.org/api/), [LibOFX açıklaması](https://github.com/libofx/libofx/blob/master/README) ve [CRoaring lisansı](https://github.com/RoaringBitmap/CRoaring/blob/master/LICENSE).
- Veri ve çizim için [HDF5 koşulları](https://github.com/HDFGroup/hdf5/blob/develop/LICENSE), [netCDF koşulları](https://www.unidata.ucar.edu/software/netcdf/copyright.html), [Graphviz lisansı](https://graphviz.org/license/), [libgd koşulları](https://github.com/libgd/libgd/blob/master/COPYING).
- Sistem kitaplıkları için [libnuma](https://github.com/numactl/numactl/blob/master/README.md), [libbacktrace](https://github.com/ianlancetaylor/libbacktrace/blob/master/LICENSE), [libsolv](https://github.com/openSUSE/libsolv/blob/master/LICENSE.BSD) ve [PAPI](https://github.com/icl-utk-edu/papi/blob/master/LICENSE.txt) lisans metinleri.
- [Argon2 lisansı](https://github.com/P-H-C/phc-winner-argon2/blob/master/LICENSE), [IANA veri açıklaması](https://www.iana.org/time-zones/tz-link), [TUF şartname deposu](https://github.com/theupdateframework/specification).

## Geçmiş kayıtlar

REV-01–05 belgeleri ve iki eski grup arşivi REV-07 ile karşılaştırıldı. REV-06 metni zaten REV-07’nin içinde bulunuyor. Önceki kaynakların aynı görevi anlatan satırları yeniden oluşturulmadı. REV-02’deki **REF-016 → REF-007** (simdutf) ve **REF-018 → REF-008** (c-utf8) eski kimlik karşılıklarıdır.

### Önceki incelemede elenen veya bekleyen adaylar

Aşağıdakiler eski kararların özgün kayıtlarıdır. Yeni kütüphane sayısına katılmamıştır.

| REV-02 kaynağı | Araştırma bulgusu | Karar |
|---|---|---|
| [jalloc](https://github.com/JordanBoswell/jalloc) | Linux x86-64 allocator; ja.s, mmap/brk, free lists, red-black trees. No license displayed in repository listing. | Block direct use until explicit rights are established; allocation, alignment, concurrency and memory limits also unresolved. |
| [AsmXml](https://tibleiz.net/asm-xml/), [FAQ](https://tibleiz.net/asm-xml/faq.html) | Author explicitly states 32-bit Assembly. | X — not x86-64 source, no direct admission. |
| [Raw XML Library](https://sourceforge.net/projects/rawxmllibrary/) | FASM XML lead plus CIL variant; x86-64 availability not established. | P — no admission; CIL excluded. |
| [aPLib documentation](https://documentation.help/aPLib/changes.html), [general](https://documentation.help/aPLib/general.html) | 64-bit support and FASM depacker documented. | P — exact source availability, license terms and independent 64-bit safe decoder must be established. Free commercial binary use is not the same as source redistribution permission. |
| [Assembly 300 snippets](https://github.com/VoxDroid/assembly-300-snippets) | Examples of heap, linked list, hash table, mutex, thread join. | P — do not treat snippets as production libraries; exact license and provenance unresolved. |
| [Thread-pool example](https://gist.github.com/leandronsp/8b11d339613e5d7f37fa4e083d07efc3) | Assembly HTTP server example using futex/queue. | P — no verified license or complete reusable thread-pool contract. No server deployment authorized. |
| [Historical zlib masmx64](https://android.googlesource.com/toolchain/gdb/%2B/21c41ff4fba78da92074beff846c759201be5a70/gdb-9.2/zlib/contrib/masmx64/inffas8664.c) | Some versions are automatically converted from earlier inline assembly; provenance risk. | X for automatic conversion output; do not adopt as direct handwritten source. |

REV-03 · [asm_game](https://github.com/gitcomit8/asm_game) başlığında Linux geçmesine rağmen incelenen README önyükleyici ve doğrudan donanım hedefi anlatıyor. Listelenen oyunlar tamamlanmış görünmüyor. PC masaüstü kütüphanesi olarak sayılmadı.

### Önceki sürümlerin ek bağlantıları

REV-07’de aynı adresle yer almayan ilk kaynak bağlantıları, keşif dizinleri, alternatif depolar ve belge adresleri aşağıdadır. Durumları tarihsel olup güncel erişim garantisi verilmez. Üretilen Assembly örnekleri doğrudan yazılmış kaynak kapsamına alınmadı.

| İlk sürüm | Bağlam | Bağlantı |
|---|---|---|
| REV-01 | ASM-002 | [source mirror](https://github.com/ifduyue/musl) |
| REV-01 | ASM-002 | [copyright evidence](https://github.com/esmil/musl/blob/master/COPYRIGHT) |
| REV-01 | ASM-006 | [audio filters](https://github.com/FFmpeg/FFmpeg/tree/master/libavfilter/x86) |
| REV-01 | ASM-006 | [LGPL-2.1-or-later for most files; exceptions including GPL](https://ffmpeg.org/doxygen/trunk/md_LICENSE.html) |
| REV-01 | REF-011 | [SQLite](https://sqlite.org/) |
| REV-01 | Kaynak dizini | [GitHub Assembly topic](https://github.com/topics/assembly) |
| REV-01 | Kaynak dizini | [x86-64 topic](https://github.com/topics/assembly-x86-64) |
| REV-01 | Kaynak dizini | [NASM topic](https://github.com/topics/nasm) |
| REV-01 | Kaynak dizini | [GitHub Search](https://github.com/search) |
| REV-01 | Kaynak dizini | [GitLab Explore](https://gitlab.com/explore) |
| REV-01 | Kaynak dizini | [Codeberg Explore](https://codeberg.org/explore/repos) |
| REV-01 | Kaynak dizini | [SourceForge Linux Assembly](https://asm.sourceforge.net/) |
| REV-01 | Kaynak dizini | [Flat Assembler forum](https://board.flatassembler.net/) |
| REV-01 | Kaynak dizini | [NASM forum](https://forum.nasm.us/) |
| REV-01 | Kaynak dizini | [MASM forum](https://masm32.com/board/) |
| REV-01 | Kaynak dizini | [Debian Sources](https://sources.debian.org/) |
| REV-01 | Kaynak dizini | [Debian Code Search](https://codesearch.debian.net/) |
| REV-01 | Kaynak dizini | [Software Heritage](https://archive.softwareheritage.org/) |
| REV-01 | Kaynak dizini | [grep.app](https://grep.app/) |
| REV-01 | Kaynak dizini | [Sourcegraph](https://sourcegraph.com/) |
| REV-01 | Kaynak dizini | [Awesome Assembler](https://github.com/Hack-Labs/awesome-assembler) |
| REV-01 | Kaynak dizini | [Assembler Libraries Collection](https://github.com/mrfearless/libraries) |
| REV-01 | musl source presence | [sources.bp](https://android.googlesource.com/platform/external/musl/+/e988d89106a3ceee08c71d4db5336c55755ee765/sources.bp) |
| REV-01 | ISA-L architecture and project licensing | [isa-l](https://formulae.brew.sh/formula/isa-l) |
| REV-01 | ISA-L Crypto build context | [CMakeLists.txt](https://github.com/intel/isa-l_crypto/blob/master/CMakeLists.txt) |
| REV-01 | ISA-L Crypto build context | [Makefile.unx](https://github.com/intel/isa-l_crypto/blob/master/Makefile.unx) |
| REV-01 | dav1d macro and license context | [x86inc.asm](https://github.com/videolan/dav1d/blob/master/src/ext/x86/x86inc.asm) |
| REV-01 | dav1d macro and license context | [README.md](https://github.com/videolan/dav1d/blob/master/README.md) |
| REV-01 | Zstd assembly file | [huf_decompress_amd64.S](https://fossies.org/linux/zstd/lib/decompress/huf_decompress_amd64.S) |
| REV-01 | Zstd assembly file | [CMakeLists.txt](https://github.com/facebook/zstd/blob/dev/build/cmake/lib/CMakeLists.txt) |
| REV-01 | Generated Assembly exclusion example | [sha256-mb-x86_64.pl](https://github.com/openssl/openssl/blob/master/crypto/sha/asm/sha256-mb-x86_64.pl) |
| REV-02 | Kaynak dizini | [GitHub 64bit-assembly topic](https://github.com/topics/64bit-assembly) |
| REV-02 | ASM-017 | [API](https://linasm.sourceforge.net/docs/index.php) |
| REV-02 | ASM-017 | [project](https://sourceforge.net/projects/linasm/) |
| REV-02 | ASM-018 | [glyph.inc](https://github.com/isene/glyph/blob/master/glyph.inc) |
| REV-02 | LinAsm | [Memory allocator docs](https://linasm.sourceforge.net/docs/alloc/index.php) |
| REV-02 | LinAsm | [Math docs](https://linasm.sourceforge.net/docs/api/math.php) |
| REV-02 | LinAsm | [statistics docs](https://linasm.sourceforge.net/docs/api/statistics.php) |
| REV-02 | LinAsm | [array docs](https://linasm.sourceforge.net/docs/api/array.php) |
| REV-02 | HeavyThing | [TLS source](https://github.com/sfinktah/HeavyThing/blob/master/tls.inc) |
| REV-02 | REF-017 | [Mbed TLS](https://github.com/Mbed-TLS) |
| REV-03 | Android x86-64 | [GameActivity](https://developer.android.com/games/agdk/game-activity) |
| REV-03 | Telefon ve PC tarayıcısı | [MDN](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Concepts) |
| REV-03 | Kaynak dizini | [SDL GPU biçim tablosu](https://wiki.libsdl.org/SDL3/SDL_GPUShaderFormat) |
| REV-03 | 01 | [SDL3](https://github.com/libsdl-org/SDL) |
| REV-03 | 12 | [miniaudio](https://github.com/mackron/miniaudio) |
| REV-03 | 17 | [libuv](https://github.com/libuv/libuv) |
| REV-05 | Kaynak dizini | [Mobil ONNX](https://onnxruntime.ai/docs/tutorials/mobile/) |
| REV-05 | Kaynak dizini | [ncnn C API](https://github.com/Tencent/ncnn/blob/master/src/c_api.h) |
| REV-05 | Kaynak dizini | [SQLite C](https://www.sqlite.org/cintro.html) |
| REV-05 | Kaynak dizini | [GEOS C](https://libgeos.org/usage/c_api/) |
| REV-05 | Kaynak dizini | [DuckDB C](https://github.com/duckdb/duckdb/blob/main/src/include/duckdb.h) |

## REV-07

Aşağıda REV-07’nin eksiksiz metni ve içerdiği önceki katalog yer alır.

---


# EONVIUM · eTradeon ve LASR SaaS

**REV-07 · 15 Aralık 2026 · Kütüphane araştırması**

[1. eTradeon](#etradeon) · [2. LASR](#lasr) · [3. Önceki envanter](#önceki-envanter)

Bu revizyonda eTradeon’un doğrudan web API’lerine erişimi, gerektiğinde izinli sayfalardan veri toplaması ve LASR’nin api.linguaeon.com üzerinden hizmet sunması incelendi. İki sistem bağımsızdır. Aşağıda önerilen sunucu, depolama ve uç noktalar mimari adaylardır. Tüm REV-06 içeriği dosyanın ikinci kısmında yer alır.

| İhtiyaç | İlk seçim | Hangi durumda genişler? |
|---|---|---|
| eTradeon API erişimi | libcurl multi + yyjson + SQLite | Sayfalanamayan büyük JSON için YAJL, mali hesaplar için libmpdec |
| eTradeon HTML | Lexbor | JavaScript ile oluşan içerik için önce izinli veri API’si, gerekirse ayrı tarayıcı hizmeti |
| LASR kontrol API’si | CivetWeb + yyjson + libsodium | Dış kimlik sağlayıcı varsa JWT doğrulama |
| LASR büyük medya | Özel nesne deposu, imzalı yükleme, çok parçalı aktarım | Tek sunucuda yerel depolama ve tus protokolü de değerlendirilebilir |
| LASR iş yönetimi | PostgreSQL + libpq | Ayrı mesaj altyapısı gerekirse NATS JetStream veya RabbitMQ |
| LASR medya işleme | FFmpeg C bileşenleri + LASR işçisi | Gelen biçimlere göre sınırlı codec kümesi |

## Assembly önceliği

Aynı işlev için inceleme sırası **Assembly → C → C++**. Aşağıdaki Assembly bölümleri dar işlemleri hızlandırma adayıdır. Performans sonuçları ölçülmedi.

| Kaynak | Kullanım | Sınır |
|---|---|---|
| [Intel ISA-L](https://github.com/intel/isa-l/blob/master/doc/functions.md) · ASM-004 | Sıkıştırma ve veri bütünlüğü | libcurl zaten açılmış içerik veriyorsa ikinci kez açma. Gerekli algoritma, CPU ve veri biçimini eşleştir. |
| [json-asm](https://github.com/sebyx07/json-asm) · ASM-009 | JSON işlemleri | Unicode, sayısal kesinlik, C ABI ve bellek sınırı doğrulanmalı. Sürekli akış desteği açık. |
| [BLAKE3](https://github.com/BLAKE3-team/BLAKE3/blob/master/c/README.md) · R5-004 | Dosya özeti ve aynı içeriği saptama | Nesne deposunun zorunlu sağlama toplamı ayrıca hesaplanır. |
| [FFmpeg audio_convert.asm](https://github.com/FFmpeg/FFmpeg/blob/master/libswresample/x86/audio_convert.asm) | LASR öncesi ses örneği dönüşümleri | x86 işlemleri üst kütüphanenin veri düzenine bağlı. |
| [HTTP-ASM64](https://github.com/barrettotte/HTTP-ASM64) · ASM-016 | HTTP sunucusu örneği | Kimlik doğrulama, TLS, büyük yükleme ve iş kuyruğu kapsamı yetersiz. |

Bu araştırmada iki sistemin tüm gereksinimlerini karşılayan bağımsız x86-64 Assembly istemcisi veya SaaS sunucusu saptanmadı. Yüksek hacim için öncelikli kararlar akış işleme, sınırlandırılmış eşzamanlılık ve kalıcı iş takibidir.

## eTradeon

**Veri akışı**  
Kaynak API’si → sayfa veya akış okuma → biçim ve alan doğrulama → fiyat normalleştirme → tekilleştirme → kalıcı kayıt. HTML yalnız API’de eksik olan ve toplanmasına izin verilen alanlarda devreye girer.

### C kütüphaneleri

| Kayıt | Kaynak | Karar |
|---|---|---|
| ET01 | [libcurl multi](https://curl.se/libcurl/c/libcurl-multi.html) · 19 | Birden fazla isteği tek olay döngüsünde yönetir. [Sunucu başına bağlantı sınırı](https://curl.se/libcurl/c/CURLMOPT_MAX_HOST_CONNECTIONS.html) ile sağlayıcının saniyelik istek kotası ayrıca yönetilir. |
| ET02 | [libcurl URL API](https://curl.se/libcurl/c/libcurl-url.html) ve [uriparser](https://github.com/uriparser/uriparser) | Göreli bağlantıları çözme. libcurl yeterliyse ek bağımlılık gerekmez. |
| ET03 | [yyjson](https://github.com/ibireme/yyjson) · R5-028 | Sınırlı API sayfalarında okuma ve yazma. Depo MIT lisansını bildiriyor. |
| ET04 | [YAJL](https://github.com/lloyd/yajl) | Parçalı JSON girdisi için olay tabanlı ayrıştırıcı. ISC lisansı. Seçilecek sürümün bakım durumunu incele. |
| ET05 | [Lexbor](https://github.com/lexbor/lexbor) | HTML, DOM ve CSS seçicileri. Kaynağa özgü seçicileri ve hangi alanın nereden alındığını kaydet. |
| ET06 | [libxml2](https://gnome.pages.gitlab.gnome.org/libxml2/html/HTMLparser_8h.html) · R5-032 | XML, XPath ve mevcut XML tabanlı ürün akışları. Harici varlık çözümleme sınırları gerekli. |
| ET07 | [libmpdec](https://www.bytereef.org/mpdecimal/) | Ondalık fiyat, vergi, komisyon, kur ve yuvarlama. Girdiyi ondalık metin olarak koru. Sabit ölçek uygunsa en küçük para birimi de değerlendirilebilir. |
| ET08 | [SQLite UPSERT](https://www.sqlite.org/lang_upsert.html) ve [WAL](https://www.sqlite.org/wal.html) · REF-011 | Yerel ürünlerin tekilleştirilmesi ve artımlı güncelleme. Tek yazıcı, kısa işlemler. WAL için aynı makinede yerel dosya kullanılır. |
| ET09 | [libcsv](https://github.com/rgamble/libcsv) · 23, [Expat](https://github.com/libexpat/libexpat) · REF-009 | Tedarikçi CSV ve XML akışlarını küçük parçalarla işle. |
| ET10 | [libcurl sıkıştırma](https://curl.se/libcurl/c/CURLOPT_ACCEPT_ENCODING.html), [Brotli](https://github.com/google/brotli), Zstandard · ASM-011 | Destek derlemeye bağlıdır. Ağda indirilen boyut ile açılmış içerik boyutuna ayrı sınır koy. |
| ET11 | [libuv](https://docs.libuv.org/en/v1.x/) · 17 | Mevcut masaüstü olay döngüsüne asenkron dosya, zamanlayıcı ve iptal bağlantısı gerekirse değerlendir. |
| ET12 | [libsodium](https://doc.libsodium.org/generating_random_data) · R5-008 | Rastgele tanımlayıcı üretimi. Kalıcı erişim anahtarları için işletim sisteminin güvenli saklama mekanizması ayrıca gerekir. |

### C++ ve platform seçenekleri

| Kaynak | Kapsam | C uygulaması açısından |
|---|---|---|
| [Google robotstxt](https://github.com/google/robotstxt) | robots.txt eşleştirme | C++ kaynak adayı. Hazır uygun C ABI doğrulanmadı. [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) kuralları site izinlerinden ayrı ele alınır. |
| [simdjson](https://github.com/simdjson/simdjson) | Büyük JSON için alternatif | Temel API C++. Mevcut C girişi, sayısal kesinlik ve bellek gereksinimi değerlendirilmeden seçilmemeli. |
| [Chrome Headless](https://developer.chrome.com/docs/chromium/headless) ve [DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) | Sayfa çalıştıktan sonra oluşan DOM | Ayrı tarayıcı süreci ve sürüm yönetimi gerekir. Bağlantı yalnız denetlenen yerel oturuma ayrılır. Eklenti kurma zorunluluğu yoktur. |

### Büyük hacim ve doğruluk

1. Kaynak başına API adresini, kimlik yöntemini, kotayı, sayfa imlecini ve son başarılı aktarımı sakla. Kaynakların fiili API sözleşmeleri belirtilmediği için sabit kota varsayılmadı.
2. [Yazma geri çağrısı](https://curl.se/libcurl/c/CURLOPT_WRITEFUNCTION.html) ağdan gelen bayt parçalarını verir. Parça sınırları kayıt sınırı olmayabilir. Sınırlı sayfa için yyjson, büyük tek belge için artımlı YAJL kullanımı araştırıldı.
3. Sonraki sayfa imlecini ancak kayıtlar kalıcı olduktan sonra ilerlet. Aynı kaydı yeniden almak güvenli olmalı. Örnek kimlik kaynak + mağaza + ürün + varyanttır. Fiyat geçmişi ayrı zaman damgasıyla tutulur.
4. [429 ve Retry-After](https://www.rfc-editor.org/rfc/rfc6585) yanıtlarına uy. Sağlayıcı sınırları içinde gecikmeli yeniden dene. Erişim reddi, oturum gereksinimi veya CAPTCHA durumunu kullanıcıya bildir.
5. Yalnız izinli HTTPS hedeflerini kullan. Yönlendirmeleri aynı izin politikasıyla değerlendir, başka kaynağa kimlik bilgisi aktarma. [TLS doğrulama](https://curl.se/libcurl/c/CURLOPT_SSL_VERIFYPEER.html) · [Yönlendirme](https://curl.se/libcurl/c/CURLOPT_FOLLOWLOCATION.html)
6. Eksik fiyatı sıfır sayma. Hatalı sayfa biçimi, stok yokluğu ve gerçekten boş sonuç farklı durumlar olarak tutulur.

## LASR

**Hizmet adresi** · https://api.linguaeon.com  
Önerilen başlangıç ortamı Linux sunucudur. İstemciler HTTPS ile bağlanır. İşlemci, GPU, işçi sayısı, sunucu sağlayıcısı ve yükleme limitleri seçilmemiştir.

### C kütüphaneleri ve hizmet bileşenleri

| Kayıt | Kaynak | Karar |
|---|---|---|
| LS01 | [CivetWeb](https://github.com/civetweb/civetweb) · [İstek işleyicisi](https://github.com/civetweb/civetweb/blob/master/docs/api/mg_set_request_handler.md) | C API ile gömülü HTTP sunucusu. MIT lisans göstergesi. Kısa kontrol istekleri için ilk aday. |
| LS02 | [H2O](https://github.com/h2o/h2o) | C sunucu kütüphanesi, MIT. Alternatif olarak HTTP altyapısı ve olay döngüsü için değerlendirilebilir. |
| LS03 | [NGINX](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) ve [FastCGI](https://github.com/fastcgi-archives/fcgi2) | NGINX bağımsız ön sunucudur. Mevcut [FastCGI](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html) kurulumu varsa C FastCGI uygulaması ayrı seçenek. |
| LS04 | [yyjson](https://github.com/ibireme/yyjson) | İstekler, iş durumu, zaman damgaları ve hata nesneleri. Medya verisi ayrı taşınır. |
| LS05 | [libsodium](https://doc.libsodium.org/hashing/generic_hashing) ve [LibJWT](https://github.com/benmcollins/libjwt) | Rastgele API anahtarı ve sunucuda anahtarlı özet saklama. JWT gerekiyorsa doğrulama algoritması, yayıncı, hedef kitle ve süre kontrolü. |
| LS06 | [PostgreSQL libpq](https://www.postgresql.org/docs/current/libpq-async.html) | Müşteri, iş, yükleme, sonuç, kota ve kullanım muhasebesi. [Satır güvenliği](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) ikinci erişim katmanı olabilir. |
| LS07 | [PostgreSQL iş paylaşımı](https://www.postgresql.org/docs/current/sql-select.html) | İlk aşamada FOR UPDATE SKIP LOCKED ile kısa işlemde iş al, süreli sahipliği kaydet ve işlemi kapat. Çözümleme boyunca veritabanı kilidi tutma. |
| LS08 | [nats.c](https://github.com/nats-io/nats.c) ve [JetStream](https://docs.nats.io/nats-concepts/jetstream/consumers) | Ayrı işçi makineleri ve yeniden teslim gerekirse. Sunucu ek hizmettir. Tekrar teslimde aynı işin iki kez ücretlenmesini engelle. |
| LS09 | [rabbitmq-c](https://github.com/alanxz/rabbitmq-c) | AMQP tabanlı kuyruk için alternatif C istemcisi. Ayrı RabbitMQ sunucusu gerekir. |
| LS10 | [aws-c-auth](https://github.com/awslabs/aws-c-auth), [aws-c-s3](https://github.com/awslabs/aws-c-s3), [libcurl SigV4](https://curl.se/libcurl/c/CURLOPT_AWS_SIGV4.html) | S3 türü erişim, istek imzası ve büyük nesne aktarımı. libcurl seçeneği mevcut HTTP isteğini imzalar. İmzalı URL üretimi ayrı işlevdir. R2 uyumunu işlem bazında kontrol et. |
| LS11 | [libavformat](https://ffmpeg.org/doxygen/trunk/group__lavf__decoding.html), [libavcodec](https://ffmpeg.org/), [libswresample](https://ffmpeg.org/doxygen/trunk/group__lswr.html) | Kapsayıcı açma, ses kanalını çözme ve LASR’nin beklediği biçime örnekleme. İzinli biçimler, süre ve açılmış ses boyutu sınırları gerekir. |
| LS12 | [CMetrics](https://github.com/fluent/cmetrics) | Kuyruk uzunluğu, işçi durumu, bekleme süresi, hata, işleme süresi, işlenen medya saniyesi ve aktarım baytları. |
| LS13 | [libwebsockets](https://github.com/warmcat/libwebsockets) · R5-017 | Canlı durum bildirimi gerektiğinde. İlk sürümde iş kimliğiyle durum sorgusu yeterli olabilir. |

### C++ seçenekleri ve bakım bulguları

- [whisper.cpp C arayüzü](https://github.com/ggml-org/whisper.cpp/blob/master/include/whisper.h) ve [ONNX Runtime C API](https://onnxruntime.ai/docs/get-started/with-c.html) model motoru araştırması içindir. Hizmet tasarımında işin sahibi LASR’dir.
- [CTranslate2](https://opennmt.net/CTranslate2/) için gereken Whisper işlevlerinin hazır C ABI kapsamı açık kalıyor. SaaS erişimi bu seçime bağlı değildir.
- [Ulfius](https://github.com/babelouest/ulfius), [Iddawc](https://github.com/babelouest/iddawc), [Rhonabwy](https://github.com/babelouest/rhonabwy) ve [prometheus-client-c](https://github.com/digitalocean/prometheus-client-c) sayfalarında arşivlenmiş depo bilgisi görüldü. Bu nedenle ilk adaylar arasına alınmadılar.

### Büyük dosyalar için iki dağıtım seçeneği

| Yol | Nasıl işler? | Karar noktası |
|---|---|---|
| Özel nesne deposu | API yüklemeyi açar. İstemci geçici yetkiyle dosyayı doğrudan depoya yollar. API yüklemenin gerçekten tamamlandığını doğrular. | Çok sayıda müşteri, büyük video ve farklı işçi makineleri için aday. Depolama ve istek maliyetleri ayrıca değerlendirilir. |
| Kendi sunucun | İstemci bir [tus](https://tus.io/protocols/resumable-upload) uyumlu yükleme hizmetine parça gönderir. Kesintiden sonra sunucunun bildirdiği konumdan devam eder. | Tek sunucuda disk kotası, temizleme ve bağlantı kapasitesi önemlidir. tus bir protokoldür. C sunucu uygulaması seçimi açık. |

Cloudflare R2 olası sağlayıcıdır. [İmzalı adresler](https://developers.cloudflare.com/r2/api/s3/presigned-urls/) R2 S3 alan adını kullanır. api.linguaeon.com iş kontrolünü üstlenir. Tüm baytların aynı özel adresten geçmesi istenirse farklı bir yükleme mimarisi gerekir. Tarayıcıdan gönderimde [CORS](https://developers.cloudflare.com/r2/buckets/cors/) ve istemcinin ETag okuyabilmesi incelenir.

[Çok parçalı yüklemede](https://developers.cloudflare.com/r2/objects/multipart-objects/) son parça dışında boyutlar eşit, her biri 5 MiB–5 GiB aralığında ve toplam en fazla 10.000 parçadır. Örneğin 1 GiB dosya 16 MiB’lik 64 parçaya ayrılabilir. Parça numarası ve ETag kalıcı tutulur. Yeniden bağlanmada eksikler tekrar yüklenir. [R2 S3 işlem tablosu](https://developers.cloudflare.com/r2/api/s3/api/) · [Yaşam döngüsü](https://developers.cloudflare.com/r2/buckets/object-lifecycles/)

Cloudflare üzerinden vekillenen normal web isteğinde [413 sınırı](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/) plan ve alan adı ayarına bağlıdır. Free ve Pro için belgelenen 100 MB istek sınırı, doğrudan nesne deposu üzerindeki toplam dosya kapasitesinden ayrıdır.

### Önerilen API akışı

| İstek | İşlev |
|---|---|
| POST /v1/uploads | Müşteri ve kotayı doğrula. Yükleme kimliği ve yükleme yöntemini döndür. |
| POST /v1/uploads/{id}/parts | Yetkili parçalar için kısa süreli yükleme adresleri üret. |
| POST /v1/uploads/{id}/complete | Parça listesini, müşteri sahipliğini, nesne boyutunu ve bütünlüğü depodan doğrula. Girdiyi sabitle. |
| POST /v1/jobs | Yükleme kimliği, dil ve çıktı biçimini al. Aynı müşteri ve istek anahtarıyla yinelenen talebi tekilleştir. 202 ve iş adresi döndür. |
| GET /v1/jobs/{id} | Sırada, işleniyor, tamamlandı, başarısız veya iptal edildi durumunu döndür. |
| GET /v1/jobs/{id}/result | Yalnız iş sahibi için üretilmiş JSON, SRT veya WebVTT sonucunu sun. |
| POST /v1/jobs/{id}/cancel | İptal isteğini kaydet. İşçinin güvenli duruşunu ve ücret durumunu kesinleştir. |
| DELETE /v1/jobs/{id} | İlgili medya ve çıktı silme akışını başlat. Gerekli muhasebe kaydını ayrı tut. |

[HTTP 202](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted) işin kabul edildiğini bildirir. [RFC 9457](https://www.ietf.org/rfc/rfc9457.html) hata yanıtları için ortak biçim sunar. Bu uç noktalar tasarım önerisidir.

### İşçiler, maliyet ve veri koruması

- API yalnız müşterinin tamamlanmış yükleme kimliğini kabul eder. İşçi indirilecek konumu sunucunun kayıtlarından alır. Yükleme yetkisi olan geçici adresler günlüklere yazılmaz.
- Medya doğrulaması ayrı işlem sınırında yapılır. Sıkıştırılmış bayt, çözülmüş süre, disk, RAM ve iş süresi sınırlanır. Kişiye ait ses ve transkriptler için saklama süresi ürün kararıdır.
- İşçi süreli sahipliğini yeniler. Yenilenmeyen işler sınırlandırılmış sayıda tekrar alınabilir. Yalnız güncel sahip sonuç yayımlar. Sonuç ile ücret kaydı iş kimliğine göre tekilleştirilir.
- Müşteri başına eşzamanlı iş, kuyruk uzunluğu ve toplam dakika kotası uygulanır. Dosya boyutu kapasite planlamak için tek başına yeterli değildir.
- Kapasite hesabı için gerçek zaman katsayısı = çözümleme süresi / medya süresi. Bağımsız eşdeğer işçilerin teorik saatlik kapasitesi = işçi sayısı × 60 / katsayı medya dakikası. Ortak CPU, GPU ve disk kullanımında doğrusal artış varsayılmamalıdır. Geçmiş 6 ve 2 dakikalık sonuçlardan medya süresi ve sunucu profili olmadan kapasite çıkarılamaz.

Bu araştırma kaynak ve hizmet seçimidir. Kurulum, alan adı yayını, kullanıcı verisi aktarımı, ücretli hizmet açılışı veya yeni performans ölçümü yapılmadı. C ve C++ entegrasyonu için yürürlükteki proje kapsamı, hazır C ABI, lisans ve bağımlılık kabulü ayrıca değerlendirilir.

---

## Önceki envanter

Aşağıdaki REV-06, tarihsel kimlikler ve kaynak bağlantılarıyla birlikte korunmuştur.

# EONVIUM · Uygulama, oyun motoru ve oyun kütüphaneleri

**REV-06 · 15 Aralık 2026**

[İşlevler](#işlevler) · [C arayüzleri](#c-arayüzleri) · [Alternatifler](#alternatifler) · [Ana envanter](#ana-envanter)

## Sonuç

55 işlevin 28’inde temel işi sağlayan C veya C arayüzlü C++ adayı bulundu. 11 işlev için işletim sistemi veya mağaza servisi gerekiyor. Bir işlev için paketleme araçları bulundu. 15 işlevde kaynaklar gereksinimin bir bölümünü karşılıyor.

| Alan | C | C++ ve C arayüzü | Platform | Araç | Kısmi | Toplam |
|---|---:|---:|---:|---:|---:|---:|
| Masaüstü uygulamaları | 8 | 4 | 2 | 1 | 3 | 18 |
| Mobil uygulamalar ve oyunlar | 3 | 0 | 8 | 0 | 2 | 13 |
| Masaüstü oyun motoru ve oyunlar | 5 | 2 | 0 | 0 | 7 | 14 |
| Yapay zekâ ve multimedya | 5 | 1 | 1 | 0 | 3 | 10 |
| **Toplam** | 21 | 7 | 11 | 1 | 15 | 55 |

**Sayım yöntemi.** REV-05’in 161 kaydı özgün kimlikleriyle ana envanterde yer alır. Aşağıdaki 55 satır işlev başlıklarıdır. Bazıları aynı kaynağa veya zaten envanterde olan bir alt bileşene gider. Bir platform belgesi, bir örnek ve bir kütüphane farklı kanıt türleridir. 

**Kapsam.** Linux, Windows ve macOS için uygulama, motor ve oyun geliştirme. Android ve iOS için uygulama ve oyun geliştirme. M ile başlayan işlev kodları mobil cihazlara aittir. Oyun motoru araştırması masaüstüyle sınırlıdır. G01–G14 içindeki oynanış bileşenlerinin mobil uyumu ayrıca incelenmelidir.

## İşlevler

Öncelik aynı işlev için **Assembly → C → C++**. Doğrudan yazılmış, bağımsız x86-64 Assembly ile 55 başlıktan herhangi birinin tamamını karşılayan yeni bir çözüm doğrulanamadı. **C** ve **C++** sütunları önerilen ilk işlev yolunu sayar. Kaynak bağlantıları canlı proje belgelerine gider. Uyumluluk durumu ve eksikler her satırda açıklanır.

### Assembly düzeyindeki ek kaynaklar

| Kaynak | Kullanım | Sınır |
|---|---|---|
| [FFmpeg · input.asm](https://github.com/FFmpeg/FFmpeg/blob/master/libswscale/x86/input.asm) | Video oynatma ve kayıt için görüntü girişi ve piksel dönüşümü | x86 çekirdeği. Veri düzeni, CPU seçimi ve makrolar üst kütüphaneye bağlı. |
| [FFmpeg · audio_convert.asm](https://github.com/FFmpeg/FFmpeg/blob/master/libswresample/x86/audio_convert.asm) | Ses dosyası ve model girişi arasında örnek biçimi dönüşümü | Filtre, mikrofon erişimi ve VAD ayrı aşamalar. |
| [ASMTP](https://github.com/Samathy/ASMTP) | SMTP sunucusu örneği | İstemci işlevi ve x86-64 hedefi doğrulanmadığı için D04’te libcurl önde. |

İlk iki dosya ASM-006 ile ilişkili ek kaynak konumlarıdır. Ayrı dağıtılabilir kütüphane olarak sayılmaz. x86-64 hedefinde i5-3470 için AVX2 ve FMA3 gerektiren yordamlar elenir. Apple Silicon ve fiziksel ARM64 telefonlar için ilgili projenin ayrı işlemci yolu gerekir.

### Masaüstü uygulamaları

| Kod | İşlev | Durum | Kaynaklar | Kapsam ve açık kalan iş |
|---|---|---|---|---|
| D01 | Güncelleme | Platform | Linux [libflatpak](https://docs.flatpak.org/en/latest/libflatpak-api-reference.html) C, Windows [WinSparkle](https://github.com/vslavik/winsparkle) C arayüzü, macOS [Sparkle](https://github.com/sparkle-project/Sparkle) Apple çatısı | Dağıtım kanalına bağlı. macOS çerçevesinin C çağrısı açık. |
| D02 | Kurulum ve paket | Araç | [CPack](https://cmake.org/cmake/help/latest/module/CPack.html) ile Linux [DEB](https://cmake.org/cmake/help/latest/cpack_gen/deb.html), Windows [WiX](https://cmake.org/cmake/help/latest/cpack_gen/wix.html), macOS [productbuild](https://cmake.org/cmake/help/latest/cpack_gen/productbuild.html) | Dağıtım aracıdır. Paket imzalama ve mağaza koşulları ayrıca ele alınır. |
| D03 | Yazıcı | Platform | [CUPS](https://github.com/OpenPrinting/cups) C ve [Linux Print portalı](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Print.html), [Windows Print Spooler](https://learn.microsoft.com/en-us/windows/win32/printdocs/startdocprinter) | Linux ve macOS için CUPS sürümünü, Windows için yazıcı veri biçimini kontrol et. |
| D04 | SMTP, IMAP, POP3 | C | [libcurl](https://curl.se/libcurl/) · 19 | Üç protokolün aktarımı mevcut. MIME, posta kutusu durumu ve kimlik yönetimi ayrıca gerekir. [ASMTP](https://github.com/Samathy/ASMTP) bir sunucu örneği. |
| D05 | DOCX ve ODT | C++ | [LibreOfficeKit C başlığı](https://github.com/LibreOffice/core/blob/master/include/LibreOfficeKit/LibreOfficeKit.h) · [kapsam](https://github.com/LibreOffice/core/blob/master/libreofficekit/README.md) | Öncelikle dönüştürme. Belge düzenleme için dağıtım boyutu ve deneysel API sınırları açık. |
| D06 | PPTX | C++ | [LibreOfficeKit](https://github.com/LibreOffice/core/blob/master/include/LibreOfficeKit/LibreOfficeKit.h) · [Office biçimleri](https://help.libreoffice.org/latest/en-US/text/shared/guide/ms_user.html) | Sunum dönüştürme adayı. Animasyon ve geçişlerin korunması ayrıca değerlendirilir. |
| D07 | OCR | C++ | [Tesseract C API](https://github.com/tesseract-ocr/tesseract/blob/main/include/tesseract/capi.h) | Dil modeli ve Leptonica görüntü bağımlılığı gerekir. |
| D08 | Barkod ve QR | C | [ZBar](https://github.com/mchehab/zbar) okuma, [Zint](https://github.com/zint/zint) üretim, libqrencode QR üretimi. Sonraki seçenek [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp/blob/master/wrappers/c/README.md) | Okuma ve yazma için desteklenen sembol kümelerini eşleştir. |
| D09 | Tam metin arama | C | [SQLite FTS5](https://www.sqlite.org/fts5.html) · REF-011 | FTS5 etkin olmalı. Türkçe I/İ ve sözcük kökü davranışı ayrı konu. |
| D10 | Excel formülleri | Kısmi | [ExcelFormulaCalculationEngine](https://github.com/RedNeath/ExcelFormulaCalculationEngine) C, [Gnumeric](https://github.com/GNOME/gnumeric) C kaynakları | İlk aday sınırlı formül değerlendirme sağlar. Gnumeric uygulama kaynağıdır. Tam Excel uyumu açık. |
| D11 | PostgreSQL ve MySQL | C | [libpq](https://www.postgresql.org/docs/current/libpq.html), [MySQL C API](https://dev.mysql.com/doc/c-api/8.4/en/) | İstemci sürümü, lisans ve TLS ayarlarını eşleştir. |
| D12 | Yedekleme ve eşitleme | C | [SQLite Backup](https://www.sqlite.org/backup.html), [Session](https://www.sqlite.org/sessionintro.html), [librsync](https://github.com/librsync/librsync) | Veritabanı anlık kopyası, değişiklik kümesi ve dosya farkı ayrı işlevler. Çakışma politikası ürüne ait. |
| D13 | Günlük ve çökme raporu | C | [log.c](https://github.com/rxi/log.c), [Sentry Native](https://github.com/getsentry/sentry-native) | Yerel kayıt ve çökme toplama ayrıdır. Dışa gönderim ayrıca yetki gerektirir. |
| D14 | IPC | C | [libuv pipe](https://docs.libuv.org/en/v1.x/pipe.html), [NNG](https://github.com/nanomsg/nng) | Windows adlandırılmış kanalları ve Unix yerel soketleri. Mesaj boyutu ve erişim sınırı belirlenmeli. |
| D15 | Seri port | C | [libserialport](https://github.com/sigrokproject/libserialport) | Port yapılandırma ve asenkron erişim. Cihaz izinleri işletim sistemine bağlı. |
| D16 | Bluetooth ve BLE | C++ | Linux [BlueZ](https://github.com/bluez/bluez) C, ortak BLE için [SimpleBLE](https://github.com/SimpleBLE/SimpleBLE) C bağları | SimpleBLE lisansı ve seçilen platformdaki C kapsamı kontrol edilmeli. Klasik Bluetooth profilleri ayrı. |
| D17 | Akıllı kart ve e-imza | Kısmi | [OpenSC](https://github.com/OpenSC/OpenSC), [libp11](https://github.com/OpenSC/libp11) C | PKCS#11 erişimi için adaylar. ACS ACR39U okuyucu desteği kartın veya sağlayıcı modülünün çalışmasını tek başına göstermez. |
| D18 | Lisans yönetimi | Kısmi | [libsodium imza doğrulama](https://doc.libsodium.org/public-key_cryptography/public-key_signatures) C | İmzalı lisans kaydını doğrulayabilir. Aktivasyon, iptal ve çevrimdışı süre politikasını ürün belirler. |

### Mobil uygulamalar ve oyunlar

| Kod | İşlev | Durum | Kaynaklar | Kapsam ve açık kalan iş |
|---|---|---|---|---|
| M01 | Konum | Platform | [Android Location](https://developer.android.com/develop/sensors-and-location/location), [Core Location](https://developer.apple.com/documentation/corelocation) | İzin ve arka plan konumu ayrı. Ortak hazır C ABI açık. |
| M02 | Kamera | C | [SDL3 Camera](https://wiki.libsdl.org/SDL3/CategoryCamera), [izin durumu](https://wiki.libsdl.org/SDL3/SDL_GetCameraPermissionState) | Canlı kare alma için C adayı. Mobil kamera arka ucu, izin ve kayıt özellikleri cihaz bazında değişir. |
| M03 | İvmeölçer ve jiroskop | C | [SDL3 Sensor](https://wiki.libsdl.org/SDL3/CategorySensor), [Android NDK](https://developer.android.com/ndk/reference/group/sensor), [Core Motion](https://developer.apple.com/documentation/coremotion) | Sensör bulunurluğu, birimler ve örnekleme sıklığı hedefe bağlı. |
| M04 | NFC | Platform | [Android NFC](https://developer.android.com/develop/connectivity/nfc), [Core NFC](https://developer.apple.com/documentation/corenfc) | Etiket türü, cihaz ve uygulama yetkisi sınırlayıcı. |
| M05 | Bildirimler | Platform | [Android Notifications](https://developer.android.com/develop/ui/views/notifications), [UserNotifications](https://developer.apple.com/documentation/usernotifications) | Yerel bildirim ile uzak bildirim teslimi ayrı servisler. |
| M06 | Arka plan görevleri | Platform | [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent), [BackgroundTasks](https://developer.apple.com/documentation/backgroundtasks) | Zamanlama ve yürütme süresini işletim sistemi belirler. |
| M07 | Biyometri | Platform | [Android Biometrics](https://developer.android.com/identity/sign-in/biometric-auth), [LocalAuthentication](https://developer.apple.com/documentation/localauthentication) | Doğrulama sistem tarafından yönetilir. Ortak hazır C ABI açık. |
| M08 | Anahtar saklama | Platform | [Android Keystore](https://developer.android.com/privacy-and-security/keystore), [Keychain](https://developer.apple.com/documentation/security/keychain-services) | Apple Security C işlevleri mevcut. Android erişim yolu farklı. |
| M09 | Çalışma zamanı izinleri | Kısmi | [SDL_RequestAndroidPermission](https://wiki.libsdl.org/SDL3/SDL_RequestAndroidPermission), [Android izinleri](https://developer.android.com/training/permissions/requesting), [Apple korumalı kaynakları](https://developer.apple.com/documentation/bundleresources/protected-resources) | Android için SDL3 çağrısı var. iOS tarafında her servis kendi izin sürecini yönetir. |
| M10 | Uygulama içi satın alma | Platform | [Google Play Billing](https://developer.android.com/google/play/billing/integrate), [StoreKit](https://developer.apple.com/documentation/storekit/in-app-purchase) | Mağaza hesabı, satın alma ve hak doğrulama mağazaya bağlı. Ortak C yolu açık. |
| M11 | Reklam | Platform | [Google Mobile Ads Android](https://developers.google.com/admob/android/quick-start), [iOS](https://developers.google.com/admob/ios/quick-start) | Sağlayıcı SDK örneği. Platform dilleri ve veri izinleri ayrıca incelenir. |
| M12 | Yaşam döngüsü | C | [SDL3 uygulama olayları](https://wiki.libsdl.org/SDL3/SDL_EventType), [UIKit yaşam döngüsü](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle) | Arka plana geçiş, dönüş ve bellek uyarılarında uygulama durumu korunmalı. |
| M13 | Pil ve enerji | Kısmi | [SDL_GetPowerInfo](https://wiki.libsdl.org/SDL3/SDL_GetPowerInfo), [Android pil](https://developer.android.com/training/monitoring-device-state/battery-monitoring), [iOS pil](https://developer.apple.com/documentation/uikit/uidevice/batterylevel) | SDL3 durum okur. Enerji bütçesi ve arka plan kısıtları platforma bağlı. |

### Masaüstü oyun motoru ve oyunlar

| Kod | İşlev | Durum | Kaynaklar | Kapsam ve açık kalan iş |
|---|---|---|---|---|
| G01 | İskelet animasyonu | C | [raylib modelleri](https://github.com/raysan5/raylib/blob/master/src/rmodels.c), [ufbx](https://github.com/ufbx/ufbx) C | Kemik pozlarını ve animasyon verisini işleme. Geçiş grafiği ürüne ait. |
| G02 | Ters kinematik | C | [TheComet/ik](https://github.com/TheComet/ik) C89 | Zincir çözümü için aday. Eksenler ve eklem limitlerini incele. |
| G03 | Parçacıklar | Kısmi | [raylib parçacık örneği](https://github.com/raysan5/raylib/blob/master/examples/textures/textures_particles_blending.c) C | Örnek çizim ve karıştırmayı gösterir. Yayıcı, parçacık havuzu ve 3B sıralama açık. |
| G04 | Arazi ve açık dünya | Kısmi | [raylib yükseklik haritası](https://www.raylib.com/examples/models/loader.html?name=models_heightmap), [stb_voxel_render](https://github.com/nothings/stb/blob/master/stb_voxel_render.h) C | Geometri ve voksel çizimi. Bölge yükleme, dikişler ve büyük dünya akışı açık. |
| G05 | Prosedürel üretim | C | [FastNoiseLite C](https://github.com/Auburn/FastNoiseLite), [stb_perlin](https://github.com/nothings/stb/blob/master/stb_perlin.h) | Gürültü alanları. Dünya kuralları ve tohum sürekliliği ayrıca tanımlanır. |
| G06 | Davranış ağaçları | Kısmi | [BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP) C++ | Hazır C ABI doğrulanmadı. Flecs C sistemleri davranış verisi tutabilir. Tam ağaç yürütücüsü açık. |
| G07 | Sahne editörü | Kısmi | [raygui](https://github.com/raysan5/raygui) C, [Flecs Explorer](https://github.com/flecs-hub/explorer), [Tiled](https://www.mapeditor.org/) | C paneli, varlık inceleme aracı ve 2B harita editörü. Bütünleşik 3B sahne düzenleme ve geri alma açık. |
| G08 | Shader yönetimi | Kısmi | [SDL_shadercross](https://github.com/libsdl-org/SDL_shadercross), [shaderc](https://github.com/google/shaderc), [raylib yeniden yükleme](https://github.com/raysan5/raylib/blob/master/examples/shaders/shaders_hot_reloading.c) | C çağrısı ile GPU programı ayrı kapsamlar. Dönüştürme araçları ve shader dilleri için uygunluk açık. |
| G09 | Görünmeyen nesneleri eleme | Kısmi | [MaskedOcclusionCulling](https://github.com/GameTechDev/MaskedOcclusionCulling) C++ SIMD | CPU tabanlı aday. Hazır C ABI ve hedef ISA açık. SIMD etiketi doğrudan Assembly kökeni göstermez. |
| G10 | Paralel iş sistemi | C++ | [C-Thread-Pool](https://github.com/Pithikos/C-Thread-Pool) C, [enkiTS](https://github.com/dougbinks/enkiTS) C++ ve TaskScheduler_c.h | Basit POSIX kuyruğu ile bağımlı iş planlaması farklı kapsamda. enkiTS C arayüzü mevcut. |
| G11 | Kumaş ve sıvı | Kısmi | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) C++ | Deforme olabilen cisimler ve sıvılar. C API ve harici matematik bağımlılıkları açık. |
| G12 | Çok oyunculu replikasyon | C | [librg](https://github.com/zpl-c/librg) C99, ENet · 14 | Görünür varlıkları çoğaltma ve taşıma ayrı bileşenler. Tahmin ve durum uzlaşması oyuna bağlı. |
| G13 | Kayıt ve geri yükleme | C | [Flecs JSON](https://www.flecs.dev/flecs/group__c__addons__json.html), SQLite · REF-011 | Kalıcı bileşen seçimi, sürüm geçişi ve bütünlük ürüne ait. |
| G14 | Varlık ve VRAM yönetimi | C++ | [PhysicsFS](https://github.com/icculus/physfs) C, [sokol_gfx](https://github.com/floooh/sokol/blob/master/sokol_gfx.h) C, [VMA](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) C API ve C++ iç yapı | Sanal dosya, GPU nesnesi ve Vulkan tahsisi ayrı. Metal ve D3D için aynı tahsisçi varsayılmaz. |

### Yapay zekâ ve multimedya

| Kod | İşlev | Durum | Kaynaklar | Kapsam ve açık kalan iş |
|---|---|---|---|---|
| V01 | Ses sentezi | C | [Flite](https://github.com/festvox/flite), [eSpeak NG](https://github.com/espeak-ng/espeak-ng), ardından [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Dil, ses kalitesi ve ses dosyalarının lisansını ayrı değerlendir. |
| V02 | Konuşmacı ayrıştırma | C++ | [sherpa-onnx C API](https://github.com/k2-fsa/sherpa-onnx/blob/master/sherpa-onnx/c-api/c-api.h) | Çevrimdışı ayrıştırma için bölümleme ve konuşmacı modeli gerekir. |
| V03 | Gürültü azaltma | C | [RNNoise](https://github.com/xiph/rnnoise), [SpeexDSP](https://github.com/xiph/speexdsp) | Örnekleme hızı, çerçeve boyutu ve konuşma kalitesini eşleştir. |
| V04 | Konuşma algılama | C | [libfvad](https://github.com/dpirch/libfvad), ardından [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Klasik ve model tabanlı yöntemler. Sessizlik eşiği ve zaman sınırları ürüne bağlı. |
| V05 | Makine çevirisi | Kısmi | [ONNX Runtime C](https://onnxruntime.ai/docs/get-started/with-c.html), [Bergamot](https://github.com/browsermt/bergamot-translator), CTranslate2 · R5-077 | ONNX için model, belirteçleme ve çözümleme gerekir. Diğer iki motorun gerekli kapsamda hazır C ABI’si açık. |
| V06 | Doğal dil işleme | Kısmi | [ICU4C](https://github.com/unicode-org/icu), [Snowball](https://github.com/snowballstem/snowball), [SentencePiece](https://github.com/google/sentencepiece) | Kelime sınırı, kök bulma ve belirteçleme farklı işler. Snowball kaynak üretimi ile SentencePiece C++ arayüzünü ayrıca incele. |
| V07 | Vektör araması | C | [sqlite-vec](https://github.com/asg017/sqlite-vec) C, [pgvector](https://github.com/pgvector/pgvector) C | SQLite içinde yerel arama veya PostgreSQL sunucu uzantısı. Model boyutu ve uzaklık metriği eşleşmeli. |
| V08 | Video oynatma | C | [libmpv client.h](https://github.com/mpv-player/mpv/blob/master/include/mpv/client.h), [FFmpeg](https://github.com/FFmpeg/FFmpeg) | Oynatma ve kod çözme farklı kapsamlar. Render hedefi, A/V senkronu ve codec lisanslarını incele. |
| V09 | Ekran kaydı | Platform | [FFmpeg cihazları](https://ffmpeg.org/ffmpeg-devices.html), [Wayland portalı](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.ScreenCast.html), [DXGI](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/desktop-dup-api), [ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) | Linux X11 ve Wayland, Windows, macOS ayrı yakalama yolları kullanır. Kaydı kodlamak ek adımdır. |
| V10 | Altyazı dönüşümü | Kısmi | [FFmpeg biçimleri](https://ffmpeg.org/ffmpeg-formats.html), [WebVTT](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/webvttdec.c), [TTML](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/ttmlenc.c), [libass](https://github.com/libass/libass) | Okuma, yazma ve görüntüleme ayrı. IMSC, iTT ve DAPT profil doğrulaması ile stil koruması açık. |

Ek kaynaklar · [sherpa-onnx konuşmacı ayrıştırma C işlevleri](https://k2-fsa.github.io/sherpa/onnx/c-api/html/speaker_diarization.html) · [bgfx görünürlük sorgusu örneği](https://github.com/bkaradzic/bgfx/blob/master/examples/26-occlusion/occlusion.cpp) · [Apple kamera ve mikrofon izni](https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media) · [SDL kamera izni](https://wiki.libsdl.org/SDL3/SDL_GetCameraPermissionState)

## C arayüzleri

REV-05’te incelemesi açık dokuz C++ kaydının sonucunda iki proje kendi C erişimini belgeliyor. Dört proje için bağımsız bağlantı katmanları bulundu. OpenCV’nin tarihsel C kapsamı sınırlı. İki projenin hedeflenen işlevleri için doğrudan C arayüzü açık kaldı. Üçüncü taraf bağları yalnızca inceleme kaydıdır.

| Eski kayıt | C erişimi | Kanıt ve karar | Önce incelenecek işlev alternatifi |
|---|---|---|---|
| REF-007 | C API | [simdutf 8.0.0 sürüm notları](https://github.com/simdutf/simdutf/releases) C girişlerini belgeliyor. C++ bağlantısı sürer. | UTF-8 doğrulama için c-utf8. |
| R5-064 | C bağı | [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp/blob/master/wrappers/c/README.md) kendi C bağını yayımlıyor. Bağın dağıtım kapsamı ayrıca incelenmeli. | ZBar ve Zint. |
| R5-067 | Harici | [cskia](https://github.com/richardwilkes/cskia) bağımsız C arayüzü sunuyor. Skia sürümüne bağlı bir ek bileşen. | Cairo ve NanoVG. |
| R5-068 | Sınırlı | [OpenCV 3.4 C API](https://docs.opencv.org/3.4.13/df/d4e/group__imgproc__c.html) yalnız tarihsel kapsamı kanıtlıyor. Güncel gereksinimler için sürüm ve sembol eşleşmesi açık. | Görüntü dönüşümleri için libvips. |
| R5-070 | Harici | [libqt6c](https://github.com/rcalixte/libqt6c) üretilmiş Qt bağları sunuyor. Kaynak kökeni ve bağımlılık sınırı açık. | GTK, libui-ng. |
| R5-071 | Açık | [wxWidgets](https://github.com/wxWidgets/wxWidgets) için genel kullanıma uygun, proje tarafından sağlanan C ABI doğrulanamadı. | Masaüstünde GTK. |
| R5-072 | Harici | [cimgui](https://github.com/cimgui/cimgui) üretilmiş C bağlantısı. Bağımsız kabul değerlendirmesi gerekir. | Nuklear, raygui. |
| R5-077 | Açık | [CTranslate2](https://opennmt.net/CTranslate2/) için gerekli Whisper ve çeviri işlevlerini kapsayan hazır C ABI doğrulanamadı. | whisper.cpp yalnız konuşma tanıma için. Çeviride V05. |
| R5-079 | Harici | [Navigation-C-](https://github.com/Likon69/Navigation-C-) belirli bir proje için C girişleri sunuyor. [Detour](https://github.com/recastnavigation/recastnavigation/blob/main/Detour/Include/DetourNavMeshQuery.h) genel C++ arayüzü kullanıyor. | libtcod yalnız ızgara araması sunar. |

## Alternatifler

161 eski kayıt, 24 işlev ailesi içinde birer kez karşılaştırıldı. Değerlendirme işlev kapsamına ve arayüze dayanır. Hız sıralaması için ölçüm yapılmadı. Eski kayıtlardaki her işlev için internetteki bütün sürümlerin incelendiği varsayılmamalıdır.

| İşlev | Eski kayıt kimlikleri | Seçim gerekçesi ve alternatif |
|---|---|---|
| Metin ve bellek | ASM-001, ASM-002, ASM-012, ASM-014, ASM-015, REF-010, R5-005 | musl x86-64 yordamlarını yalnız eşdeğer bellek işlemleriyle karşılaştır. Mimalloc ayırıcıdır. Sistem çağrıları ve ayırıcı sahipliği ayrı. |
| Matematik ve hassasiyet | ASM-003, ASM-017, ASM-027, 04, REF-005 | Matris için OpenBLAS, grafik vektörleri için cglm, genel matematikte SLEEF. GMP tam sayıları kayan nokta hesabının yerine kullanılamaz. |
| Unicode ve desen | ASM-013, REF-001, REF-008, REF-012, R5-007, REF-007, R5-057 | UTF-8 doğrulamada asm-bufferutil bağımlılığı açıksa c-utf8, ardından simdutf. ICU ve PCRE2 farklı semantik işler yapar. |
| Karma tablolar ve işler | A33, 18, R5-006 | Linux örneğinin lisansı açık. C kuyruğu ve uthash ayrı ihtiyaçlar. Bağımlı görevlerde G10. |
| Özet, kripto ve TLS | ASM-004, ASM-005, R5-004, R5-008, R5-009, R5-010, REF-017 | ISA-L ve BLAKE3 yalnız eşleşen algoritmada. TLS için C düzeyinde bütün protokol ve güven deposu aranır. |
| Yerel pencere ve giriş | A32, 01, REF-004, R5-011 | tile pencere yöneticisidir. Üç masaüstünde SDL3 veya GLFW, Linux tuş düzeni için libxkbcommon. |
| Ağ ve olay döngüsü | ASM-016, ASM-023, 17, 19, R5-013, R5-014, R5-015, R5-016, R5-017, R5-018 | Assembly örnekleri tam istemci kapsamına sahip değil. C için libuv veya libevent, HTTP için libcurl, diğerlerinde protokole özgü aday. |
| Gerçek zamanlı ağ | 14, R5-019, R5-059 | ENet UDP, PJSIP SIP, libdatachannel WebRTC. G12 varlık replikasyonu için ayrıdır. |
| Çevre birimi | 26, R5-012 | libusb veya HIDAPI. Seri port ve BLE için D15–D16. |
| Video ve altyazı | ASM-006, ASM-010, R5-001, R5-002, R5-003, R5-042 | Biçime uygun x86 yordamı ve onu sunan C API birlikte incelenir. Oynatma ve kayıt V08–V10. |
| Görüntü ve fotoğraf | ASM-007, 10, R5-022, R5-023, R5-024, R5-025, R5-026, R5-039, R5-061, R5-062, R5-068 | JPEG için libjpeg-turbo, temel yükleme için stb, tek tek biçimler için yerel codec. C++ alanını yalnız gereken işlev için değerlendir. |
| Sıkıştırma | ASM-011, 20, 21, REF-015, R5-020, R5-021 | Huffman çekirdeği tam arşiv yönetimini üstlenmez. DEFLATE için [libdeflate](https://github.com/ebiggers/libdeflate) ek C adayı, akış için zlib. |
| JSON | ASM-008, ASM-009, 22, R5-027, R5-028 | asmjson Unicode sınırları, json-asm ISA gereksinimi. C için jsmn, cJSON, yyjson veya [Jansson](https://github.com/akheron/jansson). |
| Yapısal veri | ASM-019, 23, REF-009, R5-029, R5-030, R5-031, R5-032 | CSV’de oxsv AVX2 gerektiriyorsa i5-3470 için libcsv. XML olayları için Expat, XPath için libxml2. Diğer biçimlerin sözleşmeleri farklı. |
| Ofis ve barkod | 24, 25, R5-033, R5-034, R5-035, R5-036, R5-064 | PDF üretimi ile açma ve düzenleme ayrılır. Excel, belge dönüşümü ve barkod için D05–D10. |
| Font ve metin düzeni | ASM-018, ASM-025, REF-002, R5-040, REF-013, REF-003 | glyph veya FreeType rasterleştirme, FriBidi yön hesabı, HarfBuzz şekillendirme. Tek işlevli karşılık aranmalı. |
| Çizim ve GPU | ASM-024, ASM-026, A28, A34, 02, 03, R5-037, R5-038, R5-041, R5-066, R5-067 | Assembly örnekleri hedefe özgü. Cairo ve raylib C tarafında, bgfx ise daha geniş grafik arka ucu gerektiğinde aday. |
| Sahne ve model | 08, 09, R5-060, R5-063, R5-065 | glTF için cgltf, FBX için ufbx. Assimp çoklu biçim içindir. KTX ve meshoptimizer ayrı varlık adımlarıdır. |
| Ses ve FFT | ASM-022, A29, 13, 12, REF-006, REF-014, R5-043, R5-044, R5-045, R5-046, R5-047, R5-048, R5-049, R5-069 | FFT için Libav, KissFFT veya PFFFT. MP3 için dr_libs yanında [minimp3](https://github.com/lieff/minimp3). Ses aygıtı ve konumsal ses ayrı seçimler. |
| Arayüz ve araçlar | A30, A31, 15, 16, R5-050, R5-051, R5-052, R5-053, R5-054, R5-070, R5-071, R5-072 | Linux örnekleri sınırlı. C için GTK veya Nuklear, panel için raygui. Qt ve diğer arayüzlerin ABI bulguları aşağıda. |
| Oyun dünyası | 05, 06, 07, 11, R5-078, R5-079 | 2B için Box2D, yalnız dışbükey çarpışma için libccd, tam 3B için ODE. libtcod ızgara ve Recast navigasyon ağı ayrıdır. |
| Model çıkarımı | ASM-020, ASM-021, R5-058, R5-073, R5-074, R5-075, R5-076, R5-077 | İşlemciye uygun ayrı tensör yordamları tam model çıkarımını sağlamaz. Model türüne göre mevcut C arayüzlerini karşılaştır. CT2 için ABI açık. |
| Konum ve harita | R5-080, R5-081, R5-082 | Yalnız Shapefile okuma ve yazmada [Shapelib](https://github.com/OSGeo/shapelib) C. Dönüşüm, topoloji ve raster için ayrı adaylar korunur. |
| Kalıcılık ve sürüm | REF-011, R5-055, R5-056, R5-083, R5-084, R5-085 | Kısa işlemler için SQLite, anahtar-değer için [LMDB](https://github.com/LMDB/lmdb) C, analitik sorguda DuckDB. Şifreli kayıt ve sürüm yönetimi ayrı kapsamlar. |

## REV-05’ten devralınan beş kullanım alanı

Her başlıkta önce işlevi seçin. Aynı işlevi karşılayan seçeneklerin değerlendirme sırası Assembly → C → C++. Hazır bir C arayüzü, kütüphanenin içindeki tüm kodun C ile yazıldığı anlamına gelmez.

| Hedef | İlk incelenecek bileşenler | Kapsamın sınırı |
|---|---|---|
| **1. Masaüstü uygulaması** | Pencere için SDL3 veya GTK, metin için FreeType ve HarfBuzz, veri için SQLite, ağ için libcurl | Linux, Windows, macOS. Yerel menü, IME, erişilebilirlik ve dosya seçiciyi ürün bazında inceleyin. |
| **2. Masaüstü oyun motoru** | Pencere için SDL3 veya GLFW, grafik için sokol veya bgfx, sahne için Flecs, fizik için Box2D veya ODE, kaynaklar için cgltf ve KTX | Yalnız Linux, Windows, macOS. Editör, sahne kaydı, kaynak ömrü, zaman adımı ve GPU programları motor tasarımına aittir. |
| **3. Masaüstü oyunu** | raylib veya SDL3, miniaudio, Box2D, libtcod, ENet | Linux, Windows, macOS. Basit oyun için doğrudan çizim ve giriş sağlayan tek çatı yeterli olabilir. |
| **4. Masaüstü ve mobil uygulama** | SDL3, SQLite, miniaudio. Gerekiyorsa OpenH264, wolfSSL, PJSIP, ONNX Runtime veya whisper.cpp | Beş platformda da erişim izinleri, yerel depolama, pencere yaşam döngüsü ve dağıtım incelenir. |
| **5. Masaüstü ve mobil oyun** | SDL3, miniaudio, sokol veya bgfx, KTX, libdatachannel. Fizik için Box2D adaydır. | Beş platformda dokunma, kumanda, askıya alma, GPU ve ses aygıtı kaybı değerlendirilir. |

## Platform işaretleri

- **●** Kaynağın proje veya platform belgelerinde beş hedefin tamamı için dayanak bulundu. İşaret proje düzeyindedir. Seçilen sürümün her özelliği ve her işlemci mimarisi ayrıca incelenir.
- **◇** İlgili platform için araştırma adayı. Sürüm, API, işletim sistemi ve işlemci uyumu birlikte doğrulanmayı bekliyor.
- **?** Bu taramada platforma ilişkin yeterli kanıt bulunamadı. Desteklenmediği sonucu çıkarılamaz.
- **Taşınabilir aday** olarak değerlendirilen, cihazdan bağımsız veri ve matematik kütüphanelerinde beş sütunda da ◇ yer alabilir. Özellikle mobilde bunlar için hazır dağıtım paketi varsayılmamalıdır.

**Kullanım işaretleri**  
U = uygulama, M = yalnız masaüstü oyun motoru, O = oyun. Android ve iOS sütunları yalnız U ve O içindir. Bir kaydın birden fazla kullanımı olabilir.

**C çağrısı**  
C ve Başlık, C kaynaklı işlevleri veya başlık dosyalarını belirtir. C API, proje tarafından sunulan C giriş noktalarını ifade eder. Üst API, Assembly çekirdeğine erişimin üst kütüphanenin arayüzü üzerinden araştırılması gerektiğini gösterir. Yordam için sembol ve çağrı kuralı, Örnek için ayrılabilir işlev, Açık için mevcut ve yeterli C ABI açık konudur. C++ tarafında yeni bir uyarlayıcı yazılacağı varsayılmadı.

## Beş platform için belgelenmiş ilk liste

| Sıra | Proje | İşlev | C uygulaması açısından |
|---|---|---|---|
| Assembly | [OpenH264](https://github.com/cisco/openh264) | H.264 kodlama ve çözme | C API · x86 NASM ve ARM yolları ayrı. Dağıtım koşullarını incele. Beş platform kaydı projenin tümüne aittir. |
| C | [SDL3](https://wiki.libsdl.org/SDL3/README-platforms) | Pencere, giriş, oyun kumandası ve zaman | C · SDL3 olay döngüsünü App yönetir. Mobil yaşam döngüsü ayrıca incelenir. |
| C | [sokol](https://github.com/floooh/sokol) | GPU kaynakları ve komutlar | Başlık · sokol_gfx.h için sürücü ve shader gereksinimlerini incele. Apple hedeflerinde sokol_app veya Metal için Objective-C derleme koşulu var. |
| C | [miniaudio](https://miniaud.io/) | Kayıt, miksaj ve yeniden örnekleme | C · Aygıt kaybı ile gerçek zamanlı tampon ömrünü incele. |
| C | [SQLite](https://www.sqlite.org/mostdeployed.html) | Yerel kayıt ve sorgu | C · SQLite C API’sinde bağlantı, işlem ve kayıt hatalarının sahibini belirle. |
| C | [wolfSSL](https://www.wolfssl.com/products/wolfssl/) | TLS ve gömülü sistemler | C · Lisans türünü ürüne göre incele. |
| C | [PJSIP](https://www.pjsip.org/about.htm) | SIP ve gerçek zamanlı ses | C · PJSUA C katmanını değerlendir. |
| C++ | [libdatachannel](https://github.com/paullouisageneau/libdatachannel) | WebRTC veri ve medya aktarımı, WebSocket | C API · TLS ve ICE bağımlılıkları. |
| C++ | [KTX-Software](https://github.com/KhronosGroup/KTX-Software) | GPU doku kapları, libktx | C API · C ve C++ bileşenlerini ayır. |
| C++ | [bgfx](https://bkaradzic.github.io/bgfx/overview.html) | Çoklu grafik arka ucu | C API · C99 başlığı, shader ve sürücü şartları. |
| C++ | [Qt](https://doc.qt.io/qt-6/supported-platforms.html) | Pencere ve bileşenler | Araştır · Genel Qt arayüzü C++ tabanlı. |
| C++ | [ONNX Runtime](https://onnxruntime.ai/docs/reference/compatibility.html) | Model çıkarımı | C API · Desteklenen operatör ve yürütme sağlayıcısını incele. |
| C++ | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Konuşma tanıma | C API · Model, hassasiyet ve donanım gereksinimleri ayrı. |
| C++ | [ncnn](https://github.com/Tencent/ncnn) | Mobil sinir ağı çıkarımı | C API · c_api.h ve derleme seçeneklerini incele. |

**İşlemci ayrımı.** Linux ve Windows üzerinde x86-64, macOS üzerinde Intel ve Apple Silicon, Android üzerinde arm64-v8a ve x86-64, iOS üzerinde fiziksel ARM64 cihazlar ayrı hedeflerdir. OpenH264 örneğinde taşınabilirlik, farklı işlemciler için farklı kod yollarıyla sağlanır. x86-64 için yazılmış tek bir Assembly yordamı ARM64 üzerinde yerel olarak çalışmaz. i5-3470 için AVX2 ve FMA3 gerektiren yollar uygun değildir. [Android ABI belgesi](https://developer.android.com/ndk/guides/abis) · [Apple ARM64](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms) · [OpenH264](https://github.com/cisco/openh264)

**Entegrasyon sınırı.** Apple hedeflerinde sokol_app veya Metal kullanan sokol yapılandırmasında Objective-C koşulu bulunur. Qt’nin beş işletim sistemine ulaşması, C ana uygulamasına doğrudan bağlanabileceğini göstermez. Grafik arka uçları ve mobil platform servisleri ayrıca değerlendirilmelidir. [Sokol](https://github.com/floooh/sokol) · [Qt](https://doc.qt.io/qt-6/supported-platforms.html) · [SDL Android](https://wiki.libsdl.org/SDL3/README-android) · [SDL iOS](https://wiki.libsdl.org/SDL3/README-ios)

## Ayrıntılı dizin

| Kütüphane grubu | Assembly | C | C++ | Toplam |
|---|---:|---:|---:|---:|
| Core | 14 | 13 | 3 | 30 |
| Platform | 4 | 16 | 1 | 21 |
| Formats | 9 | 29 | 5 | 43 |
| Graphics | 6 | 9 | 4 | 19 |
| Audio | 2 | 10 | 1 | 13 |
| UI | 2 | 8 | 4 | 14 |
| Domain | 0 | 4 | 10 | 14 |
| App | 1 | 3 | 3 | 7 |

### 1. Masaüstü uygulaması için ortak adaylar

**Assembly**

- Core · OpenBLAS, Agner Fog ASMLIB, GMP, BLAKE3
- Formats · FFmpeg x86 codec, libjpeg-turbo, dav1d, OpenH264, libvpx
- Graphics · libass

**C**

- Core · utf8proc, SLEEF, c-utf8, libgrapheme, mimalloc, uthash, PCRE2, libsodium, OpenSSL, wolfSSL
- Platform · SDL3, libuv, curl, libusb, Mbed TLS, GLFW, HIDAPI, libevent, c-ares, nghttp2, libssh2, libwebsockets, Paho MQTT C, PJSIP
- Formats · stb, dr_libs, miniz, libarchive, jsmn, libcsv, libHaru, libxlsxwriter, Expat, LZ4, zlib, zlib-ng, libpng, libwebp, libavif, libexif, SDL_image, cJSON, yyjson, MessagePack C, protobuf-c, LibYAML, libxml2, MuPDF, libxls, XLSX I/O, libqrencode
- Graphics · raylib, sokol, FreeType, Cairo, NanoVG, libvips, SDL_ttf, libplacebo
- Audio · miniaudio, KissFFT, PFFFT, Opus, FLAC, Vorbis, libogg, libsndfile, PortAudio
- UI · Nuklear, LVGL, FriBidi, GTK, libui-ng, Clay, MicroUI
- App · SQLite, SQLCipher, libgit2

**C++**

- Core · simdutf, ICU4C, GGML
- Platform · libdatachannel
- Formats · libheif, OpenEXR, ZXing-C++
- Graphics · bgfx, Skia, OpenCV
- Audio · OpenAL Soft
- UI · HarfBuzz, Qt, wxWidgets, Dear ImGui
- Domain · ONNX Runtime, whisper.cpp, ncnn, llama.cpp, CTranslate2, GEOS, PROJ, GDAL
- App · DuckDB, LevelDB, RocksDB


### 2. Masaüstü oyun motoru için ortak adaylar

**Assembly**

- Core · Agner Fog ASMLIB, BLAKE3
- Formats · FFmpeg x86 codec, libjpeg-turbo, dav1d, OpenH264, libvpx

**C**

- Core · cglm, utf8proc, SLEEF, c-utf8, libgrapheme, mimalloc, uthash, libsodium, OpenSSL, wolfSSL
- Platform · SDL3, ENet, libuv, curl, Mbed TLS, GLFW, HIDAPI, libevent, c-ares, nghttp2, libwebsockets, PJSIP
- Formats · cgltf, cute_headers, stb, dr_libs, miniz, libarchive, jsmn, Expat, LZ4, zlib, zlib-ng, libpng, libwebp, libavif, SDL_image, cJSON, yyjson, MessagePack C, protobuf-c, LibYAML, libxml2
- Graphics · raylib, sokol, FreeType, Cairo, NanoVG, SDL_ttf, R3D, libplacebo
- Audio · miniaudio, KissFFT, PFFFT, Opus, FLAC, Vorbis, libogg, libsndfile, PortAudio, SDL_mixer
- UI · Nuklear, LVGL, FriBidi, Clay, MicroUI
- Domain · Flecs, Box2D, libccd, libtcod
- App · SQLite, SQLCipher

**C++**

- Core · simdutf, ICU4C
- Platform · libdatachannel
- Formats · Assimp, OpenEXR, KTX-Software
- Graphics · meshoptimizer, bgfx, Skia
- Audio · OpenAL Soft
- UI · HarfBuzz, Dear ImGui
- Domain · ODE, Recast Navigation
- App · LevelDB


### 3. Masaüstü oyunu için ortak adaylar

**Assembly**

- Core · Agner Fog ASMLIB, BLAKE3
- Formats · FFmpeg x86 codec, libjpeg-turbo, dav1d, OpenH264, libvpx

**C**

- Core · cglm, utf8proc, SLEEF, c-utf8, libgrapheme, mimalloc, uthash, libsodium, OpenSSL, wolfSSL
- Platform · SDL3, ENet, libuv, curl, Mbed TLS, GLFW, HIDAPI, libevent, c-ares, nghttp2, libwebsockets, PJSIP
- Formats · cgltf, cute_headers, stb, dr_libs, miniz, libarchive, jsmn, Expat, LZ4, zlib, zlib-ng, libpng, libwebp, libavif, SDL_image, cJSON, yyjson, MessagePack C, protobuf-c, LibYAML, libxml2
- Graphics · raylib, sokol, FreeType, Cairo, NanoVG, SDL_ttf, R3D, libplacebo
- Audio · miniaudio, KissFFT, PFFFT, Opus, FLAC, Vorbis, libogg, libsndfile, PortAudio, SDL_mixer
- UI · Nuklear, LVGL, FriBidi, Clay
- Domain · Flecs, Box2D, libccd, libtcod
- App · SQLite, SQLCipher

**C++**

- Core · simdutf, ICU4C
- Platform · libdatachannel
- Formats · Assimp, KTX-Software
- Graphics · meshoptimizer, bgfx, Skia
- Audio · OpenAL Soft
- UI · HarfBuzz
- Domain · ODE, Recast Navigation
- App · LevelDB


### 4. Masaüstü ve mobil uygulama için ortak adaylar

**Assembly**

- Formats · OpenH264

**C**

- Core · utf8proc, SLEEF, c-utf8, libgrapheme, uthash, PCRE2, libsodium, wolfSSL
- Platform · SDL3, libuv, curl, Mbed TLS, nghttp2, PJSIP
- Formats · stb, dr_libs, miniz, jsmn, libcsv, libHaru, libxlsxwriter, Expat, LZ4, zlib, zlib-ng, libpng, libwebp, libavif, libexif, SDL_image, cJSON, yyjson, MessagePack C, protobuf-c, LibYAML, libxml2, MuPDF, libxls, XLSX I/O, libqrencode
- Graphics · sokol, FreeType, NanoVG, SDL_ttf, libplacebo
- Audio · miniaudio, KissFFT, PFFFT, Opus, FLAC, Vorbis, libogg
- UI · Nuklear, LVGL, Clay, MicroUI
- App · SQLite, SQLCipher, libgit2

**C++**

- Core · simdutf, ICU4C, GGML
- Platform · libdatachannel
- Formats · libheif, OpenEXR, ZXing-C++
- Graphics · bgfx, Skia, OpenCV
- UI · HarfBuzz, Qt, Dear ImGui
- Domain · ONNX Runtime, whisper.cpp, ncnn, llama.cpp, GEOS, PROJ


### 5. Masaüstü ve mobil oyun için ortak adaylar

**Assembly**

- Formats · OpenH264

**C**

- Core · cglm, utf8proc, SLEEF, c-utf8, libgrapheme, uthash, libsodium, wolfSSL
- Platform · SDL3, libuv, curl, Mbed TLS, nghttp2, PJSIP
- Formats · cgltf, cute_headers, stb, dr_libs, miniz, jsmn, Expat, LZ4, zlib, zlib-ng, libpng, libwebp, libavif, SDL_image, cJSON, yyjson, MessagePack C, protobuf-c, LibYAML, libxml2
- Graphics · sokol, FreeType, NanoVG, SDL_ttf, R3D, libplacebo
- Audio · miniaudio, KissFFT, PFFFT, Opus, FLAC, Vorbis, libogg, SDL_mixer
- UI · Nuklear, LVGL, Clay
- Domain · Flecs, Box2D, libccd, libtcod
- App · SQLite, SQLCipher

**C++**

- Core · simdutf, ICU4C
- Platform · libdatachannel
- Formats · Assimp, KTX-Software
- Graphics · meshoptimizer, bgfx, Skia
- UI · HarfBuzz
- Domain · Recast Navigation


Bu beş dizinde ortak hedefler için adaylar bulunur. Tek platforma özgü örnekler ve kısmi destekli projeler aşağıdaki ana listede korunur. Aynı kaynağın farklı dizinlerde geçmesi kayıt sayısını artırmaz.


## Ana envanter

REV-05’ten devralınan 161 kaydın platform işaretleri proje düzeyindedir. ● beş platform için önceki araştırmada belge bulunduğunu, ◇ hedef için adaylığı, ? yetersiz kanıtı gösterir. U uygulama, M masaüstü oyun motoru, O oyun anlamına gelir. C arayüzü sütunu yukarıdaki dokuz bulguya göre güncellendi. Her aday için kesin sürüm, kaynak kökeni, lisans, hedef ABI ve dış bağımlılıklar seçilen işlev üzerinden değerlendirilir.

## 1 · Assembly (38)

### Core · Assembly

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| ASM-001 | [util.asm](https://github.com/mjbrusso/util.asm) · Metin uzunluğu ve sayı dönüşümü | U | ◇ | ? | ◇ | ? | ? | Yordam | Terminal çağrılarını ayır. Tampon sınırı ve taşmayı incele. |
| ASM-002 | [musl](https://musl.libc.org/) · Bellek kopyalama, taşıma ve doldurma | U, M, O | ◇ | ? | ? | ? | ? | Yordam | src/string/x86_64 içindeki yordamların sembol adlarını ve çakışan tampon davranışını denetle. |
| ASM-003 | [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) · FP32 matris ve vektör işlemleri | U | ◇ | ◇ | ◇ | ? | ? | Üst API | kernel/x86_64 için veri dizilimi, paketleme, makro ve işlemci gereksinimlerini incele. |
| ASM-004 | [Intel ISA-L](https://github.com/intel/isa-l) · CRC ve sıkıştırma | U, M, O | ◇ | ◇ | ? | ? | ? | Üst API | Tablo, CPU seçimi ve harici sembol bağımlılıklarını belirle. |
| ASM-005 | [Intel ISA-L Crypto](https://github.com/intel/isa-l_crypto) · Özet ve kriptografik işlemler | U | ◇ | ◇ | ? | ? | ? | Üst API | İşlemci uzantılarını, dış tabloları ve güvenlik gereksinimlerini doğrula. |
| ASM-012 | [Agner Fog ASMLIB](https://agner.org/optimize/) · Bellek ve metin işlemleri | U, M, O | ◇ | ◇ | ◇ | ? | ? | Yordam | GPL koşullarını ve seçilen yordamın mimarisini incele. |
| ASM-013 | [asm-bufferutil](https://github.com/mvogttech/asm-bufferutil) · UTF-8, Base64 ve CRC | U, M, O | ? | ? | ? | ? | ? | Yordam | Node bağımlılığından ayrılabilen yordamları araştır. |
| ASM-014 | [libasm](https://github.com/timotif/libasm) · Temel metin ve sistem yordamları | U, M, O | ? | ? | ? | ? | ? | Yordam | Mimari, lisans ve libc çağrıları açık. |
| ASM-015 | [nasm_c_source](https://github.com/ecoshub/nasm_c_source) · Standart işlev örnekleri | U, M, O | ? | ? | ? | ? | ? | Yordam | Sembol adları, NASM sözdizimi ve dış çağrılar açık. |
| ASM-017 | [LinAsm source tree](https://sourceforge.net/p/linasm/linasm/ci/master/tree/source/) · Arama, sıralama, istatistik ve veri yapıları | U, M, O | ◇ | ? | ? | ? | ? | Yordam | FASM makroları ile LGPL koşullarını incele. |
| ASM-020 | [studyASM](https://github.com/KaioH3/studyASM) · FP32 softmax, GELU ve normalizasyon | U | ◇ | ? | ? | ? | ? | Yordam | AVX2 ve FMA isteyen sürümleri i5-3470 kapsamı dışında tut. |
| ASM-021 | [MLAsm](https://github.com/JGalego/MLAsm) · Vektör ve aktivasyon işlemleri | U | ◇ | ? | ? | ? | ? | Yordam | Depoda belirtilen AVX2 gereksinimi i5-3470 hedefini engelliyor. |
| ASM-027 | [GMP](https://gmplib.org/) · Çok hassasiyetli tam sayı işlemleri | U | ◇ | ◇ | ◇ | ? | ? | Üst API | mpn yordamları için sayı gösterimi, makrolar ve lisans seçimi açık. |
| R5-004 | [BLAKE3](https://github.com/BLAKE3-team/BLAKE3/blob/master/c/README.md) · Dosya özeti | U, M, O | ◇ | ◇ | ◇ | ? | ? | C API | C dizinindeki x86-64 Assembly dosyalarının köken ve ISA kontrolü gerekli. |

### Platform · Assembly

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| ASM-016 | [HTTP-ASM64](https://github.com/barrettotte/HTTP-ASM64) · Soket ve HTTP örneği | U | ? | ? | ? | ? | ? | Örnek | İşletim sistemi çağrıları ile protokol kapsamını ayır. TLS açık. |
| ASM-023 | [HeavyThing mirror](https://github.com/sfinktah/HeavyThing) · DNS ve HTTP | U | ◇ | ? | ? | ? | ? | Yordam | GPL-3.0. Arşivdeki TLS örneği sertifika zincirini doğrulamıyor. HTTPS için kapsam dışı. |
| A32 | [tile](https://github.com/isene/tile) · X11 pencere olayları | U | ◇ | ? | ? | ? | ? | Örnek | tile.asm ve strip.asm içindeki pencere yöneticisine özgü işlemleri ayır. |
| A33 | [pure-linux-threads-demo](https://github.com/skeeto/pure-linux-threads-demo) · Linux iş parçacığı oluşturma | U, M, O | ◇ | ? | ? | ? | ? | Örnek | threads-x86_64.s için lisans belirsiz. Yığın ömrü ve kapanış açık. |

### Formats · Assembly

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| ASM-006 | [FFmpeg x86 codec](https://github.com/FFmpeg/FFmpeg/tree/master/libavcodec/x86) · Ses ve video kodlama bileşenleri | U, M, O | ◇ | ◇ | ◇ | ? | ? | Üst API | libavcodec/x86 makroları ile C çağrı sözleşmesini ve dosya lisansını incele. |
| ASM-007 | [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo) · JPEG dönüşümleri | U, M, O | ◇ | ◇ | ◇ | ? | ? | Üst API | simd/x86_64 için piksel sırası, satır adımı ve tabloları denetle. |
| ASM-008 | [asmjson](https://github.com/MKuranowski/asmjson) · JSON okuma | U, M, O | ◇ | ? | ? | ? | ? | Yordam | json.s içinde libc çağrıları ve Unicode kaçış desteği eksikliği var. |
| ASM-009 | [json-asm](https://github.com/sebyx07/json-asm) · JSON okuma ve yazma | U, M, O | ◇ | ? | ? | ? | ? | Üst API | Bildirilen C API’sini, x86-64-v2 gereksinimini ve sayı sınırlarını doğrula. |
| ASM-010 | [dav1d](https://github.com/videolan/dav1d) · AV1 görüntü işlemleri | U, M, O | ◇ | ◇ | ◇ | ? | ? | Üst API | src/x86 için makro ve tablo bağımlılıklarını incele. Tam çözme akışı ek bileşenler ister. |
| ASM-011 | [Zstandard](https://github.com/facebook/zstd) · Huffman çözme | U, M, O | ◇ | ? | ? | ? | ? | Üst API | huf_decompress_amd64.S için tablo ve Zstd çerçeve sınırları açık. |
| ASM-019 | [oxsv](https://github.com/rxxuzi/oxsv) · CSV tarama ve dizinleme | U | ◇ | ? | ? | ? | ? | Yordam | AVX2 yolu i5-3470 ile uyumsuz. Tırnaklı satır sonlarını incele. |
| R5-001 | [OpenH264](https://github.com/cisco/openh264) · H.264 kodlama ve çözme | U, M, O | ● | ● | ● | ● | ● | C API | x86 NASM ve ARM yolları ayrı. Dağıtım koşullarını incele. Beş platform kaydı projenin tümüne aittir. |
| R5-002 | [libvpx](https://github.com/webmproject/libvpx) · VP8 ve VP9 | U, M, O | ◇ | ◇ | ◇ | ◇ | ? | C API | x86 için NASM veya Yasm, ARM için ayrı yordamlar. |

### Graphics · Assembly

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| ASM-018 | [glyph](https://github.com/isene/glyph) · Yazı tipi ve glif çizimi | U, M, O | ◇ | ? | ? | ? | ? | Yordam | glyph.inc için font veri sınırlarını ve glif kapsamını incele. |
| ASM-024 | [frame](https://github.com/isene/frame) · 2B piksel birleştirme | U, M, O | ◇ | ? | ? | ? | ? | Örnek | X11 sunucusundan ayrılabilen çizim yordamlarını araştır. |
| ASM-026 | [baremetal](https://github.com/ujjwalvivek/baremetal) · Işın izlemeli terminal görüntüsü | M, O | ◇ | ? | ? | ? | ? | Örnek | DDA örneğinin terminal bağlarını ve GPL-3.0 koşullarını incele. |
| A28 | [vulkasm](https://github.com/IbrahimHindawi/vulkasm) · Vulkan başlatma ve arena belleği | M, O | ? | ◇ | ? | ? | ? | Örnek | Win64. Üretilmiş tanımlar, MASM64 ve shader bağımlılıkları var. |
| A34 | [L3d-engine](https://github.com/L226n/L3d-engine) · 3B çizim örneği | M, O | ◇ | ? | ? | ? | ? | Örnek | L3d.asm eski sürüm. GPL-3.0 ve yazılabilir kod bölümü gereksinimi incelenmeli. |
| R5-003 | [libass](https://github.com/libass/libass) · ASS ve SSA altyazı çizimi | U | ◇ | ◇ | ◇ | ? | ? | C API | x86 hızlı yolları, font ve şekillendirme bağımlılıkları. |

### Audio · Assembly

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| ASM-022 | [Libav FFT](https://github.com/libav/libav/blob/master/libavcodec/x86/fft.asm) · Spektral analiz ve FFT | U, M, O | ◇ | ? | ? | ? | ? | Yordam | fft.asm için katsayılar, sıralama ve ölçekleme sözleşmesi açık. |
| A29 | [asm.fm](https://github.com/whispem/asm.fm) · Ses sentezi ve efektler | U, M, O | ◇ | ? | ? | ? | ? | Örnek | delay.asm ve reverb.asm için dosya çıkışını gerçek zamanlı tampon işinden ayır. |

### UI · Assembly

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| ASM-025 | [glass](https://github.com/isene/glass) · X11 metin gösterimi | U | ◇ | ? | ? | ? | ? | Örnek | glyph ve X11 bağımlılıkları var. Giriş olaylarını Platform ile eşleştir. |
| A30 | [spot](https://github.com/isene/spot) · Ekran üstü çizim ve işaretçi | U | ◇ | ? | ? | ? | ? | Örnek | spot.asm içindeki X11 katmanını ve olay sahipliğini incele. |

### App · Assembly

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| A31 | [show](https://github.com/isene/show) · Dosya görüntüleme akışı | U | ◇ | ? | ? | ? | ? | Örnek | show.asm uygulama örneğindeki satır gezinme mantığını incele. |

## 2 · C (92)

### Core · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| 04 | [cglm](https://github.com/recp/cglm) · Kamera, matris ve quaternion | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | C başlıklarında matris sırasını ve hizalamayı kontrol et. |
| 18 | [C-Thread-Pool](https://github.com/Pithikos/C-Thread-Pool) · İş kuyruğu | U, M, O | ◇ | ? | ◇ | ? | ? | C | thpool.c için POSIX, iptal ve kapanış davranışını incele. |
| REF-001 | [utf8proc](https://github.com/JuliaStrings/utf8proc) · Unicode normalleştirme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Unicode sürümünü ve dönen tamponun sahibini belirle. |
| REF-005 | [SLEEF](https://github.com/shibatch/sleef) · Vektörel matematik | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | C bölümünü esas al. Hassasiyet ve işlemci sürümünü eşleştir. |
| REF-008 | [c-utf8](https://github.com/chansen/c-utf8) · UTF-8 doğrulama ve çözme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Eksik son karakter ile geçersiz dizinin hata sonucunu ayır. |
| REF-010 | [musl](https://musl.libc.org/) · Bellek ayırma ve sayısal dönüşüm | U | ◇ | ? | ? | ? | ? | C | musl içindeki C algoritmaları. Sistem libc sembolleriyle çakışmayı incele. |
| REF-012 | [libgrapheme](https://github.com/FRIGN/libgrapheme) · Karakter, kelime ve satır sınırları | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Unicode veri sürümü ve bayt konumlarını eşleştir. |
| R5-005 | [mimalloc](https://github.com/microsoft/mimalloc) · Bellek ayırma | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | Modüller arası bellek sahibini belirle. |
| R5-006 | [uthash](https://github.com/troydhanson/uthash) · Karma tablolar, listeler ve diziler | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | — |
| R5-007 | [PCRE2](https://github.com/PCRE2Project/pcre2) · Düzenli ifadeler | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | JIT koşullarını ayrıca kontrol et. |
| R5-008 | [libsodium](https://github.com/jedisct1/libsodium) · Şifreleme, imza, parola özeti | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | İşlemci ve entropi kaynağını denetle. |
| R5-009 | [OpenSSL](https://www.openssl.org/) · TLS ve kripto | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | Üretilmiş Assembly bölümleri ayrı değerlendirilir. |
| R5-010 | [wolfSSL](https://www.wolfssl.com/products/wolfssl/) · TLS ve gömülü sistemler | U, M, O | ● | ● | ● | ● | ● | C | Lisans türünü ürüne göre incele. |

### Platform · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| 01 | [SDL3](https://wiki.libsdl.org/SDL3/README-platforms) · Pencere, giriş, oyun kumandası ve zaman | U, M, O | ● | ● | ● | ● | ● | C | SDL3 olay döngüsünü App yönetir. Mobil yaşam döngüsü ayrıca incelenir. |
| 14 | [ENet](https://github.com/lsalzman/enet) · UDP üzerinden güvenilir paket teslimi | M, O | ◇ | ◇ | ◇ | ? | ? | C | Kanal ve paket sahipliğini belirle. Oturum güvenliği ayrı gereksinim. |
| 17 | [libuv](https://github.com/libuv/libuv/blob/v1.x/SUPPORTED_PLATFORMS.md) · Asenkron dosya, ağ ve zamanlayıcılar | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Olay döngüsü sahibini ve açık işlemlerin kapanışını belirle. |
| 19 | [curl](https://github.com/curl/curl) · HTTP ve HTTPS aktarımı | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | libcurl için TLS sağlayıcısı, sertifika deposu ve iptal davranışını incele. |
| 26 | [libusb](https://github.com/libusb/libusb) · USB erişimi | U | ◇ | ◇ | ◇ | ◇ | ? | C | Aygıt izinleri, aktarım tamponları ve bağlantı kesilmesini incele. |
| REF-004 | [libxkbcommon](https://github.com/xkbcommon/libxkbcommon) · Klavye düzeni ve tuş birleştirme | U | ◇ | ? | ? | ? | ? | C | Tuş haritasının kaynağını ve oturum ömrünü belirle. |
| REF-017 | [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) · TLS ve sertifika doğrulama | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Seçilen sürümün güven deposu ve kripto bağımlılıklarını doğrula. |
| R5-011 | [GLFW](https://github.com/glfw/glfw) · Masaüstünde pencere, giriş, OpenGL ve Vulkan yüzeyi | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | — |
| R5-012 | [HIDAPI](https://github.com/libusb/hidapi) · USB ve Bluetooth HID | U, M, O | ◇ | ◇ | ◇ | ◇ | ? | C | Android erişim yetkileri ayrıca incelenir. |
| R5-013 | [libevent](https://github.com/libevent/libevent) · Olay döngüsü, soket ve zamanlayıcı | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | — |
| R5-014 | [c-ares](https://github.com/c-ares/c-ares) · Asenkron DNS | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | Sistem çözümleyiciyle uyumu kontrol et. |
| R5-015 | [nghttp2](https://github.com/nghttp2/nghttp2) · HTTP/2 çerçeveleri ve akışları | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Taşıma ve TLS ayrıca gerekir. |
| R5-016 | [libssh2](https://github.com/libssh2/libssh2) · SSH ve SFTP istemcisi | U | ◇ | ◇ | ◇ | ? | ? | C | Kripto sağlayıcısını incele. |
| R5-017 | [libwebsockets](https://github.com/warmcat/libwebsockets) · WebSocket ve HTTP olayları | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | — |
| R5-018 | [Paho MQTT C](https://github.com/eclipse-paho/paho.mqtt.c) · Cihaz mesajlaşması, MQTT istemcisi | U | ◇ | ◇ | ◇ | ? | ? | C | — |
| R5-019 | [PJSIP](https://www.pjsip.org/about.htm) · SIP ve gerçek zamanlı ses | U, M, O | ● | ● | ● | ● | ● | C | PJSUA C katmanını değerlendir. |

### Formats · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| 08 | [cgltf](https://github.com/jkuhlmann/cgltf) · glTF ve GLB yükleme | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | cgltf.h ile okunan tamponların ömrünü Graphics ile eşleştir. |
| 09 | [cute_headers](https://github.com/RandyGaul/cute_headers) · Aseprite ve Tiled verisi | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | cute_aseprite.h ve cute_tiled.h içindeki C bölümlerini incele. |
| 10 | [stb](https://github.com/nothings/stb) · Görüntü yükleme ve atlas yerleşimi | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | stb_image.h ve stb_rect_pack.h için boyut sınırlarını belirle. |
| 13 | [dr_libs](https://github.com/mackron/dr_libs) · WAV, MP3 ve FLAC çözme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | dr_wav, dr_mp3 ve dr_flac çıktısının örnek türünü Audio ile eşleştir. |
| 20 | [miniz](https://github.com/richgel999/miniz) · ZIP ve DEFLATE | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Açılan toplam boyutu ve arşiv içi yolları sınırla. |
| 21 | [libarchive](https://github.com/libarchive/libarchive) · Çok biçimli arşiv okuma | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | Akış yöntemini ve istenen biçimlerin bağımlılıklarını seç. |
| 22 | [jsmn](https://github.com/zserge/jsmn) · JSON belirteçleri | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | Belirteç sayısı, şema ve sayı aralığını ayrıca doğrula. |
| 23 | [libcsv](https://github.com/rgamble/libcsv) · CSV ayrıştırma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | Parçalı giriş, ayırıcı ve boş alan davranışını kontrol et. |
| 24 | [libHaru](https://github.com/libharu/libharu) · PDF oluşturma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | Yazı tipi, karakter kodlaması ve sayfa yerleşimini incele. |
| 25 | [libxlsxwriter](https://github.com/jmcnamara/libxlsxwriter) · XLSX raporu yazma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | Dosya kapanışındaki hata sonucunu App katmanına ilet. |
| REF-009 | [Expat](https://github.com/libexpat/libexpat) · XML okuma | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Öğe derinliği, varlık genişletme ve olay işleyicisi sınırlarını belirle. |
| REF-015 | [LZ4](https://github.com/lz4/lz4) · LZ4 sıkıştırma | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Blok ve çerçeve API’lerini ayır. Açılmış veri sınırını belirle. |
| R5-020 | [zlib](https://github.com/madler/zlib) · DEFLATE ve gzip | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-021 | [zlib-ng](https://github.com/zlib-ng/zlib-ng) · DEFLATE | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | zlib uyumlu mod ve native API ayrımı. |
| R5-022 | [libpng](https://www.libpng.org/pub/png/libpng.html) · PNG okuma ve yazma | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | zlib bağımlılığı. |
| R5-023 | [libwebp](https://github.com/webmproject/libwebp) · WebP kodlama, çözme ve animasyon | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-024 | [libavif](https://github.com/AOMediaCodec/libavif) · AVIF görüntüleri | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | AV1 sağlayıcısını seç. |
| R5-025 | [libexif](https://github.com/libexif/libexif) · Fotoğraf üstverisi okuma ve yazma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-026 | [SDL_image](https://github.com/libsdl-org/SDL_image) · SDL ile resim yükleme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Etkin kod çözücüleri incele. |
| R5-027 | [cJSON](https://github.com/DaveGamble/cJSON) · JSON ağacı ve serileştirme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-028 | [yyjson](https://github.com/ibireme/yyjson) · JSON okuma ve yazma | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Sayı ve bellek sınırlarını belirle. |
| R5-029 | [MessagePack C](https://github.com/msgpack/msgpack-c) · İkili veri aktarımı | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | C dalını seç. |
| R5-030 | [protobuf-c](https://github.com/protobuf-c/protobuf-c) · Protobuf | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Koşullu | Şema üreticisi ve üretilen dosyalar ayrıca incelenmeli. |
| R5-031 | [LibYAML](https://github.com/yaml/libyaml) · YAML olayları ve belge yazımı | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-032 | [libxml2](https://github.com/GNOME/libxml2) · XML, XPath ve HTML | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Dış kaynak çözümlemeyi denetle. |
| R5-033 | [MuPDF](https://mupdf.com/) · PDF görüntüleme ve düzenleme | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | AGPL veya ticari lisans koşullarını incele. |
| R5-034 | [libxls](https://github.com/libxls/libxls) · Eski Excel XLS belgelerini okuma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-035 | [XLSX I/O](https://github.com/brechtsanders/xlsxio) · XLSX satırlarını okuma ve yazma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | ZIP ve XML bağımlılıkları. |
| R5-036 | [libqrencode](https://github.com/fukuchi/libqrencode) · QR kodu oluşturma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |

### Graphics · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| 02 | [raylib](https://github.com/raysan5/raylib) · 2B ve 3B çizim | U, M, O | ◇ | ◇ | ◇ | ◇ | ? | C | rtextures ve rmodels bölümleri için pencere sahibini Platform ile eşleştir. iOS yolu ayrıca doğrulanmalı. |
| 03 | [sokol](https://github.com/floooh/sokol) · GPU kaynakları ve komutlar | U, M, O | ● | ● | ● | ● | ● | Başlık | sokol_gfx.h için sürücü ve shader gereksinimlerini incele. Apple hedeflerinde sokol_app veya Metal için Objective-C derleme koşulu var. |
| REF-002 | [FreeType](https://freetype.org/) · Font okuma ve rasterleştirme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Font lisansı, glif tamponu ve yüz nesnesinin ömrü ayrı konular. |
| R5-037 | [Cairo](https://www.cairographics.org/) · Vektör çizimi, PDF ve görüntü yüzeyleri | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | — |
| R5-038 | [NanoVG](https://github.com/memononen/nanovg) · 2B vektör çizimi | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | OpenGL ve shader koşullarını incele. |
| R5-039 | [libvips](https://github.com/libvips/libvips) · Büyük görüntülerde dönüşüm | U | ◇ | ◇ | ◇ | ? | ? | C | GLib ve codec bağımlılıkları. |
| R5-040 | [SDL_ttf](https://github.com/libsdl-org/SDL_ttf) · Font ve metin çizimi | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | SDL ve FreeType sürümlerini eşleştir. |
| R5-041 | [R3D](https://github.com/Bigfoot71/r3d) · raylib için aydınlatma, gölge ve PBR | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | GPU gereksinimleri açık. |
| R5-042 | [libplacebo](https://libplacebo.org/) · Video ölçekleme, renk yönetimi ve GPU filtreleri | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |

### Audio · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| 12 | [miniaudio](https://miniaud.io/) · Kayıt, miksaj ve yeniden örnekleme | U, M, O | ● | ● | ● | ● | ● | C | Aygıt kaybı ile gerçek zamanlı tampon ömrünü incele. |
| REF-006 | [KissFFT](https://github.com/mborgerding/kissfft) · FFT | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Sayısal hassasiyet, dönüşüm boyutu ve ölçekleme biçimini belirle. |
| REF-014 | [PFFFT](https://github.com/marton78/pffft) · Gerçek ve karmaşık FFT | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | C çekirdeğinin hizalama ve çıktı sıralamasını doğrula. |
| R5-043 | [Opus](https://github.com/xiph/opus) · Konuşma ve müzik kodlama | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-044 | [FLAC](https://github.com/xiph/flac) · Kayıpsız ses | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | libFLAC bölümünü seç. |
| R5-045 | [Vorbis](https://github.com/xiph/vorbis) · Vorbis ses kodlama ve çözme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-046 | [libogg](https://github.com/xiph/ogg) · Ogg paketleri ve akış yönetimi | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |
| R5-047 | [libsndfile](https://github.com/libsndfile/libsndfile) · Ses dosyalarını örnek düzeyinde okuma ve yazma | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | — |
| R5-048 | [PortAudio](https://www.portaudio.com/) · Masaüstü ses giriş ve çıkışı | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | — |
| R5-049 | [SDL_mixer](https://github.com/libsdl-org/SDL_mixer) · Ses kanalları, müzik ve efekt katmanı | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | — |

### UI · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| 15 | [Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) · Panel, düğme ve metin girişi | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | Nuklear çizim komutlarını Graphics, giriş olaylarını Platform sağlar. |
| 16 | [LVGL](https://github.com/lvgl/lvgl) · Dokunmatik arayüz ve odak | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | LVGL için ekran güncellemesi ve giriş aygıtı sözleşmesini incele. |
| REF-013 | [FriBidi](https://github.com/fribidi/fribidi) · Çift yönlü yazı | U, M, O | ◇ | ◇ | ◇ | ? | ? | C | Mantıksal ve görsel konum dönüşümünü imleç hareketiyle eşleştir. |
| R5-050 | [GTK](https://github.com/GNOME/gtk) · Masaüstü arayüzü, menüler, erişilebilirlik | U | ◇ | ◇ | ◇ | ? | ? | C | Arka uç ve sürüm seçimi. |
| R5-051 | [libui-ng](https://github.com/libui-ng/libui-ng) · Yerel masaüstü bileşenleri | U | ◇ | ◇ | ◇ | ? | ? | C API | Platforma özgü kaynak dillerini incele. Uygulama çatısından bağımsız C ABI denetlenmeli. |
| R5-052 | [Clay](https://github.com/nicbarker/clay) · Arayüz yerleşimi | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Başlık | Çizim ve giriş katmanı gerekir. |
| R5-053 | [MicroUI](https://github.com/rxi/microui) · Küçük editör ve araç panelleri | U, M | ◇ | ◇ | ◇ | ◇ | ◇ | C | Çizim arka ucu gerekir. |
| R5-054 | [LCUI](https://github.com/lc-soft/LCUI) · Masaüstü bileşenleri ve stil sistemi | U | ◇ | ◇ | ? | ? | ? | C | — |

### Domain · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| 05 | [Flecs](https://github.com/SanderMertens/flecs) · Varlıklar ve bileşenler | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Flecs C API’sinde kimlik ve silme davranışını incele. |
| 06 | [Box2D](https://github.com/erincatto/box2d) · 2B fizik ve çarpışma | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | C17 sürümünde sabit zaman adımı ve temas olaylarını incele. |
| 07 | [libccd](https://github.com/danfis/libccd) · 3B dışbükey çarpışma | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | GJK, EPA ve MPR için şekil verisini ve sayısal toleransı belirle. |
| 11 | [libtcod](https://github.com/libtcod/libtcod) · Izgarada yol bulma ve görüş alanı | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | libtcod içindeki C işlevlerini seç. Harita ve koordinat sınırlarını belirle. |

### App · C

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| REF-011 | [SQLite](https://www.sqlite.org/mostdeployed.html) · Yerel kayıt ve sorgu | U, M, O | ● | ● | ● | ● | ● | C | SQLite C API’sinde bağlantı, işlem ve kayıt hatalarının sahibini belirle. |
| R5-055 | [SQLCipher](https://github.com/sqlcipher/sqlcipher) · Şifrelenmiş SQLite | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C | Anahtar ve kripto sağlayıcısı gerekir. |
| R5-056 | [libgit2](https://github.com/libgit2/libgit2) · Yerel sürüm yönetimi ve depo verisi | U | ◇ | ◇ | ◇ | ◇ | ◇ | C | Ağ işlemleri ayrı yetki konusudur. |

## 3 · C++ (31)

### Core · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| REF-007 | [simdutf](https://github.com/simdutf/simdutf) · UTF-8, UTF-16 ve UTF-32 dönüşümü | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C API | [simdutf 8.0.0 sürüm notları](https://github.com/simdutf/simdutf/releases) C girişlerini belgeliyor. C++ bağlantısı sürer. |
| R5-057 | [ICU4C](https://github.com/unicode-org/icu) · Unicode, sıralama, yerel tarih ve sayı kuralları | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C API | Veri paketi gerekir. |
| R5-058 | [GGML](https://github.com/ggml-org/ggml) · Tensör işlemleri | U | ◇ | ◇ | ◇ | ◇ | ◇ | C API | CPU ve GPU arka uçlarını ayrı incele. |

### Platform · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| R5-059 | [libdatachannel](https://github.com/paullouisageneau/libdatachannel) · WebRTC veri ve medya aktarımı, WebSocket | U, M, O | ● | ● | ● | ● | ● | C API | TLS ve ICE bağımlılıkları. |

### Formats · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| R5-060 | [Assimp](https://github.com/assimp/assimp) · 3B model içe aktarma | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C API | C giriş noktalarının biçim kapsamını incele. |
| R5-061 | [libheif](https://github.com/strukturag/libheif) · HEIF ve AVIF | U | ◇ | ◇ | ◇ | ◇ | ◇ | C API | Kodlayıcı eklentileri ve lisansları değişir. |
| R5-062 | [OpenEXR](https://github.com/AcademySoftwareFoundation/openexr) · HDR görüntü biçimi | U, M | ◇ | ◇ | ◇ | ◇ | ◇ | C alt API | OpenEXRCore C katmanını seç. |
| R5-063 | [KTX-Software](https://github.com/KhronosGroup/KTX-Software) · GPU doku kapları, libktx | M, O | ● | ● | ● | ● | ● | C API | C ve C++ bileşenlerini ayır. |
| R5-064 | [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp) · Barkod ve QR okuma | U | ◇ | ◇ | ◇ | ◇ | ◇ | C bağı | [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp/blob/master/wrappers/c/README.md) kendi C bağını yayımlıyor. Bağın dağıtım kapsamı ayrıca incelenmeli. |

### Graphics · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| R5-065 | [meshoptimizer](https://github.com/zeux/meshoptimizer) · 3B ağ sadeleştirme, veri yerleşimi ve LOD | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C API | — |
| R5-066 | [bgfx](https://bkaradzic.github.io/bgfx/overview.html) · Çoklu grafik arka ucu | U, M, O | ● | ● | ● | ● | ● | C API | C99 başlığı, shader ve sürücü şartları. |
| R5-067 | [Skia](https://skia.org/) · 2B grafik | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Harici | [cskia](https://github.com/richardwilkes/cskia) bağımsız C arayüzü sunuyor. Skia sürümüne bağlı bir ek bileşen. |
| R5-068 | [OpenCV](https://github.com/opencv/opencv) · Görüntü işleme | U | ◇ | ◇ | ◇ | ◇ | ◇ | Sınırlı | [OpenCV 3.4 C API](https://docs.opencv.org/3.4.13/df/d4e/group__imgproc__c.html) yalnız tarihsel kapsamı kanıtlıyor. Güncel gereksinimler için sürüm ve sembol eşleşmesi açık. |

### Audio · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| R5-069 | [OpenAL Soft](https://github.com/kcat/openal-soft) · Konumsal ses | U, M, O | ◇ | ◇ | ◇ | ? | ? | C API | Aygıt arka uçları ayrıca incelenir. |

### UI · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| REF-003 | [HarfBuzz](https://github.com/harfbuzz/harfbuzz) · Metin şekillendirme | U, M, O | ◇ | ◇ | ◇ | ◇ | ◇ | C API | Mevcut C arayüzü üzerinden glif konumlarını Graphics ile paylaşma adayı. |
| R5-070 | [Qt](https://doc.qt.io/qt-6/supported-platforms.html) · Pencere ve bileşenler | U | ● | ● | ● | ● | ● | Harici | [libqt6c](https://github.com/rcalixte/libqt6c) üretilmiş Qt bağları sunuyor. Kaynak kökeni ve bağımlılık sınırı açık. |
| R5-071 | [wxWidgets](https://github.com/wxWidgets/wxWidgets) · Yerel masaüstü arayüzü | U | ◇ | ◇ | ◇ | ? | ? | Açık | [wxWidgets](https://github.com/wxWidgets/wxWidgets) için genel kullanıma uygun, proje tarafından sağlanan C ABI doğrulanamadı. |
| R5-072 | [Dear ImGui](https://github.com/ocornut/imgui) · Editör panelleri | U, M | ◇ | ◇ | ◇ | ◇ | ◇ | Harici | [cimgui](https://github.com/cimgui/cimgui) üretilmiş C bağlantısı. Bağımsız kabul değerlendirmesi gerekir. |

### Domain · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| R5-073 | [ONNX Runtime](https://onnxruntime.ai/docs/reference/compatibility.html) · Model çıkarımı | U | ● | ● | ● | ● | ● | C API | Desteklenen operatör ve yürütme sağlayıcısını incele. |
| R5-074 | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) · Konuşma tanıma | U | ● | ● | ● | ● | ● | C API | Model, hassasiyet ve donanım gereksinimleri ayrı. |
| R5-075 | [ncnn](https://github.com/Tencent/ncnn) · Mobil sinir ağı çıkarımı | U | ● | ● | ● | ● | ● | C API | c_api.h ve derleme seçeneklerini incele. |
| R5-076 | [llama.cpp](https://github.com/ggml-org/llama.cpp) · Yerel dil modeli çıkarımı | U | ◇ | ◇ | ◇ | ◇ | ◇ | C API | Model lisansı, RAM ve donanım ayrı. |
| R5-077 | [CTranslate2](https://github.com/OpenNMT/CTranslate2) · Transformer çıkarımı | U | ◇ | ◇ | ◇ | ? | ? | Açık | [CTranslate2](https://opennmt.net/CTranslate2/) için gerekli Whisper ve çeviri işlevlerini kapsayan hazır C ABI doğrulanamadı. |
| R5-078 | [ODE](https://www.ode.org/) · Rijit cisim fiziği, sürtünme ve eklemler | M, O | ◇ | ◇ | ◇ | ? | ? | C API | — |
| R5-079 | [Recast Navigation](https://github.com/recastnavigation/recastnavigation) · 3B yol bulma ve kalabalık simülasyonu | M, O | ◇ | ◇ | ◇ | ◇ | ◇ | Harici | [Navigation-C-](https://github.com/Likon69/Navigation-C-) belirli bir proje için C girişleri sunuyor. [Detour](https://github.com/recastnavigation/recastnavigation/blob/main/Detour/Include/DetourNavMeshQuery.h) genel C++ arayüzü kullanıyor. |
| R5-080 | [GEOS](https://github.com/libgeos/geos) · Geometrik sorgular ve kesişim | U | ◇ | ◇ | ◇ | ◇ | ◇ | C API | geos_c.h. |
| R5-081 | [PROJ](https://github.com/OSGeo/PROJ) · Coğrafi koordinat dönüşümü | U | ◇ | ◇ | ◇ | ◇ | ◇ | C API | Veri dosyaları gerekebilir. |
| R5-082 | [GDAL](https://github.com/OSGeo/gdal) · Harita, raster ve vektör dosyaları | U | ◇ | ◇ | ◇ | ? | ? | C API | Gerekli sürücüleri seç. |

### App · C++

| ID | Proje ve işlev | Kullanım | Linux | Windows | macOS | Android | iOS | C çağrısı | İnceleme notu |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|---|
| R5-083 | [DuckDB](https://github.com/duckdb/duckdb) · Gömülü analitik SQL | U | ◇ | ◇ | ◇ | ? | ? | C API | duckdb.h üzerinden erişim. |
| R5-084 | [LevelDB](https://github.com/google/leveldb) · Anahtar ve değer depolama | U, M, O | ◇ | ◇ | ◇ | ? | ? | C API | leveldb/c.h. |
| R5-085 | [RocksDB](https://github.com/facebook/rocksdb) · Kalıcı anahtar ve değer depolama | U | ◇ | ◇ | ◇ | ? | ? | C API | Sıkıştırma bağımlılıkları. |


