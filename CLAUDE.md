# CLAUDE.md

Slide (in italiano) della lezione "Errori comuni nell'utilizzo di test
neuropsicologici" per il Master. La lezione è riusata ogni anno accademico.

## File
- `Errori_Test.qmd` → `quarto render Errori_Test.qmd` → `Errori_Test.pdf` (beamer, xelatex). Il PDF è versionato.
- `00-Template.qmd`: template beamer di base.
- `Figures/` è in `.gitignore`: le figure esistono solo in locale, quindi il render funziona solo su questa macchina.
- Licenza CC BY-NC-SA 4.0 (`LICENSE`, `README.md`).

## Git
- GitHub: `giorgioarcara/Master-Errori-Test-Neuropsicologici` (prima si chiamava `2025-Errori-Test-Neuropsicologici`).
- Un tag annotato per ogni anno accademico: `AAyyyyyyyy` (es. `AA20252026`).
- Quando si fa un rebase o un merge con un conflitto su `Errori_Test.pdf`, ricompilare il PDF invece di scegliere una delle due versioni.

## Domande Wooclap
- `Wooclap_domande.md`: una domanda per ciascuno dei 7 errori (E1–E7). È **solo locale** (in `.gitignore`): non va committato.
- Workflow: `.md` → Moodle XML (conversione fatta dall'utente) → import su Wooclap.
- Scopo: far riflettere su casi limite, **non** verificare. Nessuna risposta corretta (MC con tutte le `fraction="0"`).
- Tipi: MC oppure Word cloud. È probabile che l'import Moodle XML non supporti le Word cloud: vanno importate come domanda aperta o create a mano.
- Ogni blocco ha gli stessi campi: ID, Tipo, Momento (Inizio/Durante/Fine + titolo della slide), Domanda, Opzioni, Risposta corretta, Note per la discussione (da non esportare).
