# Francia, la media dei sondaggi per le presidenziali 2027 (primo turno)

| Dataviz | Cartella |
|---|---|
| L’andamento dei candidati nei sondaggi (tooltip con partito e orientamento) | `media-sondaggi/` |
| I primi due nei sondaggi, confronto 2022 e 2027 per giorni al voto | `confronto-2022/` |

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

## Riepilogo del lavoro (3 dicembre 2026)
- **Dati aggiornati**: riscaricate le pagine Wikipedia (francese e inglese); Poliwave resta quello copiato il 22 novembre (si aggiorna solo incollando di nuovo la tabella). 62 sondaggi del 2026, ultimo Ifop del 27-30 novembre; la media arriva al 28 novembre. Corretto un doppione (Cluster 17 / Cluster17, scritto in modo diverso nelle due pagine). Rigenerati `media.csv`, `sondaggi.csv` e `confronto-2022.csv`.
- **Grafico dei candidati**: nel tooltip ogni candidato ha nome, partito e orientamento politico; sotto il grafico l’elenco con partito, traduzione e orientamento. Mostrati i sette candidati con almeno il 3% nell’ultima media (tolto Zemmour, ora al 2,5%).
- **Confronto 2022-2027**: i primi due candidati (2022 Macron e Le Pen, 2027 Le Pen e Mélenchon) con asse x in giorni che mancano al primo turno (10 aprile 2022, 18 aprile 2027). A 141 giorni dal voto Le Pen è al 32,3% (nel 2022, 16,9%) e Mélenchon al 17,7% (Macron 2022, 23,6%).
- **Limiti**: l’orientamento politico è una sintesi della redazione; le medie sono stime con margine al 95% (±); il modello (filtro di Kalman con correzione per istituto) non è agganciato ai risultati elettorali passati.
