# wejdzdosieci — strona firmowa

Strona wizytówka firmy tworzącej strony internetowe dla małych firm.
Statyczna, bez build-procesu — wystarczy wgrać pliki na hosting.

## Zawartość projektu

| Plik | Opis |
|---|---|
| `index.html` | Cała strona (HTML + CSS + JS w jednym pliku) |
| `polityka-prywatnosci.html` | Podstrona z polityką prywatności (RODO) |
| `fonts.css` + folder `fonts/` | Czcionki hostowane lokalnie (bez Google Fonts — zgodność z RODO) |
| `favicon.svg` | Ikona strony (karta przeglądarki) |
| `apple-touch-icon.png` | Ikona na ekranie głównym iPhone/iPad |
| `og-image.png` | Miniatura przy udostępnianiu linku (Facebook, WhatsApp, Messenger…) |
| `robots.txt` | Wskazówki dla wyszukiwarek |
| `sitemap.xml` | Mapa strony dla Google |

> ⚠️ **Wgraj także cały folder `fonts/`** — bez niego strona straci czcionki.

## Jak wrzucić na hosting

**Wszystkie pliki muszą trafić do głównego katalogu strony** (zwykle `public_html/` lub `www/`).

### Opcja A — klasyczny hosting (nazwa.pl, home.pl, OVH, cyber_Folks itp.)
1. Zaloguj się do panelu hostingu lub przez FTP (np. program FileSpila / FileZilla).
2. Wgraj **wszystkie pliki** z tego folderu do katalogu głównego (`public_html`).
3. Podepnij domenę `wejdzdosieci.pl` do tego hostingu (w panelu hostingu / u rejestratora domeny).
4. Gotowe — strona działa pod `https://wejdzdosieci.pl`.

### Opcja B — darmowy hosting statyczny (Cloudflare Pages / Netlify / GitHub Pages)
1. Wrzuć folder na konto wybranej usługi (przeciągnij i upuść lub połącz z repozytorium).
2. W ustawieniach podłącz własną domenę `wejdzdosieci.pl`.
3. Certyfikat HTTPS zwykle włącza się automatycznie.

> **HTTPS:** upewnij się, że hosting ma włączony certyfikat SSL (https). Większość hostingów robi to automatycznie / jednym kliknięciem.

## Jak edytować treść

Wszystko jest w pliku `index.html`. Najczęstsze zmiany:

- **E-mail / telefon** — wyszukaj w pliku `kontakt@wejdzdosieci.pl` oraz `889105850` i podmień.
- **Teksty** (usługi, FAQ, opisy) — znajdź dany fragment tekstu i edytuj bezpośrednio.
- **Kolory** — na górze pliku, w sekcji `:root { ... }` (np. `--acid` to kolor akcentu).

## Po zmianie domeny / treści

- Jeśli zmienisz domenę, podmień adres `https://wejdzdosieci.pl` w sekcji `<head>` (meta `og:*`, `canonical`) oraz w `robots.txt` i `sitemap.xml`.
- Po większej aktualizacji warto zaktualizować datę `<lastmod>` w `sitemap.xml`.
- Po publikacji możesz zgłosić stronę w [Google Search Console](https://search.google.com/search-console) i wysłać tam `sitemap.xml`.

## Zgodność / RODO

- ✅ **Do uzupełnienia:** w pliku `polityka-prywatnosci.html` znajdź `[uzupełnij: imię i nazwisko]` i wpisz swoje dane (administrator danych). To jedyne pole do wypełnienia.
- ✅ Czcionki są hostowane lokalnie — strona **nie wysyła adresu IP odwiedzających do Google**.
- ✅ Strona **nie używa ciasteczek śledzących ani analityki**, więc nie potrzebuje banera cookie.
- ℹ️ Działasz na działalności nierejestrowanej — nie musisz podawać NIP/nazwy firmy. **Gdy zarejestrujesz działalność**, dodaj w stopce: nazwę, NIP i adres (wymóg ustawowy) oraz zaktualizuj politykę prywatności.
- ℹ️ Jeśli w przyszłości dodasz formularz, Google Analytics, Facebook Pixel itp. — wróci obowiązek banera zgody na cookies i aktualizacji polityki.

> To nie jest porada prawna. Przy wątpliwościach skonsultuj się z prawnikiem.

## Podgląd lokalnie

Wystarczy otworzyć `index.html` w przeglądarce (dwuklik). Internet jest potrzebny tylko do pobrania czcionek (Google Fonts).
