# CompositionQuest — Complete Composition Learning Platform

A responsive, offline-capable, static learning website modelled on the uploaded GrammarQuest-Expanded-Lessons project.

## Included
- 17 study chapters covering the A–Z subject areas and composition skills.
- 20 Intermediate essay prompts from the January 2026 Composition Assessment.
- 15 Final report prompts from the July 2026 Composition Assessment.
- Chapter explanations, subtopics, examples and practice tasks.
- Essay planning workspace and printable essay outline.
- Report planning workspace and printable report plan.
- 20-question knowledge quiz, chapter completion tracking, personal notes, progress backup and light/dark theme.
- Responsive layout and service-worker caching for offline use after first online visit.

## Publish directly to GitHub Pages
1. Extract the ZIP.
2. Upload **all files and folders inside this ZIP** to the root of your GitHub repository. `index.html` must be at the repository root.
3. In Settings → Pages, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. Open the published Pages URL. No npm, build step or GitHub Actions workflow is required.

## Run locally
Open `index.html` for basic use. For service-worker/offline testing, run a local static server, for example `python -m http.server 8000`, then open `http://localhost:8000`.

## Sources and scope
The 20 Intermediate prompts are from the Aquinas Intermediate Level Composition Assessment (January 2026). The 15 Final prompts are from the Aquinas Final Level Composition Assessment (July 2026). The teaching explanations, examples and practice tasks are supplementary educational content, not official model answers or marking schemes. Other earlier scanned papers were not fully verified page by page and are not claimed as completely covered.

## Privacy
Progress and notes are stored in local browser storage. No login, backend or database is required.
