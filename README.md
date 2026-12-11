# Sportaround · lo sport dal vivo vicino a te

Web app a mappa: apri, e vedi le partite e le gare dei prossimi giorni intorno a te (o nella città che cerchi):
cosa si gioca, dove e quando (Italia e fascia di circa 150 km oltre confine: Francia, Svizzera, Austria, Slovenia, Monaco, Liechtenstein), con il link ai biglietti e il canale TV per chi non può andare.

Progetto separato da [Posto in Tribuna](https://www.instagram.com/postointribuna/), che viene citata in ogni scheda
evento come guida allo sport in TV.

## Com'è fatta (versione 1)

| File | A cosa serve |
| --- | --- |
| `index.html` | Tutta l'app: mappa OpenStreetMap (Leaflet), filtri per sport, data e distanza, «vicino a me», ricerca di città o squadre, scheda evento |
| `eventi.json` | Gli eventi e gli impianti (con coordinate). È l'unico file da aggiornare |
| `manifest.webmanifest`, `sw.js`, `icona-*` | Installazione sulla schermata Home e funzionamento senza rete |

Costo zero: GitHub Pages per l'hosting, tessere della mappa di OpenStreetMap, ricerca delle città con Nominatim
(OpenStreetMap). Niente server, niente account, niente store.

## Come aggiungere un evento

In `eventi.json`, dentro `"eventi"`, una riga così:

```json
{"sport": "calcio", "comp": "Serie A · 15ª giornata", "titolo": "Inter - Torino", "inizio": "2026-12-13T15:00",
 "imp": "sansiro", "tv": ["DAZN"], "biglietti": "https://www.inter.it"}
```

- `imp` è la chiave di un impianto in `"impianti"` (nome, città, latitudine, longitudine e, se non è in Italia, `paese`: FR, CH, AT, SI, MC, LI, SM). Se l'impianto è nuovo, aggiungilo lì.
- `genere` (facoltativo): `"F"` per una gara femminile se non si capisce già da «femminile»/«Women» nel nome.
- `"daConfermare": true` quando l'orario non è ufficiale: nell'app compare con «~» e un avviso.
- Senza `biglietti` l'app mostra «Cerca i biglietti» (ricerca Google).
- `sport` può essere: `calcio`, `pallavolo`, `basket`, `invernali`, `hockey`, `curling`, `rugby`, `pallamano`, `pallanuoto`, `padel`, `ciclismo`, `atletica`, `motori`, `altro`.
- `dettaglio` (facoltativo): una riga in più, es. «2ª manche alle 13:30».

## Prossime versioni

1. Aggiornamento settimanale automatico di `eventi.json` (richiesta di modifica su GitHub da approvare dal telefono).
2. Modulo «Segnala un evento» per società e organizzatori, con approvazione prima della pubblicazione.
3. Calendari ufficiali da federazioni e comitati regionali.
