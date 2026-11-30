# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.2.3 · **Applikimos o agorutno:** 22 noemvri 2026

**Statusi:** stabilo · **Offline:** sasto

Čhiba e interfaceske: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Čhin jekh zvuko katar jekh glaso, chirurgikanes, ando browseri — jekh spektralo editori ande jekh HTML file.

**O applikacia online:** https://chiuta.github.io/EcoulSpectral/

![Screenshot](screenshot.en.png)

## So si

Ecoul Spectral si jekh editori e spektrogramenge kaj kerel buti lokalo ando browseri. Ladines jekh audio vaj video file, mrekines jekh regiuni vaxt–frekvenca pe spektrograma, pale izolines la vaj našares la. Si les automatikano arakhipe e glasoskero, kirdipe e šumoskero thaj export ando WAV. Pala o manuali andar i applikacia, nai jekh trenirimo model AI: lel o shortu-vaxteskero Fourier transformi (STFT), arakhipe e periodicitateskero (Harmonic Product Spectrum) thaj klasikano spektralo kirdipe; na thol o than e separaciaske glas/instrumentalo ande jekh complexo muzikalo mix.

## Funkcie

- Ladipe prekal drag-and-drop vaj "alos jekh file" (audio vaj video; te o video našti dekodinol, i applikacia sikavel jekh komanda ffmpeg vaš te anes avri o audio).
- Spektrograma thaj o waveform, minimapa vaš sasto file, zoom e rotasa, alosaripe e dragimasa, adjustabila ange, preciza polia `t0`, `t1`, `f0`, `f1`.
- "Izolin i alosarda" / "Našav i alosarda", "Čhin ži ki alosarda", "Fade in/out", "Normalizin", "Invertin".
- Undo/redo (↩ / ↪), loop pe alosarda, lačhipe e playbackoskero (0.5× – 2×), markeri ("+ markeri ando akanutno than").
- "Automatikane eventi", e komponentenca Mid (maškar) / Side (rig), thaj "exportin sa e eventen".
- "Automatikano glaso": "Izolin o glaso" / "Našav o glaso" pe sasto clip, e adjustabilo prago.
- "Šumo andar o fundo": profili andar i alosarda, automatikano (bi glasoskero) vaj andar o buteder cichlo kotor; "Kirdipe e šumoskero (sasto clip)" e adjustabili intensitate. O buton si aktivo sigo pala o ladipe: te na thodan profili, korkoro alol jekh (kotora bi glasoskere, aver o buteder cichlo kotor) thaj sikavel les ando statusi. E sekcie "Automatikano glaso" thaj "Šumo andar o fundo" putren pe o ladipe o dujto.
- Paruvdipe A/B, "▶ rezultati", "↻ ker les nevo sursa", tele-čhivipe WAV.
- Ghidi andre: "Tur ghidimo", "Manuali", "Shortcuts".
- "Probin jekh testosko signali": pe o ekrani o importo, ladel jekh sintetikano signali 8 sekundengo, kerdo ando browseri (jekh harmonikano glaso e formantenca, duj beep-uri 2,4 kHz thaj šumo andar o fundo), te ginaves te probines o alosaripe, "Izolin o glaso" thaj o kirdipe e šumoskero bi peskero file. Pe o ladipe o importo ande jekh sesioni putrel i sekcia "Automatikano glaso".
- Interfacia ande 8 čhiba: RO, EN, FR, IT, ES, PT, DE, HU.

## Ghidi vaš o manuš so xasnil

1. Alos i čhib (RO / EN / FR / IT / ES / PT / DE / HU).
2. Dra o audio/video file pe i pagina vaj thab "alos jekh file".
3. Dra e muiha pe i spektrograma te mrekines jekh regiuni; adjustin lakere ange vaj thov e valori ando t0/t1/f0/f1 thaj thab "Thov i alosarda".
4. Thab "Izolin i alosarda" (ruminas samo i regiuni) vaj "Našav i alosarda" (našavea la). Ašun e "▶ rezultati" thaj paruv e "⇄ A/B".
5. Vaš glaso vaj šumo, putr e sekcie "Automatikano glaso" / "Šumo andar o fundo" thaj alos o profili e šumoskero angle "Kir o šumo cichlo".
6. Te kames te kerdžas editipe pe o rezultati, thab "↻ ker les nevo sursa".
7. Čhiv tele o rezultati e "⤓ čhiv tele WAV".
8. Shortcuts (kana nai ni jekh slider vaj kutia fokusirime): **Space** pele/ačhel, **L** loop pe alosarda, **B** markeri, **U** undo, **R** redo, **← →** primutarel i alosarda (spektrograma fokusirimi), dujto klik džal ko vaxt, **?** putrel o ghidi, **Esc** phandel les.

## Privatnost thaj rjeti

- O kirdipe e audioskero kerdol lokalo; o file na bichhalol pe ni jekh serveri. Na arakhlem ni apeluri `fetch`/XHR vaj avre externe resursi ladime korkoro ando kodi.
- **Lokalo thaipe:** `localStorage`, ključi `ecoulSpectral.settings.v1` (pragi, intensitate e šumoskeri, čhib, lačhipe e playbackoskero). E audio file na si mukhle.
- E linkuri ando footer (Buy Me a Coffee, trade-free.org, chiuta.github.io) putren pe samo pe klik. E tagi Open Graph ando kodi dikhen pe `chiuta.github.io`, bi efekti ando runtime.

## Technikane trebuipe thaj limite

- Jekh moderno browseri e Web Audio (`AudioContext`) thaj canvas; o dekodipe e formatengo trubul katar e kodeci e browserosko.
- O analiza kerel STFT e prozoris 2048 sampleurengo thaj hop 512; e file buter lungo sar 10 minutur kamen konfirmacia angle o ladipe, thaj o kirdipe lengo šaj lel but vaxt thaj but memoria.
- O export si WAV PCM 16-bit, e sample rate e sursako (mono vaj stereo).

## Limite

O slogani "chirurgikano" kerel opisipe e preciziaki e manualo alosaripe pe spektrograma, na jekh perfekto automatikano separipe: o arakhipe e glasoskero si ando harmonikani periodicitate thaj šaj lel avre harmonikane šumo sar glaso, thaj pe jekh complexo muzikalo mix o rezultati šaj te ovel artefakti. O sample `esantion-muzica-voce.wav` ando repository si jekh testosko file, na linkuime andar i applikacia. O provenienca thaj e dreptura pe ada sample na si dokumentime ando repository (na linkuime andar i applikacia; te konfirminel o autori vaj te našavel pe). O slogani "chirurgikano" (andar i meta descriptia, Open Graph thaj tagline) arakhlo sar peskero vorbipe e autoreskoro; lesko sikavipe si o opra, thaj o editori na dol garancia vaš perfekto separipe e glasoskero andar jekh complexo mix.

## Lokalo / offline kerdipe

Čhiv tele o `index.html` thaj putr les ande jekh browseri; na trubul internet. O dekodipe e formatengo trubul katar e kodeci e browserosko.

## Formati thaj operacie (andar o aktualo kodi)

- **Input:** sa audio vaj video file so o browseri šaj te dekodinel (`decodeAudioData`; typikano WAV, MP3, AAC/M4A, OGG/Opus, FLAC thaj o audio trak andar MP4/WebM, pala e kodeci e browserosko). Te o dekodipe naštisarel, i applikacia sikavel jekh komanda ffmpeg. Opre 10 minutur puchel konfirmacia. Sa e kanali (mono/stereo) si arakhle.
- **Analiza:** STFT, Hann prozoris 2048 samples, hop 512.
- **Filtrisaripe/maskingo:** "Izolin i alosarda" / "Našav i alosarda" (jekh dikhtano vaxt–frekvenca e adjustabile angenca, resintezi prekal ISTFT e overlap-add).
- **Spektralo pensula:** ži ki 80 slabime regiuni (ži ki −40 dB, mekho ang, undo/redo bi limita). I pensula **slabil**. Katar 2.1.0 si la vi **spektralo farba**: dol sintetikano zvuko (ton = jekh sinusoida pe bin, vaj šumo ando banda) andre ande alosardi dikhtano pe jekh alosardo RMS nivelo, limitime ko −12 dBFS, kerdo prekal o ista pas STFT/ISTFT. Dol nevo zvuko; na ladel palpale i informacia našardi. Vi nevo: **segmenti** (etiketirime intervali vaxteskere: play, WAV, export CSV/JSON) thaj **paruvdipe e duje angažimasengo** (spektri e lungone vaxteskoro averaj ande 1/3-oktavakere banda, dBFS bi kalibrisaripe, tabela/grafiko/CSV, A/B play). E nevo teksti si ginime ando RO thaj EN; e vertimata FR/IT/ES/PT/DE/HU si masinakere vertimata, na validime katar nativne vorbitori.
- **Automatikano glaso:** harmonikano arakhipe (Harmonic Product Spectrum, 70–400 Hz) e izolisaripe/našavipe pe sasto clip.
- **Šumo andar o fundo:** spektralo kirdipe, profili andar i alosarda / automatikano (bi glaso) / o buteder cichlo kotor; opcionalno "sasto našavipe".
- **Automatikane eventi** e komponentenca Mid/Side thaj export e sa eventengo; **bazikano editipe:** fade in/out, čhinipe ži ki alosarda, normalizisaripe, reverse, lačhipe 0.5×–2×, markeri, loop, paruvdipe A/B.
- **Output:** WAV PCM, 16- vaj 24-bit, ko sample rate e sursako. Na exportinel MP3/FLAC.

## Screenshots

O repository si e screenshot e startoskere ekraniskoro. Screenshots e butjakere than (alosarda, glaso, šumo): te thol o autori.

## Istoria / Changelog
- **2.1.0 — 2026-10-27:** spektralo farba, segmenti e export CSV/JSON/WAV, paruvdipe e duje angažimasengo (detalji: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** o opisipe (meta, Open Graph, manifest, `app.json`) thaj o README (8 čhiba) akana phenen konkretnes savo formati thaj operacie si ando applikacia, pala o kodi; nota "Screenshots: te thol o autori"; rindi Statusi/Offline; CHANGELOG.md (angluno: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: zonie e atingipeskere thaj minimalo bariipe e teksteskoro.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 e 600.000 iteracie, protekcia e clickjackingoske.

### 1.2.1 — 2026-10-22

nevi opcia **24-bit WAV** vaš o rezultati thaj e clip e eventengere (checkbox paše o buton e tele-čhivipeskero); i konfirmacia vaš e fialo lungo file si jekh dialogo andre ando than e blokimasko `confirm()`. lačharipe vaš mobilo thaj accessibilitate: tekst opre 12 px thaj zonie e atingipeskere opre 24 px.

### 1.1.0 — 2026-10-14
- Backup thaj etiketisaripe e datengo (fff-kit).

### 1.0.0 — 12 oktombri 2026
- I versia thaj o data e applikimoskero o agorutno sikavol ando applikacia (footer).

### 11.10.2026 (o trito applikimos) — 11 oktombri 2026
- Lačharde: e butonia e kirdipeske e šumoskere našti thaj te thaben bi extra kadri (i sekcia sas phandli, thaj "Kir o šumo cichlo" ačhilo disabled ži kana thovelas profili). Akana i sekcia putrel pe o ladipe o importo, o buton si aktivo, thaj o profili so naj korkoro rezolvil (o mesaji ando statusi, vertimo ando 7 čhiba, phenel kadava).

### 11.10.2026 (o dujto applikimos) — 11 oktombri 2026
- Importo ekrani: o buton "Probin jekh testosko signali" (sintetikano signali kerdo lokalo; teksti ande sa e 7 čhiba). I sekcia "Automatikano glaso" putrel pe o importo ladipe.
- Dokumentacia: nevi sekcia "Technikane trebuipe thaj limite".

### 11.10.2026 — 11 oktombri 2026
- Accessibilitate: titlo h1 (wordmark), e butjakeri zona (main) rodo e ladipeskere zona/e butjakere than; axe kontrola bi violacie ko 1280 thaj 360 px.
- Thodo jekh rigido Content-Security-Policy (script e hash; bi rjetake konekcie, samo blob:/data:).

## Licenca

MIT vaš o kodi thaj i struktura e applikacijaki — dikh o file `LICENSE`. Sa e librarie e trito rigaskere, so si andre ando file, arakhen peskere licenci. O sample file `esantion-muzica-voce.wav` na si kotor andar adava dedikuipe; e dreptura pe leste ačhen rezervime ži ki jekh avri deklaracia.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakti: alexio@trom.tf.

## Audit

2026-10-10 (rundi 2, 2026-10-11: slogani thaj sample .wav samo dokumentime, bi paruvimata ando applikacia) — dikhlo o kodi (bi apeluri rjetake), accessibilitate (axe: kontrasti lačhardo) thaj o funkcionipe (ladipe WAV, izolisaripe e alosardako, izolisaripe e glasoskero).
