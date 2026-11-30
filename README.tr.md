# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 22 Kasım 2026

**Durum:** kararlı · **Çevrimdışı:** tam

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bir sesi bir sesten cerrahi hassasiyetle, doğrudan tarayıcıda ayırın — tek bir HTML dosyasında spektral düzenleyici.

**Canlı uygulama:** https://chiuta.github.io/EcoulSpectral/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

Ecoul Spectral, tarayıcıda yerel olarak çalışan bir spektrogram düzenleyicisidir. Bir ses ya da video dosyası yüklersiniz, spektrogram üzerinde bir zaman–frekans bölgesi işaretlersiniz, ardından o bölgeyi yalıtır veya kaldırırsınız. Otomatik ses algılama, gürültü azaltma ve WAV dışa aktarma içerir. Uygulamadaki kılavuza göre eğitilmiş bir yapay zekâ modeli değildir: kısa süreli Fourier dönüşümünü (STFT), periyodiklik algılamasını (Harmonic Product Spectrum) ve klasik spektral çıkarmayı kullanır; karmaşık bir müzik karışımında ses/enstrümantal ayrıştırmanın yerini tutmaz.

## Özellikler

- Sürükle-bırak veya "dosya seç" ile yükleme (ses veya video; video çözülemezse uygulama sesi çıkarmak için bir ffmpeg komutu gösterir).
- Spektrogram ve dalga biçimi, tüm dosya için mini harita, tekerlekle yakınlaştırma, sürükleyerek seçim, ayarlanabilir kenarlar, hassas `t0`, `t1`, `f0`, `f1` alanları.
- "Seçimi yalıt" / "Seçimi kaldır", "Seçime kırp", "Belirme/Sönme", "Normalleştir", "Ters çevir".
- Geri al/yinele (↩ / ↪), seçimde döngü, oynatma hızı (0,5× – 2×), işaretçiler ("+ geçerli konuma işaretçi").
- Mid (orta) / Side (yan) bileşenleriyle "Otomatik olaylar" ve "tüm olayları dışa aktar".
- "Otomatik ses": tüm klip üzerinde "Sesi yalıt" / "Sesi kaldır", ayarlanabilir eşikle.
- "Arka plan gürültüsü": seçimden, otomatik (sessiz bölümlerden) veya en sessiz bölümden profil; ayarlanabilir şiddetle "Gürültüyü azalt (tüm klip)". Düğme yüklemeden hemen sonra etkindir: bir profil belirlememişseniz otomatik olarak birini seçer (sessiz bölümler, aksi halde en sessiz bölüm) ve durumda gösterir. "Otomatik ses" ve "Arka plan gürültüsü" bölümleri ilk yüklemede açılır.
- A/B karşılaştırma, "▶ sonuç", "↻ yeni kaynak olarak kullan", WAV indirme.
- Yerleşik rehber: "Rehberli tur", "Kılavuz", "Kısayollar".
- "Bir test sinyali dene": ilk ekranda tarayıcıda üretilen 8 sn'lik sentetik bir sinyal yükler (formantlı harmonik bir ses, iki adet 2,4 kHz bip sesi ve arka plan gürültüsü); böylece kendi dosyanız olmadan seçimi, "Sesi yalıt" ve gürültü azaltmayı deneyebilirsiniz. Bir oturumdaki ilk yüklemede "Otomatik ses" bölümü açılır.
- 8 dilde arayüz: RO, EN, FR, IT, ES, PT, DE, HU.

## Kullanım kılavuzu

1. Dili seçin (RO / EN / FR / IT / ES / PT / DE / HU).
2. Ses/video dosyasını sayfaya sürükleyin veya "dosya seç"e basın.
3. Bir bölgeyi işaretlemek için fareyle spektrogram üzerinde sürükleyin; kenarlarını ayarlayın veya değerleri t0/t1/f0/f1 alanlarına yazıp "Seçimi ayarla"ya basın.
4. "Seçimi yalıt"a (yalnızca bölge kalır) veya "Seçimi kaldır"a (bölge silinir) basın. "▶ sonuç" ile dinleyin ve "⇄ A/B" ile karşılaştırın.
5. Ses veya gürültü için "Otomatik ses" / "Arka plan gürültüsü" bölümlerini açın ve "Gürültüyü azalt"tan önce gürültü profilini seçin.
6. Sonuç üzerinde düzenlemeye devam etmek isterseniz "↻ yeni kaynak olarak kullan"a basın.
7. Sonucu "⤓ WAV indir" ile indirin.
8. Kısayollar (hiçbir kaydırıcı veya kutu odakta değilken): **Boşluk** oynatır/durdurur, **L** seçimde döngü, **B** işaretçi, **U** geri al, **R** yinele, **← →** seçimi kaydırır (spektrogram odakta), çift tıklama o ana atlar, **?** rehberi açar, **Esc** kapatır.

## Gizlilik ve ağ

- Ses işleme yerel olarak yapılır; dosya hiçbir sunucuya yüklenmez. Kodda `fetch`/XHR çağrısı veya otomatik yüklenen harici kaynak bulamadım.
- **Yerel depolama:** `localStorage`, `ecoulSpectral.settings.v1` anahtarı (eşikler, gürültü şiddeti, dil, oynatma hızı). Ses dosyaları kaydedilmez.
- Alt bilgideki bağlantılar (Buy Me a Coffee, trade-free.org, chiuta.github.io) yalnızca tıklandığında açılır. Koddaki Open Graph etiketleri `chiuta.github.io` adresine işaret eder; çalışma zamanında etkisi yoktur.

## Teknik gereksinimler ve sınırlar

- Web Audio (`AudioContext`) ve canvas destekleyen modern bir tarayıcı; biçimlerin çözülmesi tarayıcının kodeklerine bağlıdır.
- Analiz, 2048 örneklik pencere ve 512 atlama ile STFT kullanır; 10 dakikadan uzun dosyalar yüklemeden önce onay gerektirir ve bunları işlemek uzun sürebilir ve çok bellek kullanabilir.
- Dışa aktarım, kaynağın örnekleme hızında (mono veya stereo) 16 bit PCM WAV'dır.

## Sınırlamalar

"Cerrahi" sloganı, spektrogram üzerindeki elle seçimin hassasiyetini anlatır, kusursuz bir otomatik ayrıştırmayı değil: ses algılama harmonik periyodikliğe dayanır ve diğer harmonik sesleri ses ile karıştırabilir; karmaşık bir müzik karışımında sonuç yapay izler (artefakt) içerebilir. Depodaki `esantion-muzica-voce.wav` örneği bir test dosyasıdır ve uygulamadan bağlantı verilmemiştir. Bu örneğin kaynağı ve hakları depoda belgelenmemiştir (uygulamadan bağlantı verilmemiştir; yazar tarafından doğrulanmalı veya kaldırılmalıdır). "Cerrahi" sloganı (meta açıklamadan, Open Graph'tan ve slogan satırından) yazarın ifadesi olarak korunmuştur; anlamı yukarıda belirtilendir ve düzenleyici, karmaşık bir karışımdan bir sesin kusursuz ayrıştırılmasını garanti etmez.

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; internet gerektirmez. Biçimlerin çözülmesi tarayıcının kodeklerine bağlıdır.

## Biçimler ve işlemler (gerçek koddan)

- **Girdi:** tarayıcının çözebildiği her ses veya video dosyası (`decodeAudioData`; tarayıcının kodeklerine bağlı olarak tipik olarak WAV, MP3, AAC/M4A, OGG/Opus, FLAC ve MP4/WebM'in ses izi). Çözme başarısız olursa uygulama bir ffmpeg komutu gösterir. 10 dakikayı aşarsa onay ister. Tüm kanallar (mono/stereo) korunur.
- **Analiz:** STFT, 2048 örneklik Hann penceresi, atlama 512.
- **Süzme/maskeleme:** "Seçimi yalıt" / "Seçimi kaldır" (ayarlanabilir kenarlı bir zaman–frekans dikdörtgeni, örtüşme-toplama ile ISTFT kullanarak yeniden sentez).
- **Spektral fırça:** en fazla 80 bastırılmış alan (−40 dB'ye kadar, yumuşak kenar, sınırsız geri al/yinele). Fırça **bastırır**. 2.1.0'dan beri **spektral boya** da vardır: seçili dikdörtgenin içine seçilen bir RMS düzeyinde (−12 dBFS ile sınırlı) sentetik ses ekler (ton = her bin için bir sinüs, ya da banda sınırlı gürültü); aynı STFT/ISTFT geçişiyle oluşturulur. Yeni ses ekler; kaybolan bilgiyi geri getirmez. Ayrıca yeni: **bölümler** (etiketli zaman aralıkları: oynat, WAV, CSV/JSON dışa aktarma) ve **iki kaydın karşılaştırılması** (1/3 oktav bantlarında uzun dönem ortalama spektrum, kalibre edilmemiş dBFS, tablo/grafik/CSV, A/B oynatma). Yeni metinler RO ve EN dillerinde yazılmıştır; FR/IT/ES/PT/DE/HU çevirileri makine çevirisidir, anadili konuşanlarca doğrulanmamıştır.
- **Otomatik ses:** harmonik algılama (Harmonic Product Spectrum, 70–400 Hz) ile tüm klipte yalıtma/kaldırma.
- **Arka plan gürültüsü:** spektral çıkarma, seçimden / otomatik (sessiz) / en sessiz kesitten profil; isteğe bağlı "tam kaldırma".
- Mid/Side bileşenleriyle **otomatik olaylar** ve tüm olayların dışa aktarımı; **temel düzenleme:** belirme/sönme, seçime kırpma, normalleştirme, tersine çevirme, hız 0,5×–2×, işaretçiler, döngü, A/B karşılaştırma.
- **Çıktı:** kaynağın örnekleme hızında PCM WAV, 16 veya 24 bit. MP3/FLAC dışa aktarmaz.

## Ekran görüntüleri

Depo, başlangıç ekranının görüntüsünü içerir. Çalışma alanı görüntüleri (seçim, ses, gürültü): yazar tarafından eklenecek.

## Geçmiş / Değişiklik günlüğü
- **2.1.0 — 2026-10-27:** spektral boya, CSV/JSON/WAV dışa aktarmalı bölümler, iki kaydın karşılaştırması (ayrıntılar: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** açıklama (meta, Open Graph, manifest, `app.json`) ve README (8 dil) artık uygulamanın hangi biçimlere ve işlemlere sahip olduğunu koda dayanarak somut olarak belirtiyor; "Ekran görüntüleri: yazar tarafından eklenecek" notu; Durum/Çevrimdışı satırları; CHANGELOG.md (önceki: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: 600.000 yinelemeli PBKDF2, tıklama gasbına (clickjacking) karşı koruma.

### 1.2.1 — 2026-10-22

sonuç ve olay klipleri için yeni **24 bit WAV** seçeneği (indirme düğmesinin yanındaki onay kutusu); çok uzun dosyalar için onay, engelleyici `confirm()` yerine satır içi bir iletişim kutusudur. mobil ve erişilebilirlik iyileştirmeleri: metin en az 12 px ve dokunma hedefleri en az 24 px.

### 1.1.0 — 2026-10-14
- Yedekleme ve veri etiketleme (fff-kit).

### 1.0.0 — 12 Ekim 2026
- Sürüm ve son güncelleme tarihi uygulamada gösterilir (alt bilgi).

### 11.10.2026 (üçüncü güncelleme) — 11 Ekim 2026
- Düzeltildi: gürültü azaltma düğmelerine ek adımlar olmadan basılamıyordu (bölüm kapalıydı ve profil belirlenene kadar "Gürültüyü azalt" devre dışı kalıyordu). Artık bölüm ilk yüklemede açılıyor, düğme etkin ve eksik profil otomatik olarak çözülüyor (7 dile çevrilmiş durum iletisi bunu belirtir).

### 11.10.2026 (ikinci güncelleme) — 11 Ekim 2026
- İlk ekran: "Bir test sinyali dene" düğmesi (yerel olarak üretilen sentetik sinyal; metinler 7 dilin tamamında). "Otomatik ses" bölümü ilk yüklemede açılır.
- Belgelendirme: yeni "Teknik gereksinimler ve sınırlar" bölümü.

### 11.10.2026 — 11 Ekim 2026
- Erişilebilirlik: h1 başlığı (logo yazısı), yükleme alanı/çalışma alanı çevresinde ana alan (main); 1280 ve 360 px'te ihlalsiz axe denetimi.
- Katı bir Content-Security-Policy eklendi (karma değerli betik; ağ bağlantısı yok, yalnızca blob:/data:).

## Lisans

Uygulamanın kodu ve yapısı için MIT — `LICENSE` dosyasına bakın. Dosyaya dahil edilen üçüncü taraf kitaplıkları kendi lisanslarını korur. `esantion-muzica-voce.wav` örnek dosyası bu bağışın parçası değildir; haklar ayrı bir beyana kadar saklı kalır.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf.

## Denetim

2026-10-10 (2. tur, 2026-10-11: slogan ve .wav örneği yalnızca belgelendi, uygulamada değişiklik yok) — kod (ağ çağrısı yok), erişilebilirlik (axe: karşıtlık düzeltildi) ve işleyiş (WAV yükleme, seçimin yalıtılması, sesin yalıtılması) denetlendi.
