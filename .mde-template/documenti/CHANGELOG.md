# CHANGELOG

## 3.0.0 — 2026-12-08
- ⚠️ incompatibile: i workflow sono nella forma nuova (versione 4) e chiedono MdExplorer 2026.12.06.14 o più nuovo. Il giro comincia avviando il workflow; ogni agente ha il suo prompt, e chi risponde di un agente sceglie se i suoi passi partono da soli. Cosa fare: aggiorna MdExplorer prima del template, poi dai di nuovo fiducia ai tre agenti. I giri aperti con la versione 2 finiscono con quella.
- I documenti dei workflow si chiamano ora `fonte.workflow.md` e `controllo.workflow.md`, come i loro JSON: nell'albero hanno accanto l'icona per avviarli. Un progetto con la versione 2 va ricreato, o i percorsi vanno corretti a mano in `.development.yml`.

## 2.0.0 — 2026-10-21
- ⚠️ incompatibile: il template è nel formato 2 e chiede MdExplorer 2026.10.21.2 o più nuovo. Agenti, ruoli e workflow arrivano solo con la città degli agenti accesa; le skill stanno nella cartella del template e MDE le copia in .claude/skills/. Cosa fare: aggiorna MdExplorer prima di aggiornare il template; senza la città, accendila dalle impostazioni del progetto per avere gli agenti.
- Il metodo si chiama «Document Driven Development», in italiano e in inglese (era «Scrittura sistematica dei documenti»).

## 1.1.0 — 2026-10-20
- Lo strato comune parla anche inglese: i rami `en` (struttura) ed `example` (esempio), con agenti, workflow, skill, file iniziali e teoria in inglese, e le slide inglesi per la vetrina di «Crea nuovo progetto».

- Le schede italiane hanno tutte le sette sezioni (mancava «Formato dell'artefatto»).
## 1.0.0 — 2026-10-19
- Prima versione dello strato comune: il wiki del progetto (fonti intatte, pagine, indice, registro), tre agenti (redattore, revisore, bibliotecario), due workflow (una fonte nel wiki, il controllo del wiki), la skill `documenti-wiki` e la teoria degli LLM wiki. Serve MdExplorer 2026.10.19.14 o più nuovo.
