# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësimi i fundit:** 2026-11-22

**Statusi:** i qëndrueshëm · **Offline:** plotësisht

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ndaje një tingull nga zëri, në mënyrë kirurgjikale, drejtpërdrejt në shfletues — një redaktues spektral në një skedar të vetëm HTML.

**Aplikacioni live:** https://chiuta.github.io/EcoulSpectral/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Ecoul Spectral është një redaktues spektrogrami që punon lokalisht në shfletues. Ngarkon një skedar audio ose video, shënon një rajon kohë–frekuencë në spektrogram, pastaj e veçon ose e heq. Përfshin zbulim automatik të zërit, zvogëlim zhurme dhe eksport në WAV. Sipas manualit në aplikacion, nuk është model i trajnuar inteligjence artificiale: përdor transformimin e shkurtër të Furierit (STFT), zbulimin e periodicitetit (Harmonic Product Spectrum) dhe zbritjen klasike spektrale; nuk zëvendëson ndarjen zë/instrumente në një miks muzikor kompleks.

## Veçoritë

- Ngarkim me tërheqje e lëshim ose me „choose a file“ (audio ose video; nëse videoja nuk mund të dekodohet, aplikacioni shfaq një komandë ffmpeg për nxjerrjen e audios).
- Spektrogram dhe formë vale, minihartë për gjithë skedarin, zmadhim me rrotën, përzgjedhje me tërheqje, skaje të rregullueshme, fusha të sakta `t0`, `t1`, `f0`, `f1`.
- „Isolate selection“ / „Remove selection“, „Trim to selection“, „Fade in/out“, „Normalize“, „Invert“.
- Zhbëj/ribëj (↩ / ↪), përsëritje në përzgjedhje, shpejtësi luajtjeje (0,5× – 2×), shënues („+ marker at current position“).
- „Automatic events“, me përbërës Mid (qendër) / Side (anësor) dhe „export all events“.
- „Automatic voice“: „Isolate voice“ / „Remove voice“ mbi gjithë klipin, me prag të rregullueshëm.
- „Background noise“: profil nga përzgjedhja, automatik (pa zë) ose nga pjesa më e qetë; „Reduce noise (whole clip)“ me intensitet të rregullueshëm. Butoni është aktiv menjëherë pas ngarkimit: nëse nuk keni vendosur profil, zgjedh automatikisht një (pjesët pa zë, përndryshe pjesën më të qetë) dhe e shfaq në status. Seksionet „Automatic voice“ dhe „Background noise“ hapen në ngarkimin e parë.
- Krahasim A/B, „▶ result“, „↻ use as new source“, shkarkim WAV.
- Udhëzues i integruar: „Guided tour“, „Manual“, „Shortcuts“.
- „Try a test signal“: në ekranin fillestar ngarkon një sinjal sintetik 8 s të gjeneruar në shfletues (zë harmonik me formantë, dy bip 2,4 kHz dhe zhurmë sfondi), që të mund të provoni përzgjedhjen, „Isolate voice“ dhe zvogëlimin e zhurmës pa skedar tuajin. Në ngarkimin e parë në një seancë hapet seksioni „Automatic voice“.
- Ndërfaqe në 8 gjuhë: RO, EN, FR, IT, ES, PT, DE, HU.

## Udhëzues përdorimi

1. Zgjidhni gjuhën (RO / EN / FR / IT / ES / PT / DE / HU).
2. Tërhiqni skedarin audio/video te faqja ose shtypni „choose a file“.
3. Tërhiqni me mausin mbi spektrogram për të shënuar një rajon; rregulloni skajet e tij ose shkruani vlerat te t0/t1/f0/f1 dhe shtypni „Set selection“.
4. Shtypni „Isolate selection“ (mbani vetëm rajonin) ose „Remove selection“ (e fshini). Dëgjoni me „▶ result“ dhe krahasoni me „⇄ A/B“.
5. Për zë ose zhurmë, hapni seksionet „Automatic voice“ / „Background noise“ dhe zgjidhni profilin e zhurmës përpara „Reduce noise“.
6. Nëse doni të vazhdoni redaktimin mbi rezultatin, shtypni „↻ use as new source“.
7. Shkarkoni rezultatin me „⤓ download WAV“.
8. Shkurtore (kur asnjë rrëshqitës ose kuti nuk është në fokus): **Space** luan/ndalon, **L** përsëritje në përzgjedhje, **B** shënues, **U** zhbëj, **R** ribëj, **← →** lëviz përzgjedhjen (spektrogram në fokus), klikimi i dyfishtë kërcen te çasti, **?** hap udhëzuesin, **Esc** e mbyll.

## Privatësia dhe rrjeti

- Përpunimi i audios bëhet lokalisht; skedari nuk ngarkohet në asnjë server. Nuk kam gjetur thirrje `fetch`/XHR ose burime të jashtme të ngarkuara automatikisht në kod.
- **Ruajtje lokale:** `localStorage`, çelësi `ecoulSpectral.settings.v1` (pragje, intensiteti i zhurmës, gjuha, shpejtësia e luajtjes). Skedarët audio nuk ruhen.
- Lidhjet në fund të faqes (Buy Me a Coffee, trade-free.org, chiuta.github.io) hapen vetëm me klikim. Etiketat Open Graph në kod drejtojnë te `chiuta.github.io`, pa efekt gjatë ekzekutimit.

## Kërkesa teknike dhe kufizime

- Një shfletues modern me Web Audio (`AudioContext`) dhe canvas; dekodimi i formateve varet nga kodekët e shfletuesit.
- Analiza përdor një STFT me dritare 2048 mostrash dhe hap (hop) 512; skedarët mbi 10 minuta kërkojnë konfirmim përpara ngarkimit dhe përpunimi i tyre mund të zgjasë shumë e të përdorë shumë memorie.
- Eksporti është WAV PCM 16-bit, me shpejtësinë e mostrimit të burimit (mono ose stereo).

## Kufizime

Slogani „kirurgjikal“ përshkruan saktësinë e përzgjedhjes manuale në spektrogram, jo një ndarje automatike të përsosur: zbulimi i zërit bazohet te periodiciteti harmonik dhe mund t'i ngatërrojë tingujt e tjerë harmonikë me zërin, ndërsa në një miks muzikor kompleks rezultati mund të përmbajë artefakte. Shembulli `esantion-muzica-voce.wav` në depo është skedar prove, i palidhur nga aplikacioni. Origjina dhe të drejtat mbi këtë shembull nuk janë dokumentuar në depo (i palidhur nga aplikacioni; do të konfirmohet nga autori ose do të hiqet). Slogani „kirurgjikal“ (nga përshkrimi meta, Open Graph dhe parulla) mbahet si shprehje e autorit; kuptimi i tij është ai më sipër, dhe redaktuesi nuk garanton një ndarje të përsosur të zërit nga një miks kompleks.

## Ekzekutim lokal / offline

Shkarkoni `index.html` dhe hapeni në shfletues; nuk kërkon internet. Dekodimi i formateve varet nga kodekët e shfletuesit.

## Formate dhe operacione (nga kodi aktual)

- **Hyrje:** çdo skedar audio ose video që shfletuesi mund ta dekodojë (`decodeAudioData`; zakonisht WAV, MP3, AAC/M4A, OGG/Opus, FLAC dhe pista audio e MP4/WebM, sipas kodekëve të shfletuesit). Nëse dekodimi dështon, aplikacioni shfaq një komandë ffmpeg. Mbi 10 minuta kërkon konfirmim. Të gjitha kanalet (mono/stereo) ruhen.
- **Analiza:** STFT, dritare Hann 2048 mostrash, hop 512.
- **Filtrim/maskim:** „Isolate selection“ / „Remove selection“ (një drejtkëndësh kohë–frekuencë me skaje të rregullueshme, risintezë me ISTFT me overlap-add).
- **Furça spektrale:** deri në 80 zona të zbutura (deri në −40 dB, skaj i butë, zhbëj/ribëj pa kufi). Furça **zbut**. Që nga 2.1.0 ka edhe **bojë spektrale**: shton tingull sintetik (ton = një sinusoidë për bin, ose zhurmë e kufizuar në brez) brenda drejtkëndëshit të zgjedhur me një nivel RMS të zgjedhur, i kufizuar në −12 dBFS, i vizatuar me të njëjtin kalim STFT/ISTFT. Shton tingull të ri; nuk rikthen informacionin e humbur. Të reja janë edhe **segmentet** (intervale kohore me etiketë: luajtje, eksport WAV, CSV/JSON) dhe **krahasimi i dy regjistrimeve** (spektër mesatar afatgjatë në breza 1/3 oktave, dBFS i pakalibruar, tabelë/grafik/CSV, luajtje A/B). Tekstet e reja u shkruan në RO dhe EN; përkthimet FR/IT/ES/PT/DE/HU janë përkthime makinerike, të pavlerësuara nga folës amtarë.
- **Zëri automatik:** zbulim harmonik (Harmonic Product Spectrum, 70–400 Hz) me veçim/heqje mbi gjithë klipin.
- **Zhurma e sfondit:** zbritje spektrale, profil nga përzgjedhja / automatik (pa zë) / pjesa më e qetë; „heqje e plotë“ opsionale.
- **Ngjarje automatike** me përbërës Mid/Side dhe eksport të të gjitha ngjarjeve; **redaktim bazë:** fade in/out, prerje te përzgjedhja, normalizim, kthim mbrapsht, shpejtësi 0,5×–2×, shënues, përsëritje, krahasim A/B.
- **Dalje:** PCM WAV, 16- ose 24-bit, me shpejtësinë e mostrimit të burimit. Nuk eksporton MP3/FLAC.

## Pamje ekrani

Depoja përmban pamjen e ekranit fillestar. Pamjet e hapësirës së punës (përzgjedhje, zë, zhurmë): do t'i shtojë autori.

## Historia / Changelog
- **2.1.0 — 2026-10-27:** bojë spektrale, segmente me eksport CSV/JSON/WAV, krahasim i dy regjistrimeve (detaje: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** përshkrimi (meta, Open Graph, manifest, `app.json`) dhe README (8 gjuhë) tani tregojnë konkretisht cilat formate dhe operacione ka aplikacioni, sipas kodit; shënim „Pamje ekrani: do t'i shtojë autori“; rreshtat Status/Offline; CHANGELOG.md (e mëparshmja: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: zona prekjeje dhe madhësia minimale e tekstit.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking.

### 1.2.1 — 2026-10-22

opsion i ri **WAV 24-bit** për rezultatin dhe klipet e ngjarjeve (kuti zgjedhjeje pranë butonit të shkarkimit); konfirmimi për skedarë shumë të gjatë është dialog i brendshëm në vend të `confirm()` bllokues. Përmirësime për celular dhe aksesueshmëri: tekst së paku 12 px dhe zona prekjeje së paku 24 px.

### 1.1.0 — 2026-10-14
- Kopje rezervë dhe etiketim i të dhënave (fff-kit).

### 1.0.0 — 12 tetor 2026
- Versioni dhe data e përditësimit të fundit shfaqen në aplikacion (fund i faqes).

### 11.10.2026 (përditësimi i tretë) — 11 tetor 2026
- Rregulluar: butonat e zvogëlimit të zhurmës nuk mund të shtypeshin pa hapa shtesë (seksioni ishte i mbyllur dhe „Reduce noise“ mbetej joaktiv derisa vendosej profil). Tani seksioni hapet në ngarkimin e parë, butoni është aktiv dhe profili që mungon zgjidhet automatikisht (mesazhi i statusit, i përkthyer në 7 gjuhë, e thotë këtë).

### 11.10.2026 (përditësimi i dytë) — 11 tetor 2026
- Ekrani fillestar: butoni „Try a test signal“ (sinjal sintetik i gjeneruar lokalisht; tekste në të 7 gjuhët). Seksioni „Automatic voice“ hapet në ngarkimin e parë.
- Dokumentacioni: seksion i ri „Kërkesa teknike dhe kufizime“.

### 11.10.2026 — 11 tetor 2026
- Aksesueshmëria: titulli h1 (wordmark), zona kryesore (main) rreth zonës së ngarkimit/hapësirës së punës; kontrolli axe pa shkelje në 1280 dhe 360 px.
- U shtua një Content-Security-Policy e rreptë (skript me hash; pa lidhje rrjeti, vetëm blob:/data:).

## Licenca

MIT për kodin dhe strukturën e aplikacionit — shihni skedarin `LICENSE`. Çdo bibliotekë e palëve të treta e përfshirë në skedar ruan licencat e veta. Skedari shembull `esantion-muzica-voce.wav` nuk është pjesë e kësaj dedikimi; të drejtat mbi të mbeten të rezervuara deri në një deklaratë të veçantë.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Auditi

2026-10-10 (raundi 2, 2026-10-11: slogani dhe shembulli .wav vetëm të dokumentuar, pa ndryshime në aplikacion) — u kontrollua kodi (pa thirrje rrjeti), aksesueshmëria (axe: kontrasti u korrigjua) dhe funksionimi (ngarkimi i WAV, veçimi i përzgjedhjes, veçimi i zërit).
