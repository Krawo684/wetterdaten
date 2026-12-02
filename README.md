# Wetterdaten für Deutschland (Regionsmittel)

Wetterprognosen und Reanalyse für Deutschland (plus 50 km Rand), als Regionsmittel in Parquet.
Fester, einmaliger Stand bis einschließlich **31.10.2026**; das Repo wird nicht aktualisiert.

| Ordner | Inhalt | Läufe (UTC) | Zeitraum |
|---|---|---|---|
| `data/ifs_ens_stats` | ECMWF IFS-Ensemble: Kontrolllauf, Mittel, Streuung (1, 5 und 25 Regionen) | 00 | ab 2024-04 |
| `data/ifs_ens_members` | dasselbe, alle 51 Varianten einzeln (nur 1 und 5 Regionen) | 00 | ab 2024-04 |
| `data/gfs` | NOAA GFS | 00 | ab 2024-04 |
| `data/icon_eu` | DWD ICON-EU | 00, 06 | ab 2026-02 |
| `data/icon_d2` | DWD ICON-D2 (Wind 10 m, Strahlung direkt/diffus); bis 2026-06 drei Läufe am Tag, danach alle acht | 00–21, alle 3 h | ab 2025-07-27 |
| `data/mosmix` | DWD MOSMIX_L (Stationsprognose), gemittelt auf 1 und 5 Regionen; eine Datei je Prognosezeitpunkt, siehe unten | 03 | ab 2026-05-14 |
| `data/era5` | ERA5-Reanalyse (tatsächliches Wetter) | stündlich | ab 2023-01 |

Je Monat eine Datei `YYYY-MM.parquet` (Monat des Laufstarts, bei ERA5 des Wetters).

## Spalten

- `run_init`, `valid_time`: Laufstart und Gültigkeitszeit in UTC; `step_minutes`: Vorlauf.
- `c`: Anzahl der Regionen (1 = ganz Deutschland, 5, 25); `cluster`: Region, gezählt von 0.
  `regionen.csv` nennt je Region den Schwerpunkt.
- `wind_speed_10m/80m/100m` (m/s): je Gitterpunkt aus u und v berechnet, danach gemittelt.
- `temperature_2m` (°C), `cloud_cover` (0 bis 1).
- `sw_global`, `sw_direct`, `sw_diffuse`, `sw_direct_horizontal` (W/m²): Mittel über den Abschnitt, der bei `valid_time`
  **endet**. Beim Schritt 0 fehlt der Wert.
- IFS-Statistik: Endungen `_ctrl`, `_mean`, `_std`. Bei den Varianten steht die Nummer in `member`.

Reichweite und Schrittweite: IFS bis 192 h, alle 3 h (nach 144 h: 6 h); GFS bis 192 h, stündlich (nach 120 h: 3 h);
ICON-EU bis 120 h, stündlich (nach 78 h: 3 h).

ICON-D2: Wind steht stündlich, Strahlung viertelstündlich, beide in einer Tabelle; die jeweils anderen Zeilen sind leer.
ICON-D2-Strahlung ist das Mittel über die Viertelstunde, die bei `valid_time` **beginnt**.

**MOSMIX** hat ein anderes Format: breite Tabelle je Prognosezeitpunkt (`mosmix_D-7`, `mosmix_D-3`, `mosmix_D-1_11`),
eine Zeile je Viertelstunde des Liefertags. `as_of` ist der Prognosezeitpunkt (UTC), benutzt ist der jüngste
03-UTC-Lauf, der dann fertig war (`mosmix_run_age_h`). Spalten `mosmix_<größe>_c<anzahl>_<region>`; `_error` sind die
Fehlerschätzer des DWD. Kein Wind in 100 m, kein Winter (Beginn Mai 2026).

## Benutzen

```python
import pandas as pd
df = pd.read_parquet("data/ifs_ens_stats/")          # alle Monate
de = df[df.c == 1]                                    # Deutschlandmittel
```

## Was man wissen muss

- **Zeitstempel ist nicht Verfügbarkeit.** Ein 00-UTC-Lauf ist erst Stunden später veröffentlicht
  (IFS-Ensemble bei dynamical.org etwa ab 08:30 UTC vollständig). Für eine Prognose nur Läufe benutzen, die am
  Prognosezeitpunkt schon da waren.
- **ERA5 ist kein Prognosewetter.** Es liegt erst Tage später vor und eignet sich nur als Vergleich oder als
  Referenz mit perfektem Wetter, nicht als Eingang einer echten Prognose.
- ERA5 liegt im Ausschnitt 47–56 °N; die südlichste Gitterreihe (46,75 °N) nimmt den nächsten ERA5-Punkt bei 47 °N.
- IFS-Variante 0 ist bis 2026-05-12 der Kontrolllauf, danach der Hauptlauf.
- Einzelne IFS-Läufe haben leere Strahlungswerte an wenigen Gitterpunkten; sie sind beim Mitteln ausgelassen.

Quellen und Lizenzen: siehe `LIZENZEN.md`.
