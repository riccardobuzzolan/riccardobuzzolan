# riccardobuzzolan (repository storico di redirect)

Cartella locale: `siti\portfolio-redirect` (prima chiamata portfolio)

## Scopo
Accompagnare i vecchi collegamenti al sito attuale https://riccardobuzzolan.github.io/. Non contiene un secondo portfolio.

## Stack
HTML statico + `vercel.json` (redirect permanente di tutti i percorsi). Nessun package.json.

## Comandi
Da verificare (vedi `docs/TECHNICAL.md` e la cartella `scripts/`).

## Repo e deploy
- GitHub: riccardobuzzolan/riccardobuzzolan, branch main
- Vercel: progetto `riccardo-buzzolan-portfolio`
- GitHub Pages: https://riccardobuzzolan.github.io/riccardobuzzolan/ (ignora `vercel.json`, usa il meta refresh)
- Firebase: non usato

## Vincoli
- Le pagine di fallback mantengono canonical, `noindex, follow`, meta refresh e link manuale. Non devono richiedere JavaScript.
- I parametri ricevuti non devono scegliere hostname o percorso della destinazione.

## Stato (17/12/2026)
Clone pulito di main fcb1197. Il sito vero è clonato in `..\portfolio`.

## Prossimo intervento
Da verificare.
