# futbolveri

Football-Data.co.uk futbol n?tic?l?ri arxivi (CSV).

## M?nb?
- Main leagues: https://football-data.co.uk/downloadm.php
- Extra leagues: https://football-data.co.uk/data.php (`/new/<CODE>.csv`)
- Notes/key: https://football-data.co.uk/notes.txt

## Struktura
- `Country/League/<season>_<DIV>.csv` ? ?sas liqalar (m?vs?m-fayl).
- `Country/<League>/<CODE>.csv` ? ?lav? liqalar (b?t?n tarix?? t?k faylda).

## Qeyd
- 2026-12-07: `Italy/Serie_A/2627_I1.csv` v? `Turkey/Super_Lig/2627_T1.csv` ???n t?sdiql?nmi? bitmi? oyunlar lokal ?lav? edilib (upstream h?l? yenil?nm?mi?di); sonrak? refresh zaman? bu s?tirl?r saxlan?l?b.
- Yenil?nm? tarixi: 2026-12-13 (football-data.co.uk "Updated: 11/12/26" ?sas?nda; 2627 main + extra CSV-l?r yoxlan?ld?, yaln?z MEX.csv +1 oyun).
