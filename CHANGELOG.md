# Jurnal de modificări — Ecoul Spectral

Format: [SemVer](https://semver.org/lang/ro/) MAJOR.MINOR.PATCH.

## 2.3.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.

## 2.2.5 — 2026-12-13

- SEO: `<title>` descriptiv și descriere de sub 160 de caractere, mutate la începutul `<head>`; `og:image` și `og:url` indică acum domeniul propriu (nu adresa github.io, care redirecționează); adăugate `canonical`, JSON-LD `WebApplication`, `meta referrer`, `robots.txt` și `sitemap.xml`

## 2.2.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.2.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.2.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.2.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.2.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.1.8 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.1.1 — 2026-11-03

Peisaj sonor comun (FFF): mixer Web Audio cu straturi de zgomot/ploaie/valuri/vânt/drone/ton, profile dormit/studiu/preparat (presetări, fără afirmații de efect), oprire automată, export/import sound/profile și randare WAV; local, fără server.

## 2.1.0 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.1.0 — 2026-10-27 (anterior: v2.0.1)

Stare: stabil · Offline: complet

### Adăugat
- **Pictură spectrală**: în secțiunea Pensulă, selecția poate fi adăugată ca zonă „pictată” — ton (o sinusoidă pe bin, faze fixe, reproductibil) sau zgomot cu bandă limitată, la un nivel RMS ales, plafonat la −12 dBFS. Energia se adaugă direct în STFT și se resintetizează prin ISTFT-ul existent, în aceeași trecere cu atenuările pensulei (anulare/refacere/listă comune; zonele de atenuare suprapuse atenuează și sunetul pictat). Nu recuperează informație: adaugă sunet nou.
- **Segmente (adnotări)**: intervale de timp etichetate din selecție, cu ascultare, salvare WAV 16 biți, export listă CSV și JSON, marcaj pe spectrogramă; se șterg la încărcarea altui fișier.
- **Comparare a două înregistrări**: spectru mediu pe termen lung (Welch, Hann 4096) în benzi de 1/3 de octavă, în dBFS necalibrat; tabel, grafic, CSV, ascultare A/B, aliniere opțională a RMS-ului lui B (câștig limitat ca vârful ≤ 0,98).
- Texte noi scrise în RO și EN; traduceri FR/IT/ES/PT/DE/HU adăugate ulterior — traducere automată, nevalidată de vorbitori nativi.
- Teste noi: `tests/paint-segments-compare-v21.test.mjs`.

### Neimplementat
- Capturi de ecran noi: de adăugat de autor.
- Comparare cu calibrare (dB SPL) și compararea a mai mult de două înregistrări: nu există — nu se pot afirma niveluri acustice absolute fără calibrare.

## 2.0.1 — 2026-10-27 (anterior: v2.0.0)

Stare: stabil · Offline: complet

Aplicat după mini-recenzia din 2026-10-27.

### Adăugat / modificat
- Descrierea (meta `description`, Open Graph, Twitter, `manifest.webmanifest`, `app.json`) nu mai este generică: enumeră operațiile reale (regiuni timp–frecvență STFT/ISTFT, pensulă spectrală, voce armonică, scădere spectrală a zgomotului, Mid/Side, fade/tăiere/normalizare, export WAV 16/24 biți).
- README (8 limbi): secțiune „Formate și operații (din codul real)” scrisă pe baza codului (formate de intrare dependente de codecurile browserului, STFT 2048/512, pensulă cu max. 80 zone, HPS 70–400 Hz, ieșire WAV 16/24 biți; nu exportă MP3/FLAC); precizarea că pensula atenuează, nu „pictează”/sintetizează; linii „Stare: stabil”, „Offline: complet”.
- Notă „Capturi de ecran: de adăugat de autor” (depozitul are doar captura ecranului de start).

### Neimplementat
- Capturi de ecran noi ale spațiului de lucru (selecție, voce, zgomot): de adăugat de autor — nu pot fi produse automat.
- Nicio modificare de cod funcțional: versiunea 2.0.1 este doar de texte/descrieri.

## 2.0.0
- Versiunea anterioară (vezi istoricul din README).
