# dr n. med. Karolina Jakubiec-Wiśniewska — strona prezentacyjna

Jednostronicowa wizytówka lekarki: ginekolożki i położniczki z Krakowa.
Czysty HTML, CSS i JavaScript — bez frameworków, bez builda, bez `npm install`.

---

## Struktura

```
.
├── index.html            ← cała treść strony
├── assets/
│   ├── css/style.css     ← style (tokeny kolorów i typografii na górze pliku)
│   ├── js/app.js         ← losowanie opinii, animacja USG, scroll reveal
│   └── favicon.svg
├── .nojekyll             ← wyłącza przetwarzanie Jekyllem na GitHub Pages
├── .gitignore
└── README.md
```

Strona jest w pełni statyczna — żeby ją obejrzeć lokalnie, wystarczy
dwukrotnie kliknąć `index.html`.

---

## Publikacja na GitHub Pages

Poniżej dwa warianty. **Wybierz wariant A**, jeśli chcesz mieć całkowitą
pewność, że ta strona nigdzie nie zderzy się z Twoim cennikiem.

### Wariant A — osobne repozytorium (zalecany)

Strona żyje we własnym repo, więc fizycznie nie ma jak trafić do tego
samego katalogu co inny projekt.

1. Na GitHubie: **New repository** → nazwa np. `dr-karolina`, widoczność
   **Public** (Pages dla prywatnych repo wymaga płatnego planu), **bez**
   zaznaczania „Add a README file".
2. W terminalu, w katalogu z tymi plikami:

   ```bash
   git init
   git add .
   git commit -m "Strona prezentacyjna dr Jakubiec-Wisniewskiej"
   git branch -M main
   git remote add origin https://github.com/TWOJ-LOGIN/dr-karolina.git
   git push -u origin main
   ```

3. W repo: **Settings → Pages**. W sekcji *Build and deployment* ustaw
   **Source: Deploy from a branch**, **Branch: `main`**, **Folder: `/ (root)`**
   → **Save**.
4. Po 1–2 minutach strona żyje pod adresem:

   ```
   https://TWOJ-LOGIN.github.io/dr-karolina/
   ```

### Wariant B — podkatalog w repo, które już masz

Jeśli wolisz trzymać wszystko w jednym repo obok cennika, wrzuć te pliki
do **własnego, osobnego katalogu** — nigdy do korzenia repo i nigdy do
katalogu, w którym leży cennik.

```
twoje-repo/
├── cennik/          ← zostaje nietknięty
│   └── index.html
└── dr-karolina/     ← tu wgrywasz zawartość tego folderu
    ├── index.html
    └── assets/
```

```bash
cd twoje-repo
mkdir dr-karolina
cp -r /sciezka/do/tych/plikow/* dr-karolina/
git add dr-karolina
git commit -m "Dodaje strone dr Jakubiec-Wisniewskiej"
git push
```

Adres: `https://TWOJ-LOGIN.github.io/twoje-repo/dr-karolina/`

**Dlaczego to bezpieczne:** wszystkie ścieżki w `index.html` są względne
(`assets/css/style.css`, a nie `/assets/css/style.css`), więc strona
działa w dowolnym podkatalogu. Nazwy plików CSS i JS też są schowane
w `assets/`, więc nie nadpiszą żadnego `style.css` z cennika.

**Jedyna wspólna rzecz:** plik `.nojekyll` musi leżeć w **korzeniu repo**,
nie w podkatalogu. Jeśli go tam jeszcze nie masz — przenieś go poziom wyżej.

---

## Co jest warte podmiany

| Element | Gdzie | Uwaga |
|---|---|---|
| Zdjęcie | `index.html`, `id="portrait"` | Teraz ładuje się z serwera ZnanyLekarz. Jeśli chcesz uniezależnić stronę, wrzuć plik do `assets/img/` i podmień `src`. Gdy obrazek się nie wczyta, automatycznie pokaże się monogram „KJW". |
| Opinie | `assets/js/app.js`, tablica `REVIEWS` | Każdy wpis to `{t: treść, w: kto, d: kiedy, s: usługa, v: weryfikacja}`. Dopisanie kolejnej opinii nie wymaga żadnych innych zmian — kropki i licznik dostosują się same. |
| Kolory i typografia | `assets/css/style.css`, blok `:root` | Cała paleta i trzy kroje pisma siedzą w zmiennych CSS na samej górze. |
| Ceny | `index.html`, sekcja `price-list` | Zwykłe wiersze HTML. |

---

## Dwie rzeczy na koniec

- **Opinie są streszczeniami** napisanymi własnymi słowami, nie kopiami
  wpisów z ZnanyLekarz — oryginalne treści są chronione prawem autorskim.
  Informacja o tym jest w stopce strony i lepiej jej nie usuwać.
- **To strona nieoficjalna.** Jeśli miałaby stać się realną wizytówką
  lekarki, warto pokazać jej stronę przed publikacją — chodzi zarówno
  o zgodę na wykorzystanie zdjęcia, jak i o to, że przy usługach
  medycznych obowiązują ograniczenia w reklamie.
