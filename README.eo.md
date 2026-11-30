# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senkonekte:** tute

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Apartigu sonon disde voĉo, kirurge, rekte en la retumilo — spektra redaktilo en unu HTML-dosiero.

**Vivanta aplikaĵo:** https://chiuta.github.io/EcoulSpectral/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Ecoul Spectral estas spektrogram-redaktilo, kiu funkcias loke en la retumilo. Vi ŝargas aŭdio- aŭ videodosieron, markas tempo–frekvencan regionon sur la spektrogramo, kaj poste izolas aŭ forigas ĝin. Ĝi inkluzivas aŭtomatan voĉdetekton, brureduktadon kaj WAV-eksporton. Laŭ la manlibro en la aplikaĵo, ĝi ne estas trejnita AI-modelo: ĝi uzas la mallongdaŭran Fourier-transformon (STFT), periodecan detekton (Harmonic Product Spectrum) kaj klasikan spektran subtrahon; ĝi ne anstataŭas apartigon de voĉo/instrumentaĵo en kompleksa muzika miksaĵo.

## Funkcioj

- Ŝargado per ŝovo-kaj-faligo aŭ "elekti dosieron" (aŭdio aŭ video; se la video ne povas esti malkodita, la aplikaĵo montras ffmpeg-komandon por eltiri la sonon).
- Spektrogramo kaj ondoformo, minimapo por la tuta dosiero, zomo per la rado, elekto per ŝovado, alĝustigeblaj randoj, precizaj kampoj `t0`, `t1`, `f0`, `f1`.
- "Izoli elekton" / "Forigi elekton", "Tondi al elekto", "Laŭgrada ekaperigo/formalaperigo", "Normaligi", "Inversigi".
- Malfari/refari (↩ / ↪), ciklo sur la elekto, ludrapideco (0.5× – 2×), markoj ("+ marko ĉe la nuna pozicio").
- "Aŭtomataj eventoj", kun komponantoj Mid (centra) / Side (flanka) kaj "eksporti ĉiujn eventojn".
- "Aŭtomata voĉo": "Izoli voĉon" / "Forigi voĉon" sur la tuta klipo, kun alĝustigebla sojlo.
- "Fona bruo": profilo el la elekto, aŭtomata (sen voĉo) aŭ el la plej trankvila parto; "Redukti bruon (tuta klipo)" kun alĝustigebla intenseco. La butono estas aktiva tuj post la ŝargado: se vi ne difinis profilon, ĝi aŭtomate elektas unu (partoj sen voĉo, alie la plej trankvila parto) kaj montras ĝin en la stato. La sekcioj "Aŭtomata voĉo" kaj "Fona bruo" malfermiĝas ĉe la unua ŝargado.
- A/B-komparo, "▶ rezulto", "↻ uzi kiel novan fonton", elŝuto de WAV.
- Enkonstruita gvidilo: "Gvidita vizito", "Manlibro", "Fulmklavoj".
- "Provi testan signalon": sur la komenca ekrano ĝi ŝargas 8 s longan sintezan signalon generitan en la retumilo (harmonia voĉo kun formantoj, du 2.4 kHz-pepoj kaj fona bruo), por ke vi povu provi la elekton, "Izoli voĉon" kaj brureduktadon sen propra dosiero. Ĉe la unua ŝargado en sesio la sekcio "Aŭtomata voĉo" malfermiĝas.
- Interfaco en 8 lingvoj: RO, EN, FR, IT, ES, PT, DE, HU.

## Uzgvidilo

1. Elektu la lingvon (RO / EN / FR / IT / ES / PT / DE / HU).
2. Ŝovu la aŭdio-/videodosieron sur la paĝon aŭ premu "elekti dosieron".
3. Ŝovu per la muso sur la spektrogramo por marki regionon; alĝustigu ĝiajn randojn aŭ tajpu la valorojn en t0/t1/f0/f1 kaj premu "Difini elekton".
4. Premu "Izoli elekton" (vi konservas nur la regionon) aŭ "Forigi elekton" (vi forigas ĝin). Aŭskultu per "▶ rezulto" kaj komparu per "⇄ A/B".
5. Por voĉo aŭ bruo, malfermu la sekciojn "Aŭtomata voĉo" / "Fona bruo" kaj elektu la brusprofilon antaŭ "Redukti bruon".
6. Se vi volas daŭre redakti la rezulton, premu "↻ uzi kiel novan fonton".
7. Elŝutu la rezulton per "⤓ elŝuti WAV".
8. Fulmklavoj (kiam neniu ŝovilo aŭ skatolo havas fokuson): **Spacoklavo** ludas/haltigas, **L** ciklo sur la elekto, **B** marko, **U** malfari, **R** refari, **← →** movas la elekton (spektrogramo kun fokuso), duobla klako saltas al la momento, **?** malfermas la gvidilon, **Esc** fermas ĝin.

## Privateco kaj reto

- La aŭdioprilaborado okazas loke; la dosiero ne estas alŝutata al iu ajn servilo. Mi ne trovis vokojn `fetch`/XHR nek aŭtomate ŝargatajn eksterajn rimedojn en la kodo.
- **Loka stokado:** `localStorage`, ŝlosilo `ecoulSpectral.settings.v1` (sojloj, brua intenseco, lingvo, ludrapideco). Aŭdiodosieroj ne estas konservataj.
- La ligiloj en la piedlinio (Buy Me a Coffee, trade-free.org, chiuta.github.io) malfermiĝas nur per klako. La Open Graph-etikedoj en la kodo montras al `chiuta.github.io`, sen efiko dum funkciado.

## Teknikaj postuloj kaj limoj

- Moderna retumilo kun Web Audio (`AudioContext`) kaj canvas; la malkodado de formatoj dependas de la kodekoj de la retumilo.
- La analizo uzas STFT kun fenestro de 2048 specimenoj kaj paŝo de 512; dosieroj pli longaj ol 10 minutoj postulas konfirmon antaŭ la ŝargado, kaj ilia prilaborado povas daŭri longe kaj uzi multe da memoro.
- La eksporto estas 16-bita PCM-WAV, kun la specimenfrekvenco de la fonto (mono aŭ stereo).

## Limigoj

La slogano "kirurge" priskribas la precizecon de mana elekto sur la spektrogramo, ne perfektan aŭtomatan apartigon: la voĉdetekto baziĝas sur harmonia periodeco kaj povas konfuzi aliajn harmoniajn sonojn kun voĉo, kaj en kompleksa muzika miksaĵo la rezulto povas enhavi artefaktojn. La specimeno `esantion-muzica-voce.wav` en la deponejo estas testa dosiero, ne ligita el la aplikaĵo. La origino kaj la rajtoj pri ĉi tiu specimeno ne estas dokumentitaj en la deponejo (ne ligita el la aplikaĵo; konfirmenda de la aŭtoro aŭ forigenda). La slogano "kirurge" (el la meta-priskribo, Open Graph kaj sloganlinio) estas konservita kiel esprimo de la aŭtoro; ĝia signifo estas la supra, kaj la redaktilo ne garantias perfektan apartigon de voĉo el kompleksa miksaĵo.

## Funkciado loke / senkonekte

Elŝutu `index.html` kaj malfermu ĝin en retumilo; ĝi ne postulas interreton. La malkodado de formatoj dependas de la kodekoj de la retumilo.

## Formatoj kaj operacioj (el la fakta kodo)

- **Enigo:** ajna aŭdio- aŭ videodosiero, kiun la retumilo povas malkodi (`decodeAudioData`; tipe WAV, MP3, AAC/M4A, OGG/Opus, FLAC kaj la sonspuro de MP4/WebM, laŭ la kodekoj de la retumilo). Se la malkodado malsukcesas, la aplikaĵo montras ffmpeg-komandon. Super 10 minutoj ĝi petas konfirmon. Ĉiuj kanaloj (mono/stereo) estas konservataj.
- **Analizo:** STFT, Hann-fenestro de 2048 specimenoj, paŝo 512.
- **Filtrado/maskado:** “Izoli elekton” / “Forigi elekton” (tempo–frekvenca rektangulo kun alĝustigeblaj randoj, resintezo per ISTFT kun overlap-add).
- **Spektra peniko:** ĝis 80 malfortigitaj areoj (ĝis −40 dB, mola rando, senlima malfari/refari). La peniko **malfortigas**. Ekde 2.1.0 ĝi havas ankaŭ **spektran farbon**: ĝi aldonas sintezan sonon (tono = unu sinusoido por ujo, aŭ bendlimigita bruo) ene de la elektita rektangulo je elektita RMS-nivelo, limigita al −12 dBFS, bildigita tra la sama STFT/ISTFT-pasigo. Ĝi aldonas novan sonon; ĝi ne restarigas perditan informon. Ankaŭ novaj: **segmentoj** (etikeditaj tempaj intervaloj: ludi, WAV, CSV/JSON-eksporto) kaj **komparo de du registraĵoj** (longdaŭra averaĝa spektro en 1/3-oktavaj bendoj, nekalibrita dBFS, tabelo/diagramo/CSV, A/B-ludado). Novaj tekstoj estis verkitaj en RO kaj EN; la tradukoj FR/IT/ES/PT/DE/HU estas maŝintradukoj, ne validigitaj de denaskaj parolantoj.
- **Aŭtomata voĉo:** harmonia detekto (Harmonic Product Spectrum, 70–400 Hz) kun izolo/forigo sur la tuta klipo.
- **Fona bruo:** spektra subtraho, profilo el la elekto / aŭtomata (sen voĉo) / plej trankvila parto; laŭvola “kompleta forigo”.
- **Aŭtomataj eventoj** kun komponantoj Mid/Side kaj eksporto de ĉiuj eventoj; **baza redaktado:** laŭgrada ekaperigo/formalaperigo, tondi al elekto, normaligi, inversigi, rapido 0.5×–2×, markoj, ciklo, A/B-komparo.
- **Eligo:** PCM-WAV, 16- aŭ 24-bita, kun la specimenfrekvenco de la fonto. Ĝi ne eksportas MP3/FLAC.

## Ekrankopioj

La deponejo enhavas la ekrankopion de la komenca ekrano. Ekrankopioj de la laborspaco (elekto, voĉo, bruo): aldonendaj de la aŭtoro.

## Historio / Ŝanĝprotokolo
- **2.1.0 — 2026-10-27:** spektra farbo, segmentoj kun CSV/JSON/WAV-eksporto, komparo de du registraĵoj (detaloj: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** la priskribo (meta, Open Graph, manifesto, `app.json`) kaj la README (8 lingvoj) nun konkrete deklaras, kiujn formatojn kaj operaciojn la aplikaĵo havas, surbaze de la kodo; noto “Ekrankopioj: aldonendaj de la aŭtoro”; linioj Stato/Senkonekte; CHANGELOG.md (antaŭe: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grandeco.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking.

### 1.2.1 — 2026-10-22

nova opcio **24-bita WAV** por la rezulto kaj la eventaj klipoj (markobutono apud la elŝutbutono); la konfirmo por tre longaj dosieroj estas enlinia dialogo anstataŭ la blokanta `confirm()`. plibonigoj por poŝaparatoj kaj alirebleco: teksto almenaŭ 12 px kaj tuŝceloj almenaŭ 24 px.

### 1.1.0 — 2026-10-14
- Savkopio kaj etikedado de datumoj (fff-kit).

### 1.0.0 — 12 oktobro 2026
- La versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo (piedlinio).

### 11.10.2026 (tria ĝisdatigo) — 11 oktobro 2026
- Riparite: la butonoj de brureduktado ne povis esti premataj sen plia agado (la sekcio estis fermita, kaj "Redukti bruon" restis malŝaltita ĝis profilo estis difinita). Nun la sekcio malfermiĝas ĉe la unua ŝargado, la butono estas aktiva, kaj la mankanta profilo estas solvata aŭtomate (la statmesaĝo, tradukita en la 7 lingvojn, tion diras).

### 11.10.2026 (dua ĝisdatigo) — 11 oktobro 2026
- Komenca ekrano: la butono "Provi testan signalon" (sinteza signalo generita loke; tekstoj en ĉiuj 7 lingvoj). La sekcio "Aŭtomata voĉo" malfermiĝas ĉe la unua ŝargado.
- Dokumentaro: nova sekcio "Teknikaj postuloj kaj limoj".

### 11.10.2026 — 11 oktobro 2026
- Alirebleco: titolo h1 (vortmarko), ĉefa areo (main) ĉirkaŭ la ŝargareo/laborspaco; axe-kontrolo sen malobservoj je 1280 kaj 360 px.
- Aldonita strikta Content-Security-Policy (skripto kun haŝo; neniu retkonekto, nur blob:/data:).

## Permesilo

MIT por la kodo kaj strukturo de la aplikaĵo — vidu la dosieron `LICENSE`. Ajnaj triaj bibliotekoj inkluzivitaj en la dosiero konservas siajn proprajn permesilojn. La specimena dosiero `esantion-muzica-voce.wav` ne apartenas al ĉi tiu dediĉo; la rajtoj pri ĝi restas rezervitaj ĝis aparta deklaro.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf.

## Revizio

2026-10-10 (dua rondo, 2026-10-11: slogano kaj .wav-specimeno nur dokumentitaj, neniuj ŝanĝoj en la aplikaĵo) — kontrolitaj la kodo (neniuj retvokoj), alirebleco (axe: kontrasto korektita) kaj funkciado (WAV-ŝargado, izolo de elekto, izolo de voĉo).
