# Modułowy szablon publikacji naukowych

Szablon LaTeX do artykułów, raportów i prac dyplomowych, oparty na klasie
`memoir`. Korzysta z **pdfLaTeX i Bibera**, obsługuje polski i angielski,
a treść oddziela od metadanych i ustawień składu. Wszystkie warianty
korzystają z tej samej preambuły; profil wybiera się w `doc.tex`.

## Szybki start

1. Utwórz własne repozytorium z tego szablonu (na GitHubie: **Use this
   template**, jeśli repozytorium ma włączoną tę opcję) lub skopiuj projekt.
2. Zainstaluj narzędzia opisane w sekcji [Wymagania](#wymagania).
3. Otwórz **cały katalog projektu** w VS Code i zainstaluj polecane
   rozszerzenie **LaTeX Workshop** (`James-Yu.latex-workshop`).
4. W `doc.tex` wybierz profil, zmieniając wartość w jednej linii:

   ```tex
   \providecommand{\DocumentProfile}{article}
   ```

   | Wartość | Struktura treści | Pliki do edycji |
   | --- | --- | --- |
   | `article` (domyślnie) | Sekcje, tytuł nad tekstem | `content/article.tex` |
   | `thesis` | Rozdziały, osobna strona tytułowa z danymi dyplomu | `content/chapters/` |
   | `report` | Rozdziały, osobna strona tytułowa | `content/chapters/` |

5. Uzupełnij `config/metadata.tex` (tytuł, autor, instytucja, słowa
   kluczowe; dla dyplomu również kierunek i opiekun). Rodzaj dyplomu
   określa `\DocumentType`, np. `Praca inżynierska`.
6. W `config/document.tex` wybierz język, druk jedno- lub dwustronny
   i potrzebne części dokumentu. Zastąp znaczniki `\todo{...}` w treści
   i streszczeniach oraz demonstracyjną literaturę własnymi materiałami.
7. Otwórz `doc.tex` i zapisz go albo uruchom **LaTeX Workshop: Build LaTeX
   project** (`Ctrl+Alt+B`). Wynik znajdziesz w **`build/doc.pdf`**.
   Podgląd: **LaTeX Workshop: View LaTeX PDF file** (`Ctrl+Alt+V`).

## Wymagania

Zainstaluj jedną kompletną dystrybucję: **TeX Live** (na macOS także
MacTeX) albo **MiKTeX**. Dla recept ogólnych polecenia `pdflatex` i `biber`
muszą być dostępne w `PATH` procesu VS Code; recepta MiKTeX Linux używa
bezpośrednich ścieżek opisanych niżej. Do kompilacji poleceniem `latexmk -pdf` potrzebne
są dodatkowo Latexmk i Perl. Samo rozszerzenie edytora ani pojedynczy
program `pdftex` nie wystarczą.

Potrzebne pakiety obejmują `memoir`, `babel` z polskim i angielskim,
`tgtermes`, `txfonts` (font maszynowy `txtt`), `graphicx`, `tabularx`,
`subcaption`, `enumitem`, `etoolbox`, `listings`, `biblatex` i `hyperref`
wraz z zależnościami oraz polskimi wzorcami dzielenia wyrazów. Biber
musi być zgodny z zainstalowanym `biblatex`. Szablon nie wymaga
`shell-escape` ani Pythona.

Przed użyciem recept ogólnych lub kompilacją w terminalu sprawdź:

```sh
pdflatex --version
biber --version
latexmk -v
```

Ostatnie polecenie jest potrzebne tylko dla recepty Latexmk. Po instalacji
lub zmianie `PATH` zamknij wszystkie okna VS Code i uruchom edytor ponownie.
Przy równoległych instalacjach TeX Live i MiKTeX sprawdź, z której
dystrybucji pochodzą polecenia; unikaj przypadkowego mieszania narzędzi.

## Kompilacja w VS Code

Ustawienia w `.vscode/settings.json` włączają budowanie **przy zapisie
pliku `.tex`**. Recepty pdfLaTeX z Biberem wykonują:

```text
pdfLaTeX → Biber → pdfLaTeX → pdfLaTeX
```

To pełny przebieg obejmujący bibliografię, spisy i odwołania, bez wymagania
Latexmk. W tym projekcie wybrana jest recepta **MiKTeX Linux (pdfLaTeX +
Biber)**. Wywołuje bezpośrednio `/opt/miktex/bin/miktex-pdftex` z opcją
`-undump=pdflatex` oraz Biber z katalogu
`$HOME/.miktex/texmfs/install/executables/linux-x86_64/biber/`. Działa także
wtedy, gdy brakuje dowiązań MiKTeX w `PATH`, a systemowe `pdflatex`
wskazuje inną, niekompletną instalację TeX Live.

**Po skopiowaniu szablonu na inny komputer** ustaw
`latex-workshop.latex.recipe.default` na `first`, aby używać ogólnej
recepty **pdfLaTeX + Biber + pdfLaTeX x2** z poleceniami z `PATH`, albo
na **latexmk (pdfLaTeX + Biber)**, aby automatycznie dobierać liczbę
przebiegów. Receptę można jednorazowo uruchomić przez **LaTeX Workshop:
Build with recipe**. Wybór ten nie zmienia kompilacji w terminalu.
Znaczenie ustawień opisuje [dokumentacja LaTeX Workshop](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile).

Komentarze `% !TeX root = ...` kierują edytor z plików treści,
konfiguracji i stylów do `doc.tex`. Dzięki temu zapis rozdziału nie
przełącza dokumentu na domyślny profil `main.tex`. Do nowych plików dodaj
analogiczny komentarz ze ścieżką względną, np. dla rozdziału:

```tex
% !TeX root = ../../doc.tex
```

`main.tex` zawiera wspólną strukturę dokumentu. Można go kompilować
bezpośrednio w terminalu jako raport (`build/main.pdf`); w VS Code plikiem
użytkownika pozostaje `doc.tex`. Nie ma osobnych plików wejściowych
`article.tex` ani `thesis.tex`.

## Kompilacja w terminalu

Wszystkie polecenia uruchamiaj z katalogu projektu. `.latexmkrc` wybiera
pdfLaTeX i zapis do `build/`; Latexmk wykrywa potrzebę uruchomienia Bibera.

```sh
latexmk -pdf doc.tex
```

Bez Latexmk (po utworzeniu katalogu `build/`):

```sh
mkdir -p build
pdflatex -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -recorder -output-directory=build doc.tex
biber --input-directory=build --output-directory=build doc
pdflatex -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -recorder -output-directory=build doc.tex
pdflatex -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -recorder -output-directory=build doc.tex
```

W PowerShell zamiast `mkdir -p build` można użyć
`New-Item -ItemType Directory -Force build`. Zatrzymaj kompilację i popraw
błąd, jeśli którykolwiek etap zakończy się niepowodzeniem.

Profil można też wybrać na potrzeby pojedynczej kompilacji, bez edycji
`doc.tex` (przykład dla Bash):

```sh
latexmk -pdf -jobname=thesis -usepretex='\def\DocumentProfile{thesis}' doc.tex
```

Czyszczenie plików pomocniczych: `latexmk -c doc.tex`. Wariant
`latexmk -C doc.tex` usuwa również PDF. Po zmianie profilu sprawdź cały
dokument i zaczekaj na zakończenie wszystkich przebiegów.

## Struktura projektu

```text
doc.tex                     wybór profilu i plik główny w VS Code
main.tex                    wspólna struktura dokumentu
config/
  document.tex              profil domyślny, język, druk, opcjonalne części
  metadata.tex              dane autora i publikacji
  language.tex              kodowanie, Babel, nazwy elementów
  fonts.tex                 fonty tekstu i kodu
  layout.tex                marginesy, interlinia i akapity
  bibliography.tex          styl cytowań i baza literatury
  links.tex                 hiperłącza i metadane PDF
styles/                     moduły składu i makra; kolejność: preamble.tex
content/
  frontmatter.tex           kolejność części wstępnych
  frontmatter/              streszczenia PL/EN i skróty
  body.tex                  wybór i kolejność plików treści
  article.tex               sekcje artykułu
  chapters/                 rozdziały raportu lub dyplomu
  appendices/               dodatki
examples/                   przykłady równania, tabeli, rysunku i kodu
bibliography/references.bib  domyślna baza literatury
assets/figures/             własne ilustracje
.latexmkrc                  ustawienia kompilacji przez Latexmk
.vscode/                    recepty i polecane rozszerzenia
AGENTS.md                   instrukcje dla narzędzi AI pracujących w repo
build/                      wygenerowane PDF i pliki pomocnicze (poza Git)
```

## Dostosowanie treści i składu

Przełączniki w `config/document.tex`, np. `\IncludeFigurestrue` lub
`\IncludeFiguresfalse`, sterują streszczeniami, spisami, skrótami,
dodatkami i obsługą kodu. Raport i dyplom domyślnie mają streszczenia,
spis treści i dodatek z przykładami. Artykuł pomija spis treści i dodatek.
Końcowy blok `\ifArticle` ustala te dwa wyjątki; tam zmień je dla artykułu.
Przy `\IncludeCodefalse` usuń lub osłoń także własne listingi.

Nowy rozdział dodaj w `content/chapters/` i dopisz jego `\input{...}`
w `content/body.tex`. Rozdziały używają `\chapter`, artykuł — `\section`.
Ścieżki w poleceniach LaTeX licz od katalogu projektu. Pliki w `examples/`
są demonstracją składu, a nie wynikami badań; przed publikacją wyłącz
przykładowy dodatek lub zastąp go własnym.

`\DocumentLanguage` przyjmuje `polish` lub `english`; przełącza Babel,
dzielenie wyrazów i automatyczne nazwy. Treść, metadane i podpisy trzeba
przetłumaczyć samodzielnie. Streszczenia są w osobnych plikach PL i EN.
`\DocumentSides` przyjmuje `oneside` albo `twoside`; w trybie dwustronnym
mogą wystąpić celowe puste strony przed rozdziałami.

W `styles/commands.tex` znajdują się makra:

- `\todo{brakująca treść}` — widoczny znacznik do usunięcia przed publikacją;
- `\eng{termin}` — angielski odpowiednik terminu w polskim tekście;
- `\captionsource{podpis}{źródło}` — podpis ze źródłem pomijanym w spisie.

Ilustracje PDF, PNG i JPG umieszczaj w `assets/figures/`, np.
`\includegraphics[width=.8\linewidth]{nazwa-pliku.pdf}`. Przykłady pokazują
podpisy ze źródłem, etykiety, odwołania, `tabularx`, wzór i listing
z polskimi znakami. Ilustracje i tabele przywołuj w tekście.

Literaturę zapisuj w `bibliography/references.bib` i cytuj przez
`\cite{klucz}`. Domyślnie cytowania są numeryczne, a wykaz sortowany
alfabetycznie (`sorting=nyt`). Kolejność cytowania uzyskasz przez
`sorting=none` w `config/bibliography.tex`. Do wykazu trafiają przywołane
źródła. Rekord `example` demonstruje mechanizm cytowania;
zastąp go zweryfikowaną literaturą własnego tematu i zaktualizuj cytowania.

Układ domyślny: A4, 12 pkt, jedna kolumna, pojedyncza interlinia i boczne
marginesy 2,5 cm. Font tekstowy to **TeX Gyre Termes**, a nie Times New
Roman. Profil `thesis` nie potwierdza zgodności z wymogami uczelni.
Ustawienia trzeba dostosować do dostarczonych wymagań; dla czasopisma
wymagającego własnej klasy należy skorzystać z szablonu wydawcy.
