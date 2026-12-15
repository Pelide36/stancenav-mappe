# Mappe di StanceNav

Mappe offline per StanceNav, il navigatore per auto ribassate. Coprono l'Italia: strade per calcolare i percorsi, più ostacoli e stato del fondo.

**Non serve scaricare niente da qui:** l'app prende la mappa dalle [release](../../releases) e la tiene aggiornata.

## Cosa c'è in una release
| File | Contenuto |
|---|---|
| `index.json` | versione, data dei dati e SHA-256 di ogni parte |
| `manifest.json` | descrizione della mappa, area coperta e SHA-256 dei file interi |
| `routing.tar.NN.gz` | grafo stradale per [Valhalla](https://github.com/valhalla/valhalla), diviso in parti |
| `stance.db.NN.gz` | dossi, attraversamenti rialzati, fondo stradale e stime (SQLite), diviso in parti |

Ogni parte è compressa da sola con gzip: aperte e unite in ordine danno il file originale.

## Dati e licenza
© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Estratto di [Geofabrik](https://download.geofabrik.de/).

Le mappe sono database derivati da OpenStreetMap, distribuiti con licenza [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Ostacoli, fondo e tempi possono essere incompleti o sbagliati: alcuni sono stime. Gli errori sulla mappa si correggono su [OpenStreetMap](https://www.openstreetmap.org/).
