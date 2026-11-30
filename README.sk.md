# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Chirurgicky presne oddeľte zvuk od hlasu priamo v prehliadači — spektrálny editor v jedinom súbore HTML.

**Živá aplikácia:** https://chiuta.github.io/EcoulSpectral/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Ecoul Spectral je editor spektrogramov, ktorý beží lokálne v prehliadači. Načítate zvukový alebo video súbor, na spektrograme označíte oblasť čas–frekvencia a potom ju izolujete alebo odstránite. Obsahuje automatickú detekciu hlasu, redukciu šumu a export do WAV. Podľa príručky v aplikácii to nie je trénovaný model umelej inteligencie: používa krátkodobú Fourierovu transformáciu (STFT), detekciu periodicity (Harmonic Product Spectrum) a klasické spektrálne odpočítanie; nenahrádza oddeľovanie hlasu a nástrojov v zložitom hudobnom mixe.

## Funkcie

- Načítanie presunutím myšou alebo cez „vybrať súbor“ (zvuk alebo video; ak sa video nedá dekódovať, aplikácia zobrazí príkaz ffmpeg na extrakciu zvuku).
- Spektrogram a priebeh vlny, minimapa celého súboru, priblíženie kolieskom, výber ťahaním, nastaviteľné okraje, presné polia `t0`, `t1`, `f0`, `f1`.
- „Izolovať výber“ / „Odstrániť výber“, „Orezať na výber“, „Rozbeh/dobeh“, „Normalizovať“, „Obrátiť“.
- Späť/znova (↩ / ↪), slučka na výbere, rýchlosť prehrávania (0,5× – 2×), značky („+ značka na aktuálnej pozícii“).
- „Automatické udalosti“ so zložkami Mid (stred) / Side (bočná) a „exportovať všetky udalosti“.
- „Automatický hlas“: „Izolovať hlas“ / „Odstrániť hlas“ na celom zázname, s nastaviteľným prahom.
- „Šum pozadia“: profil z výberu, automatický (bez hlasu) alebo z najtichšieho úseku; „Znížiť šum (celý záznam)“ s nastaviteľnou intenzitou. Tlačidlo je aktívne ihneď po načítaní: ak ste nenastavili profil, automaticky si vyberie jeden (úseky bez hlasu, inak najtichší úsek) a zobrazí ho v stave. Sekcie „Automatický hlas“ a „Šum pozadia“ sa pri prvom načítaní otvoria.
- Porovnanie A/B, „▶ výsledok“, „↻ použiť ako nový zdroj“, stiahnutie WAV.
- Zabudovaný sprievodca: „Sprievodná prehliadka“, „Príručka“, „Skratky“.
- „Vyskúšať testovací signál“: na úvodnej obrazovke načíta 8 s syntetický signál vytvorený v prehliadači (harmonický hlas s formantmi, dve pípnutia na 2,4 kHz a šum pozadia), aby ste mohli vyskúšať výber, „Izolovať hlas“ a redukciu šumu bez vlastného súboru. Pri prvom načítaní v relácii sa otvorí sekcia „Automatický hlas“.
- Rozhranie v 8 jazykoch: RO, EN, FR, IT, ES, PT, DE, HU.

## Používateľská príručka

1. Vyberte jazyk (RO / EN / FR / IT / ES / PT / DE / HU).
2. Presuňte zvukový/video súbor na stránku alebo stlačte „vybrať súbor“.
3. Ťahaním myšou po spektrograme označte oblasť; upravte jej okraje alebo zadajte hodnoty do t0/t1/f0/f1 a stlačte „Nastaviť výber“.
4. Stlačte „Izolovať výber“ (ponechá sa len oblasť) alebo „Odstrániť výber“ (vymaže sa). Vypočujte si cez „▶ výsledok“ a porovnajte cez „⇄ A/B“.
5. Pre hlas alebo šum otvorte sekcie „Automatický hlas“ / „Šum pozadia“ a pred „Znížiť šum“ vyberte profil šumu.
6. Ak chcete pokračovať v úpravách na výsledku, stlačte „↻ použiť ako nový zdroj“.
7. Výsledok stiahnite cez „⤓ stiahnuť WAV“.
8. Skratky (keď nie je zameraný žiadny posuvník ani políčko): **Medzerník** spustí/zastaví prehrávanie, **L** slučka na výbere, **B** značka, **U** späť, **R** znova, **← →** posun výberu (zameraný spektrogram), dvojklik skočí na daný okamih, **?** otvorí sprievodcu, **Esc** ho zatvorí.

## Súkromie a sieť

- Spracovanie zvuku prebieha lokálne; súbor sa nenahráva na žiadny server. V kóde som nenašiel volania `fetch`/XHR ani automaticky načítavané externé zdroje.
- **Lokálne úložisko:** `localStorage`, kľúč `ecoulSpectral.settings.v1` (prahy, intenzita redukcie šumu, jazyk, rýchlosť prehrávania). Zvukové súbory sa neukladajú.
- Odkazy v päte (Buy Me a Coffee, trade-free.org, chiuta.github.io) sa otvoria iba po kliknutí. Značky Open Graph v kóde smerujú na `chiuta.github.io`, bez vplyvu za behu.

## Technické požiadavky a obmedzenia

- Moderný prehliadač s Web Audio (`AudioContext`) a canvas; dekódovanie formátov závisí od kodekov prehliadača.
- Analýza používa STFT s oknom 2048 vzoriek a krokom 512; súbory dlhšie ako 10 minút vyžadujú pred načítaním potvrdenie a ich spracovanie môže trvať dlho a zaberať veľa pamäte.
- Export je 16-bitový PCM WAV so vzorkovacou frekvenciou zdroja (mono alebo stereo).

## Obmedzenia

Slogan „chirurgický“ opisuje presnosť ručného výberu na spektrograme, nie dokonalé automatické oddelenie: detekcia hlasu vychádza z harmonickej periodicity a môže zamieňať iné harmonické zvuky s hlasom a v zložitom hudobnom mixe môže výsledok obsahovať artefakty. Vzorka `esantion-muzica-voce.wav` v repozitári je testovací súbor, v aplikácii neodkazovaný. Pôvod a práva k tejto vzorke nie sú v repozitári zdokumentované (v aplikácii neodkazovaná; vyžaduje potvrdenie autora alebo odstránenie). Slogan „chirurgický“ (z meta popisu, Open Graph a hesla) sa ponecháva ako autorov výraz; jeho význam je uvedený vyššie a editor nezaručuje dokonalé oddelenie hlasu od zložitého mixu.

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; nevyžaduje internet. Dekódovanie formátov závisí od kodekov prehliadača.

## Formáty a operácie (zo skutočného kódu)

- **Vstup:** akýkoľvek zvukový alebo video súbor, ktorý prehliadač dokáže dekódovať (`decodeAudioData`; typicky WAV, MP3, AAC/M4A, OGG/Opus, FLAC a zvuková stopa MP4/WebM, podľa kodekov prehliadača). Ak dekódovanie zlyhá, aplikácia zobrazí príkaz ffmpeg. Nad 10 minút žiada o potvrdenie. Všetky kanály (mono/stereo) sa zachovajú.
- **Analýza:** STFT, Hannovo okno 2048 vzoriek, krok 512.
- **Filtrovanie/maskovanie:** „Izolovať výber“ / „Odstrániť výber“ (obdĺžnik čas–frekvencia s nastaviteľnými okrajmi, resyntéza cez ISTFT s overlap-add).
- **Spektrálny štetec:** až 80 utlmených oblastí (až −40 dB, mäkký okraj, neobmedzené späť/znova). Štetec **utlmuje**. Od verzie 2.1.0 má aj **spektrálnu farbu**: pridáva syntetický zvuk (tón = jedna sínusoida na bin, alebo šum s obmedzeným pásmom) vo vnútri vybraného obdĺžnika na zvolenej úrovni RMS, obmedzenej na −12 dBFS, vykreslený tým istým prechodom STFT/ISTFT. Pridáva nový zvuk; neobnovuje stratenú informáciu. Nové sú tiež: **segmenty** (pomenované časové intervaly: prehrávanie, WAV, export CSV/JSON) a **porovnanie dvoch nahrávok** (dlhodobé priemerné spektrum v tretinooktávových pásmach, nekalibrované dBFS, tabuľka/graf/CSV, prehrávanie A/B). Nové texty boli napísané v RO a EN; preklady FR/IT/ES/PT/DE/HU sú strojové preklady, neoverené rodenými hovorcami.
- **Automatický hlas:** harmonická detekcia (Harmonic Product Spectrum, 70–400 Hz) s izoláciou/odstránením na celom zázname.
- **Šum pozadia:** spektrálne odpočítanie, profil z výberu / automatický (bez hlasu) / najtichší úsek; voliteľné „úplné odstránenie“.
- **Automatické udalosti** so zložkami Mid/Side a exportom všetkých udalostí; **základné úpravy:** rozbeh/dobeh, orezanie na výber, normalizácia, obrátenie, rýchlosť 0,5×–2×, značky, slučka, porovnanie A/B.
- **Výstup:** PCM WAV, 16 alebo 24 bitov, so vzorkovacou frekvenciou zdroja. Neexportuje MP3/FLAC.

## Snímky obrazovky

Repozitár obsahuje snímku úvodnej obrazovky. Snímky pracovnej plochy (výber, hlas, šum): doplní autor.

## História / Zoznam zmien
- **2.1.0 — 2026-10-27:** spektrálna farba, segmenty s exportom CSV/JSON/WAV, porovnanie dvoch nahrávok (podrobnosti: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** popis (meta, Open Graph, manifest, `app.json`) a README (8 jazykov) teraz na základe kódu konkrétne uvádzajú, aké formáty a operácie aplikácia má; poznámka „Snímky obrazovky: doplní autor“; riadky Stav/Offline; CHANGELOG.md (predchádzajúca: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 so 600 000 iteráciami, ochrana proti clickjackingu.

### 1.2.1 — 2026-10-22

nová možnosť **24-bitového WAV** pre výsledok a klipy udalostí (políčko vedľa tlačidla na stiahnutie); potvrdenie pre veľmi dlhé súbory je vložený dialóg namiesto blokujúceho `confirm()`. Vylepšenia pre mobily a prístupnosť: text aspoň 12 px a dotykové plochy aspoň 24 px.

### 1.1.0 — 2026-10-14
- Záloha a označovanie údajov (fff-kit).

### 1.0.0 — 12. októbra 2026
- Verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii (päta).

### 11.10.2026 (tretia aktualizácia) — 11. októbra 2026
- Opravené: tlačidlá na redukciu šumu sa nedali stlačiť bez ďalších krokov (sekcia bola zatvorená a „Znížiť šum“ zostávalo neaktívne, kým sa nenastavil profil). Teraz sa sekcia pri prvom načítaní otvorí, tlačidlo je aktívne a chýbajúci profil sa vyrieši automaticky (stavová správa, preložená do 7 jazykov, to oznámi).

### 11.10.2026 (druhá aktualizácia) — 11. októbra 2026
- Úvodná obrazovka: tlačidlo „Vyskúšať testovací signál“ (syntetický signál generovaný lokálne; texty vo všetkých 7 jazykoch). Sekcia „Automatický hlas“ sa pri prvom načítaní otvorí.
- Dokumentácia: nová sekcia „Technické požiadavky a obmedzenia“.

### 11.10.2026 — 11. októbra 2026
- Prístupnosť: nadpis h1 (wordmark), hlavná oblasť (main) okolo oblasti načítania/pracovnej plochy; kontrola axe bez porušení pri 1280 a 360 px.
- Pridaná prísna Content-Security-Policy (skript s hashom; žiadne sieťové pripojenia, iba blob:/data:).

## Licencia

MIT pre kód a štruktúru aplikácie — pozri súbor `LICENSE`. Všetky knižnice tretích strán zahrnuté v súbore si ponechávajú vlastné licencie. Vzorový súbor `esantion-muzica-voce.wav` nie je súčasťou tohto venovania; práva naň zostávajú vyhradené do osobitného vyhlásenia.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Audit

2026-10-10 (2. kolo, 2026-10-11: slogan a vzorka .wav iba zdokumentované, bez zmien v aplikácii) — skontrolovaný kód (žiadne sieťové volania), prístupnosť (axe: kontrast opravený) a fungovanie (načítanie WAV, izolácia výberu, izolácia hlasu).
