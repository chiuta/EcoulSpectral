# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.2.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis · **Sine retiaculo:** plene

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Sonum a voce separa, chirurgice, in ipso navigatro — editor spectralis in uno fasciculo HTML.

**Applicatio viva:** https://chiuta.github.io/EcoulSpectral/

![Imago tabulae](screenshot.en.png)

## Quid sit

Ecoul Spectral est editor spectrogrammatis qui localiter in navigatro operatur. Fasciculum audio vel video imponis, in spectrogrammate regionem temporis et frequentiae notas, deinde eam seiungis vel removes. Includit detectionem vocis automaticam, minutionem strepitus et exportationem WAV. Secundum manuale in applicatione, non est exemplar AI eruditum: utitur transformatione Fourier brevis temporis (STFT), detectione periodicitatis (Harmonic Product Spectrum) et subtractione spectrali classica; separationem vocis/instrumentorum in mixtura musica complexa non substituit.

## Facultates

- Impositio trahendo et demittendo vel per "elige fasciculum" (audio vel video; si video decodi non potest, applicatio mandatum ffmpeg ad audio extrahendum ostendit).
- Spectrogramma et forma undae, minimappa totius fasciculi, zoom rotula, selectio trahendo, margines adaptabiles, campi praecisi `t0`, `t1`, `f0`, `f1`.
- "Seiunge selectionem" / "Remove selectionem", "Praecide ad selectionem", "Fade in/out", "Normaliza", "Inverte".
- Retractatio/redintegratio (↩ / ↪), iteratio in selectione, celeritas reproductionis (0.5× – 2×), signa ("+ signum in positione praesenti").
- "Eventus automatici", cum componentibus Mid (centrali) / Side (laterali) et "exporta omnes eventus".
- "Vox automatica": "Seiunge vocem" / "Remove vocem" in toto clipo, cum limine adaptabili.
- "Strepitus fundi": profilum ex selectione, automaticum (sine voce) vel ex parte quietissima; "Minue strepitum (totum clipum)" cum intensitate adaptabili. Bottona statim post impositionem activa est: si profilum non constituisti, automatice unum eligit (partes sine voce, alioquin partem quietissimam) et in statu ostendit. Sectiones "Vox automatica" et "Strepitus fundi" in prima impositione aperiuntur.
- Comparatio A/B, "▶ eventus", "↻ utere ut fontem novum", download WAV.
- Ductor incorporatus: "Itinerarium ductum", "Manuale", "Compendia".
- "Tenta signum probationis": in prima scaena signum syntheticum octo secundorum in navigatro generatum imponit (vox harmonica cum formantibus, duo sibili 2.4 kHz et strepitus fundi), ut selectionem, "Seiunge vocem" et minutionem strepitus sine fasciculo proprio temptare possis. In prima impositione sessionis sectio "Vox automatica" aperitur.
- Interfacies in 8 linguis: RO, EN, FR, IT, ES, PT, DE, HU.

## Instructiones usus

1. Linguam elige (RO / EN / FR / IT / ES / PT / DE / HU).
2. Fasciculum audio/video in paginam trahe vel preme "elige fasciculum".
3. Mure in spectrogrammate trahe ut regionem notes; margines eius adapta vel valores in t0/t1/f0/f1 scribe et preme "Constitue selectionem".
4. Preme "Seiunge selectionem" (solam regionem servas) vel "Remove selectionem" (eam delet). Audi per "▶ eventus" et compara per "⇄ A/B".
5. Pro voce vel strepitu, sectiones "Vox automatica" / "Strepitus fundi" aperi et profilum strepitus elige ante "Minue strepitum".
6. Si in eventu pergere editare vis, preme "↻ utere ut fontem novum".
7. Eventum deprome per "⤓ download WAV".
8. Compendia (cum nullus slider vel cella focum habet): **Spatium** reproducit/sistit, **L** iteratio in selectione, **B** signum, **U** retractatio, **R** redintegratio, **← →** selectionem movent (spectrogramma cum foco), duplex clic ad momentum salit, **?** ductorem aperit, **Esc** claudit.

## Secretum et retiaculum

- Processus audio localiter fit; fasciculus ad nullum servitorem non oneratur. In codice nullas vocationes `fetch`/XHR neque res externas automatice impositas inveni.
- **Repositio localis:** `localStorage`, clavis `ecoulSpectral.settings.v1` (limites, intensitas strepitus, lingua, celeritas reproductionis). Fasciculi audio non servantur.
- Nexus in pede paginae (Buy Me a Coffee, trade-free.org, chiuta.github.io) solum clic aperiuntur. Notae Open Graph in codice ad `chiuta.github.io` ducunt, sine effectu in tempore operationis.

## Requisita technica et fines

- Navigator modernus cum Web Audio (`AudioContext`) et canvas; decodatio formatorum a codecs navigatri pendet.
- Analysis utilitur STFT cum fenestra 2048 exemplorum et gradu 512; fasciculi decem minutis longiores confirmationem ante impositionem requirunt, et eorum processus diu durare et multum memoriae usurpare potest.
- Exportatio est WAV PCM 16-bit, ad frequentiam exemplorum fontis (mono vel stereo).

## Limitationes

Slogan "chirurgice" praecisionem selectionis manualis in spectrogrammate describit, non separationem automaticam perfectam: detectio vocis in periodicitate harmonica fundatur et alios sonos harmonicos cum voce confundere potest, et in mixtura musica complexa eventus artefacta continere potest. Exemplum `esantion-muzica-voce.wav` in repositorio fasciculus probationis est, ab applicatione non nexus. Origo et iura huius exempli in repositorio non documentantur (ab applicatione non nexus; ab auctore confirmanda vel removenda). Slogan "chirurgice" (ex meta descriptione, Open Graph et tagline) ut expressio auctoris servatur; eius significatio est quae supra dicta est, et editor perfectam separationem vocis a mixtura complexa non spondet.

## Operatio localis / sine retiaculo

Deprome `index.html` et in navigatro aperi; interrete non eget. Decodatio formatorum a codecs navigatri pendet.

## Formata et operationes (ex codice vero)

- **Ingressus:** quilibet fasciculus audio vel video quem navigator decodare potest (`decodeAudioData`; typice WAV, MP3, AAC/M4A, OGG/Opus, FLAC et semita audio MP4/WebM, secundum codecs navigatri). Si decodatio deficit, applicatio mandatum ffmpeg ostendit. Supra 10 minuta confirmationem petit. Omnes canales (mono/stereo) servantur.
- **Analysis:** STFT, fenestra Hann 2048 exemplorum, gradus 512.
- **Filtratio/obtectio:** “Seiunge selectionem” / “Remove selectionem” (rectangulum temporis et frequentiae cum marginibus adaptabilibus, resynthesis per ISTFT cum overlap-add).
- **Penicillus spectralis:** usque ad 80 areas attenuatas (usque ad −40 dB, margo mollis, retractatio/redintegratio sine limite). Penicillus **attenuat**. Ab 2.1.0 habet etiam **pigmentum spectrale**: sonum syntheticum addit (tonus = una sinusoida per bin, vel strepitus banda limitatus) intra rectangulum selectum ad gradum RMS electum, ad −12 dBFS limitatum, per eundem transitum STFT/ISTFT redditum. Sonum novum addit; informationem amissam non recuperat. Etiam nova: **segmenta** (intervalla temporis nominata: reproductio, WAV, exportatio CSV/JSON) et **comparatio duarum recordationum** (spectrum medium longi temporis in bandis 1/3-octavae, dBFS non calibratus, tabula/diagramma/CSV, reproductio A/B). Novi textus in RO et EN scripti sunt; translationes FR/IT/ES/PT/DE/HU translationes machinales sunt, a locutoribus nativis non validatae.
- **Vox automatica:** detectio harmonica (Harmonic Product Spectrum, 70–400 Hz) cum seiunctione/remotione in toto clipo.
- **Strepitus fundi:** subtractio spectralis, profilum ex selectione / automaticum (sine voce) / tractu quietissimo; “remotio completa” optionalis.
- **Eventus automatici** cum componentibus Mid/Side et exportatio omnium eventuum; **editio fundamentalis:** fade in/out, praecide ad selectionem, normaliza, inverte, celeritas 0.5×–2×, signa, iteratio, comparatio A/B.
- **Exitus:** WAV PCM, 16- vel 24-bit, ad frequentiam exemplorum fontis. MP3/FLAC non exportat.

## Imagines tabulae

Repositorium imaginem tabulae scaenae initialis continet. Imagines tabulae spatii operis (selectio, vox, strepitus): ab auctore addendae.

## Historia / Acta mutationum
- **2.1.0 — 2026-10-27:** pigmentum spectrale, segmenta cum exportatione CSV/JSON/WAV, comparatio duarum recordationum (singula: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** descriptio (meta, Open Graph, manifestum, `app.json`) et README (8 linguae) nunc concrete declarant quae formata et operationes applicatio habeat, ex codice; nota “Imagines tabulae: ab auctore addendae”; lineae Status/Sine retiaculo; CHANGELOG.md (antea: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: scopi tactus et magnitudo textus minima.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, protectio contra clickjacking.

### 1.2.1 — 2026-10-22

nova optio **WAV 24-bit** pro eventu et clipis eventuum (cella iuxta bottonam downloadi); confirmatio pro fasciculis longissimis est dialogus in linea loco `confirm()` impedientis. perfectio pro mobilibus et accessibilitate: textus saltem 12 px et scopi tactus saltem 24 px.

### 1.1.0 — 2026-10-14
- Salvamentum et etiquetatio datorum (fff-kit).

### 1.0.0 — 12 Octobris 2026
- Versio et dies ultimae renovationis in applicatione ostenduntur (pes paginae).

### 11.10.2026 (tertia renovatio) — 11 Octobris 2026
- Correctum: bottonae minutionis strepitus sine gradibus additis premi non poterant (sectio clausa erat, et "Minue strepitum" inactiva manebat donec profilum constitueretur). Nunc sectio in prima impositione aperitur, bottona activa est, et profilum deficiens automatice solvitur (nuntius status, in 7 linguas translatus, id dicit).

### 11.10.2026 (secunda renovatio) — 11 Octobris 2026
- Scaena initialis: bottona "Tenta signum probationis" (signum syntheticum localiter generatum; textus in omnibus 7 linguis). Sectio "Vox automatica" in prima impositione aperitur.
- Documentatio: nova sectio "Requisita technica et fines".

### 11.10.2026 — 11 Octobris 2026
- Accessibilitas: titulus h1 (wordmark), area principalis (main) circa aream impositionis/spatium operis; probatio axe sine violationibus ad 1280 et 360 px.
- Addita Content-Security-Policy stricta (scriptum cum hash; nullae nexus retiaculi, solum blob:/data:).

## Licentia

MIT pro codice et structura applicationis — vide fasciculum `LICENSE`. Quaelibet bibliothecae tertiarum partium in fasciculo inclusae suas licentias servant. Fasciculus exempli `esantion-muzica-voce.wav` huic dedicationi non pertinet; iura in eum reservata manent usque ad declarationem separatam.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf.

## Recognitio

2026-10-10 (secunda series, 2026-10-11: slogan et exemplum .wav solum documentata, nullae mutationes in applicatione) — codex inspectus (nullae vocationes retiaculi), accessibilitas (axe: contrastus correctus) et operatio (impositio WAV, seiunctio selectionis, seiunctio vocis).
