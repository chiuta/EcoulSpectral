# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kirurški precizno odvojite zvuk od glasa, izravno u pregledniku — spektralni uređivač u jednoj HTML datoteci.

**Aplikacija uživo:** https://chiuta.github.io/EcoulSpectral/

![Snimka zaslona](screenshot.en.png)

## Što je to

Ecoul Spectral je uređivač spektrograma koji radi lokalno u pregledniku. Učitate audio ili video datoteku, na spektrogramu označite područje vrijeme–frekvencija, a zatim ga izdvojite ili uklonite. Uključuje automatsko otkrivanje glasa, smanjenje šuma i izvoz u WAV. Prema priručniku u aplikaciji, to nije trenirani model umjetne inteligencije: koristi kratkotrajnu Fourierovu transformaciju (STFT), otkrivanje periodičnosti (Harmonic Product Spectrum) i klasično spektralno oduzimanje; ne zamjenjuje odvajanje glasa i instrumentala u složenom glazbenom miksu.

## Značajke

- Učitavanje povlačenjem ili putem „odaberi datoteku” (audio ili video; ako se video ne može dekodirati, aplikacija prikazuje ffmpeg naredbu za izdvajanje zvuka).
- Spektrogram i valni oblik, mini-karta cijele datoteke, zumiranje kotačićem, odabir povlačenjem, podesivi rubovi, precizna polja `t0`, `t1`, `f0`, `f1`.
- „Izdvoji odabir” / „Ukloni odabir”, „Skrati na odabir”, „Postupno pojačavanje/stišavanje”, „Normaliziraj”, „Obrni”.
- Poništi/ponovi (↩ / ↪), petlja na odabiru, brzina reprodukcije (0,5× – 2×), oznake („+ oznaka na trenutačnom položaju”).
- „Automatski događaji”, s komponentama Mid (sredina) / Side (bočna) i „izvezi sve događaje”.
- „Automatski glas”: „Izdvoji glas” / „Ukloni glas” na cijelom isječku, s podesivim pragom.
- „Šum pozadine”: profil iz odabira, automatski (bez glasa) ili iz najtišeg dijela; „Smanji šum (cijeli isječak)” s podesivom jačinom. Gumb je aktivan odmah nakon učitavanja: ako niste postavili profil, automatski bira jedan (dijelovi bez glasa, inače najtiši dio) i prikazuje ga u statusu. Odjeljci „Automatski glas” i „Šum pozadine” otvaraju se pri prvom učitavanju.
- A/B usporedba, „▶ rezultat”, „↻ koristi kao novi izvor”, preuzimanje WAV-a.
- Ugrađeni vodič: „Vođena tura”, „Priručnik”, „Prečaci”.
- „Isprobaj probni signal”: na početnom zaslonu učitava sintetički signal od 8 s, generiran u pregledniku (harmonijski glas s formantima, dva zvučna signala od 2,4 kHz i šum pozadine), tako da možete isprobati odabir, „Izdvoji glas” i smanjenje šuma bez vlastite datoteke. Pri prvom učitavanju u sesiji otvara se odjeljak „Automatski glas”.
- Sučelje na 8 jezika: RO, EN, FR, IT, ES, PT, DE, HU.

## Korisnički priručnik

1. Odaberite jezik (RO / EN / FR / IT / ES / PT / DE / HU).
2. Povucite audio/video datoteku na stranicu ili pritisnite „odaberi datoteku”.
3. Povlačite mišem po spektrogramu da označite područje; podesite njegove rubove ili upišite vrijednosti u t0/t1/f0/f1 i pritisnite „Postavi odabir”.
4. Pritisnite „Izdvoji odabir” (zadržava se samo područje) ili „Ukloni odabir” (briše se). Poslušajte pomoću „▶ rezultat” i usporedite pomoću „⇄ A/B”.
5. Za glas ili šum otvorite odjeljke „Automatski glas” / „Šum pozadine” i odaberite profil šuma prije „Smanji šum”.
6. Ako želite nastaviti uređivanje na rezultatu, pritisnite „↻ koristi kao novi izvor”.
7. Preuzmite rezultat pomoću „⤓ preuzmi WAV”.
8. Prečaci (kada nijedan klizač ili polje nije u fokusu): **Razmaknica** pokreće/zaustavlja, **L** petlja na odabiru, **B** oznaka, **U** poništi, **R** ponovi, **← →** pomiču odabir (spektrogram u fokusu), dvostruki klik skače na trenutak, **?** otvara vodič, **Esc** ga zatvara.

## Privatnost i mreža

- Obrada zvuka odvija se lokalno; datoteka se ne šalje ni na jedan poslužitelj. U kodu nisam pronašao `fetch`/XHR pozive niti automatski učitane vanjske resurse.
- **Lokalna pohrana:** `localStorage`, ključ `ecoulSpectral.settings.v1` (pragovi, jačina smanjenja šuma, jezik, brzina reprodukcije). Audio datoteke se ne spremaju.
- Poveznice u podnožju (Buy Me a Coffee, trade-free.org, chiuta.github.io) otvaraju se samo klikom. Open Graph oznake u kodu upućuju na `chiuta.github.io`, bez učinka tijekom rada.

## Tehnički zahtjevi i ograničenja

- Moderan preglednik s Web Audio (`AudioContext`) i canvasom; dekodiranje formata ovisi o kodecima preglednika.
- Analiza koristi STFT s prozorom od 2048 uzoraka i korakom od 512; datoteke dulje od 10 minuta zahtijevaju potvrdu prije učitavanja, a njihova obrada može trajati dugo i koristiti puno memorije.
- Izvoz je 16-bitni PCM WAV, s frekvencijom uzorkovanja izvora (mono ili stereo).

## Ograničenja

Slogan „kirurški” opisuje preciznost ručnog odabira na spektrogramu, a ne savršeno automatsko odvajanje: otkrivanje glasa temelji se na harmonijskoj periodičnosti i može zamijeniti druge harmonijske zvukove s glasom, a u složenom glazbenom miksu rezultat može sadržavati artefakte. Uzorak `esantion-muzica-voce.wav` u repozitoriju je testna datoteka, nije povezana iz aplikacije. Podrijetlo i prava na ovaj uzorak nisu dokumentirani u repozitoriju (nije povezan iz aplikacije; potrebna potvrda autora ili uklanjanje). Slogan „kirurški” (iz meta opisa, oznaka Open Graph i podnaslova) zadržan je kao autorov izraz; njegovo je značenje navedeno gore, a uređivač ne jamči savršeno odvajanje glasa iz složenog miksa.

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; ne zahtijeva internet. Dekodiranje formata ovisi o kodecima preglednika.

## Formati i operacije (iz stvarnog koda)

- **Ulaz:** bilo koja audio ili video datoteka koju preglednik može dekodirati (`decodeAudioData`; tipično WAV, MP3, AAC/M4A, OGG/Opus, FLAC i audio zapis MP4/WebM, ovisno o kodecima preglednika). Ako dekodiranje ne uspije, aplikacija prikazuje ffmpeg naredbu. Iznad 10 minuta traži potvrdu. Svi kanali (mono/stereo) se zadržavaju.
- **Analiza:** STFT, Hannov prozor od 2048 uzoraka, korak 512.
- **Filtriranje/maskiranje:** „Izdvoji odabir” / „Ukloni odabir” (pravokutnik vrijeme–frekvencija s podesivim rubovima, resinteza pomoću ISTFT-a s overlap-add).
- **Spektralna četka:** do 80 prigušenih područja (do −40 dB, mekani rub, neograničeno poništavanje/ponavljanje). Četka **prigušuje**. Od verzije 2.1.0 ima i **spektralnu boju**: dodaje sintetički zvuk (ton = jedna sinusoida po binu ili šum ograničenog pojasa) unutar odabranog pravokutnika na odabranoj RMS razini, ograničenoj na −12 dBFS, iscrtan istim STFT/ISTFT prolazom. Dodaje novi zvuk; ne vraća izgubljene informacije. Također novo: **segmenti** (označeni vremenski intervali: reprodukcija, WAV, izvoz u CSV/JSON) i **usporedba dviju snimki** (dugoročni prosječni spektar u trećinoktavnim pojasevima, nekalibrirani dBFS, tablica/grafikon/CSV, A/B reprodukcija). Novi tekstovi napisani su na RO i EN; prijevodi na FR/IT/ES/PT/DE/HU strojni su prijevodi koje nisu potvrdili izvorni govornici.
- **Automatski glas:** harmonijsko otkrivanje (Harmonic Product Spectrum, 70–400 Hz) s izdvajanjem/uklanjanjem na cijelom isječku.
- **Šum pozadine:** spektralno oduzimanje, profil iz odabira / automatski (bez glasa) / najtiši dio; opcionalno „potpuno uklanjanje”.
- **Automatski događaji** s Mid/Side komponentama i izvozom svih događaja; **osnovno uređivanje:** postupno pojačavanje/stišavanje, skraćivanje na odabir, normalizacija, obrtanje, brzina 0,5×–2×, oznake, petlja, A/B usporedba.
- **Izlaz:** PCM WAV, 16 ili 24 bita, s frekvencijom uzorkovanja izvora. Ne izvozi MP3/FLAC.

## Snimke zaslona

Repozitorij sadrži snimku početnog zaslona. Snimke radnog prostora (odabir, glas, šum): autor će ih dodati.

## Povijest / Dnevnik promjena
- **2.1.0 — 2026-10-27:** spektralna boja, segmenti s izvozom u CSV/JSON/WAV, usporedba dviju snimki (pojedinosti: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** opis (meta, Open Graph, manifest, `app.json`) i README (8 jezika) sada konkretno navode, na temelju koda, koje formate i operacije aplikacija ima; napomena „Snimke zaslona: autor će ih dodati”; retci Status/Izvan mreže; CHANGELOG.md (prethodna: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: dodirne površine i minimalna veličina teksta.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.

### 1.2.1 — 2026-10-22

nova opcija **24-bitnog WAV-a** za rezultat i isječke događaja (potvrdni okvir pokraj gumba za preuzimanje); potvrda za vrlo duge datoteke je ugrađeni dijalog umjesto blokirajućeg `confirm()`. Dorada za mobilne uređaje i pristupačnost: tekst najmanje 12 px i dodirne površine najmanje 24 px.

### 1.1.0 — 2026-10-14
- Sigurnosna kopija i označavanje podataka (fff-kit).

### 1.0.0 — 12. listopada 2026.
- Verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji (podnožje).

### 11.10.2026 (treće ažuriranje) — 11. listopada 2026.
- Ispravljeno: gumbi za smanjenje šuma nisu se mogli pritisnuti bez dodatnih koraka (odjeljak je bio zatvoren, a „Smanji šum” je ostajao onemogućen dok se ne postavi profil). Sada se odjeljak otvara pri prvom učitavanju, gumb je aktivan, a nedostajući profil rješava se automatski (poruka u statusu, prevedena na 7 jezika, to javlja).

### 11.10.2026 (drugo ažuriranje) — 11. listopada 2026.
- Početni zaslon: gumb „Isprobaj probni signal” (sintetički signal generiran lokalno; tekstovi na svih 7 jezika). Odjeljak „Automatski glas” otvara se pri prvom učitavanju.
- Dokumentacija: novi odjeljak „Tehnički zahtjevi i ograničenja”.

### 11.10.2026 — 11. listopada 2026.
- Pristupačnost: naslov h1 (wordmark), glavno područje (main) oko područja za učitavanje/radnog prostora; axe provjera bez povreda na 1280 i 360 px.
- Dodana stroga Content-Security-Policy (skripta s hashom; bez mrežnih veza, samo blob:/data:).

## Licencija

MIT za kod i strukturu aplikacije — pogledajte datoteku `LICENSE`. Sve biblioteke trećih strana uključene u datoteku zadržavaju vlastite licencije. Uzorak `esantion-muzica-voce.wav` nije dio ovog posvećenja; prava na njega ostaju pridržana do zasebne izjave.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Revizija

2026-10-10 (drugi krug, 2026-10-11: slogan i .wav uzorak samo dokumentirani, bez promjena u aplikaciji) — provjereni su kod (bez mrežnih poziva), pristupačnost (axe: kontrast ispravljen) i rad (učitavanje WAV-a, izdvajanje odabira, izdvajanje glasa).
