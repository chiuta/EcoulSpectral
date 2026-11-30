# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Poslední aktualizace:** 2026-11-22

**Stav:** stabilní · **Offline:** plně

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Oddělte zvuk od hlasu chirurgicky přesně přímo v prohlížeči — spektrální editor v jediném souboru HTML.

**Živá aplikace:** https://chiuta.github.io/EcoulSpectral/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Ecoul Spectral je editor spektrogramu, který běží lokálně v prohlížeči. Načtete zvukový nebo video soubor, na spektrogramu vyznačíte časově-frekvenční oblast a poté ji izolujete nebo odstraníte. Obsahuje automatickou detekci hlasu, redukci šumu a export do WAV. Podle příručky v aplikaci nejde o trénovaný model umělé inteligence: používá krátkodobou Fourierovu transformaci (STFT), detekci periodicity (Harmonic Product Spectrum) a klasické spektrální odečítání; nenahrazuje oddělování hlasu/nástrojů ve složité hudební směsi.

## Funkce

- Načtení přetažením nebo přes „choose a file“ (zvuk nebo video; pokud video nelze dekódovat, aplikace zobrazí příkaz ffmpeg pro extrakci zvuku).
- Spektrogram a vlnový průběh, minimapa celého souboru, přiblížení kolečkem, výběr tažením, nastavitelné okraje, přesná pole `t0`, `t1`, `f0`, `f1`.
- „Isolate selection“ / „Remove selection“, „Trim to selection“, „Fade in/out“, „Normalize“, „Invert“.
- Zpět/znovu (↩ / ↪), smyčka na výběru, rychlost přehrávání (0,5× – 2×), značky („+ marker at current position“).
- „Automatic events“ se složkami Mid (střed) / Side (boční) a „export all events“.
- „Automatic voice“: „Isolate voice“ / „Remove voice“ na celém klipu, s nastavitelným prahem.
- „Background noise“: profil z výběru, automatický (bez hlasu) nebo z nejtišší části; „Reduce noise (whole clip)“ s nastavitelnou intenzitou. Tlačítko je aktivní ihned po načtení: pokud jste nenastavili profil, automaticky jej vybere (části bez hlasu, jinak nejtišší část) a zobrazí jej ve stavu. Sekce „Automatic voice“ a „Background noise“ se při prvním načtení otevřou.
- Porovnání A/B, „▶ result“, „↻ use as new source“, stažení WAV.
- Integrovaný průvodce: „Guided tour“, „Manual“, „Shortcuts“.
- „Try a test signal“: na úvodní obrazovce načte 8 s syntetický signál vytvořený v prohlížeči (harmonický hlas s formanty, dvě pípnutí o 2,4 kHz a šum na pozadí), takže si můžete vyzkoušet výběr, „Isolate voice“ a redukci šumu bez vlastního souboru. Při prvním načtení v relaci se otevře sekce „Automatic voice“.
- Rozhraní v 8 jazycích: RO, EN, FR, IT, ES, PT, DE, HU.

## Návod k použití

1. Vyberte jazyk (RO / EN / FR / IT / ES / PT / DE / HU).
2. Přetáhněte zvukový/video soubor na stránku nebo stiskněte „choose a file“.
3. Tažením myší po spektrogramu vyznačte oblast; upravte její okraje nebo zadejte hodnoty do t0/t1/f0/f1 a stiskněte „Set selection“.
4. Stiskněte „Isolate selection“ (ponecháte jen oblast) nebo „Remove selection“ (oblast smažete). Poslechněte si „▶ result“ a porovnejte přes „⇄ A/B“.
5. U hlasu nebo šumu otevřete sekce „Automatic voice“ / „Background noise“ a před „Reduce noise“ zvolte profil šumu.
6. Chcete-li ve změnách pokračovat na výsledku, stiskněte „↻ use as new source“.
7. Výsledek stáhněte přes „⤓ download WAV“.
8. Zkratky (když není zaměřen žádný posuvník ani pole): **Space** přehraje/zastaví, **L** smyčka na výběru, **B** značka, **U** zpět, **R** znovu, **← →** posun výběru (zaměřený spektrogram), dvojklik skočí na daný okamžik, **?** otevře průvodce, **Esc** jej zavře.

## Soukromí a síť

- Zpracování zvuku probíhá lokálně; soubor se nenahrává na žádný server. V kódu jsem nenašel žádná volání `fetch`/XHR ani automaticky načítané externí zdroje.
- **Místní úložiště:** `localStorage`, klíč `ecoulSpectral.settings.v1` (prahy, intenzita šumu, jazyk, rychlost přehrávání). Zvukové soubory se neukládají.
- Odkazy v patičce (Buy Me a Coffee, trade-free.org, chiuta.github.io) se otevřou jen po kliknutí. Značky Open Graph v kódu odkazují na `chiuta.github.io`, za běhu bez účinku.

## Technické požadavky a omezení

- Moderní prohlížeč s Web Audio (`AudioContext`) a canvas; dekódování formátů závisí na kodecích prohlížeče.
- Analýza používá STFT s oknem 2048 vzorků a krokem (hop) 512; soubory delší než 10 minut vyžadují před načtením potvrzení a jejich zpracování může trvat dlouho a spotřebovat hodně paměti.
- Export je 16bitové PCM WAV se vzorkovací frekvencí zdroje (mono nebo stereo).

## Omezení

Slogan „chirurgicky“ popisuje přesnost ručního výběru na spektrogramu, nikoli dokonalé automatické oddělení: detekce hlasu je založena na harmonické periodicitě a může zaměnit jiné harmonické zvuky za hlas a u složité hudební směsi může výsledek obsahovat artefakty. Vzorek `esantion-muzica-voce.wav` v repozitáři je testovací soubor, není z aplikace odkazován. Původ a práva k tomuto vzorku nejsou v repozitáři zdokumentovány (není odkazován z aplikace; má být potvrzeno autorem nebo odstraněn). Slogan „chirurgicky“ (z meta popisu, Open Graph a motta) je ponechán jako autorův výraz; jeho význam je výše uvedený a editor nezaručuje dokonalé oddělení hlasu od složité směsi.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; internet nevyžaduje. Dekódování formátů závisí na kodecích prohlížeče.

## Formáty a operace (podle skutečného kódu)

- **Vstup:** jakýkoli zvukový nebo video soubor, který prohlížeč dokáže dekódovat (`decodeAudioData`; typicky WAV, MP3, AAC/M4A, OGG/Opus, FLAC a zvuková stopa MP4/WebM, podle kodeků prohlížeče). Pokud dekódování selže, aplikace zobrazí příkaz ffmpeg. Nad 10 minut žádá o potvrzení. Všechny kanály (mono/stereo) se zachovají.
- **Analýza:** STFT, Hannovo okno o 2048 vzorcích, hop 512.
- **Filtrování/maskování:** „Isolate selection“ / „Remove selection“ (časově-frekvenční obdélník s nastavitelnými okraji, resyntéza pomocí ISTFT s overlap-add).
- **Spektrální štětec:** až 80 utlumených oblastí (až −40 dB, měkký okraj, neomezené zpět/znovu). Štětec **utlumuje**. Od verze 2.1.0 má také **spektrální malbu**: přidává syntetický zvuk (tón = jedna sinusovka na pás, nebo pásmově omezený šum) uvnitř vybraného obdélníku na zvolené úrovni RMS, omezené na −12 dBFS, vykreslený stejným průchodem STFT/ISTFT. Přidává nový zvuk; neobnovuje ztracenou informaci. Novinkou jsou také **segmenty** (označené časové intervaly: přehrávání, export WAV, CSV/JSON) a **porovnání dvou nahrávek** (dlouhodobé průměrné spektrum ve třetinooktávových pásmech, nekalibrované dBFS, tabulka/graf/CSV, přehrávání A/B). Nové texty byly napsány v RO a EN; překlady FR/IT/ES/PT/DE/HU jsou strojové překlady, rodilými mluvčími neověřené.
- **Automatický hlas:** harmonická detekce (Harmonic Product Spectrum, 70–400 Hz) s izolací/odstraněním na celém klipu.
- **Šum na pozadí:** spektrální odečítání, profil z výběru / automatický (bez hlasu) / nejtišší úsek; volitelné „úplné odstranění“.
- **Automatické události** se složkami Mid/Side a export všech událostí; **základní úpravy:** fade in/out, oříznutí na výběr, normalizace, obrácení, rychlost 0,5×–2×, značky, smyčka, porovnání A/B.
- **Výstup:** PCM WAV, 16 nebo 24 bitů, se vzorkovací frekvencí zdroje. Neexportuje MP3/FLAC.

## Snímky obrazovky

Repozitář obsahuje snímek úvodní obrazovky. Snímky pracovní plochy (výběr, hlas, šum): doplní autor.

## Historie / Changelog
- **2.1.0 — 2026-10-27:** spektrální malba, segmenty s exportem CSV/JSON/WAV, porovnání dvou nahrávek (podrobnosti: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** popis (meta, Open Graph, manifest, `app.json`) a README (8 jazyků) nyní konkrétně uvádějí, jaké formáty a operace aplikace podle kódu má; poznámka „Snímky obrazovky: doplní autor“; řádky Stav/Offline; CHANGELOG.md (předchozí: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimální velikost textu.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.

### 1.2.1 — 2026-10-22

nová volba **24bitového WAV** pro výsledek a klipy událostí (zaškrtávací pole vedle tlačítka stažení); potvrzení u velmi dlouhých souborů je vložený dialog místo blokujícího `confirm()`. Vylepšení pro mobily a přístupnost: text nejméně 12 px a dotykové plochy nejméně 24 px.

### 1.1.0 — 2026-10-14
- Záloha a označování dat (fff-kit).

### 1.0.0 — 12. října 2026
- Verze a datum poslední aktualizace se zobrazují v aplikaci (patička).

### 11.10.2026 (třetí aktualizace) — 11. října 2026
- Opraveno: tlačítka redukce šumu nešlo stisknout bez dalších kroků (sekce byla zavřená a „Reduce noise“ zůstávalo neaktivní, dokud nebyl nastaven profil). Nyní se sekce při prvním načtení otevře, tlačítko je aktivní a chybějící profil se vyřeší automaticky (stavová zpráva, přeložená do 7 jazyků, to oznamuje).

### 11.10.2026 (druhá aktualizace) — 11. října 2026
- Úvodní obrazovka: tlačítko „Try a test signal“ (syntetický signál generovaný lokálně; texty ve všech 7 jazycích). Sekce „Automatic voice“ se při prvním načtení otevře.
- Dokumentace: nová sekce „Technické požadavky a omezení“.

### 11.10.2026 — 11. října 2026
- Přístupnost: nadpis h1 (wordmark), hlavní oblast (main) kolem oblasti načítání/pracovní plochy; kontrola axe bez porušení při 1280 a 360 px.
- Přidána přísná Content-Security-Policy (skript s hashem; žádná síťová spojení, pouze blob:/data:).

## Licence

MIT pro kód a strukturu aplikace — viz soubor `LICENSE`. Případné knihovny třetích stran obsažené v souboru si ponechávají vlastní licence. Vzorový soubor `esantion-muzica-voce.wav` není součástí tohoto věnování; práva k němu zůstávají vyhrazena do samostatného prohlášení.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Audit

2026-10-10 (kolo 2, 2026-10-11: slogan a vzorek .wav pouze zdokumentovány, žádné změny v aplikaci) — zkontrolován kód (žádná síťová volání), přístupnost (axe: kontrast opraven) a provoz (načtení WAV, izolace výběru, izolace hlasu).
