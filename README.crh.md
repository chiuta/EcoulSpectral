# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** qararlı · **Oflayn:** tam

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Sesni avazdan cerrahiy aniqlıqta, doğrudan brauzerde ayırıñız — bir tek HTML dosyasında spektral redaktor.

**Canlı ilave:** https://chiuta.github.io/EcoulSpectral/

![Ekran körüntisi](screenshot.en.png)

## Bu nedir

Ecoul Spectral — brauzerde yerli olaraq çalışqan spektrogramma redaktoridir. Audio yahut video dosyasını yükleysiñiz, spektrogrammada zaman–çoqluq bölgesini işaretleysiñiz, soñra onı ayırasıñız yahut çıqarasıñız. İçinde avazını özü tanıyuv, şav azaltuv ve WAV eksport etüv bar. İlavedeki qollanmağa köre, o oqutılğan yapay zekâ modeli degil: qısqa vaqıtlı Furye çevirmesi (STFT), periodiklikni tapuv (Harmonic Product Spectrum) ve klassik spektral çıqarmanı qullana; mürekkep musiqi karışımında avaz/enstrumental ayırmanıñ yerini tutmay.

## Imkânlar

- Sürükle-bırağ yahut "dosya sayla" ile yükleme (audio yahut video; video çözülmese, ilave audionı çıqarmaq içün bir ffmpeg komandasını köstere).
- Spektrogramma ve dalğa körüntisi, bütün dosya içün mini xarita, çarqnen yaqınlaştıruv, sürüklep saylav, ayarlanıp olğan kenarlar, aniq `t0`, `t1`, `f0`, `f1` alanları.
- "Saylanğanı ayır" / "Saylanğanı çıqar", "Saylanğanğa qadar kes", "Yavaş açılma/sönme", "Normallaştır", "Çevir".
- Keri alma/tekrarlama (↩ / ↪), saylanğanda tekrarlav, çalma sürʼati (0.5× – 2×), işaretler ("+ cari yerde işaret").
- "Özü olğan hadiseler", Mid (merkez) / Side (yan) komponentlerinen ve "bütün hadiselerni eksport et".
- "Özü avaz": bütün parçada "Avazını ayır" / "Avazını çıqar", ayarlanıp olğan eşik ile.
- "Fon şavı": saylanğandan profil, avtomatik (avazsız) yahut eñ sakin parçadan; "Şavnı azalt (bütün parça)" ayarlanıp olğan şiddetnen. Düyme yüklegennen soñ derhal faal; eger profil berilmegen olsa, o özü birini saylay (avazsız parçalar, aksi halde eñ sakin parça) ve onı vaziyette köstere. "Özü avaz" ve "Fon şavı" bölümleri ilk yüklemede açıla.
- A/B qıyaslav, "▶ netice", "↻ yañı menba olaraq qullan", WAV indirüv.
- İçki rehber: "Rehberli tur", "Qollanma", "Qısqa yollar".
- "Sınav sinyalini sına": başlanğıç ekranında brauzerde yaratılğan 8 s sünʼiy sinyalnı yükley (formantlı armonik avaz, ekide 2,4 kHz bip ve fon şavı); beləlikle öz dosyañızsız saylavnı, "Avazını ayır"nı ve şav azaltuvnı sınap körmek mümkün. Oturımda ilk yüklemede "Özü avaz" bölümi açıla.
- 8 tilde interfeys: RO, EN, FR, IT, ES, PT, DE, HU.

## Qullanıcı rehberi

1. Tilni saylañız (RO / EN / FR / IT / ES / PT / DE / HU).
2. Audio/video dosyasını saifege sürükleñiz yahut "dosya sayla" tuşuna basıñız.
3. Bölgeni işaretlemek içün spektrogrammada sıçannen sürükleñiz; kenarlarını ayarlañız yahut t0/t1/f0/f1 alanlarına qıymetlerni yazıñız ve "Saylavnı belle" tuşuna basıñız.
4. "Saylanğanı ayır" (yalıñız bölge qala) yahut "Saylanğanı çıqar" (o siline) tuşuna basıñız. "▶ netice" ile dinleñiz ve "⇄ A/B" ile qıyaslañız.
5. Avaz yahut şav içün "Özü avaz" / "Fon şavı" bölümlerini açıñız ve "Şavnı azalt"tan evel şav profilini saylañız.
6. Netice üzerinde redaktelemege devam etmek isseñiz, "↻ yañı menba olaraq qullan" tuşuna basıñız.
7. Neticeni "⤓ WAV indir" ile indiriñiz.
8. Qısqa yollar (hiç bir sürgü yahut qutu fokusta olmağanda): **Space** çala/toqtata, **L** saylanğanda tekrarlav, **B** işaret, **U** keri al, **R** tekrarla, **← →** saylanğanı kötere (spektrogramma fokusta), çift basuv ânğa atlay, **?** rehberni açar, **Esc** onı qapatır.

## Mahremiyet ve ağ

- Audio qayta işlenüvi yerli olaraq yapıla; dosya hiç bir serverge yüklenmey. Kodda `fetch`/XHR çağırışlarını yahut avtomatik yüklenilgen taşqı resurslarını tapmadım.
- **Yerli saqlav:** `localStorage`, açar `ecoulSpectral.settings.v1` (eşikler, şav şiddeti, til, çalma sürʼati). Audio dosyaları saqlanmay.
- Aşağı kısımdaki bağlantılar (Buy Me a Coffee, trade-free.org, chiuta.github.io) yalıñız basılğanda açıla. Koddaki Open Graph teglerı `chiuta.github.io` adresine işaret ete, çalışma vaqtında tesiri yoq.

## Tehnik talaplar ve çeklemeler

- Web Audio (`AudioContext`) ve canvas destekleygen zamanavıy brauzer; formatlarnıñ çözülüvi brauzerniñ kodeklerine bağlı.
- Tahlil 2048 örnekli pencere ve 512 adımlı STFT qullana; 10 daqiqadan uzun dosyalar yüklenmezden evel tasdıq talap ete, olarnı işlemek uzun vaqıt alıp, çoq bellek qullanabile.
- Eksport — 16 bitlik PCM WAV, menbanıñ örnekleme çıqlığında (mono yahut stereo).

## Çeklemeler

"Cerrahiy" şiarı spektrogrammada qolnen saylavnıñ aniqlığını añlata, mükemmel avtomatik ayırmanı degil: avaz tapuv armonik periodiklikke dayana ve başqa armonik sesler avaznen qarıştırıla bilir, mürekkep musiqi karışımında netice artefaktlar ihtiva etebile. Repozitoriydaki `esantion-muzica-voce.wav` örnegi — sına dosyası, ilavede bağlanmağan. Bu örnekniñ menşesi ve haqları repozitoriyde belgilenmegen (ilavede bağlanmağan; müellif tarafından tasdıqlanmalı yahut çıqarılmalı). "Cerrahiy" şiarı (meta tasviri, Open Graph ve tagline'den) müellifniñ ifadesi olaraq qaldırıla; onıñ manası yuqarıda aytılğan, redaktor bir avaznı mürekkep karışımdan mükemmel ayırmanı kafilet etmey.

## Yerli / oflayn çalıştırma

`index.html` dosyasını indiriñiz ve brauzerde açıñız; internet talap etmey. Formatlarnıñ çözülüvi brauzerniñ kodeklerine bağlı.

## Formatlar ve operatsiyalar (hakiqiy koddan)

- **Kirdi:** brauzer çözip olğan er bir audio yahut video dosyası (`decodeAudioData`; tipik olaraq WAV, MP3, AAC/M4A, OGG/Opus, FLAC ve MP4/WebM'niñ audio izi, brauzerniñ kodeklerine köre). Çözüv muvafaqiyetsiz olsa, ilave bir ffmpeg komandasını köstere. 10 daqiqadan çoq olsa, tasdıq soray. Bütün kanallar (mono/stereo) saqlana.
- **Tahlil:** STFT, 2048 örnekli Hann penceresi, adım 512.
- **Süzgüç/maskalav:** “Saylanğanı ayır” / “Saylanğanı çıqar” (kenarları ayarlanıp olğan zaman–çoqluq törtburçlığı, ISTFT ile overlap-add usulında resintez).
- **Spektral fırça:** 80 ge qadar zayıflatılğan saha (−40 dB'ge qadar, yumuşaq kenar, çeksiz keri alma/tekrarlama). Fırça **zayıflata**. 2.1.0 sürümünden berli onıñ **spektral boyası** da bar: saylanğan törtburçlıq içine saylanğan RMS seviyesinde (−12 dBFS ile çeklengen) sünʼiy ses ekley (ton = er bin içün bir sinusoida, yahut bant çekli şav), aynı STFT/ISTFT keçişi ile işlenip. O yañı ses ekley; yoğalğan malümatnı tiklemey. Yañılıq olaraq: **segmentler** (etiketli vaqıt aralıqları: çalma, WAV, CSV/JSON eksport) ve **eki yazınıñ qıyaslavı** (1/3-oktava bantlarında uzun vaqıtlı ortaça spektr, kalibrlenmegen dBFS, cedvel/grafik/CSV, A/B çalma). Yañı metinler RO ve EN tillerinde yazıldı; FR/IT/ES/PT/DE/HU tercimeleri maşina tercimeleridir, ana tilli bilgiçler tarafından tasdıqlanmağan.
- **Özü avaz:** armonik tapuv (Harmonic Product Spectrum, 70–400 Hz), bütün parçada ayırma/çıqarma ile.
- **Fon şavı:** spektral çıqarma, profil saylanğandan / avtomatik (avazsız) / eñ sakin parçadan; ihtiyariy “tam çıqarma”.
- Mid/Side komponentli **özü hadiseler** ve bütün hadiselerniñ eksporti; **esas redakteleme:** yavaş açılma/sönme, saylanğanğa qadar kesüv, normallaştıruv, çevirüv, sürʼat 0.5×–2×, işaretler, tekrarlav, A/B qıyaslav.
- **Çıqtı:** PCM WAV, 16 yahut 24 bit, menbanıñ örnekleme çıqlığında. MP3/FLAC eksport etmey.

## Ekran körüntileri

Repozitoriyde başlanğıç ekranınıñ körüntisi bar. Çalışma sahasınıñ (saylav, avaz, şav) körüntileri: müellif tarafından ilave etilecek.

## Tarih / Değişiklikler jurnalı
- **2.1.0 — 2026-10-27:** spektral boya, CSV/JSON/WAV eksportlı segmentler, eki yazınıñ qıyaslavı (tafsilât: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** tasvir (meta, Open Graph, manifest, `app.json`) ve README (8 tilde) endi kodqa dayanaraq ilavede qaysı format ve operatsiyalar barlığını anıq köstere; “Ekran körüntileri: müellif tarafından ilave etilecek” qaydı; Vaziyet/Oflayn satırları; CHANGELOG.md (evelki: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: tuşuv maydanları ve eñ kiçik metin ölçüsi.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: 600 000 iterasiyalı PBKDF2, clickjacking'ge qarşı qorçalav.

### 1.2.1 — 2026-10-22

netice ve hadise parçaları içün yañı **24 bitlik WAV** secimi (indirüv tuşunıñ yanında işaretleme qutusı); pek uzun dosyalar içün tasdıq — bloklayıcı `confirm()` yerine saf içindeki diyalog. mobil ve erişilebilirlik cilâsı: metin eñ az 12 px ve tuşuv maydanları eñ az 24 px.

### 1.1.0 — 2026-10-14
- Yedek nusha ve malümatnı etiketlev (fff-kit).

### 1.0.0 — 12 Oktyabr 2026
- Sürüm ve soñki yañartma tarihı ilavede kösterile (aşağı kısım).

### 11.10.2026 (üçünci yañartma) — 11 Oktyabr 2026
- Düzetildi: şav azaltuv tuşlarına ekstra adımsız basmaq mümkün degil edi (bölüm qapalı edi, ve “Şavnı azalt” profil berilmegenge qadar faal degil edi). Endi bölüm ilk yüklemede açıla, tuşuv faal, ve yoq profil özü çözüle (vaziyet haberi, 7 tilge tercime etilgen, bunı bildire).

### 11.10.2026 (ekinci yañartma) — 11 Oktyabr 2026
- Başlanğıç ekran: “Sınav sinyalini sına” tuşu (yerli yaratılğan sünʼiy sinyal; metinler bütün 7 tilde). “Özü avaz” bölümi ilk yüklemede açıla.
- Hüccetleme: yañı “Tehnik talaplar ve çeklemeler” bölümi.

### 11.10.2026 — 11 Oktyabr 2026
- Erişilebilirlik: h1 başlığı (wordmark), yükleme sahası/çalışma sahası etrafında esas saha (main); 1280 ve 360 px'te ihlâlsiz axe teşkerüvi.
- Qatı Content-Security-Policy ilâve etildi (hash'li script; ağ bağlantıları yoq, yalıñız blob:/data:).

## Lisenziya

İlavenıñ kodı ve yapısı içün MIT — `LICENSE` dosyasına bakıñız. Dosyağa kirgizilgen üçünci taraf kitaphaneleri öz lisenziyalarını saqlay. `esantion-muzica-voce.wav` örnek dosyası bu bağışnıñ parçası degil; onıñ üzerindeki haqlar ayrı beyanat çıqqanğa qadar saqlana.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf.

## Denetleme

2026-10-10 (2-nci devre, 2026-10-11: şiar ve .wav örnegi yalıñız hüccetlendi, ilavede değişiklik yoq) — kod teşkerildi (ağ çağırışları yoq), erişilebilirlik (axe: kontrast düzetildi) ve çalışuv (WAV yüklev, saylavnı ayırma, avazını ayırma).
