# Drzewo decyzyjne i las losowy w FPGA

**Polski** · [English](README.en.md)

Sprzętowy akcelerator klasyfikatora drzewiastego (drzewo decyzyjne i las losowy) dla układu
Zynq-7000, zaprojektowany w Vitis HLS i zweryfikowany na płytce Digilent Zybo (`xc7z010clg400-1`).
Projekt zrealizowany w ramach przedmiotu **Programowanie wysokopoziomowe układów (ESL)**,
temat 14: *Drzewo decyzyjne i las losowy w sprzęcie*, rok akademicki 2026/2027.

**Autorzy:** KO, RM · **Sprawozdanie:** [PDF](docs/Sprawozdanie.pdf) ·
**Komplet wyników:** [XLSX](docs/Wyniki_ESL_ZYBO.xlsx)

## Najważniejsze wyniki

- **Zgodność bit w bit ze scikit-learn:** 0 niezgodności na 171 próbkach testowych we wszystkich
  czterech wariantach, zarówno w symulacji, jak i na płytce.
- **Wariant v1:** opóźnienie 1 takt, nowa próbka co takt (II = 1), 0 DSP, 0 BRAM,
  763 LUT (4,3% układu) po implementacji.
- **Wariant v3 (8 bitów):** ta sama dokładność co las 12-bitowy, o 22% mniej LUT i najkrótszy
  czas klasyfikacji na płytce.
- **Prawo Amdahla w praktyce:** samo obliczenie trwa 10 ns, a czas pojedynczej klasyfikacji
  wyznacza transfer danych przez AXI4-Lite.

## Spis treści

1. [Cel projektu](#cel-projektu)
2. [Model i dane](#model-i-dane)
3. [Zgodność bit w bit z modelem referencyjnym](#zgodność-bit-w-bit-z-modelem-referencyjnym)
4. [Architektura i warianty](#architektura-i-warianty)
5. [Wyniki](#wyniki)
6. [Struktura repozytorium](#struktura-repozytorium)
7. [Wymagania](#wymagania)
8. [Uruchomienie](#uruchomienie)
9. [Podział pracy](#podział-pracy)
10. [Licencja](#licencja)

## Cel projektu

Drzewo decyzyjne w każdym węźle porównuje jedną cechę z progiem. W sprzęcie oznacza to
wyłącznie komparatory: nie występują mnożenia (zerowe zużycie bloków DSP), a wszystkie
węzły mogą być obliczane jednocześnie. Celem projektu było:

- przeniesienie wytrenowanego w scikit-learn drzewa decyzyjnego, a następnie lasu losowego,
  do logiki programowalnej jako bloku IP,
- uzyskanie wyników **identycznych** z modelem referencyjnym w Pythonie,
- porównanie kolejnych wariantów architektury pod względem opóźnienia, przepustowości
  i zużycia zasobów (LUT, FF, BRAM, DSP),
- weryfikacja na płytce Zybo i porównanie z implementacją programową na procesorze ARM.

## Model i dane

| parametr | wartość |
|---|---|
| zbiór danych | Breast Cancer Wisconsin (`sklearn.datasets`) |
| liczba cech / klas / próbek | 30 / 2 / 569 |
| podział | 70% uczący, 30% testowy (171 próbek), stratyfikowany, `random_state=42` |
| drzewo | `DecisionTreeClassifier(max_depth=5)`: 27 węzłów, 14 liści |
| las | `RandomForestClassifier(n_estimators=8, max_depth=5)` |
| reprezentacja cech | liczby całkowite bez znaku, 12 bitów (wariant v3: 8 bitów) |

Cechy są skalowane metodą min-max (zakres wyznaczony na zbiorze uczącym) i kwantyzowane
do liczb całkowitych. Program na płytce korzysta z danych testowych skwantowanych
w ten sam sposób (`test_data.h`).

## Zgodność bit w bit z modelem referencyjnym

Model jest trenowany **na cechach już skwantowanych do liczb całkowitych**. Dla dowolnego
progu `t` wyznaczonego przez scikit-learn i całkowitej wartości cechy `x` zachodzi

```
x ≤ t   ⇔   x ≤ ⌊t⌋
```

Do sprzętu trafia zatem próg całkowity `⌊t⌋`, a każde porównanie daje dokładnie ten sam
wynik co w scikit-learn. Zgodność wynika z konstrukcji, a nie z doboru danych testowych.

W lesie układ stosuje głosowanie większościowe (remis rozstrzygany na korzyść klasy o niższym
numerze), podczas gdy `RandomForestClassifier.predict` uśrednia prawdopodobieństwa.
Referencją dla lasu jest więc głosowanie większościowe liczone w Pythonie na drzewach
z scikit-learn; dla użytego modelu oba sposoby dają identyczne wyniki na wszystkich próbkach.

Drzewo i las różnią się odpowiedziami na 10 próbkach testowych (przy tej samej liczbie
poprawnych klasyfikacji), a las 12- i 8-bitowy na 2 próbkach. Zero niezgodności na płytce
potwierdza więc, że każdy wariant realizuje właściwy model.

## Architektura i warianty

```mermaid
flowchart LR
    A["Python<br/>trening, kwantyzacja,<br/>eksport model.h"] --> B["Vitis HLS<br/>C++ → RTL,<br/>symulacja C"]
    B --> C["Vivado<br/>Zynq PS + IP<br/>(AXI4-Lite)"]
    C --> D["Zybo<br/>program bare-metal,<br/>test i pomiar czasu"]
```

Wszystkie cechy próbki są przekazywane jako jedno spakowane słowo przez interfejs AXI4-Lite
(12 słów 32-bitowych dla cech 12-bitowych, 8 słów dla 8-bitowych), a wynikiem funkcji jest
numer klasy. Kolejne warianty zgodnie z cyklem ulepszania wprowadzają po jednej zmianie:

| wariant | plik | opis | wynik |
|---|---|---|---|
| **v0** | `dt_v0_seq.cpp` | drzewo zapisane w ROM (BRAM), jeden węzeł = słowo 64-bitowe; przechodzenie węzeł po węźle | punkt odniesienia: 17 taktów, II = 18 |
| **v1** | `dt_v1_par.cpp` | komparator dla każdego węzła, wszystkie porównania jednocześnie; liść wybierany iloczynem porównań na ścieżce; potok `II=1` | 1 takt, II = 1, mniej LUT niż v0, brak BRAM |
| **v2** | `rf_v2_forest.cpp` | las 8 drzew w architekturze v1 liczonych równolegle + głosowanie | II = 1, +32% LUT względem v1, dokładność bez zmian |
| **v3** | `rf_v2_forest.cpp` + `gen/b8` | wariant v2 z cechami i progami 8-bitowymi | −22% LUT względem v2, dokładność bez zmian, najkrótszy czas na płytce |

## Wyniki

Zegar docelowy 100 MHz, układ `xc7z010clg400-1`, Vitis HLS i Vivado 2026.1.

### Dokładność (Python, zbiór testowy 171 próbek)

| model | float | 12 bitów | 8 bitów |
|---|---|---|---|
| drzewo, `max_depth=5` | 92,98% | 92,98% | 92,40% |
| las, 8 × `max_depth=5` | 92,98% | 92,98% | 92,98% |

Dokładność w zależności od szerokości cech (2–16 bitów) i głębokości drzewa:
[`results/sweep.md`](results/sweep.md).

### Synteza HLS

Fmax to odwrotność szacowanego okresu zegara z raportu HLS, a nie wartość zmierzona.

| wariant | opóźnienie [takty] | II [takty] | Fmax [MHz] | LUT | FF | BRAM18K | DSP |
|---|---|---|---|---|---|---|---|
| v0 | 17 | 18 | 151,0 | 1031 | 831 | 2 | 0 |
| v1 | 1 | 1 | 154,8 | 1000 | 415 | 0 | 0 |
| v2 | 2 | 1 | 153,5 | 2525 | 446 | 0 | 0 |
| v3 | 2 | 1 | 146,5 | 2387 | 334 | 0 | 0 |

### Implementacja Vivado

Cały projekt (blok IP + logika AXI) po rozmieszczeniu i trasowaniu. Wszystkie ograniczenia
czasowe dla 100 MHz są spełnione. Szacunki HLS dla lasu (v2, v3) są wyraźnie zawyżone
względem wyników po implementacji.

| wariant | LUT | LUT [%] | FF | FF [%] | BRAM18K | DSP | WNS [ns] |
|---|---|---|---|---|---|---|---|
| v0 | 915 | 5,20 | 1279 | 3,63 | 1 | 0 | 2,078 |
| v1 | 763 | 4,34 | 878 | 2,49 | 0 | 0 | 3,386 |
| v2 | 1008 | 5,73 | 909 | 2,58 | 0 | 0 | 3,256 |
| v3 | 782 | 4,44 | 796 | 2,26 | 0 | 0 | 3,909 |

### Pomiary na płytce Zybo

Program `zybo/dt_host.c`, wyniki odczytane przez UART, licznik globalny procesora 325 MHz.

| parametr | v0 | v1 | v2 | v3 |
|---|---|---|---|---|
| niezgodności układu z Pythonem | 0 / 171 | 0 / 171 | 0 / 171 | 0 / 171 |
| poprawne klasyfikacje | 159 / 171 | 159 / 171 | 159 / 171 | 159 / 171 |
| słowa AXI4-Lite na próbkę | 12 | 12 | 12 | 8 |
| przyrost licznika dla 171 próbek | 363 219 | 354 707 | 354 761 | 280 851 |
| czas układu z transferem wg licznika [ns/próbkę] | 6536 | 6382 | 6383 | 5054 |
| czas układu z transferem wg programu [ns/próbkę] | 1633 | 1595 | 1595 | 1263 |
| czas drzewa na ARM wg programu [ns/próbkę] | 118 | 118 | 118 | 116 |

Czas układu obejmuje pakowanie cech, zapisy AXI4-Lite, start, odpytywanie `ap_done`
i odczyt wyniku. Samo obliczenie w v1 to 1 takt (10 ns), więc dominuje komunikacja.
Wariant v3 jest najszybszy, bo przesyła 8 zamiast 12 słów. Pełne wykorzystanie II = 1
wymagałoby przesyłania wielu próbek naraz (np. AXI4-Stream z DMA).

**Uwaga do czasów bezwzględnych.** Czasy wypisywane przez program są ok. 4 razy mniejsze niż
wynikające z przyrostu licznika. Bardziej wiarygodne są wartości z licznika: różnica między
v0 i v1 wynosi według nich 153 ns na próbkę, co odpowiada 16 dodatkowym taktom v0 przy
100 MHz (160 ns), podczas gdy według programu tylko 38 ns. Prawdopodobną przyczyną jest
przeliczanie taktów na nanosekundy w programie (stała `COUNTS_PER_SECOND` z biblioteki
xiltimer). Wszystkie czasy z programu są zaniżone w tej samej proporcji, więc porównania
względne pozostają poprawne. Czas na ARM dotyczy pojedynczego drzewa (także dla v2 i v3),
program skompilowano z `-O0`.

## Struktura repozytorium

```
├── python/
│   ├── train_export.py     trening, kwantyzacja, eksport modelu i danych testowych do C++
│   └── hls_report.py       zestawienie wyników syntezy wszystkich wariantów
├── gen/
│   ├── b12/                model 12-bitowy: model.h, test_data.h, test_data.npz, summary.json
│   └── b8/                 model 8-bitowy (wariant v3)
├── hls/
│   ├── dt.h                typy wspólne (ap_uint) i deklaracje funkcji
│   ├── dt_v0_seq.cpp       wariant v0
│   ├── dt_v1_par.cpp       wariant v1
│   ├── rf_v2_forest.cpp    warianty v2 i v3
│   ├── tb.cpp              testbench (zgodność bit w bit z Pythonem)
│   ├── run_hls.tcl         symulacja C, synteza, kosymulacja i eksport IP
│   └── run_csim.sh         symulacja C kompilatorem g++
├── vivado/
│   └── build_bd.tcl        projekt blokowy Zynq + IP, bitstream, platforma .xsa
├── zybo/
│   └── dt_host.c           program bare-metal na procesor ARM
├── results/
│   ├── sweep.md            dokładność a szerokość cech i głębokość drzewa
│   └── hls_results.md      zestawienie wyników syntezy HLS
└── docs/
    ├── Sprawozdanie.pdf    sprawozdanie z projektu
    └── Wyniki_ESL_ZYBO.xlsx  komplet wyników: HLS, Vivado, pomiary na płytce
```

Pliki w `gen/` są generowane przez `train_export.py` i dołączone do repozytorium, aby kod HLS
można było syntetyzować bez uruchamiania Pythona.

## Wymagania

- AMD Vivado i Vitis (wyniki uzyskano w wersji 2026.1; skrypty HLS i Vivado obsługują wersje
  od 2020.2, program na płytce korzysta z biblioteki xiltimer z nowego środowiska Vitis)
- Python 3.8+ z pakietami `numpy` i `scikit-learn`
- płytka Digilent Zybo / Zybo Z7-10 (`xc7z010`); skrypty obsługują też Zybo Z7-20 (`xc7z020`)
- pliki płytek Digilent dla Vivado ([Digilent/vivado-boards](https://github.com/Digilent/vivado-boards):
  zawartość katalogu `new/board_files` należy skopiować do `<Vivado>/data/boards/board_files`)
- terminal szeregowy (np. PuTTY, Tera Term) do odczytu wyników z UART

## Uruchomienie

```bash
git clone https://github.com/Sirkorn707/esl-tree-project.git
cd esl-tree-project
```

### 1. Model (opcjonalnie, pliki w `gen/` są już wygenerowane)

```bash
pip install numpy scikit-learn
python3 python/train_export.py              # gen/b12
python3 python/train_export.py --bits 8     # gen/b8
python3 python/train_export.py --sweep      # results/sweep.md
```

Parametry: `--dataset`, `--depth`, `--trees`, `--forest-depth`, `--bits`, `--seed`.

### 2. Vitis HLS

```bash
cd hls
vitis-run --mode hls --tcl run_hls.tcl      # Vitis 2024.1 i nowsze (w tym 2026.1)
vitis_hls -f run_hls.tcl                    # Vitis HLS 2020.2–2023.2
cd .. && python3 python/hls_report.py       # results/hls_results.md
```

Zmienne środowiskowe: `VARIANTS="v0 v1"` ogranicza listę wariantów, `COSIM=0` pomija
kosymulację, `PART=xc7z020clg400-1` wybiera układ Zybo Z7-20 (domyślnie `xc7z010clg400-1`).

Konfiguracja w GUI: funkcja główna `dt_v0`, `dt_v1` lub `rf_v2`; w polu CFLAGS pliku źródłowego
i testbencha `-I<repo>/gen/b12` (dla v3: `gen/b8`); testbench dodatkowo `-DVARIANT=0|1|2`;
część `xc7z010clg400-1`, okres zegara 10 ns.

Szybka symulacja C bez Vitis (wymaga nagłówków `ap_int.h`):

```bash
AP_INCLUDE=<ścieżka>/include hls/run_csim.sh
```

### 3. Vivado

```bash
cd vivado
vivado -mode batch -source build_bd.tcl -tclargs v1 zybo-z7-10     # Zybo Z7-10
vivado -mode batch -source build_bd.tcl -tclargs v1 zybo           # Zybo (pierwsza wersja)
vivado -mode batch -source build_bd.tcl -tclargs v1                # Zybo Z7-20
```

Skrypt tworzy projekt blokowy (Zynq PS z ustawieniami płytki + IP z HLS na `M_AXI_GP0`),
generuje bitstream i zapisuje platformę sprzętową `vivado/out/dt_v1.xsa` (z bitstreamem)
oraz raporty zasobów i taktowania po implementacji. Równoważnie w GUI: projekt z płytką Zybo →
ZYNQ7 Processing System → Run Block Automation → dodanie IP z HLS → Run Connection Automation →
Create HDL Wrapper → Generate Bitstream → File › Export › Export Hardware (Include bitstream).

### 4. Program na Zybo (Vitis, bare-metal)

1. W Vitis utworzyć komponent platformy z pliku `.xsa` (system *standalone*, procesor
   `ps7_cortexa9_0`) i go zbudować.
2. Utworzyć komponent aplikacji z szablonu *Empty Application (C)* dla tej platformy.
3. Do katalogu `src` aplikacji skopiować `zybo/dt_host.c` oraz `gen/b12/model.h`
   i `gen/b12/test_data.h` (dla v3: pliki z `gen/b8`).
4. W `dt_host.c` ustawić `DT_VARIANT` (0, 1 lub 2 dla v2/v3) oraz `DT_BASEADDR` zgodnie
   z adresem IP w Address Editor w Vivado (w tym projekcie `0x40000000`), a następnie
   zbudować aplikację.
5. Podłączyć płytkę przez micro-USB (zworka bootowania w pozycji JTAG), otworzyć terminal
   szeregowy 115200 8N1 i uruchomić aplikację. Vitis wgrywa bitstream i program.

Wynik dla wariantu v1:

```
=== ESL temat 14: wariant 1, cechy 12-bitowe, 171 probek ===
IP @ 0x40000000, ap_return 0x10, xp 0x18 (12 slow)
DEBUG: t0=1441410, t1=1796117, ticks=354707, freq=325000000
Niezgodnosci HW vs Python: 0
Dokladnosc HW: 159/171 (92.9%)
Czas na probke: HW (z transferem AXI-Lite) 1595 ns, SW drzewo na ARM 118 ns
Kontrola SW vs Python: 0 niezgodnosci
TEST OK
```

## Podział pracy

| osoba | zakres |
|---|---|
| KO | model i weryfikacja: trening i eksport modelu, analiza dokładności, program na płytkę i pomiary |
| RM | implementacja sprzętowa: synteza HLS, projekt w Vivado, analiza zasobów i czasu |

Wyniki, sprawozdanie i prezentację przygotowano wspólnie.

## Licencja

Projekt udostępniono na licencji [MIT](LICENSE).
