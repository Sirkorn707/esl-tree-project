# Wyniki syntezy HLS (xc7z010clg400-1, zegar 10 ns, Vitis HLS 2026.1)

| wariant | opis | opóźnienie [takty] | II [takty] | okres zegara [ns] | LUT | FF | BRAM18K | DSP | dokładność |
|---|---|---|---|---|---|---|---|---|---|
| v0 | drzewo w ROM, węzeł po węźle (12 bit) | 17 | 18 | 6.622 | 1031 | 831 | 2 | 0 | 0.9298 |
| v1 | wszystkie porównania naraz (12 bit) | 1 | 1 | 6.459 | 1000 | 415 | 0 | 0 | 0.9298 |
| v2 | las 8 drzew + głosowanie (12 bit) | 2 | 1 | 6.515 | 2525 | 446 | 0 | 0 | 0.9298 |
| v3 | las 8 drzew + głosowanie (8 bit) | 2 | 1 | 6.827 | 2387 | 334 | 0 | 0 | 0.9298 |
