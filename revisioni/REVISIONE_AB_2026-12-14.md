# Revisione scientifica e redazionale del 14 dicembre 2026

[Articolo in PDF nella versione descritta](https://github.com/maberlanda/27-card-tensor-structure/blob/53dc55d7691a871eadc31726f5dc8d3eb3edce1c/paper/Articolo.pdf) · [Testo LaTeX nella versione descritta](https://github.com/maberlanda/27-card-tensor-structure/blob/53dc55d7691a871eadc31726f5dc8d3eb3edce1c/paper/articolo_corpo.tex) · [Versione precedente](https://github.com/maberlanda/27-card-tensor-structure/commit/33175d4449f7dc61861d421d2203dc1809b01706)

Questa nota documenta la revisione del 14 dicembre 2026. L’articolo è stato poi ulteriormente rivisto: sottotitolo, contenuti, bibliografia, numero di pagine e impronte della versione corrente sono diversi. Si veda l’[edizione italiana corrente](../paper/Articolo.pdf).

La revisione chiarisce quali osservazioni bastino a ricostruire un esito del gioco e quali consentano di riconoscerlo fra tutte le permutazioni. La versione integrale conserva il titolo, la numerazione dei risultati, la famiglia tensoriale estesa e l’appendice sulle distribuzioni rettangolari. Il sommario è stato aggiornato dopo la revisione del testo.

## Ricostruzione e riconoscimento

Nella ricostruzione si sa che la permutazione è digitalmente separabile e se ne cercano i fattori locali. Nel riconoscimento si deve decidere se una permutazione arbitraria sia separabile. Per $N=b^m$, con $b,m\ge 2$, i numeri minimi di osservazioni esatte nel caso peggiore sono i seguenti.

| Dati osservati | Ricostruzione | Riconoscimento |
|---|---:|---:|
| Singole somme di fibra | $m(b-1)$ | $m(b-1)$ |
| Immagini di singole posizioni | $b-1$ | $N-1$ |
| Somme di fibra su 27 carte | 6 | 6 |
| Immagini puntuali su 27 carte | 2 | 26 |

Per le ventisette carte, le immagini di 0 e 13 forniscono le immagini locali delle cifre 0 e 1 a ciascun livello. La terza è obbligata. Se la separabilità è da accertare, due posizioni inesplorate permettono ancora di scambiare due immagini dell’identità senza alterare i dati osservati.

Il §6.1 dimostra che nessuno dei quattro minimi diminuisce se una strategia deterministica sceglie ogni osservazione in base alle risposte precedenti. Si considerano separatamente i due tipi di dati. L’adattività riguarda la scelta delle osservazioni, mentre il gioco resta non adattivo. Il confronto conta le osservazioni e non misura il lavoro necessario per calcolarle.

La Proposizione 6.9 caratterizza le sottofamiglie fissate di singole somme. Per quelle sufficienti, il Teorema 6.10 stabilisce le soglie ottimali con errori reali di valore assoluto al più $\delta$ su ciascuna somma. Occorre $\delta<1/2$ per il riconoscimento e $\delta<b^{m-1}/2$ per la ricostruzione a separabilità nota. Il risultato sulle scelte adattive riguarda dati esatti.

## Altri interventi

- **§§1–4.** Precisato il rapporto con i risultati precedenti. La notazione distingue lo stadio $T_h$ dalla matrice di trasporto $\mathcal T_i(\pi)$. Il sommario richiama la ricostruzione dei fattori locali mediante matrici di incidenza.
- **§5.** Esplicitata l’equivalenza fra l’inversione interna dei mazzetti e un rovesciamento globale seguito da distribuzione ordinaria con raccolta corretta. Dimostrato che gli stadi ordinari senza rovesciamento generano il prodotto semidiretto descritto nell’Osservazione 5.5.
- **§§6–7.** Definite le somme per ogni permutazione. Distinti i valori candidati dalle permutazioni locali effettive. Esteso l’argomento di unicità agli esiti di partite interrotte. Precisate le soglie di ricostruzione per livello e la differenza fra errori reali e interi.
- **§8.** Dedotta la struttura ciclica dai cicli dei fattori. Le 27 classi di coniugio interne dei 216 esiti separabili su 27 carte si distribuiscono in sette tipi di ciclo nel gruppo simmetrico ambiente.
- **§9.** Conservate le formule di inversione, la lettura geometrica della dimostrazione di unicità e la delimitazione del confronto bibliografico. Precisate le ipotesi del criterio di riconoscimento.
- **Bibliografia.** Integrati Gergonne, Quintero (2006), Harrison–Brennan–Gapinski e Gruber–Holzer. Le 20 voci seguono l’ordine di prima citazione.

## Verifiche

Le verifiche computazionali della revisione comprendono l’enumerazione delle permutazioni su 4, 8 e 9 posizioni. Su 27 carte sono state controllate le 648 trasformazioni del gruppo con rotazioni, compresi i 216 esiti separabili, e le numerosità dei sette tipi di ciclo. Ulteriori controlli hanno riguardato il caso di 16 posizioni in base quattro.

Per le 27 carte sono state esaminate tutte le 382 sottofamiglie con meno di sei somme e le 27 sottofamiglie minime sufficienti. Per il riconoscimento puntuale sono state verificate le 351 scelte di 25 posizioni. Le scelte più piccole sono coperte per inclusione. La validità per strategie adattive discende dalla dimostrazione del §6.1. Non è stato enumerato l’intero gruppo simmetrico su 27 posizioni.

Il PDF finale compilato con XeLaTeX comprende 29 pagine. Il log non segnala errori, avvisi, caratteri mancanti o anomalie dei riquadri. Sono state verificate le destinazioni dei 51 rinvii e dei 30 richiami bibliografici. Il PDF contiene inoltre 25 annotazioni esterne, comprese due aree per il collegamento NUMDAM. Il Teorema 5.4 e l’Esempio 7.1 sono interamente alle pagine 13 e 21 rispettivamente.

## Identificazione dei file

Impronte SHA-256 della versione verificata. Per il sorgente si considerano testo UTF-8 e terminatori di riga LF.

| File | SHA-256 |
|---|---|
| `paper/articolo_corpo.tex` | `9b78ce2f87a121d82bdc37462dff7dd0d755aa061f8f00dc7402fb74f005c010` |
| `paper/Articolo.pdf` | `5b077ac93c2236991faac3d76066a0dc7d943f21df846e0586c7384ce6f6fcd4` |
