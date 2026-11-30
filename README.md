# Francia, la media dei sondaggi per le presidenziali 2027 (primo turno)

| Dataviz | Cartella |
|---|---|
| L’andamento dei candidati nei sondaggi | `media-sondaggi/` |
| Le Pen, il confronto con il 2022 | `confronto-2022/` |

## Dati
- `data/media.csv`: media giornaliera per candidato e margine al 95% (±), in %.
- `data/sondaggi.csv`: i singoli sondaggi usati (data = metà del periodo di rilevazione), con il numero di ipotesi pubblicate e i valori dello scenario usato.

## Fonte e metodo
- Sondaggi: unione di tre fonti, dal 2026: Wikipedia francese ("Liste de sondages sur l'élection présidentielle française de 2027", base), Wikipedia inglese ("Opinion polling for the 2027 French presidential election") e Poliwave. Stesso istituto e data di fine entro un giorno = stesso sondaggio; per ogni sondaggio si usa la fonte che riporta più candidati.
- Per ogni sondaggio con più ipotesi di candidature si usa lo scenario con più candidati (a parità, il primo pubblicato).
- Media: filtro di Kalman (local level, come l'Eurosondaggio di Eunews) con errore di campionamento p(1−p)/n più un errore minimo di metodo e correzione per istituto (house effect). Nessun ancoraggio al voto del 2022.
- Il calcolo è in `sondaggi_francia/wikipedia/kalman_fr.py` (fuori da questa repository).

## Confronto con il 2022
- `data/confronto-2022.csv`: medie 2022 e 2027 per giorni mancanti al primo turno. Sondaggi 2021-2022 da Wikipedia inglese, stesso modello; rilevazioni sovrapposte dello stesso istituto contate una volta.
