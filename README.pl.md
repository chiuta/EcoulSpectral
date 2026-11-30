# Ecoul Spectral

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna · **Offline:** pełny

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Oddziel dźwięk od głosu chirurgicznie, prosto w przeglądarce — edytor spektralny w jednym pliku HTML.

**Aplikacja online:** https://chiuta.github.io/EcoulSpectral/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Ecoul Spectral to edytor spektrogramu działający lokalnie w przeglądarce. Wczytujesz plik audio lub wideo, zaznaczasz na spektrogramie obszar czasowo-częstotliwościowy, a następnie go izolujesz lub usuwasz. Zawiera automatyczne wykrywanie głosu, redukcję szumu i eksport do WAV. Według podręcznika w aplikacji nie jest to wytrenowany model AI: wykorzystuje krótkoczasową transformatę Fouriera (STFT), wykrywanie okresowości (Harmonic Product Spectrum) i klasyczne odejmowanie widmowe; nie zastępuje rozdzielania głosu/instrumentów w złożonym miksie muzycznym.

## Funkcje

- Wczytywanie przez przeciągnięcie lub „choose a file” (audio lub wideo; jeśli wideo nie da się zdekodować, aplikacja pokazuje polecenie ffmpeg do wyodrębnienia dźwięku).
- Spektrogram i przebieg fali, minimapa całego pliku, powiększanie kółkiem, zaznaczanie przeciąganiem, regulowane krawędzie, precyzyjne pola `t0`, `t1`, `f0`, `f1`.
- „Isolate selection” / „Remove selection”, „Trim to selection”, „Fade in/out”, „Normalize”, „Invert”.
- Cofnij/ponów (↩ / ↪), pętla na zaznaczeniu, szybkość odtwarzania (0,5× – 2×), znaczniki („+ marker at current position”).
- „Automatic events” ze składowymi Mid (środek) / Side (boczna) i „export all events”.
- „Automatic voice”: „Isolate voice” / „Remove voice” na całym klipie, z regulowanym progiem.
- „Background noise”: profil z zaznaczenia, automatyczny (bez głosu) lub z najcichszego fragmentu; „Reduce noise (whole clip)” z regulowaną intensywnością. Przycisk jest aktywny od razu po wczytaniu: jeśli nie ustawiono profilu, automatycznie wybiera go (fragmenty bez głosu, w przeciwnym razie najcichszy fragment) i pokazuje go w statusie. Sekcje „Automatic voice” i „Background noise” otwierają się przy pierwszym wczytaniu.
- Porównanie A/B, „▶ result”, „↻ use as new source”, pobieranie WAV.
- Wbudowany przewodnik: „Guided tour”, „Manual”, „Shortcuts”.
- „Try a test signal”: na ekranie początkowym wczytuje 8-sekundowy sygnał syntetyczny wygenerowany w przeglądarce (głos harmoniczny z formantami, dwa sygnały 2,4 kHz i szum tła), dzięki czemu możesz wypróbować zaznaczanie, „Isolate voice” i redukcję szumu bez własnego pliku. Przy pierwszym wczytaniu w sesji otwiera się sekcja „Automatic voice”.
- Interfejs w 8 językach: RO, EN, FR, IT, ES, PT, DE, HU.

## Instrukcja obsługi

1. Wybierz język (RO / EN / FR / IT / ES / PT / DE / HU).
2. Przeciągnij plik audio/wideo na stronę lub naciśnij „choose a file”.
3. Przeciągnij myszą po spektrogramie, aby zaznaczyć obszar; dostosuj jego krawędzie lub wpisz wartości w t0/t1/f0/f1 i naciśnij „Set selection”.
4. Naciśnij „Isolate selection” (zostaje tylko obszar) lub „Remove selection” (usuwasz go). Posłuchaj przez „▶ result” i porównaj przez „⇄ A/B”.
5. Dla głosu lub szumu otwórz sekcje „Automatic voice” / „Background noise” i wybierz profil szumu przed „Reduce noise”.
6. Jeśli chcesz dalej edytować wynik, naciśnij „↻ use as new source”.
7. Pobierz wynik przez „⤓ download WAV”.
8. Skróty (gdy żaden suwak ani pole nie ma fokusu): **Space** odtwarza/zatrzymuje, **L** pętla na zaznaczeniu, **B** znacznik, **U** cofnij, **R** ponów, **← →** przesuwanie zaznaczenia (spektrogram z fokusem), dwukrotne kliknięcie przeskakuje do danej chwili, **?** otwiera przewodnik, **Esc** go zamyka.

## Prywatność i sieć

- Przetwarzanie dźwięku odbywa się lokalnie; plik nie jest wysyłany na żaden serwer. W kodzie nie znalazłem wywołań `fetch`/XHR ani automatycznie ładowanych zasobów zewnętrznych.
- **Pamięć lokalna:** `localStorage`, klucz `ecoulSpectral.settings.v1` (progi, intensywność szumu, język, szybkość odtwarzania). Pliki audio nie są zapisywane.
- Linki w stopce (Buy Me a Coffee, trade-free.org, chiuta.github.io) otwierają się tylko po kliknięciu. Znaczniki Open Graph w kodzie wskazują na `chiuta.github.io`, bez wpływu w czasie działania.

## Wymagania techniczne i ograniczenia

- Nowoczesna przeglądarka z Web Audio (`AudioContext`) i canvas; dekodowanie formatów zależy od kodeków przeglądarki.
- Analiza używa STFT z oknem 2048 próbek i krokiem (hop) 512; pliki dłuższe niż 10 minut wymagają potwierdzenia przed wczytaniem, a ich przetwarzanie może trwać długo i zużywać dużo pamięci.
- Eksport to 16-bitowy PCM WAV, z częstotliwością próbkowania źródła (mono lub stereo).

## Ograniczenia

Hasło „chirurgicznie” opisuje precyzję ręcznego zaznaczania na spektrogramie, a nie doskonałe automatyczne rozdzielenie: wykrywanie głosu opiera się na okresowości harmonicznej i może mylić inne dźwięki harmoniczne z głosem, a w złożonym miksie muzycznym wynik może zawierać artefakty. Próbka `esantion-muzica-voce.wav` w repozytorium jest plikiem testowym, nie jest podlinkowana z aplikacji. Pochodzenie i prawa do tej próbki nie są udokumentowane w repozytorium (brak linku z aplikacji; do potwierdzenia przez autora lub usunięcia). Hasło „chirurgicznie” (z opisu meta, Open Graph i hasła przewodniego) pozostawiono jako wyrażenie autora; jego znaczenie jest powyższe, a edytor nie gwarantuje doskonałego oddzielenia głosu od złożonego miksu.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie wymaga internetu. Dekodowanie formatów zależy od kodeków przeglądarki.

## Formaty i operacje (na podstawie rzeczywistego kodu)

- **Wejście:** dowolny plik audio lub wideo, który przeglądarka potrafi zdekodować (`decodeAudioData`; zazwyczaj WAV, MP3, AAC/M4A, OGG/Opus, FLAC i ścieżka audio MP4/WebM, zależnie od kodeków przeglądarki). Jeśli dekodowanie się nie powiedzie, aplikacja pokazuje polecenie ffmpeg. Powyżej 10 minut prosi o potwierdzenie. Wszystkie kanały (mono/stereo) są zachowane.
- **Analiza:** STFT, okno Hanna 2048 próbek, hop 512.
- **Filtrowanie/maskowanie:** „Isolate selection” / „Remove selection” (prostokąt czasowo-częstotliwościowy z regulowanymi krawędziami, resynteza przez ISTFT z overlap-add).
- **Pędzel spektralny:** do 80 stłumionych obszarów (do −40 dB, miękka krawędź, nieograniczone cofnij/ponów). Pędzel **tłumi**. Od wersji 2.1.0 ma także **malowanie spektralne**: dodaje dźwięk syntetyczny (ton = jedna sinusoida na prążek lub szum pasmowo ograniczony) wewnątrz zaznaczonego prostokąta na wybranym poziomie RMS, ograniczonym do −12 dBFS, renderowany tym samym przebiegiem STFT/ISTFT. Dodaje nowy dźwięk; nie odzyskuje utraconej informacji. Nowością są też **segmenty** (opisane przedziały czasu: odtwarzanie, eksport WAV, CSV/JSON) i **porównanie dwóch nagrań** (długookresowe widmo uśrednione w pasmach tercjowych, niekalibrowane dBFS, tabela/wykres/CSV, odtwarzanie A/B). Nowe teksty napisano w RO i EN; tłumaczenia FR/IT/ES/PT/DE/HU są tłumaczeniami maszynowymi, niezweryfikowanymi przez native speakerów.
- **Automatyczny głos:** detekcja harmoniczna (Harmonic Product Spectrum, 70–400 Hz) z izolowaniem/usuwaniem na całym klipie.
- **Szum tła:** odejmowanie widmowe, profil z zaznaczenia / automatyczny (bez głosu) / najcichszy fragment; opcjonalne „całkowite usunięcie”.
- **Automatyczne zdarzenia** ze składowymi Mid/Side i eksportem wszystkich zdarzeń; **edycja podstawowa:** fade in/out, przycięcie do zaznaczenia, normalizacja, odwrócenie, szybkość 0,5×–2×, znaczniki, pętla, porównanie A/B.
- **Wyjście:** PCM WAV, 16 lub 24 bity, z częstotliwością próbkowania źródła. Nie eksportuje MP3/FLAC.

## Zrzuty ekranu

Repozytorium zawiera zrzut ekranu początkowego. Zrzuty przestrzeni roboczej (zaznaczenie, głos, szum): do dodania przez autora.

## Historia / Changelog
- **2.1.0 — 2026-10-27:** malowanie spektralne, segmenty z eksportem CSV/JSON/WAV, porównanie dwóch nagrań (szczegóły: CHANGELOG.md).
- **2.0.1 — 2026-10-27:** opis (meta, Open Graph, manifest, `app.json`) i README (8 języków) podają teraz konkretnie, jakie formaty i operacje ma aplikacja, na podstawie kodu; uwaga „Zrzuty ekranu: do dodania przez autora”; linie Status/Offline; CHANGELOG.md (poprzednia: v2.0.0).

### 1.2.3 — 2026-10-22

fff-kit 1.1.4: obszary dotykowe i minimalny rozmiar tekstu.

### 1.2.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.

### 1.2.1 — 2026-10-22

nowa opcja **24-bitowego WAV** dla wyniku i klipów zdarzeń (pole wyboru obok przycisku pobierania); potwierdzenie dla bardzo długich plików to okno wbudowane zamiast blokującego `confirm()`. Dopracowanie dla urządzeń mobilnych i dostępności: tekst co najmniej 12 px i obszary dotykowe co najmniej 24 px.

### 1.1.0 — 2026-10-14
- Kopia zapasowa i etykietowanie danych (fff-kit).

### 1.0.0 — 12 października 2026
- Wersja i data ostatniej aktualizacji są wyświetlane w aplikacji (stopka).

### 11.10.2026 (trzecia aktualizacja) — 11 października 2026
- Naprawiono: przycisków redukcji szumu nie dało się nacisnąć bez dodatkowych kroków (sekcja była zamknięta, a „Reduce noise” pozostawało nieaktywne do ustawienia profilu). Teraz sekcja otwiera się przy pierwszym wczytaniu, przycisk jest aktywny, a brakujący profil jest rozwiązywany automatycznie (komunikat statusu, przetłumaczony na 7 języków, o tym informuje).

### 11.10.2026 (druga aktualizacja) — 11 października 2026
- Ekran początkowy: przycisk „Try a test signal” (sygnał syntetyczny generowany lokalnie; teksty we wszystkich 7 językach). Sekcja „Automatic voice” otwiera się przy pierwszym wczytaniu.
- Dokumentacja: nowa sekcja „Wymagania techniczne i ograniczenia”.

### 11.10.2026 — 11 października 2026
- Dostępność: nagłówek h1 (wordmark), obszar główny (main) wokół obszaru wczytywania/przestrzeni roboczej; kontrola axe bez naruszeń przy 1280 i 360 px.
- Dodano ścisłą Content-Security-Policy (skrypt z hashem; brak połączeń sieciowych, tylko blob:/data:).

## Licencja

MIT dla kodu i struktury aplikacji — zob. plik `LICENSE`. Ewentualne biblioteki zewnętrzne zawarte w pliku zachowują własne licencje. Plik próbki `esantion-muzica-voce.wav` nie jest objęty tym przekazaniem; prawa do niego pozostają zastrzeżone do odrębnego oświadczenia.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Audyt

2026-10-10 (runda 2, 2026-10-11: hasło i próbka .wav tylko udokumentowane, bez zmian w aplikacji) — sprawdzono kod (brak wywołań sieciowych), dostępność (axe: poprawiony kontrast) i działanie (wczytywanie WAV, izolowanie zaznaczenia, izolowanie głosu).
